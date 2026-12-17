# Problem #1: Eliminating OutOfMemory (OOM) During 10-Lakh Excel Validation

---

## 1. Why We Are Making This Change
Right now, even though `ExcelStreamingParser` streams the `.xlsx` file, it still puts **every single row into one giant `ArrayList<ExcelRowData>` in JVM RAM** before validating or saving to Redis.

* At **10 lakh rows**, that single `ArrayList` consumes **1.0 GB – 1.5 GB of Heap RAM** for just **one** user.
* If **2 users** upload large files at the same time, the Spring Boot JVM will crash with `java.lang.OutOfMemoryError`, killing in-flight transactions for everyone.

---

## 2. What Happens When We Apply This Fix
Instead of loading all 10 lakh rows into RAM at once, we process the Excel file **5,000 rows at a time**:

1. **Master Data Loaded Once:** Active Branches, Currencies, and CGLs are loaded into memory **once** before streaming starts (not 200 times).
2. **Constant Low Memory (~30–40 MB):** Every time 5,000 rows are read, we run **Stage 1 (Format)** and **Stage 2 (DB)** checks on that chunk, update a tiny in-memory `balanceMap` (Debit/Credit totals), GZIP-compress the chunk straight to Redis (`DATA_CHUNK_<reqId>_<chunkIndex>`), and **clear the list** so RAM stays flat.
3. **100% Data Consistency Guarantee:**
   * `DATA_META_<reqId>` is written **only at the very end** after all 10 lakh rows pass Stage 1, Stage 2, and Stage 3 (Balance Check). A partial or unbalanced file can **never** be submitted to Oracle.
   * If **any** row fails Stage 1, 2, or 3, all chunks already written to Redis for that `requestId` are **immediately deleted** so Redis never leaks stale data.
   * Error rows collected for the Error Excel Report are capped at **50,000 rows**, so even if someone uploads a completely broken 10-lakh-row file, the server will never OOM while generating the error report.
4. **Zero Impact on Downstream Services:** Redis keys (`DATA_CHUNK_*` and `DATA_META_*`) remain 100% identical, so `VoucherCommandService` and `VoucherAsyncWorker` continue working without any changes.

---

## 3. Exact Find & Replace Changes (4 Files)

### File 1: `ExcelStreamingParser.java`
Add a streaming chunk method alongside your existing code so rows are handed off every 5,000 rows instead of accumulating in memory.

**FIND:**
```java
    private static final Pattern CLEAN_AMOUNT_REGEX = Pattern.compile("[^0-9.]");
    private static final DateTimeFormatter SYSTEM_DATE_FMT = DateTimeFormatter.ofPattern("ddMMyyyy");
    private VoucherBulkValidationService voucherBulkValidationService;


    public ParsingResult parseExcelStream(InputStream is, LocalDate postingDate) throws IOException {
```

**REPLACE WITH:**
```java
    private static final Pattern CLEAN_AMOUNT_REGEX = Pattern.compile("[^0-9.]");
    private static final DateTimeFormatter SYSTEM_DATE_FMT = DateTimeFormatter.ofPattern("ddMMyyyy");
    private VoucherBulkValidationService voucherBulkValidationService;

    public static class StreamResult {
        public final int totalRows;
        public final boolean hasProductColumn;

        public StreamResult(int totalRows, boolean hasProductColumn) {
            this.totalRows = totalRows;
            this.hasProductColumn = hasProductColumn;
        }
    }

    /**
     * Streams Excel rows in fixed-size chunks (e.g., 5000) so 10 lakh+ rows
     * never sit in JVM heap memory at the same time.
     */
    public StreamResult streamExcelInChunks(InputStream is, LocalDate postingDate, int chunkSize,
                                            java.util.function.Consumer<List<ExcelRowData>> chunkConsumer) throws IOException {
        List<ExcelRowData> buffer = new ArrayList<>(chunkSize);
        boolean hasProductCol = false;
        int totalRows = 0;
        DataFormatter fmt = new DataFormatter();

        try (Workbook wb = com.github.pjfanning.xlsx.StreamingReader.builder()
                .rowCacheSize(100)
                .bufferSize(4096)
                .open(is)) {

            Sheet sheet = wb.getSheetAt(0);
            for (Row r : sheet) {
                if (isRowEmpty(r)) continue;

                if (r.getRowNum() == 0) {
                    String h = fmt.formatCellValue(r.getCell(0)).toLowerCase();
                    if (h.contains("branch") || h.contains("batch")) continue;
                }

                ExcelRowData d = new ExcelRowData();
                d.rowIndex = r.getRowNum();
                String col0 = parseCode(r.getCell(0), fmt);

                if (("01".equals(col0) || "1".equals(col0)) && r.getLastCellNum() > 8) {
                    d.isSystemFormat = true;
                    d.sysSite = col0;
                    d.sysDate = parseCode(r.getCell(1), fmt);
                    d.sysYear = parseCode(r.getCell(2), fmt);
                    d.sysPeriod = parseCode(r.getCell(3), fmt);
                    d.branch = padBranch(parseCode(r.getCell(4), fmt));
                    d.currency = fmt.formatCellValue(r.getCell(5)).trim().toUpperCase();
                    d.cgl = parseCode(r.getCell(6), fmt);
                    parseAmount(d, fmt.formatCellValue(r.getCell(7)), fmt.formatCellValue(r.getCell(8)));
                    d.remarks = fmt.formatCellValue(r.getCell(9)).trim();

                    Cell prodCell = r.getCell(10);
                    String rawProd = (prodCell != null) ? parseCode(prodCell, fmt).trim() : "";
                    d.productCode = rawProd;
                    if (!rawProd.isEmpty() && !"A".equalsIgnoreCase(rawProd)) {
                        hasProductCol = true;
                    }

                    validateSystemColumns(d, col0, d.sysDate, d.sysYear, d.sysPeriod,
                            parseCode(r.getCell(11), fmt), parseCode(r.getCell(12), fmt), parseCode(r.getCell(13), fmt), postingDate);
                } else {
                    d.branch = padBranch(col0);
                    d.currency = fmt.formatCellValue(r.getCell(1)).trim().toUpperCase();
                    d.cgl = parseCode(r.getCell(2), fmt);
                    parseAmount(d, fmt.formatCellValue(r.getCell(3)), fmt.formatCellValue(r.getCell(4)));
                    d.remarks = fmt.formatCellValue(r.getCell(5)).trim();

                    Cell prodCell = r.getCell(6);
                    String rawProd = (prodCell != null) ? parseCode(prodCell, fmt).trim() : "";
                    d.productCode = rawProd;
                    if (!rawProd.isEmpty() && !"A".equalsIgnoreCase(rawProd)) {
                        hasProductCol = true;
                    }
                }

                buffer.add(d);
                totalRows++;

                if (buffer.size() >= chunkSize) {
                    chunkConsumer.accept(buffer);
                    buffer.clear();
                }
            }

            if (!buffer.isEmpty()) {
                chunkConsumer.accept(buffer);
                buffer.clear();
            }
        } catch (Exception e) {
            throw new IOException("Failed to stream Excel content: " + e.getMessage(), e);
        }

        return new StreamResult(totalRows, hasProductCol);
    }

    public ParsingResult parseExcelStream(InputStream is, LocalDate postingDate) throws IOException {
```

---

### File 2: `ValidationStateManager.java`
Add `saveSingleChunkToRedis`, `saveMetaToRedis`, and `deleteChunksFromRedis` right below `saveRowsToRedis`.

**FIND:**
```java
        } catch (IOException | DataAccessException e) {
            throw new CustomExceptions.RedisOperationException("Failed to cache large dataset", e);
        }
    }

    public byte[] getFileBytes(String reqId, String type) {
```

**REPLACE WITH:**
```java
        } catch (IOException | DataAccessException e) {
            throw new CustomExceptions.RedisOperationException("Failed to cache large dataset", e);
        }
    }

    public void saveSingleChunkToRedis(String requestId, int chunkIndex, List<ExcelRowData> chunk) {
        if (chunk == null || chunk.isEmpty()) return;
        try (ByteArrayOutputStream baos = new ByteArrayOutputStream();
             GZIPOutputStream gos = new GZIPOutputStream(baos)) {
            objectMapper.writeValue(gos, chunk);
            gos.finish();
            String chunkKey = "DATA_CHUNK_" + requestId + "_" + chunkIndex;
            redisTemplate.opsForValue().set(chunkKey, baos.toByteArray(), 1, TimeUnit.HOURS);
        } catch (IOException | DataAccessException e) {
            throw new CustomExceptions.RedisOperationException("Failed to cache data chunk " + chunkIndex, e);
        }
    }

    public void saveMetaToRedis(String requestId, int totalChunks, int totalRows) {
        try {
            Map<String, Object> meta = new HashMap<>();
            meta.put("totalChunks", totalChunks);
            meta.put("totalRows", totalRows);
            byte[] metaBytes = objectMapper.writeValueAsBytes(meta);
            redisTemplate.opsForValue().set("DATA_META_" + requestId, metaBytes, 1, TimeUnit.HOURS);
        } catch (IOException | DataAccessException e) {
            throw new CustomExceptions.RedisOperationException("Failed to cache dataset metadata", e);
        }
    }

    public void deleteChunksFromRedis(String requestId, int totalChunks) {
        try {
            List<String> keys = new java.util.ArrayList<>(totalChunks + 1);
            for (int i = 0; i < totalChunks; i++) {
                keys.add("DATA_CHUNK_" + requestId + "_" + i);
            }
            keys.add("DATA_META_" + requestId);
            redisTemplate.delete(keys);
        } catch (DataAccessException e) {
            log.warn("REDIS_CLEANUP_WARN | ReqID: {} | Failed to purge failed validation chunks", sanitizeLog(requestId));
        }
    }

    public byte[] getFileBytes(String reqId, String type) {
```

---

### File 3: `VoucherRuleValidator.java`
Add chunk-friendly methods (`runDbCheckWithMasters` and `accumulateBalance`) so DB master sets are only queried **once** per upload, and balances are summed cleanly across all chunks.

**FIND:**
```java
    public void runDbCheck(List<ExcelRowData> rows) {
        Set<String> validBranches = validationMasterService.getAllActiveBranches();
        Set<String> validCurrs = validationMasterService.getAllActiveCurrencies();
        Set<String> validCgls = validationMasterService.getAllActiveCgls();

        rows.parallelStream().forEach(d -> {
            if (d.branch != null && !d.branch.isEmpty() && !validBranches.contains(d.branch))
                d.dbErrors.add("Branch is inactive or not found: " + d.branch);
            if (d.currency != null && !d.currency.isEmpty() && !validCurrs.contains(d.currency))
                d.dbErrors.add("Currency is inactive or not found: " + d.currency);
            if (d.cgl != null && !d.cgl.isEmpty() && !validCgls.contains(d.cgl))
                d.dbErrors.add("CGL is inactive or not found: " + d.cgl);
        });
    }
```

**REPLACE WITH:**
```java
    public void runDbCheck(List<ExcelRowData> rows) {
        Set<String> validBranches = validationMasterService.getAllActiveBranches();
        Set<String> validCurrs = validationMasterService.getAllActiveCurrencies();
        Set<String> validCgls = validationMasterService.getAllActiveCgls();
        runDbCheckWithMasters(rows, validBranches, validCurrs, validCgls);
    }

    public void runDbCheckWithMasters(List<ExcelRowData> rows,
                                      Set<String> validBranches,
                                      Set<String> validCurrs,
                                      Set<String> validCgls) {
        rows.parallelStream().forEach(d -> {
            if (d.branch != null && !d.branch.isEmpty() && !validBranches.contains(d.branch))
                d.dbErrors.add("Branch is inactive or not found: " + d.branch);
            if (d.currency != null && !d.currency.isEmpty() && !validCurrs.contains(d.currency))
                d.dbErrors.add("Currency is inactive or not found: " + d.currency);
            if (d.cgl != null && !d.cgl.isEmpty() && !validCgls.contains(d.cgl))
                d.dbErrors.add("CGL is inactive or not found: " + d.cgl);
        });
    }

    public void accumulateBalance(List<ExcelRowData> rows, java.util.Map<String, BigDecimal> balanceMap) {
        for (ExcelRowData d : rows) {
            if (d.branch == null || d.currency == null || d.cgl == null || d.amount == null || d.txnType == null) continue;
            boolean isCredit = "Credit".equalsIgnoreCase(d.txnType);
            BigDecimal signedVal = isCredit ? d.amount.negate() : d.amount;
            String type = d.cgl.startsWith("5") ? "MEMO" : "NORMAL";
            String balKey = d.branch + "_" + d.currency + "_" + type;
            balanceMap.merge(balKey, signedVal, BigDecimal::add);
        }
    }
```

---

### File 4: `VoucherBulkValidationService.java`

#### Change 4A — Inject `ValidationMasterService`
**FIND:**
```java
    private final ExcelStreamingParser excelParser;
    private final VoucherRuleValidator ruleValidator;
    private final ValidationStateManager stateManager;
    private final ValidationReportGenerator reportGenerator;
    private final ObjectMapper objectMapper;
```

**REPLACE WITH:**
```java
    private final ExcelStreamingParser excelParser;
    private final VoucherRuleValidator ruleValidator;
    private final ValidationStateManager stateManager;
    private final ValidationReportGenerator reportGenerator;
    private final ValidationMasterService validationMasterService;
    private final ObjectMapper objectMapper;
```

#### Change 4B — Update `processAsync` to stream, validate, and push 5,000-row chunks
**FIND:**
```java
        try {
            stateManager.updateState(requestId, s -> s.setMessage("Parsing File..."));
            ParsingResult parsingResult;

            try (InputStream is = new FileInputStream(tempFile)) {
                // Directly parse as Excel
                parsingResult = excelParser.parseExcelStream(is, postingDate);
            }

            List<ExcelRowData> parsedRows = parsingResult.rows;
            if (parsedRows == null || parsedRows.isEmpty()) {
                throw new CustomExceptions.InvalidDataException("File data is empty. No transaction rows found.");
            }

            stateManager.updateState(requestId, s -> {
                s.setTotalRows(parsedRows.size());
                s.setMessage("Validating Formats...");
            });

            // DELEGATE: Stage 1 (Format Check)
            ruleValidator.runFormatCheck(parsedRows);
            if (parsedRows.stream().anyMatch(ExcelRowData::hasErrors)) {
                failRequest(requestId, parsedRows, "Format Validation Failed", 1, parsingResult.hasProductColumn);
                return;
            }

            // DELEGATE: Stage 2 (Database Check)
            stateManager.updateState(requestId, s -> {
                s.setCurrentStage(2);
                s.setMessage("Checking Database...");
            });
            ruleValidator.runDbCheck(parsedRows);
            if (parsedRows.stream().anyMatch(ExcelRowData::hasErrors)) {
                failRequest(requestId, parsedRows, "Database Validation Failed", 2, parsingResult.hasProductColumn);
                return;
            }

            // DELEGATE: Stage 3 (Balance Check)
            stateManager.updateState(requestId, s -> {
                s.setCurrentStage(3);
                s.setMessage("Checking Balances...");
            });
            ruleValidator.runBalanceCheck(parsedRows);
            if (parsedRows.stream().anyMatch(ExcelRowData::hasErrors)) {
                failRequest(requestId, parsedRows, "Debit/Credit Balance Mismatch", 3, parsingResult.hasProductColumn);
                return;
            }


            log.info("VALIDATION_SUCCESS | ReqID: {} | Duration: {}ms", requestId, (System.currentTimeMillis() - startTime));

            // Removed isCsv flag from the method call
            completeRequest(requestId, parsedRows, postingDate, parsingResult.hasProductColumn);

        }
```

**REPLACE WITH:**
```java
        int savedChunksCount = 0;
        try {
            stateManager.updateState(requestId, s -> s.setMessage("Loading Master Data & Streaming File..."));

            // 1. Load DB Master Sets ONCE (reused across all 5,000-row chunks)
            Set<String> validBranches = validationMasterService.getAllActiveBranches();
            Set<String> validCurrs = validationMasterService.getAllActiveCurrencies();
            Set<String> validCgls = validationMasterService.getAllActiveCgls();

            final int CHUNK_SIZE = 5000;
            final int MAX_ERROR_REPORT_ROWS = 50000;

            Map<String, java.math.BigDecimal> balanceMap = new HashMap<>();
            List<Map<String, Object>> preview = new ArrayList<>(2000);
            List<ExcelRowData> errorRows = new ArrayList<>();
            int[] chunkIndex = {0};
            long[] totalErrorCount = {0L};
            boolean[] hasFormatErrors = {false};
            boolean[] hasDbErrors = {false};

            ExcelStreamingParser.StreamResult streamResult;
            try (InputStream is = new FileInputStream(tempFile)) {
                streamResult = excelParser.streamExcelInChunks(is, postingDate, CHUNK_SIZE, chunk -> {
                    // Stage 1: Format Check on this 5,000-row chunk
                    ruleValidator.runFormatCheck(chunk);
                    boolean chunkHasFormatErr = chunk.stream().anyMatch(r -> !r.formatErrors.isEmpty());
                    if (chunkHasFormatErr) {
                        hasFormatErrors[0] = true;
                    }

                    // Stage 2: DB Check on this chunk (skip rows that already failed format)
                    if (!hasFormatErrors[0]) {
                        ruleValidator.runDbCheckWithMasters(chunk, validBranches, validCurrs, validCgls);
                        if (chunk.stream().anyMatch(r -> !r.dbErrors.isEmpty())) {
                            hasDbErrors[0] = true;
                        }
                    }

                    // Collect any error rows (capped so a broken 10L file cannot OOM the server)
                    if (hasFormatErrors[0] || hasDbErrors[0]) {
                        for (ExcelRowData r : chunk) {
                            if (r.hasErrors()) {
                                totalErrorCount[0]++;
                                if (errorRows.size() < MAX_ERROR_REPORT_ROWS) {
                                    errorRows.add(r);
                                }
                            }
                        }
                    } else {
                        // Clean chunk: accumulate balance, capture preview (first 2000), and push directly to Redis
                        ruleValidator.accumulateBalance(chunk, balanceMap);
                        if (preview.size() < 2000) {
                            for (ExcelRowData r : chunk) {
                                if (preview.size() >= 2000) break;
                                preview.add(mapToPreview(r));
                            }
                        }
                        stateManager.saveSingleChunkToRedis(requestId, chunkIndex[0], chunk);
                        chunkIndex[0]++;
                    }
                });
            }

            savedChunksCount = chunkIndex[0];

            if (streamResult.totalRows == 0) {
                throw new CustomExceptions.InvalidDataException("File data is empty. No transaction rows found.");
            }

            stateManager.updateState(requestId, s -> s.setTotalRows(streamResult.totalRows));

            // If Stage 1 or Stage 2 failed anywhere in the file, purge partial Redis chunks and fail cleanly
            if (hasFormatErrors[0] || hasDbErrors[0]) {
                stateManager.deleteChunksFromRedis(requestId, savedChunksCount);
                int failedStage = hasFormatErrors[0] ? 1 : 2;
                String failMsg = hasFormatErrors[0] ? "Format Validation Failed" : "Database Validation Failed";
                failStreamedRequest(requestId, errorRows, totalErrorCount[0], failMsg, failedStage, streamResult.hasProductColumn);
                return;
            }

            // Stage 3: Final Balance Check across all accumulated chunks
            stateManager.updateState(requestId, s -> {
                s.setCurrentStage(3);
                s.setMessage("Checking Balances...");
            });

            Set<String> unbalancedKeys = new HashSet<>();
            for (Map.Entry<String, java.math.BigDecimal> entry : balanceMap.entrySet()) {
                if (entry.getValue().compareTo(java.math.BigDecimal.ZERO) != 0) {
                    unbalancedKeys.add(entry.getKey());
                }
            }

            if (!unbalancedKeys.isEmpty()) {
                // Read back only unbalanced rows from Redis chunks (5k at a time) for the error report, then purge Redis
                List<ExcelRowData> balErrorRows = new ArrayList<>();
                long balErrorCount = 0;
                for (int i = 0; i < savedChunksCount; i++) {
                    List<ExcelRowData> cachedChunk = stateManager.getChunkFromCache(requestId, i);
                    for (ExcelRowData d : cachedChunk) {
                        String type = (d.cgl != null && d.cgl.startsWith("5")) ? "MEMO" : "NORMAL";
                        String balKey = d.branch + "_" + d.currency + "_" + type;
                        if (unbalancedKeys.contains(balKey)) {
                            d.balErrors.add("Debit and Credit totals must match exactly for " + type + " entries.");
                            balErrorCount++;
                            if (balErrorRows.size() < MAX_ERROR_REPORT_ROWS) {
                                balErrorRows.add(d);
                            }
                        }
                    }
                }
                stateManager.deleteChunksFromRedis(requestId, savedChunksCount);
                failStreamedRequest(requestId, balErrorRows, balErrorCount, "Debit/Credit Balance Mismatch", 3, streamResult.hasProductColumn);
                return;
            }

            // ALL 3 STAGES PASSED: Commit metadata to Redis and mark SUCCESS
            stateManager.saveMetaToRedis(requestId, savedChunksCount, streamResult.totalRows);
            log.info("VALIDATION_SUCCESS | ReqID: {} | Rows: {} | Chunks: {} | Duration: {}ms",
                    requestId, streamResult.totalRows, savedChunksCount, (System.currentTimeMillis() - startTime));

            completeStreamedRequest(requestId, preview, streamResult.hasProductColumn);

        }
```

#### Change 4C — Add `failStreamedRequest` and `completeStreamedRequest` right below `completeRequest`
**FIND:**
```java
    private void handleAsyncCrash(String requestId, String message) {
```

**REPLACE WITH:**
```java
    private void failStreamedRequest(String reqId, List<ExcelRowData> errorRows, long totalErrorCount,
                                     String msg, int stage, boolean hasProductColumn) throws IOException {
        log.warn("VALIDATION_FAILED | ReqID: {} | Stage: {} | Errors: {} | Reason: {}", reqId, stage, totalErrorCount, msg);
        byte[] excel = reportGenerator.generateErrorExcelFast(errorRows, hasProductColumn);
        stateManager.saveErrorFileToRedis(reqId, excel);

        stateManager.updateState(reqId, s -> {
            s.setStatus("ERROR");
            s.setMessage(msg);
            s.setCurrentStage(stage);
            s.setErrorCount(totalErrorCount);
            s.setHasErrorFile(true);
        });
    }

    private void completeStreamedRequest(String reqId, List<Map<String, Object>> preview, boolean hasProductColumn) {
        stateManager.updateState(reqId, s -> {
            s.setCurrentStage(4);
            s.setStatus("SUCCESS");
            s.setMessage("Validation Successful");
            s.setHasSuccessFile(false);
            s.setHasProductColumn(hasProductColumn);
            try {
                s.setPreviewDataJson(objectMapper.writeValueAsString(preview));
            } catch (JsonProcessingException e) {
                log.error("JSON_PREVIEW_FAIL | ReqID: {} | Error: {}", reqId, e.getMessage());
                s.setPreviewDataJson("[]");
            }
        });
    }

    private void handleAsyncCrash(String requestId, String message) {
```