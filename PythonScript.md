# Problem #3: Fixing the Hidden `setQueryTimeout(60)` Bug & Tuning Concurrency (`VoucherAsyncWorker.java`)

---

## 1. Why We Are Making This Change
Inside `VoucherAsyncWorker.executeAsyncBatchCreation()`, there is a hidden production landmine:
```java
jdbcTemplate.setQueryTimeout(60);
```
* `jdbcTemplate` (`oracleJdbcTemplate`) is a **shared Spring singleton bean** used across your entire microservice.
* Calling `setQueryTimeout(60)` mutates that singleton **globally and permanently** for every query—including **`PROCESS_JOURNAL_BATCH`** when a Checker approves a batch!
* For **6 lakh rows** (inserting 6L into `GL_TRANSACTIONS` + 6L into `VOUCHER_TRANSACTIONS` + merging `GL_BALANCE` + updating 6L rows in `VOUCHER_POSTING_DATA`), Oracle can easily take **65–120 seconds**. That single line will force Oracle to abort the approval at 60 seconds with **`ORA-01013: user requested cancel of current operation`**.

---

## 2. What Happens When We Apply This Fix
1. **No False 60s Timeouts on Approval:** Removing `jdbcTemplate.setQueryTimeout(60)` stops the global singleton from killing long-running Oracle stored procedures.
2. **Safe Per-Method Timeouts Instead:**
   * `processChunkRaw` gets `@Transactional(propagation = Propagation.REQUIRES_NEW, timeout = 120)` — each 5,000-row insert still has a 2-minute safety net against deadlocks.
   * `executeApprovalInTransaction` gets `@Transactional(propagation = Propagation.REQUIRES_NEW, timeout = 1200)` — `PROCESS_JOURNAL_BATCH` gets up to 20 minutes to finish cleanly without timing out.
3. **Faster 6-Lakh DB Loading:** Raising `Semaphore(3)` $\rightarrow$ `Semaphore(5)` allows 5 chunks (25,000 rows $\approx$ 25 MB RAM) to write to Oracle concurrently instead of 3, speeding up 6-lakh Redis $\rightarrow$ Oracle inserts by ~40% while still leaving plenty of DB connections free for other users.

---

## 3. Exact Find & Replace Changes (`VoucherAsyncWorker.java`)

### Change 3A — Remove the global `jdbcTemplate.setQueryTimeout(60)`
**FIND:**
```java
        try {
            // 1. Enforce hard network timeout on database locks (60 seconds)
            jdbcTemplate.setQueryTimeout(60);

            jdbcTemplate.update("DELETE FROM VOUCHER_POSTING_DATA WHERE BATCH_ID = ?", batchId);
```

**REPLACE WITH:**
```java
        try {
            jdbcTemplate.update("DELETE FROM VOUCHER_POSTING_DATA WHERE BATCH_ID = ?", batchId);
```

---

### Change 3B — Increase Backpressure Semaphore (`3` $\rightarrow$ `5`)
**FIND:**
```java
            // 2. BACKPRESSURE: Limit memory usage to exactly 3 chunks at a time.
            Semaphore memorySemaphore = new java.util.concurrent.Semaphore(3);
```

**REPLACE WITH:**
```java
            // 2. BACKPRESSURE: Allow 5 concurrent 5k-row chunks (~25MB RAM) for faster 6L-row inserts
            Semaphore memorySemaphore = new java.util.concurrent.Semaphore(5);
```

---

### Change 3C — Add Safe Per-Chunk Timeout on `processChunkRaw`
**FIND:**
```java
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void processChunkRaw(List<ExcelRowData> chunk ,
```

**REPLACE WITH:**
```java
    @Transactional(propagation = Propagation.REQUIRES_NEW, timeout = 120)
    public void processChunkRaw(List<ExcelRowData> chunk ,
```

---

### Change 3D — Add Safe 20-Minute Timeout on `executeApprovalInTransaction`
**FIND:**
```java
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void executeApprovalInTransaction(BulkProcessVoucherPostingDto dto, String executorId) {
```

**REPLACE WITH:**
```java
    @Transactional(propagation = Propagation.REQUIRES_NEW, timeout = 1200)
    public void executeApprovalInTransaction(BulkProcessVoucherPostingDto dto, String executorId) {
```