# Problem #5: Oracle `PROCESS_JOURNAL_BATCH` & Database Tuning for 6-Lakh Batches

---

## 1. Why We Are Making This Change
When a Final Approver approves a **6-lakh-row** batch, `PROCESS_JOURNAL_BATCH` inserts **12 lakh rows total** (6L into `GL_TRANSACTIONS` + 6L into `VOUCHER_TRANSACTIONS`), merges into `GL_BALANCE`, and updates 6L rows in `VOUCHER_POSTING_DATA`.

In your current procedure, three subtle Oracle behaviors slow this down significantly:
1. **`PARALLEL` without `ENABLE_PARALLEL_DML`:** Oracle ignores parallel `INSERT` unless `ENABLE_PARALLEL_DML` is explicitly included in the hint—so your 12 lakh inserts are currently running single-threaded.
2. **Unused `COUNT(*)` Scan:** Step 0.5 runs `SELECT COUNT(*) INTO v_txn_count FROM voucher_posting_data ...`, but `v_txn_count` is never used anywhere in the procedure—wasting an extra 6-lakh-row scan.
3. **Default Sequence Cache (`CACHE 20`):** If `GL_TRANSACTIONS_SEQ`, `VOUCHER_TRANSACTIONS_SEQ`, or `VOUCHER_POSTING_DATA_SEQ` use Oracle's default cache of 20, inserting 6 lakh rows hits the Oracle data dictionary **30,000 times** per sequence, causing heavy `enq: SQ - contention` waits.

---

## 2. What Happens When We Apply This Fix
1. **True Parallel Inserts:** Adding `ENABLE_PARALLEL_DML` to `GL_TRANSACTIONS` and `VOUCHER_TRANSACTIONS` cuts insert time by **3x–5x** on multi-core Oracle servers.
   * *(Note: We intentionally do **NOT** put `ENABLE_PARALLEL_DML` on `GL_BALANCE`, because Step 4 reads `GL_BALANCE` immediately after Step 3 in the same transaction—putting parallel DML there would cause `ORA-12838`.)*
2. **Zero Wasted Scans:** Removing the unused `v_txn_count` query eliminates one full scan of 6 lakh rows.
3. **Zero Sequence Contention & Fast Lookups:** Ensuring `CACHE 5000` on sequences and verifying composite indexes on `VOUCHER_POSTING_DATA` and `GL_BALANCE` keeps 6-lakh approvals consistently fast without lock contention.

---

## 3. Exact Find & Replace Changes in `PROCESS_JOURNAL_BATCH`

### Change 5A — Remove Unused `v_txn_count` Scan
**FIND:**
```sql
    -- ==============================================================================
    -- 0.5. PRE-CALCULATE TRANSACTION COUNT
    -- ==============================================================================
    SELECT COUNT(*) INTO v_txn_count
    FROM voucher_posting_data
    WHERE BATCH_ID = p_batch_id AND REQ_STATUS = 'P';
```

**REPLACE WITH:**
```sql
    -- Step 0.5 removed: v_txn_count was unused and caused an extra scan on 6L+ rows
```

---

### Change 5B — Enable True Parallel DML on `GL_TRANSACTIONS` Insert
**FIND:**
```sql
    INSERT /*+ PARALLEL(GL_TRANSACTIONS, 8) */ INTO GL_TRANSACTIONS (
```

**REPLACE WITH:**
```sql
    INSERT /*+ ENABLE_PARALLEL_DML PARALLEL(GL_TRANSACTIONS, 8) */ INTO GL_TRANSACTIONS (
```

---

### Change 5C — Enable True Parallel DML on `VOUCHER_TRANSACTIONS` Insert
**FIND:**
```sql
    INSERT /*+ PARALLEL(VOUCHER_TRANSACTIONS, 8) */ INTO VOUCHER_TRANSACTIONS (
```

**REPLACE WITH:**
```sql
    INSERT /*+ ENABLE_PARALLEL_DML PARALLEL(VOUCHER_TRANSACTIONS, 8) */ INTO VOUCHER_TRANSACTIONS (
```

---

## 4. DBA / SQL Verification Script (Run Once in Oracle)

Run these checks in SQL Developer / SQL*Plus to ensure your indexes and sequences are tuned for 6 lakh rows:

### A. Verify Composite Indexes Exist
```sql
SELECT index_name, table_name, column_name, column_position
FROM user_ind_columns
WHERE table_name IN ('VOUCHER_POSTING_DATA', 'GL_BALANCE')
ORDER BY table_name, index_name, column_position;
```

If either of these composite indexes is missing, create them (using `ONLINE` so production tables are not locked):
```sql
CREATE INDEX IDX_VPD_BATCH_STATUS
    ON VOUCHER_POSTING_DATA (BATCH_ID, REQ_STATUS) ONLINE;

CREATE INDEX IDX_GLB_KEY_DATE
    ON GL_BALANCE (BRANCH_CODE, CURRENCY, CGL, BALANCE_DATE) ONLINE;
```

### B. Increase Sequence Cache to `5000` (Massive Speedup for 6L Inserts)
```sql
ALTER SEQUENCE VOUCHER_POSTING_DATA_SEQ CACHE 5000;
ALTER SEQUENCE GL_TRANSACTIONS_SEQ CACHE 5000;
ALTER SEQUENCE VOUCHER_TRANSACTIONS_SEQ CACHE 5000;
```

### C. Quick Check on `UNDO` & `TEMP` Space (Share with DBA)
For 6 lakh rows (12 lakh inserted ledger rows + `ORDER BY` sort), confirm Oracle has at least **3–4 GB** of free space in both the `UNDO` and `TEMP` tablespaces.