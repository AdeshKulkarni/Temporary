# Excel Upload & Validation API: Complete Technical Flow (Up to 6 Lakh Rows)

This document explains the updated **Excel Upload API** end-to-end—covering every class, method, validation stage, Redis key, and memory safeguard introduced to smoothly handle up to **6 lakh (600,000) rows** and **60 MB** files using only **~30–40 MB of JVM RAM**.

---

## 1. Quick Reference: Files & Methods Involved

| Step | Class / File | Method(s) | Responsibility |
| :--- | :--- | :--- | :--- |
| **1. API Entry** | `VoucherBulkUploadController.java` | `initiateValidation()` | Accepts `MultipartFile` at `POST /api/voucher/bulk-validate-init` and immediately returns a `requestId`. |
| **2. Security & Temp File** | `VoucherBulkValidationService.java` | `initiateValidation()` | Enforces 1 KB – 60 MB limit, filename/MIME rules, writes upload to `/tmp`, initializes Redis status, and triggers async processing. |
| **3. Master Data Preload** | `ValidationMasterService.java` | `getAllActiveBranches()`<br>`getAllActiveCurrencies()`<br>`getAllActiveCgls()` | Loads active Oracle master sets **once** per upload into fast `HashSet`s (with tuned JDBC fetch sizes). |
| **4. Streaming Parser** | `ExcelStreamingParser.java` | `streamExcelInChunks()` | Streams `.xlsx` rows from disk via `StreamingReader` and hands off **5,000 rows at a time** to a callback, clearing RAM after each chunk. |
| **5. Rule Validation** | `VoucherRuleValidator.java` | `runFormatCheck()`<br>`runDbCheckWithMasters()`<br>`accumulateBalance()` | Runs Stage 1 (Format), Stage 2 (DB master check), and accumulates Stage 3 (Debit/Credit balance) per chunk. |
| **6. Redis Chunk & State** | `ValidationStateManager.java` | `saveSingleChunkToRedis()`<br>`saveMetaToRedis()`<br>`deleteChunksFromRedis()`<br>`saveErrorFileToRedis()`<br>`updateState()` | GZIP-compresses and stores 5,000-row chunks in Redis, commits metadata only on full success, or purges chunks on failure. |
| **7. Error Report** | `ValidationReportGenerator.java` | `generateErrorExcelFast()` | Builds a streaming `SXSSFWorkbook(100)` error Excel file (capped at 50,000 error rows) with formula-injection protection. |
| **8. Status & Download** | `VoucherBulkUploadController.java`<br>`VoucherBulkValidationService.java`<br>`ValidationStateManager.java` | `getState()`<br>`getFileBytes()`<br>`getStatusFromRedis()` | Lets the frontend poll validation progress (`PROCESSING` / `SUCCESS` / `ERROR`) and download the error Excel if validation fails. |

---

## 2. End-to-End Visual Flow

```mermaid
flowchart TD
    A["Frontend uploads .xlsx<br/>POST /api/voucher/bulk-validate-init"] --> B["VoucherBulkValidationService.initiateValidation()<br/>Checks 1KB–60MB, Filename, MIME<br/>Saves to /tmp/UPLOAD_*.tmp"]
    B --> C["Save BULK_STATUS = PROCESSING (Stage 1)<br/>Return requestId immediately (Sync)"]
    B -. "@Async('bulkExecutor')" .-> D["processAsync() Starts"]

    D --> E["Preload Master Sets ONCE<br/>Branches, Currencies, CGLs"]
    E --> F["ExcelStreamingParser.streamExcelInChunks()<br/>Reads 5,000 rows into buffer"]

    F --> G["Stage 1: runFormatCheck(chunk)<br/>Stage 2: runDbCheckWithMasters(chunk)"]
    G --> H{"Any Format or<br/>DB Errors?"}

    H -- "Yes" --> I["Add bad rows to errorRows<br/>(capped at 50,000 rows)"]
    H -- "No" --> J["accumulateBalance(chunk, balanceMap)<br/>Capture first 2,000 rows for preview<br/>GZIP & save DATA_CHUNK_reqId_idx to Redis"]

    I --> K["buffer.clear() — Free RAM<br/>Loop next 5,000 rows"]
    J --> K

    K --> L{"End of File?<br/>Any Stage 1/2 Errors?"}
    L -- "Yes (Failed)" --> M["deleteChunksFromRedis()<br/>generateErrorExcelFast()<br/>Save FILE_reqId_ERROR<br/>Status = ERROR"]

    L -- "No (Clean)" --> N["Stage 3: Check balanceMap<br/>Every Branch + Currency + NORMAL/MEMO == 0?"]
    N -- "Unbalanced" --> O["Read back unbalanced rows from Redis (5k at a time)<br/>deleteChunksFromRedis()<br/>generateErrorExcelFast()<br/>Status = ERROR (Stage 3)"]

    N -- "All Balanced (0)" --> P["saveMetaToRedis(DATA_META_reqId)<br/>Status = SUCCESS (Stage 4) + 2,000-row Preview"]

    M --> Q["finally: Delete /tmp file & clear MDC"]
    O --> Q
    P --> Q
```

---

## 3. Detailed Step-by-Step Breakdown

### Phase 1: Synchronous Upload & Security Gate
1. **Controller Entry — `VoucherBulkUploadController.initiateValidation()`**
   * Receives the uploaded `MultipartFile` and `postingDate`.
   * Rejects empty files immediately and delegates to `voucherBulkValidationService.initiateValidation(file, postingDate)`.
2. **Security Validation — `VoucherBulkValidationService.initiateValidation()`**
   * **File Size Bounds:** Rejects files smaller than **1 KB** or larger than **60 MB** (`60L * 1024 * 1024`).
   * **Filename Safety:** Must be non-blank, $\le 35$ characters, contain only a single `.` (blocks double extensions like `.xlsx.exe`), and match `^[a-zA-Z0-9_\-\s\(\)]+\.(xlsx|xls)$`.
   * **MIME Check:** Accepts `.xlsx`, `.xls`, `application/octet-stream`, or `application/zip`.
   * **Zip Bomb Config (`static` block):** Sets `ZipSecureFile.setMinInflateRatio(0.0001)` and `ZipSecureFile.setMaxEntrySize(1 GB)` so compressed 6-lakh `.xlsx` files can expand `sheet1.xml` cleanly without false zip-bomb errors.
3. **Secure Disk Spill & Immediate Response**
   * Generates a unique `UUID` (`requestId`).
   * Creates a temp file on `/tmp` (`UPLOAD_<requestId>_*.tmp`) with strict `rw-------` POSIX permissions (only readable/writable by the app user) and streams the file straight to disk.
   * Writes initial status (`PROCESSING`, `currentStage = 1`) to Redis (`BULK_STATUS_<requestId>`).
   * Fires `self.processAsync(...)` on the **`bulkExecutor`** thread pool and **immediately returns `requestId`** to the frontend so the HTTP request never blocks or times out.

---

### Phase 2: Async Master Preload & Chunked Streaming Loop
Inside **`VoucherBulkValidationService.processAsync()`** (`@Async("bulkExecutor")`):

1. **Preload Reference Data Once**
   * Calls **`ValidationMasterService`**:
     * `getAllActiveBranches()` (`STATUS = 1`, JDBC `fetchSize = 5000`)
     * `getAllActiveCurrencies()` (`FLAG = 1`, JDBC `fetchSize = 1000`)
     * `getAllActiveCgls()` (`STATUS = 1`, JDBC `fetchSize = 2000`)
   * Stored in `HashSet<String>` for $O(1)$ instant lookups across all 6 lakh rows without hitting Oracle again.
2. **Stream File in 5,000-Row Chunks — `ExcelStreamingParser.streamExcelInChunks()`**
   * Uses `com.github.pjfanning.xlsx.StreamingReader` (`rowCacheSize = 100`, `bufferSize = 4096`) to read the `.xlsx` XML sequentially from disk.
   * Skips empty rows and the header row (row 0 if it contains `"branch"` or `"batch"`).
   * Parses each row into an `ExcelRowData` object (supports both standard 7-column and 14-column system formats, pads branch codes, cleans amounts, and detects if `Product Code` is populated).
   * Every time `buffer` reaches **`5,000` rows** (and once more for the final remainder), it invokes the `chunkConsumer` callback and immediately calls **`buffer.clear()`** so JVM heap stays flat (~30–40 MB).
3. **Per-Chunk Validation & Redis Caching (Inside `chunkConsumer`)**
   * **Stage 1 — `VoucherRuleValidator.runFormatCheck(chunk)`:** Validates mandatory fields, `Dr`/`Cr` type, non-zero positive amount (up to 16 digits / 4 decimals), 5-digit branch, 3-letter currency, 10-digit CGL, optional 8-digit product code, and 2–30 alphanumeric remarks.
   * **Stage 2 — `VoucherRuleValidator.runDbCheckWithMasters(chunk, validBranches, validCurrs, validCgls)`:** If no Stage 1 errors exist, checks every row in parallel (`chunk.parallelStream()`) against the preloaded Oracle master `HashSet`s.
   * **If the chunk has errors:** Appends only failing rows to `errorRows` (capped at **`50,000` rows** to protect RAM) and increments `totalErrorCount`.
   * **If the chunk is clean:**
     1. Calls **`VoucherRuleValidator.accumulateBalance(chunk, balanceMap)`** to add each row's signed value (`Credit` = negative, `Debit` = positive) into `balanceMap` keyed by `Branch_Currency_NORMAL` or `Branch_Currency_MEMO` (CGL starting with `5` = `MEMO`).
     2. Captures the first **2,000 rows** into `preview` (via `mapToPreview()`).
     3. Calls **`ValidationStateManager.saveSingleChunkToRedis(requestId, chunkIndex, chunk)`**, which serializes the 5,000 rows to JSON, GZIP-compresses them (~150–250 KB), and writes them to Redis under `DATA_CHUNK_<requestId>_<chunkIndex>` (TTL: **1 hour**).

---

### Phase 3: Stage 1/2 Short-Circuit & Stage 3 Global Balance Check
Once `streamExcelInChunks()` finishes reading the entire file:

1. **Empty File Guard:** If `totalRows == 0`, throws `InvalidDataException` and marks status `ERROR`.
2. **If Stage 1 or Stage 2 Failed Anywhere in the File:**
   * Calls **`ValidationStateManager.deleteChunksFromRedis(requestId, savedChunksCount)`** to immediately purge any earlier clean chunks already written to Redis.
   * Calls **`failStreamedRequest()`** (Stage 1 or Stage 2).
3. **Stage 3 — Global Balance Verification:**
   * Updates Redis status to Stage 3 (`"Checking Balances..."`).
   * Scans `balanceMap` (which accumulated totals across **all** rows from Row 1 to Row 6,00,000—so matching Debit/Credit rows can be in any random order).
   * Any `Branch_Currency_NORMAL/MEMO` key whose net sum is $\ne 0$ is added to `unbalancedKeys`.
   * **If unbalanced:**
     * Reads back the cached chunks from Redis **5,000 rows at a time** via `stateManager.getChunkFromCache(requestId, i)`, attaches the balance mismatch error message to rows belonging to `unbalancedKeys` (capped at 50,000 rows for the report), purges all Redis chunks via `deleteChunksFromRedis()`, and calls **`failStreamedRequest()`** (Stage 3).

---

### Phase 4: Success Commit vs. Failure & Cleanup

#### Path A: All 3 Stages Passed (`SUCCESS`)
1. Calls **`ValidationStateManager.saveMetaToRedis(requestId, savedChunksCount, streamResult.totalRows)`** — writes `DATA_META_<requestId>` (`totalChunks`, `totalRows`, TTL: **1 hour**). Because metadata is written *last*, a partial or invalid upload can **never** be submitted to Oracle.
2. Calls **`completeStreamedRequest(requestId, preview, hasProductColumn)`** — updates `BULK_STATUS_<requestId>` to:
   * `status = "SUCCESS"`
   * `currentStage = 4`
   * `previewDataJson` = JSON of the first 2,000 rows for the UI table.

#### Path B: Any Stage Failed (`ERROR`)
Inside **`failStreamedRequest()`**:
1. Calls **`ValidationReportGenerator.generateErrorExcelFast(errorRows, hasProductColumn)`**:
   * Uses `SXSSFWorkbook(100)` (streaming Excel writer) to write the failing rows with a red `ERRORS` column.
   * Calls `sanitize()` on every text cell to prefix leading `=`, `+`, `-`, `@` with `'` (prevents Excel CSV/Formula Injection).
2. Calls **`ValidationStateManager.saveErrorFileToRedis(requestId, excel)`** — stores the error `.xlsx` bytes in Redis under `FILE_<requestId>_ERROR` (TTL: **30 minutes**).
3. Updates `BULK_STATUS_<requestId>` to `status = "ERROR"`, `hasErrorFile = true`, `errorCount = totalErrorCount`.

#### Guaranteed Cleanup (`finally` block)
* Deletes the temporary `/tmp/UPLOAD_<requestId>_*.tmp` file from disk.
* Clears `MDC` logging context.

---

### Phase 5: Frontend Polling & Error File Download
* **Polling Progress:** Frontend polls the status endpoint $\rightarrow$ `VoucherBulkValidationService.getState(reqId)` $\rightarrow$ `ValidationStateManager.getStatusFromRedis(reqId)` (sanitizes `reqId` via `sanitizeIdLocal` and reads `BULK_STATUS_<reqId>`).
* **Downloading Error Report:** If `status == "ERROR"` and `hasErrorFile == true`, frontend hits the file download endpoint $\rightarrow$ `VoucherBulkValidationService.getFileBytes(reqId, "ERROR")` $\rightarrow$ `ValidationStateManager.getFileBytes(reqId, type)` (reads `FILE_<reqId>_ERROR`).
* **Next Step (Submit):** Once `status == "SUCCESS"`, the Maker clicks **Submit**, passing `requestId` to `POST /api/voucher/create-batch-from-cache`, which reads `DATA_META_<reqId>` and `DATA_CHUNK_<reqId>_*` from Redis and loads them into Oracle.

---

## 4. Redis Keys Used by the Excel Upload API

| Redis Key Pattern | Written By | TTL | Contents |
| :--- | :--- | :--- | :--- |
| `BULK_STATUS_<requestId>` | `ValidationStateManager.saveStatusToRedis()` / `updateState()` | 2 Hours | JSON of `BulkUploadStateDto` (status, stage 1–4, totalRows, errorCount, 2,000-row preview). |
| `DATA_CHUNK_<requestId>_<0..N>` | `ValidationStateManager.saveSingleChunkToRedis()` | 1 Hour | GZIP-compressed JSON array of 5,000 validated `ExcelRowData` rows (~150–250 KB each). |
| `DATA_META_<requestId>` | `ValidationStateManager.saveMetaToRedis()` | 1 Hour | JSON `{ totalChunks, totalRows }` — committed **only** after all 3 stages pass. |
| `FILE_<requestId>_ERROR` | `ValidationStateManager.saveErrorFileToRedis()` | 30 Mins | Raw bytes of the generated `.xlsx` Error Report (only created if validation fails). |

---

## 5. Key Production Safeguards Built Into This Flow

1. **Flat ~30–40 MB RAM Usage:** Even a 6-lakh-row file never holds more than 5,000 rows in JVM memory at once.
2. **Random Row Order Support:** `balanceMap` sums Debit/Credit totals across the entire file, so a Debit on Row 1 and its matching Credit on Row 6,00,000 balance cleanly.
3. **Atomic Consistency:** `DATA_META_<reqId>` is written only after Stage 1, 2, and 3 all pass; any failure immediately deletes partial Redis chunks.
4. **Error-File OOM Protection:** Even if a user uploads a completely corrupted 6-lakh-row file, the error report caps collected rows at 50,000 so the server never crashes building the error Excel.
5. **Security Hardening:** Strict 60 MB cap, 1 GB `ZipSecureFile` limit, POSIX `rw-------` temp files, character-whitelist ID sanitization (`sanitizeIdLocal`), and Excel formula-injection sanitization.