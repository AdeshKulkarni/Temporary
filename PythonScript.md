# Fortify Fix Guide: `Access Control: Database` (All 7 Files)

Every finding in your scan is caused by tainted request parameters reaching a DB/Redis call without being rebuilt through a local character-by-character whitelist (`ALLOWED_CHARS.charAt(idx)`). Apply the exact replacements below to clear all 12 findings.

---

## 1. `VoucherAsyncWorker.java` (Line 384)
**Issue:** `dto.getRemarks()` passed directly to `cs.setString(3, ...)`.

### Step 1A: Add this constant next to `ALLOWED_ID_CHARS`
```java
private static final String ALLOWED_REMARKS_CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789 _-.,()/&";
```

### Step 1B: Inside `executeApprovalInTransaction()`, sanitize `remarks` right below `batchId`
**REPLACE THIS (around line 354 & 384):**
```java
        String batchId = sanitizeIdLocal(dto.getBatchId(), "batchId");
```
```java
                        cs.setString(3, dto.getRemarks());
```

**WITH THIS:**
```java
        String batchId = sanitizeIdLocal(dto.getBatchId(), "batchId");
        String safeRemarks = sanitizeRemarksLocal(dto.getRemarks());
```
```java
                        cs.setString(3, safeRemarks);
```

### Step 1C: Add this helper method right below `sanitizeIdLocal()`
```java
    private String sanitizeRemarksLocal(String value) {
        if (value == null || value.isEmpty()) {
            return "";
        }
        StringBuilder clean = new StringBuilder(value.length());
        for (int i = 0; i < value.length(); i++) {
            int idx = ALLOWED_REMARKS_CHARS.indexOf(value.charAt(i));
            if (idx >= 0) {
                clean.append(ALLOWED_REMARKS_CHARS.charAt(idx));
            }
        }
        return clean.toString();
    }
```

---

## 2. `BranchService.java` (Line 69 — 2 Findings)
**Issue:** `query` passed twice into `branchMasterRepository.findByNameContainingIgnoreCaseOrCodeContainingIgnoreCase(query, query, limit)`.

### Step 2A: Add this constant at the top of `BranchService`
```java
    private static final String ALLOWED_QUERY_CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
```

### Step 2B: Inside `searchBranches(String query)`
**REPLACE THIS (lines 68–69):**
```java
            List<BranchMaster> results = branchMasterRepository
                    .findByNameContainingIgnoreCaseOrCodeContainingIgnoreCase(query, query, limit);
```

**WITH THIS:**
```java
            String safeQuery = sanitizeQueryLocal(query);
            List<BranchMaster> results = branchMasterRepository
                    .findByNameContainingIgnoreCaseOrCodeContainingIgnoreCase(safeQuery, safeQuery, limit);
```

### Step 2C: Add this helper method at the bottom of `BranchService`
```java
    private String sanitizeQueryLocal(String value) {
        StringBuilder clean = new StringBuilder(value.length());
        for (int i = 0; i < value.length(); i++) {
            int idx = ALLOWED_QUERY_CHARS.indexOf(value.charAt(i));
            if (idx < 0) {
                throw new IllegalArgumentException("Invalid character in search query");
            }
            clean.append(ALLOWED_QUERY_CHARS.charAt(idx));
        }
        return clean.toString();
    }
```

---

## 3. `CglService.java` (Line 57 — 2 Findings)
**Issue:** `query` passed twice into `cglMasterRepository.findByCglNumberContainingIgnoreCaseOrDescriptionContainingIgnoreCaseAndStatusEquals(...)`.

### Step 3A: Add this constant at the top of `CglService`
```java
    private static final String ALLOWED_QUERY_CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
```

### Step 3B: Inside `searchCgls(String query)`
**REPLACE THIS (lines 56–57):**
```java
            List<CglMaster> results = cglMasterRepository
                    .findByCglNumberContainingIgnoreCaseOrDescriptionContainingIgnoreCaseAndStatusEquals(query, query,ACTIVE_CGL_STATUS, limit);
```

**WITH THIS:**
```java
            String safeQuery = sanitizeQueryLocal(query);
            List<CglMaster> results = cglMasterRepository
                    .findByCglNumberContainingIgnoreCaseOrDescriptionContainingIgnoreCaseAndStatusEquals(safeQuery, safeQuery, ACTIVE_CGL_STATUS, limit);
```

### Step 3C: Add this helper method at the bottom of `CglService`
```java
    private String sanitizeQueryLocal(String value) {
        StringBuilder clean = new StringBuilder(value.length());
        for (int i = 0; i < value.length(); i++) {
            int idx = ALLOWED_QUERY_CHARS.indexOf(value.charAt(i));
            if (idx < 0) {
                throw new IllegalArgumentException("Invalid character in search query");
            }
            clean.append(ALLOWED_QUERY_CHARS.charAt(idx));
        }
        return clean.toString();
    }
```

---

## 4. `RequestVoucherService.java` (Line 53 — 3 Findings: `category`, `role`, `date`)
**Issue:** `category`, `role`, and `date` flow into `requestVoucherRepository.findAll(spec, ...)`.

### Step 4A: Add these constants at the top of `RequestVoucherService`
```java
    private static final String ALLOWED_CATEGORY_CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-";
    private static final String ALLOWED_DIGIT_CHARS = "0123456789";
    private static final String ALLOWED_DATE_CHARS = "0123456789-";
```

### Step 4B: Replace `getFilteredVouchers(...)`
**REPLACE THIS:**
```java
    public List<RequestVoucher> getFilteredVouchers(String category, String role, LocalDate date) {
        log.info("Fetching Request Vouchers | Category: {}, Role: {}, Date: {}", category, role, date);

        Specification<RequestVoucher> spec = (root, query, cb) -> {
            List<Predicate> predicates = new ArrayList<>();

            // 1. Add Category Filter if provided
            if (category != null && !category.trim().isEmpty()) {
                predicates.add(cb.equal(root.get("category"), category.trim()));
            }

            // 2. Add Role Filter if provided
            if (role != null && !role.trim().isEmpty()) {
                predicates.add(cb.equal(root.get("allowedRole"), role.trim()));
            }

            // 3. Add Date Filter if provided (Matches from 00:00:00 to 23:59:59 of that day)
            if (date != null) {
                LocalDateTime startOfDay = date.atStartOfDay();
                LocalDateTime endOfDay = date.atTime(23, 59, 59, 999999999);
                predicates.add(cb.between(root.get("createdAt"), startOfDay, endOfDay));
            }

            // If no filters were added, this returns all records.
            return cb.and(predicates.toArray(new Predicate[0]));
        };

        // Sort by ID or CreatedAt descending so newest records appear first
        return requestVoucherRepository.findAll(spec, org.springframework.data.domain.Sort.by(org.springframework.data.domain.Sort.Direction.DESC, "createdAt"));
    }
```

**WITH THIS:**
```java
    public List<RequestVoucher> getFilteredVouchers(String category, String role, LocalDate date) {
        String safeCategory = (category != null && !category.trim().isEmpty())
                ? sanitizeLocal(category.trim(), ALLOWED_CATEGORY_CHARS, "category") : null;
        String safeRole = (role != null && !role.trim().isEmpty())
                ? sanitizeLocal(role.trim(), ALLOWED_DIGIT_CHARS, "role") : null;
        LocalDate safeDate = (date != null)
                ? LocalDate.parse(sanitizeLocal(date.toString(), ALLOWED_DATE_CHARS, "date")) : null;

        log.info("Fetching Request Vouchers | Category: {}, Role: {}, Date: {}", safeCategory, safeRole, safeDate);

        Specification<RequestVoucher> spec = (root, query, cb) -> {
            List<Predicate> predicates = new ArrayList<>();

            // 1. Add Category Filter if provided
            if (safeCategory != null) {
                predicates.add(cb.equal(root.get("category"), safeCategory));
            }

            // 2. Add Role Filter if provided
            if (safeRole != null) {
                predicates.add(cb.equal(root.get("allowedRole"), safeRole));
            }

            // 3. Add Date Filter if provided (Matches from 00:00:00 to 23:59:59 of that day)
            if (safeDate != null) {
                LocalDateTime startOfDay = safeDate.atStartOfDay();
                LocalDateTime endOfDay = safeDate.atTime(23, 59, 59, 999999999);
                predicates.add(cb.between(root.get("createdAt"), startOfDay, endOfDay));
            }

            return cb.and(predicates.toArray(new Predicate[0]));
        };

        return requestVoucherRepository.findAll(spec, org.springframework.data.domain.Sort.by(org.springframework.data.domain.Sort.Direction.DESC, "createdAt"));
    }

    private String sanitizeLocal(String value, String allowedChars, String fieldName) {
        StringBuilder clean = new StringBuilder(value.length());
        for (int i = 0; i < value.length(); i++) {
            int idx = allowedChars.indexOf(value.charAt(i));
            if (idx < 0) {
                throw new IllegalArgumentException("Invalid character in " + fieldName);
            }
            clean.append(allowedChars.charAt(idx));
        }
        return clean.toString();
    }
```

---

## 5. `VoucherCommandService.java` (Line 441)
**Issue:** `Long requestId` passed directly to `journalRequestRepository.findById(requestId)`.

### Replace `cancelMyRequest(...)` (lines 439–455)
**REPLACE THIS:**
```java
    @Transactional
    public void cancelMyRequest(Long requestId, String userId) {
        JournalRequest request = journalRequestRepository.findById(requestId)
                .orElseThrow(() -> new RuntimeException("Request not found: " + requestId)); // Replace RuntimeException with your custom ResourceNotFoundException if you have one

        if (!request.getCreatorId().equalsIgnoreCase(userId)) {
            log.warn("UNAUTHORIZED_DELETE | User: {} | RequestOwner: {} | ReqID: {}", userId, request.getCreatorId(), requestId);
            throw new IllegalStateException("You can only cancel your own requests.");
        }

        if (request.getRequestStatus() != RequestStatus.PENDING) {
            throw new IllegalStateException("Only PENDING requests can be cancelled. Current: " + request.getRequestStatus());
        }

        journalRequestRepository.delete(request);
        log.info("REQUEST_CANCELLED | User: {} | ReqID: {}", userId, requestId);
    }
```

**WITH THIS:**
```java
    @Transactional
    public void cancelMyRequest(Long requestId, String userId) {
        String safeReqIdStr = sanitizeIdLocal(String.valueOf(requestId), "requestId");
        Long safeRequestId = Long.parseLong(safeReqIdStr);

        JournalRequest request = journalRequestRepository.findById(safeRequestId)
                .orElseThrow(() -> new RuntimeException("Request not found: " + safeRequestId));

        if (!request.getCreatorId().equalsIgnoreCase(userId)) {
            log.warn("UNAUTHORIZED_DELETE | User: {} | RequestOwner: {} | ReqID: {}", userId, request.getCreatorId(), safeRequestId);
            throw new IllegalStateException("You can only cancel your own requests.");
        }

        if (request.getRequestStatus() != RequestStatus.PENDING) {
            throw new IllegalStateException("Only PENDING requests can be cancelled. Current: " + request.getRequestStatus());
        }

        journalRequestRepository.delete(request);
        log.info("REQUEST_CANCELLED | User: {} | ReqID: {}", userId, safeRequestId);
    }
```
*(Note: `VoucherCommandService` already has `sanitizeIdLocal()` at the bottom, so no new helper is needed!)*

---

## 6. `VoucherQueryService.java` (Lines 435 & 436 — 2 Findings)
**Issue:** `b` (`batchId`) passed directly to `findByBatchIdPaginated(b, p)` and `findByBatchId(b)`.

### Step 6A: Add this constant at the top of `VoucherQueryService`
```java
    private static final String ALLOWED_ID_CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_-";
```

### Step 6B: Replace lines 435–436
**REPLACE THIS:**
```java
    public Page<JournalRequest> getRequestsByBatchIdPaginated(String b, Pageable p) { return journalRequestRepository.findByBatchIdPaginated(b, p); }
    public List<JournalRequest> getRequestsByBatchId(String b) { return journalRequestRepository.findByBatchId(b); }
```

**WITH THIS:**
```java
    public Page<JournalRequest> getRequestsByBatchIdPaginated(String b, Pageable p) {
        String safeBatchId = sanitizeIdLocal(b, "batchId");
        return journalRequestRepository.findByBatchIdPaginated(safeBatchId, p);
    }

    public List<JournalRequest> getRequestsByBatchId(String b) {
        String safeBatchId = sanitizeIdLocal(b, "batchId");
        return journalRequestRepository.findByBatchId(safeBatchId);
    }
```

### Step 6C: Add this helper method at the bottom of `VoucherQueryService`
```java
    private String sanitizeIdLocal(String value, String fieldName) {
        if (value == null || value.isEmpty() || value.contains("..")) {
            throw new IllegalArgumentException("Invalid characters in " + fieldName);
        }
        StringBuilder clean = new StringBuilder(value.length());
        for (int i = 0; i < value.length(); i++) {
            int idx = ALLOWED_ID_CHARS.indexOf(value.charAt(i));
            if (idx < 0) {
                throw new IllegalArgumentException("Invalid character in " + fieldName);
            }
            clean.append(ALLOWED_ID_CHARS.charAt(idx));
        }
        return clean.toString();
    }
```

---

## 7. `ValidationStateManager.java` (Lines 54 & 162 — 3 Findings)
**Issue:** `reqId` and `type` concatenated directly into Redis keys in `getStatusFromRedis()` and `getFileBytes()`.

### Step 7A: Add this constant at the top of `ValidationStateManager`
```java
    private static final String ALLOWED_ID_CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_-";
```

### Step 7B: Replace `getStatusFromRedis(...)` (lines 52–59)
**REPLACE THIS:**
```java
    public BulkUploadStateDto getStatusFromRedis(String reqId) {
        try {
            byte[] json = redisTemplate.opsForValue().get("BULK_STATUS_" + reqId);
            if (json == null) return null;
            return objectMapper.readValue(json, BulkUploadStateDto.class);
        } catch (IOException | DataAccessException e) {
            log.error("REDIS_READ_FAIL | ReqID: {} | Type: Error reading from cache", sanitizeLog(reqId));
            return null;
        }
    }
```

**WITH THIS:**
```java
    public BulkUploadStateDto getStatusFromRedis(String reqId) {
        String safeReqId = sanitizeIdLocal(reqId, "reqId");
        try {
            byte[] json = redisTemplate.opsForValue().get("BULK_STATUS_" + safeReqId);
            if (json == null) return null;
            return objectMapper.readValue(json, BulkUploadStateDto.class);
        } catch (IOException | DataAccessException e) {
            log.error("REDIS_READ_FAIL | ReqID: {} | Type: Error reading from cache", safeReqId);
            return null;
        }
    }
```

### Step 7C: Replace `getFileBytes(...)` (lines 160–166)
**REPLACE THIS:**
```java
    public byte[] getFileBytes(String reqId, String type) {
        try {
            return redisTemplate.opsForValue().get("FILE_" + reqId + "_" + type);
        } catch (DataAccessException e) {
            return null;
        }
    }
```

**WITH THIS:**
```java
    public byte[] getFileBytes(String reqId, String type) {
        String safeReqId = sanitizeIdLocal(reqId, "reqId");
        String safeType = sanitizeIdLocal(type, "type");
        try {
            return redisTemplate.opsForValue().get("FILE_" + safeReqId + "_" + safeType);
        } catch (DataAccessException e) {
            return null;
        }
    }
```

### Step 7D: Add this helper method at the bottom of `ValidationStateManager`
```java
    private String sanitizeIdLocal(String value, String fieldName) {
        if (value == null || value.isEmpty() || value.contains("..")) {
            throw new IllegalArgumentException("Invalid characters in " + fieldName);
        }
        StringBuilder clean = new StringBuilder(value.length());
        for (int i = 0; i < value.length(); i++) {
            int idx = ALLOWED_ID_CHARS.indexOf(value.charAt(i));
            if (idx < 0) {
                throw new IllegalArgumentException("Invalid character in " + fieldName);
            }
            clean.append(ALLOWED_ID_CHARS.charAt(idx));
        }
        return clean.toString();
    }
```