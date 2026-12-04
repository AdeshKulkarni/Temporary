# Voucher Batch Processing: Redis-to-DB Flow & Status Lifecycle (`S` $\rightarrow$ `P` $\rightarrow$ `A`)

This document explains, step by step, how voucher records move from an uploaded Excel file into **Redis**, from **Redis** into the **Oracle Database**, and how `VOUCHER_POSTING.BATCH_STATUS` and `VOUCHER_POSTING_DATA.REQ_STATUS` transition from **`S`** $\rightarrow$ **`P`** $\rightarrow$ **`A`**, along with the exact files and methods responsible at every stage.

---

## Quick Reference Summary

| Phase | What Happens | File(s) Responsible | Method(s) Responsible | Status Change |
| :--- | :--- | :--- | :--- | :--- |
| **1. Put into Redis** | Excel is streamed, validated in 3 stages, GZIP-compressed into 5,000-row chunks, and cached in Redis. | `VoucherBulkUploadController.java`<br>`VoucherBulkValidationService.java`<br>`ExcelStreamingParser.java`<br>`VoucherRuleValidator.java`<br>`ValidationStateManager.java` | `initiateValidation()`<br>`processAsync()`<br>`parseExcelStream()`<br>`completeRequest()`<br>`saveRowsToRedis()` | Redis `BULK_STATUS`:<br>`PROCESSING` $\rightarrow$ `SUCCESS` |
| **2. Create Master (`S`)** | Master batch row is created synchronously in `VOUCHER_POSTING` before background DB inserts begin. | `VoucherActionController.java`<br>`VoucherCommandService.java` | `createBatchFromCache()`<br>`createBatchFromCacheAsync()` | `VOUCHER_POSTING.BATCH_STATUS` = **`'S'`**<br>`REQUEST_VOUCHER.STATUS` = **`'USED'`** |
| **3. Redis $\rightarrow$ DB (`S` $\rightarrow$ `P`)** | Chunks are read from Redis, unzipped, batch-inserted into `VOUCHER_POSTING_DATA`, and batch is flipped to Pending. | `VoucherAsyncWorker.java`<br>`ValidationStateManager.java` | `executeAsyncBatchCreation()`<br>`getTotalChunks()`<br>`getChunkFromCache()`<br>`processChunkRaw()` | `VOUCHER_POSTING_DATA.REQ_STATUS` = **`'P'`**<br>`VOUCHER_POSTING.BATCH_STATUS`: **`'S'`** $\rightarrow$ **`'P'`** |
| **4. Schedule Update (`S` $\rightarrow$ `P`)** | Updates schedule time & checks if all rows finished loading; flips `S` $\rightarrow$ `P` and notifies Checkers if ready. | `VoucherActionController.java`<br>`VoucherCommandService.java` | `updateSchedule()`<br>`updateBatchSchedule()` | `VOUCHER_POSTING.BATCH_STATUS`: **`'S'`** $\rightarrow$ **`'P'`** *(if all rows loaded)* |
| **5. Approval & Execution (`P` $\rightarrow$ `A`)** | Checker/Final Approver accepts batch; atomic lock flips `P` $\rightarrow$ `A`; Oracle procedure posts to GL and updates row statuses to `A`. | `VoucherActionController.java`<br>`VoucherWorkflowEngine.java`<br>`VoucherCommandService.java`<br>`VoucherAsyncWorker.java` | `processCheckerAction()`<br>`processWorkflowAction()`<br>`processBulkRequestsAsync()`<br>`executeAsyncBatchProcessing()`<br>`executeApprovalInTransaction()` | `VOUCHER_POSTING.BATCH_STATUS`: **`'P'`** $\rightarrow$ **`'A'`**<br>`VOUCHER_POSTING_DATA.REQ_STATUS`: **`'P'`** $\rightarrow$ **`'A'`** |

---

## Visual Status Flow

```mermaid
flowchart LR
    A["Excel Upload<br/>(Temp File)"] --> B["Redis Cache<br/>DATA_CHUNK_* (GZIP)"]
    B --> C["VOUCHER_POSTING<br/>BATCH_STATUS = 'S'"]
    C --> D["Insert 5k-row chunks into<br/>VOUCHER_POSTING_DATA (REQ_STATUS = 'P')"]
    D --> E["All Rows Inserted /<br/>Schedule Updated<br/>BATCH_STATUS = 'P'"]
    E --> F["Intermediate Checkers<br/>Accept (Stays 'P')"]
    F --> G["Final Approver Accepts<br/>Atomic Lock: BATCH_STATUS = 'A'"]
    G --> H["PROCESS_JOURNAL_BATCH<br/>REQ_STATUS = 'A'<br/>BATCH_STATUS = 'A'"]
```

---

## Phase 1: Putting Validated Records into Redis

When a user uploads an Excel file, the application avoids inserting unvalidated rows directly into Oracle. Instead, it validates everything in memory and caches the clean rows in **Redis** in compressed chunks.

### Step 1.1: Upload Entry Point
* **File:** `VoucherBulkUploadController.java`
* **Method:** `initiateValidation(MultipartFile file, LocalDate postingDate, HttpServletRequest request)`
* **Endpoint:** `POST /api/voucher/bulk-validate-init`
* **What it does:** Checks that the file is not empty and delegates to `voucherBulkValidationService.initiateValidation(file, postingDate)`. Returns a `requestId` immediately so the UI can poll for progress.

### Step 1.2: File Security Checks & Async Trigger
* **File:** `VoucherBulkValidationService.java`
* **Method:** `initiateValidation(MultipartFile file, LocalDate postingDate)`
* **What it does:**
  1. Validates file size (1 KB to 50 MB), filename characters/length, single extension (`.xls`/`.xlsx`), and MIME type.
  2. Generates a UUID `requestId` and copies the uploaded stream to a secure temporary file on disk (`UPLOAD_<requestId>_*.tmp`).
  3. Initializes `BulkUploadStateDto` (`status = "PROCESSING"`, `currentStage = 1`) and saves it to Redis via `stateManager.saveStatusToRedis(requestId, state)` (key: `BULK_STATUS_<requestId>`, TTL 2 hours).
  4. Launches `self.processAsync(...)` on the `@Async("bulkExecutor")` thread pool.

### Step 1.3: Streaming Parse & 3-Stage Validation
* **File:** `VoucherBulkValidationService.java`
* **Method:** `processAsync(String requestId, String tempFilePath, String filename, LocalDate postingDate)`
* **What it does:**
  1. Calls **`ExcelStreamingParser.parseExcelStream(is, postingDate)`** to stream rows into `List<ExcelRowData>` without loading the entire workbook into RAM.
  2. Runs 3 validation checks via **`VoucherRuleValidator`**:
     * `runFormatCheck(parsedRows)` — checks Dr/Cr, amount > 0, 10-digit CGL, 5-char Branch, 3-char Currency, and 2–30 alphanumeric Remarks.
     * `runDbCheck(parsedRows)` — checks Branch, Currency, and CGL against active Oracle master tables via `ValidationMasterService`.
     * `runBalanceCheck(parsedRows)` — verifies that Total Debits = Total Credits per `Branch + Currency + NORMAL/MEMO`.
  3. If any stage fails, `failRequest(...)` generates an error Excel report and caches it in Redis (`FILE_<requestId>_ERROR`).
  4. If all stages pass, it calls **`completeRequest(requestId, parsedRows, postingDate, hasProductColumn)`**.

### Step 1.4: Compressing & Writing Rows to Redis
* **File:** `VoucherBulkValidationService.java` $\rightarrow$ **`ValidationStateManager.java`**
* **Methods:** `completeRequest(...)` $\rightarrow$ **`saveRowsToRedis(String requestId, List<ExcelRowData> rows)`**
* **What it does:**
  1. Splits the validated `rows` list into chunks of **5,000 rows** each (`chunkSize = 5000`).
  2. Serializes each chunk to JSON and compresses it with `GZIPOutputStream`.
  3. Writes each compressed chunk to Redis under the key:
     * **`DATA_CHUNK_<requestId>_<chunkIndex>`** (TTL: **1 Hour**)
  4. Writes metadata (`totalChunks` and `totalRows`) to Redis under the key:
     * **`DATA_META_<requestId>`** (TTL: **1 Hour**)
  5. Updates `BULK_STATUS_<requestId>` to `status = "SUCCESS"` (Stage 4) with a 2,000-row UI preview.

---

## Phase 2: Moving Records from Redis to Oracle DB (Initial Status `'S'`)

When the Maker clicks **Submit**, the system creates the parent batch record with status **`'S'`** (Staging / Saving in progress) so Checkers cannot see a half-loaded batch while the background worker copies rows from Redis to Oracle.

### Step 2.1: Submit Entry Point
* **File:** `VoucherActionController.java`
* **Method:** `createBatchFromCache(CacheBatchPostingDto payload, String token)`
* **Endpoint:** `POST /api/voucher/create-batch-from-cache`
* **What it does:** Extracts `userId` and `userRole` from the JWT token and calls `commandService.createBatchFromCacheAsync(...)`. Returns `202 Accepted` with the newly generated `batchId`.

### Step 2.2: Creating the Master Batch Record with Status `'S'`
* **File:** `VoucherCommandService.java`
* **Method:** `createBatchFromCacheAsync(String requestId, String commonRemarks, String creatorId, Integer creatorRole, String vid, LocalDateTime scheduledTime)`
* **What it does:**
  1. **Distributed Lock:** Acquires a Redis lock `LOCK_REQ_<safeRequestId>` (TTL 60 minutes) to prevent duplicate submissions.
  2. **VID Lock & Consumption:** Runs `SELECT STATUS FROM REQUEST_VOUCHER WHERE VID = ? FOR UPDATE`. Confirms it is `ACTIVE`, then immediately updates `REQUEST_VOUCHER.STATUS = 'USED'` via `workflowEngine.updateVidStatus(safeVid, VoucherStatus.USED)`.
  3. **Sequence Generation:** Calls `sequenceService.getNextBatchId()` (`BATCH_SEQ`) and `sequenceService.getNextJournalIdPrefix()` (`JRNL_SEQ`).
  4. **Metadata Lookup:** Reads `DATA_META_<safeRequestId>` from Redis to obtain `totalRows`.
  5. **Workflow Routing:** Queries `WORKFLOW_TRANSITIONS` for `WORKFLOW_ORDER = 1` (to get `workflowCode`) and `WORKFLOW_ORDER = 2` (to get `firstApproverWorkflowId` for `PENDING_AT`).
  6. **Saves `VOUCHER_POSTING` with Status `'S'`:**
     * Sets **`posting.setBatchStatus("S")`**
     * Sets `recordsCount = totalRows`, `pendingAt = firstApproverWorkflowId`, and schedule fields (`IS_EXECUTION_SCHEDULED = "YES"/"NO"`, `SCHEDULED_TIME`).
     * Persists via `voucherPostingRepository.save(posting)`.
     * Logs `"Submitted"` or `"Submitted (Scheduled)"` into `VOUCHER_WORKFLOW`.
  7. **Post-Commit Async Handoff:** Registers `TransactionSynchronizationManager.registerSynchronization(afterCommit)` so that **only after the `'S'` master row is committed in Oracle**, it triggers:
     * `asyncWorker.executeAsyncBatchCreation(...)`.

### Step 2.3: Reading Chunks from Redis & Batch-Inserting into Oracle
* **File:** `VoucherAsyncWorker.java` (with helper calls to `ValidationStateManager.java`)
* **Method:** `executeAsyncBatchCreation(...)` (`@Async("bulkExecutor")`)
* **What it does:**
  1. Cleans any partial rows (`DELETE FROM VOUCHER_POSTING_DATA WHERE BATCH_ID = ?`).
  2. Calls **`validationStateManager.getTotalChunks(requestId)`** to read `DATA_META_<requestId>` from Redis.
  3. Uses a `Semaphore(3)` (backpressure) so at most **3 chunks (15,000 rows)** are held in JVM memory simultaneously, dispatching tasks to `chunkWorkerExecutor`.
  4. For each chunk index `0 .. totalChunks - 1`:
     * **Reads from Redis:** Calls **`validationStateManager.getChunkFromCache(requestId, chunkIndex)`**, which fetches `DATA_CHUNK_<requestId>_<chunkIndex>`, decompresses it via `GZIPInputStream`, and deserializes it back into `List<ExcelRowData>`.
     * **Writes to Oracle:** Calls **`self.processChunkRaw(...)`** (`@Transactional(propagation = Propagation.REQUIRES_NEW)`).

### Step 2.4: Row-Level JDBC Batch Insert (`REQ_STATUS = 'P'`)
* **File:** `VoucherAsyncWorker.java`
* **Method:** `processChunkRaw(...)`
* **What it does:**
  * Executes a high-speed `jdbcTemplate.batchUpdate(...)` inserting each 5,000-row chunk into **`VOUCHER_POSTING_DATA`**:
    * `REQ_ID` = `VOUCHER_POSTING_DATA_SEQ.NEXTVAL`
    * **`REQ_STATUS` = `'P'`** (Pending)
    * `REQ_DATE` = current IST timestamp (`Asia/Kolkata`)
    * `JOURNAL_ID` = `<journalPrefix>-<globalIdx>`
    * `REQ_AMOUNT` = positive for Credit (`CR`), negative for Debit (`DR`)
    * `REQ_BRANCH_CODE`, `REQ_CURRENCY`, `REQ_CGL`, `REQ_NARRATION`, `REQ_PRODUCT`

---

## Phase 3: Changing Status from `'S'` $\rightarrow$ `'P'` (Two Coordinated Paths)

Because bulk insertion runs asynchronously while the user may also confirm/update the schedule, your system uses a **double-safe mechanism** so `BATCH_STATUS` flips from **`'S'`** to **`'P'`** (making it visible to Checkers) **only after all rows are completely inserted**.

### Path A: Inside `VoucherAsyncWorker.executeAsyncBatchCreation(...)`
* **File:** `VoucherAsyncWorker.java`
* **When it runs:** Immediately after `CompletableFuture.allOf(...)` finishes all chunks.
* **What it does:**
  1. Verifies row count integrity (`successfulRowsCount.get() == totalRows`).
  2. Executes the status transition from **`'S'`** to **`'P'`**:
     ```sql
     UPDATE VOUCHER_POSTING
     SET BATCH_STATUS = 'P'
     WHERE BATCH_ID = ?
     AND BATCH_STATUS = 'S'
     ```
  3. Sends `100% COMPLETED` progress via `progressService.sendProgress(...)`.
  4. Queries `WORKFLOW_TRANSITIONS` (`WORKFLOW_ORDER = 2`) and notifies the first Checker role via `notificationWriterService.createNextStepApprovalNotification(...)`.
  5. Releases the Redis lock `LOCK_REQ_<requestId>` in the `finally` block.

### Path B: Inside `VoucherCommandService.updateBatchSchedule(...)`
* **File:** `VoucherActionController.java` $\rightarrow$ **`VoucherCommandService.java`**
* **Endpoint & Methods:** `POST /api/voucher/update-schedule` (`updateSchedule()`) $\rightarrow$ **`updateBatchSchedule(String rawBatchId, String scheduledTime)`**
* **What it does:**
  1. Confirms the batch exists in `VOUCHER_POSTING` and ensures `REQUEST_VOUCHER.STATUS` is set to `'USED'`.
  2. If `scheduledTime` is provided:
     * Validates it via `workflowEngine.validateScheduledTime(parsedTime, false)`.
     * Updates `VOUCHER_POSTING` (`SCHEDULED_TIME`, `IS_SCHEDULE_OVERRIDE = 'NO'`, `IS_EXECUTION_SCHEDULED = 'YES'`).
     * Updates `VOUCHER_WORKFLOW` (`LAST_ACTION = 'Submitted (Scheduled)'`, `SCHEDULED_TIME`).
  3. **Smart Double-Lock Check:** Runs a SQL check comparing expected rows (`VOUCHER_POSTING.RECORDS_COUNT`) vs. actual inserted rows (`COUNT(*) FROM VOUCHER_POSTING_DATA WHERE BATCH_ID = ?`):
     * **If `isDataLoaded == 1` (all chunks already finished):** Runs `UPDATE VOUCHER_POSTING SET BATCH_STATUS = 'P' WHERE BATCH_ID = ?` and immediately sends the Step 2 Checker notification.
     * **If `isDataLoaded == 0` (chunks still writing in background):** Does **not** flip to `'P'` and does **not** notify yet; defers both to `VoucherAsyncWorker.executeAsyncBatchCreation(...)` (Path A).

*(Note: For small manual entries via `POST /api/voucher/create-batch` $\rightarrow$ `VoucherCommandService.createBatchRequest(...)`, Redis and status `'S'` are bypassed completely—rows are inserted synchronously with `REQ_STATUS = 'P'` and `BATCH_STATUS = 'P'`.)*

---

## Phase 4: Accepting the Batch & Changing Status from `'P'` $\rightarrow$ `'A'`

Once `BATCH_STATUS = 'P'`, the batch appears in the Checker's inbox (`VoucherQueryService.getPendingBatchesForChecker(...)`).

### Step 4.1: Checker / Approver Action Entry Point
* **File:** `VoucherActionController.java`
* **Method:** `processCheckerAction(String token, ProcessVoucherRequestDto dto)`
* **Endpoint:** `POST /api/voucher/workflow/action`
* **What it does:** Extracts `userId` and `userRole` from the JWT token and calls `workflowEngine.processWorkflowAction(dto, userId, userRole)`.

### Step 4.2: Multi-Stage Workflow Progression
* **File:** `VoucherWorkflowEngine.java`
* **Method:** `processWorkflowAction(ProcessVoucherRequestDto dto, String executorId, Integer executorRole)`
* **What it does:**
  1. Validates mandatory remarks (2–30 alphanumeric characters + single spaces).
  2. Enforces **Segregation of Duties** (Maker cannot approve their own batch), checks role authorization against `WORKFLOW_TRANSITIONS.ALLOWED_ROLE_ID`, and prevents duplicate approvals by the same user.
  3. **If Intermediate Checker (`IS_FINAL_APPROVAL = 'N'`):**
     * Advances `VOUCHER_POSTING.PENDING_AT` to `WORKFLOW_ORDER + 1`.
     * **`BATCH_STATUS` remains `'P'`** so the next Checker can act on it.
     * Logs `"Approved (<stageName>)"` in `VOUCHER_WORKFLOW` and notifies creators.
  4. **If Final Approver (`IS_FINAL_APPROVAL = 'Y'`):**
     * Advances `PENDING_AT` to the Execution stage (`currentOrder + 1`).
     * Checks schedule rules / overrides (`overrideScheduleLapse`, `newScheduledTime`).
     * **Branch 1 — Scheduled for Future Time:**
       * Keeps **`BATCH_STATUS = 'P'`**, logs `"Final Approval(Scheduled)"` or `"Final Approval(Sch. Override)"`, and waits for the background scheduler to pick it up at `SCHEDULED_TIME`.
     * **Branch 2 — Immediate Execution:**
       * Logs `"Final Approval(Posted)"` or `"Final Approval(Imm. Override)"`.
       * Updates `REQUEST_VOUCHER.STATUS` to **`COMPLETED`**.
       * Triggers execution by calling **`commandService.processBulkRequestsAsync(execDto, executorId, executorRole)`**.

### Step 4.3: Atomic Execution Lock (`'P'` $\rightarrow$ `'A'`)
* **File:** `VoucherCommandService.java`
* **Method:** `processBulkRequestsAsync(BulkProcessVoucherPostingDto dto, String executorId, Integer executorRole)`
  *(Also callable directly via `VoucherActionController.processBulkRequests` at `POST /api/voucher/process-bulk`, or by the background scheduler for scheduled batches.)*
* **What it does:**
  1. Runs an atomic SQL lock to transition the batch from **`'P'`** to **`'A'`** and prevent double execution:
     ```sql
     UPDATE VOUCHER_POSTING
     SET BATCH_STATUS = 'A'
     WHERE BATCH_ID = ? AND BATCH_STATUS IN ('P', 'PENDING')
     ```
  2. If `updated == 0`, throws `IllegalStateException` (already processing or invalid state).
  3. Publishes `"Approval Queued..."` progress and hands off to **`asyncWorker.executeAsyncBatchProcessing(dto, executorId)`**.

### Step 4.4: Oracle Procedure Execution & Final `'A'` Commit
* **File:** `VoucherAsyncWorker.java`
* **Methods:** `executeAsyncBatchProcessing(...)` (`@Async("bulkExecutor")`) $\rightarrow$ **`executeApprovalInTransaction(...)`** (`@Transactional(propagation = Propagation.REQUIRES_NEW)`)
* **What it does:**
  1. Re-verifies Segregation of Duties (`creatorId != executorId`).
  2. Invokes the Oracle Stored Procedure:
     ```sql
     {call PROCESS_JOURNAL_BATCH(batchId, executorId, remarks, 'A', o_cursor)}
     ```
     * Inside Oracle, `PROCESS_JOURNAL_BATCH` inserts into `GL_TRANSACTIONS` and `VOUCHER_TRANSACTIONS`, merges into `GL_BALANCE`, returns updated balances in `o_cursor`, and updates all line items in **`VOUCHER_POSTING_DATA`**:
       * **`REQ_STATUS`: `'P'` $\rightarrow$ `'A'`** (with `EXECUTION_DATE` set to IST).
  3. Executes the final master table update in Oracle:
     ```sql
     UPDATE VOUCHER_POSTING
     SET BATCH_STATUS = 'A', EXECUTED_AT = SYSTIMESTAMP, EXECUTOR_ID = ?
     WHERE BATCH_ID = ?
     ```
  4. Logs `"Execution Completed"` in `VOUCHER_WORKFLOW` via `workflowEngine.logWorkflowAction(...)`.
  5. Calls **`hdfsSyncService.syncToDataLake(syncData)`** to sync balances to Hive/HDFS. If HDFS fails, it does **not** roll back Oracle—it inserts the `batchId` into `HDFS_SYNC_RETRY_QUEUE` for `HdfsRecoveryService.retryFailedHdfsSyncs()`.
  6. Sends `100% COMPLETED` progress and notifies the Maker that the batch was approved.

---

## Phase 5: What Happens on Failure or Rejection?

| Scenario | File & Method | Exact Status & Cleanup Behavior |
| :--- | :--- | :--- |
| **Crash during Redis $\rightarrow$ DB copy (`S`)** | `VoucherAsyncWorker.handleAsyncFailure()` | Reverts VID to `'ACTIVE'`, deletes orphan rows from `VOUCHER_POSTING_DATA`, and sets `VOUCHER_POSTING.BATCH_STATUS = 'Q'`. |
| **Checker Rejects Batch (`P`)** | `VoucherWorkflowEngine.processWorkflowAction()` | Sets `VOUCHER_POSTING.BATCH_STATUS = 'REJECTED'` (and `'R'`), sets `VOUCHER_POSTING_DATA.REQ_STATUS = 'R'`, logs `"Rejected (<stage>)"`, notifies all prior actors, and resets VID to `'ACTIVE'`. |
| **Oracle Procedure Fails during Execution (`A`)** | `VoucherAsyncWorker.handleAsyncApprovalError()` | Reverts `VOUCHER_POSTING.BATCH_STATUS = 'P'`, `IS_EXECUTION_SCHEDULED = 'NO'`, resets `PENDING_AT` to the final approval step, logs `"Execution Failed"` (with exact `ORA-XXXXX` code), and notifies Production Support (Role `52`) to retry. |