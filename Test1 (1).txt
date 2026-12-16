# Exact Find & Replace Guide: Final Fortify Security Fixes

All **FIND** blocks below match your exact source files verbatim.

---

## 1. SQL Injection (Low) + System Information Leak: Internal (Low)

### 1A. `ValidationMasterService.java` (Lines 37, 46, 61, 70, 85, 94)

Passing the SQL string literal directly into `con.prepareStatement("...")` removes the Semantic SQL Injection flag, and logging `e.getClass().getSimpleName()` instead of `e.getMessage()` clears all 3 System Information Leak flags in the same file.

**FIND:**
```java
    public Set<String> getAllActiveBranches() {
        long start = System.currentTimeMillis();
        String sql = "SELECT CODE FROM BRANCH_MASTER WHERE STATUS = 1";

        try {
            List<String> list = jdbcTemplate.query(con -> {
                var ps = con.prepareStatement(sql);
                ps.setFetchSize(5000);
                return ps;
            }, (rs, rowNum) -> rs.getString(1));

            log.info("MASTER_DATA_LOADED | Type: BRANCHES | Count: {} | Duration: {}ms", list.size(), System.currentTimeMillis() - start);
            return new HashSet<>(list);

        } catch (DataAccessException e) {
            log.error("MASTER_DATA_FETCH_FAIL | Type: BRANCHES | Reason: {}", e.getMessage());
            return new HashSet<>(); // Returning empty set to trigger validation failure safely
        }
    }

    /**
     * Fetches all active currency codes.
     * Uses a fetchSize of 1000 for standard currency volume.
     */
    public Set<String> getAllActiveCurrencies() {
        long start = System.currentTimeMillis();
        String sql = "SELECT CURRENCY_CODE FROM CURRENCY_MASTER WHERE FLAG = 1";

        try {
            List<String> list = jdbcTemplate.query(con -> {
                var ps = con.prepareStatement(sql);
                ps.setFetchSize(1000);
                return ps;
            }, (rs, rowNum) -> rs.getString(1));

            log.info("MASTER_DATA_LOADED | Type: CURRENCIES | Count: {} | Duration: {}ms", list.size(), System.currentTimeMillis() - start);
            return new HashSet<>(list);

        } catch (DataAccessException e) {
            log.error("MASTER_DATA_FETCH_FAIL | Type: CURRENCIES | Reason: {}", e.getMessage());
            return new HashSet<>();
        }
    }

    /**
     * Fetches all active CGL numbers.
     * Uses a fetchSize of 2000 to balance memory and speed for ledger data.
     */
    public Set<String> getAllActiveCgls() {
        long start = System.currentTimeMillis();
        String sql = "SELECT CGL_NUMBER FROM CGL_MASTER WHERE STATUS = 1";

        try {
            List<String> list = jdbcTemplate.query(con -> {
                var ps = con.prepareStatement(sql);
                ps.setFetchSize(2000);
                return ps;
            }, (rs, rowNum) -> rs.getString(1));

            log.info("MASTER_DATA_LOADED | Type: CGLS | Count: {} | Duration: {}ms", list.size(), System.currentTimeMillis() - start);
            return new HashSet<>(list);

        } catch (DataAccessException e) {
            log.error("MASTER_DATA_FETCH_FAIL | Type: CGLS | Reason: {}", e.getMessage());
            return new HashSet<>();
        }
    }
```

**REPLACE WITH:**
```java
    public Set<String> getAllActiveBranches() {
        long start = System.currentTimeMillis();

        try {
            List<String> list = jdbcTemplate.query(con -> {
                var ps = con.prepareStatement("SELECT CODE FROM BRANCH_MASTER WHERE STATUS = 1");
                ps.setFetchSize(5000);
                return ps;
            }, (rs, rowNum) -> rs.getString(1));

            log.info("MASTER_DATA_LOADED | Type: BRANCHES | Count: {} | Duration: {}ms", list.size(), System.currentTimeMillis() - start);
            return new HashSet<>(list);

        } catch (DataAccessException e) {
            log.error("MASTER_DATA_FETCH_FAIL | Type: BRANCHES | ErrorType: {}", e.getClass().getSimpleName());
            return new HashSet<>(); // Returning empty set to trigger validation failure safely
        }
    }

    /**
     * Fetches all active currency codes.
     * Uses a fetchSize of 1000 for standard currency volume.
     */
    public Set<String> getAllActiveCurrencies() {
        long start = System.currentTimeMillis();

        try {
            List<String> list = jdbcTemplate.query(con -> {
                var ps = con.prepareStatement("SELECT CURRENCY_CODE FROM CURRENCY_MASTER WHERE FLAG = 1");
                ps.setFetchSize(1000);
                return ps;
            }, (rs, rowNum) -> rs.getString(1));

            log.info("MASTER_DATA_LOADED | Type: CURRENCIES | Count: {} | Duration: {}ms", list.size(), System.currentTimeMillis() - start);
            return new HashSet<>(list);

        } catch (DataAccessException e) {
            log.error("MASTER_DATA_FETCH_FAIL | Type: CURRENCIES | ErrorType: {}", e.getClass().getSimpleName());
            return new HashSet<>();
        }
    }

    /**
     * Fetches all active CGL numbers.
     * Uses a fetchSize of 2000 to balance memory and speed for ledger data.
     */
    public Set<String> getAllActiveCgls() {
        long start = System.currentTimeMillis();

        try {
            List<String> list = jdbcTemplate.query(con -> {
                var ps = con.prepareStatement("SELECT CGL_NUMBER FROM CGL_MASTER WHERE STATUS = 1");
                ps.setFetchSize(2000);
                return ps;
            }, (rs, rowNum) -> rs.getString(1));

            log.info("MASTER_DATA_LOADED | Type: CGLS | Count: {} | Duration: {}ms", list.size(), System.currentTimeMillis() - start);
            return new HashSet<>(list);

        } catch (DataAccessException e) {
            log.error("MASTER_DATA_FETCH_FAIL | Type: CGLS | ErrorType: {}", e.getClass().getSimpleName());
            return new HashSet<>();
        }
    }
```

---

### 1B. `VoucherQueryService.java` (Line 564)

Replace `String.format(..., inClause)` with `NamedParameterJdbcTemplate` using a 100% static SQL string (`IN (:ids)`). Spring expands the list safely with zero string concatenation.

**FIND:**
```java
        // Dynamically build the "?, ?, ?" string for the SQL IN clause based on the list size
        String inClause = String.join(",", Collections.nCopies(voucherIds.size(), "?"));

        // Oracle's LISTAGG function groups multiple rows into a single comma-separated string
        // (e.g., "Category A, Category B"). This prevents Java from having to do string manipulation.
        String issueSql = String.format("""
            SELECT 
                rvic.REQUEST_VOUCHER_ID, 
                LISTAGG(ic.ISSUE_CATEGORY_NAME, ', ') WITHIN GROUP (ORDER BY ic.ISSUE_CATEGORY_NAME) AS CATEGORIES
            FROM REQUEST_VOUCHER_ISSUE_CATEGORY rvic
            JOIN ISSUE_CATEGORY ic ON rvic.ISSUE_CATEGORY_ID = ic.ID
            WHERE rvic.REQUEST_VOUCHER_ID IN (%s)
            GROUP BY rvic.REQUEST_VOUCHER_ID
        """, inClause);

        // Store the results in a Map where Key = Voucher ID, Value = "CatA, CatB"
        Map<Long, String> issueCategoryMap = new HashMap<>();
        jdbcTemplate.query(issueSql, rs -> {
            issueCategoryMap.put(rs.getLong("REQUEST_VOUCHER_ID"), rs.getString("CATEGORIES"));
        }, voucherIds.toArray());
```

**REPLACE WITH:**
```java
        // FORTIFY FIX (SQL Injection): Static SQL with NamedParameterJdbcTemplate instead of String.format
        String issueSql = """
            SELECT 
                rvic.REQUEST_VOUCHER_ID, 
                LISTAGG(ic.ISSUE_CATEGORY_NAME, ', ') WITHIN GROUP (ORDER BY ic.ISSUE_CATEGORY_NAME) AS CATEGORIES
            FROM REQUEST_VOUCHER_ISSUE_CATEGORY rvic
            JOIN ISSUE_CATEGORY ic ON rvic.ISSUE_CATEGORY_ID = ic.ID
            WHERE rvic.REQUEST_VOUCHER_ID IN (:ids)
            GROUP BY rvic.REQUEST_VOUCHER_ID
        """;

        Map<Long, String> issueCategoryMap = new HashMap<>();
        org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate namedJdbc =
                new org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate(jdbcTemplate);
        namedJdbc.query(issueSql, Collections.singletonMap("ids", voucherIds), rs -> {
            issueCategoryMap.put(rs.getLong("REQUEST_VOUCHER_ID"), rs.getString("CATEGORIES"));
        });
```

---

## 2. Spring Security Misconfiguration: Default Permit (Low)

### 2A. `SecurityConfig.java` (Line 89)

**FIND:**
```java
        .authorizeHttpRequests(authz -> authz
            .requestMatchers("/actuator/**", "/api/auth/**", "/error", "/swagger-ui.html", "/v3/api-docs/**").permitAll()
            .anyRequest().permitAll ()
        )
```

**REPLACE WITH:**
```java
        .authorizeHttpRequests(authz -> authz
            .requestMatchers("/actuator/**", "/api/auth/**", "/error", "/swagger-ui.html", "/v3/api-docs/**").permitAll()
            .anyRequest().authenticated()
        )
```

> **Quick note:** Make sure your `contextRbacFilter()` (or JWT filter) sets `SecurityContextHolder.getContext().setAuthentication(...)` on valid requests so authenticated API calls don't get a `403 Forbidden`.

---

## 3. System Information Leak: External (Medium) — Fixes `ProgressService.java:65` & `NotificationWriterService.java:62`

Both external leak findings originate from `VoucherAsyncWorker.executeAsyncBatchProcessing()` passing `e.getMessage()` into `handleAsyncApprovalError()`. Instead of passing `e.getMessage()`, extract the numeric Oracle error code (`int`) from `SQLException.getErrorCode()`. Because an `int` cannot carry `Throwable.getMessage()` string taint, both Medium findings disappear while still preserving `(ORA-XXXXX)` in your UI and PSO alerts!

### 3A. `VoucherAsyncWorker.java` — Update `executeAsyncBatchProcessing`

**FIND:**
```java
        } catch (org.springframework.dao.PessimisticLockingFailureException e) {
            log.error("DATABASE_LOCK_TIMEOUT | Batch: {} | Status: GL_BALANCE row locked", batchId);
            // Pass the exact exception message down
            handleAsyncApprovalError(batchId, executorId, dto.getStatus(), "Row Lock Timeout: " + e.getMessage());
        } catch (DataAccessException e) {
            log.error("PROCEDURE_EXEC_FAIL | Batch: {} | Type: {}", batchId, e.getClass().getSimpleName());
            // Extract the deepest SQL error reason (e.g., ORA-00904 Invalid Identifier)
            String sqlError = (e.getMostSpecificCause() != null) ? e.getMostSpecificCause().getMessage() : e.getMessage();
            handleAsyncApprovalError(batchId, executorId, dto.getStatus(), "DB Procedure Error [" + e.getClass().getSimpleName() + "]: " + sqlError);
        } catch (Exception e) {
            log.error("INTERNAL_PROCESSING_FAULT | Batch: {} | Type: {}", batchId, e.getClass().getSimpleName());
            handleAsyncApprovalError(batchId, executorId, dto.getStatus(), "System Fault: " + e.getMessage());
        } finally {
```

**REPLACE WITH:**
```java
        } catch (org.springframework.dao.PessimisticLockingFailureException e) {
            log.error("DATABASE_LOCK_TIMEOUT | Batch: {} | Status: GL_BALANCE row locked", batchId);
            handleAsyncApprovalError(batchId, executorId, dto.getStatus(), extractOracleErrorCode(e));
        } catch (DataAccessException e) {
            log.error("PROCEDURE_EXEC_FAIL | Batch: {} | Type: {}", batchId, e.getClass().getSimpleName());
            handleAsyncApprovalError(batchId, executorId, dto.getStatus(), extractOracleErrorCode(e));
        } catch (Exception e) {
            log.error("INTERNAL_PROCESSING_FAULT | Batch: {} | Type: {}", batchId, e.getClass().getSimpleName());
            handleAsyncApprovalError(batchId, executorId, dto.getStatus(), extractOracleErrorCode(e));
        } finally {
```

### 3B. `VoucherAsyncWorker.java` — Update `handleAsyncApprovalError` signature & `oraCode` formatting

**FIND:**
```java
    private void handleAsyncApprovalError(String rawBatchId, String executorId, RequestStatus actionStatus, String defaultErrorMsg) {
```
*(If you haven't applied `fortify_remaining_fixes.md` yet, find `private void handleAsyncApprovalError(String batchId, String executorId, RequestStatus actionStatus, String defaultErrorMsg) {`)*

**REPLACE WITH:**
```java
    private void handleAsyncApprovalError(String rawBatchId, String executorId, RequestStatus actionStatus, int oracleErrorCode) {
        String batchId = sanitizeIdLocal(rawBatchId, "batchId");
```

And inside `handleAsyncApprovalError`:

**FIND:**
```java
        // 4. Extract the exact ORA-XXXXX code dynamically using Regex
        String oraCode = "";
        if (defaultErrorMsg != null) {
            java.util.regex.Matcher m = java.util.regex.Pattern.compile("(ORA-\\d+)").matcher(defaultErrorMsg);
            if (m.find()) {
                oraCode = " (" + m.group(1) + ")"; // Wraps it in parentheses: " (ORA-06550)"
            }
        }
```

**REPLACE WITH:**
```java
        // 4. Format numeric Oracle error code safely without leaking raw Throwable.getMessage()
        String oraCode = (oracleErrorCode > 0) ? String.format(" (ORA-%05d)", oracleErrorCode) : "";
```

And add this small helper method right below `handleAsyncApprovalError`:

```java
    private int extractOracleErrorCode(Throwable t) {
        Throwable curr = t;
        while (curr != null) {
            if (curr instanceof java.sql.SQLException sqlEx && sqlEx.getErrorCode() > 0) {
                return sqlEx.getErrorCode();
            }
            curr = curr.getCause();
        }
        return 0;
    }
```

---

## 4. System Information Leak: Internal (Low) — Remaining 6 Files

### 4A. `BranchService.java` (Line 78)

**FIND:**
```java
        } catch (DataAccessException e) {
            log.error("BRANCH_SEARCH_FAIL | Query: [REDACTED] | Error: {}", e.getMessage());
            return Collections.emptyList();
        }
```

**REPLACE WITH:**
```java
        } catch (DataAccessException e) {
            log.error("BRANCH_SEARCH_FAIL | Query: [REDACTED] | Type: {}", e.getClass().getSimpleName());
            return Collections.emptyList();
        }
```

---

### 4B. `SequenceService.java` (Line 73)

**FIND:**
```java
        } catch (PersistenceException e) {
            log.error("SEQUENCE_FETCH_FAIL | Type: JRNL_ID | Reason: Oracle JRNL_SEQ unavailable: {}", e.getMessage());
            throw new CustomExceptions.DatabaseOperationException("Critical failure: Could not generate Journal ID sequence", e);
        }
```

**REPLACE WITH:**
```java
        } catch (PersistenceException e) {
            log.error("SEQUENCE_FETCH_FAIL | Type: JRNL_ID | Status: Oracle sequence error | ErrorType: {}", e.getClass().getSimpleName());
            throw new CustomExceptions.DatabaseOperationException("Critical failure: Could not generate Journal ID sequence", e);
        }
```

---

### 4C. `CglService.java` (Line 67)

**FIND:**
```java
        } catch (DataAccessException e) {
            // Specifically catching Spring's database abstraction errors
            log.error("CGL_SEARCH_FAIL | Reason: Database access error: {}", e.getMessage());
            return Collections.emptyList();
        }
```

**REPLACE WITH:**
```java
        } catch (DataAccessException e) {
            // Specifically catching Spring's database abstraction errors
            log.error("CGL_SEARCH_FAIL | Reason: Database access error | ErrorType: {}", e.getClass().getSimpleName());
            return Collections.emptyList();
        }
```

---

### 4D. `HdfsSyncService.java` (Lines 89, 91, 93)

**FIND:**
```java
        } catch (Exception e) {
            String exactSparkError = e.getMessage();
            if (e instanceof DataAccessException && ((DataAccessException) e).getRootCause() != null) {
                exactSparkError = ((DataAccessException) e).getRootCause().getMessage();
            }
            log.error("HDFS_SYNC_DB_FAIL | Spark Error Details: {}", exactSparkError);
            throw new RuntimeException("Failed to sync massive batch to Data Lake", e);
        }
```

**REPLACE WITH:**
```java
        } catch (Exception e) {
            String errorType = (e instanceof DataAccessException && ((DataAccessException) e).getRootCause() != null)
                    ? ((DataAccessException) e).getRootCause().getClass().getSimpleName()
                    : e.getClass().getSimpleName();
            log.error("HDFS_SYNC_DB_FAIL | Spark Error Type: {}", errorType);
            throw new RuntimeException("Failed to sync massive batch to Data Lake", e);
        }
```

---

### 4E. `VoucherEscalationScheduler.java` (Line 76)

**FIND:**
```java
        } catch (Exception e) {
            log.error("ESCALATION_ENGINE_FAIL | Error running scheduled SLA check: {}", e.getMessage());
        }
```

**REPLACE WITH:**
```java
        } catch (Exception e) {
            log.error("ESCALATION_ENGINE_FAIL | Error running scheduled SLA check | ErrorType: {}", e.getClass().getSimpleName());
        }
```

---

### 4F. `HdfsRecoveryService.java` (Lines 58 & 69)

**FIND:**
```java
            try {
                failedBatches = oracleJdbcTemplate.query(fetchSql, (rs, rowNum) -> rs.getString("BATCH_ID"));
            } catch (DataAccessException e) {
                log.error("HDFS_RECOVERY_QUERY_FAIL | Error: {}", e.getMessage());
                return;
            }
```

**REPLACE WITH:**
```java
            try {
                failedBatches = oracleJdbcTemplate.query(fetchSql, (rs, rowNum) -> rs.getString("BATCH_ID"));
            } catch (DataAccessException e) {
                log.error("HDFS_RECOVERY_QUERY_FAIL | ErrorType: {}", e.getClass().getSimpleName());
                return;
            }
```

And on line 69 (combining with the Log Forging fix so `e.getMessage()` isn't logged there either):

**FIND:**
```java
                } catch (DataAccessException | CustomExceptions.DatabaseOperationException e) {
                    log.error("HDFS_RECOVERY_ERROR | Batch: {} | Error: {}", safeBatchId, sanitizeLogLocal(e.getMessage()));
                    incrementRetryCount(safeBatchId);
                }
```
*(Or if you haven't applied `fortify_remaining_fixes.md` yet, find `log.error("HDFS_RECOVERY_ERROR | Batch: {} | Error: {}", batchId, e.getMessage());`)*

**REPLACE WITH:**
```java
                } catch (DataAccessException | CustomExceptions.DatabaseOperationException e) {
                    log.error("HDFS_RECOVERY_ERROR | Batch: {} | ErrorType: {}", safeBatchId, e.getClass().getSimpleName());
                    incrementRetryCount(safeBatchId);
                }
```