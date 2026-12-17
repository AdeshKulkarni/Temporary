# Problem #4: Fixing Checker Excel Download Hang & High RAM on 6-Lakh Batches

---

## 1. File 1: `VoucherQueryService.java` (Exact Match to Your Current File)

**FIND:**
```java
    public byte[] generateBatchExcel(String batchId) {

        String safeBatchId = SecuritySanitizer.sanitizeId(batchId);
        int initialBufferSize = 5 * 1024 * 1024; // 5 MB

        try (SXSSFWorkbook workbook = new SXSSFWorkbook(100);
              ByteArrayOutputStream out = new ByteArrayOutputStream(initialBufferSize)) {

            Sheet sheet = workbook.createSheet("Batch_" + safeBatchId);
            Row headerRow = sheet.createRow(0);
            String[] columns = {"Branch", "Currency", "CGL", "Amount", "Dr/Cr", "Remarks", "Product Code"};

            for (int i = 0; i < columns.length; i++) {
                org.apache.poi.ss.usermodel.Cell cell = headerRow.createCell(i);
                cell.setCellValue(columns[i]);
            }

            // FIX: Use '?' parameter instead of String concatenation
            String sql = "SELECT REQ_BRANCH_CODE, REQ_CURRENCY, REQ_CGL, REQ_AMOUNT, REQ_NARRATION, REQ_PRODUCT " +
                    "FROM VOUCHER_POSTING_DATA WHERE BATCH_ID = ? ORDER BY REQ_ID ASC";

            final int[] rowIdx = {1};

            jdbcTemplate.query(
                    sql,
                    rs -> {
                        org.apache.poi.ss.usermodel.Row row = sheet.createRow(rowIdx[0]++);

                        row.createCell(0).setCellValue(rs.getString("REQ_BRANCH_CODE") != null ? rs.getString("REQ_BRANCH_CODE") : "");
                        row.createCell(1).setCellValue(rs.getString("REQ_CURRENCY") != null ? rs.getString("REQ_CURRENCY") : "");
                        row.createCell(2).setCellValue(rs.getString("REQ_CGL") != null ? rs.getString("REQ_CGL") : "");

                        BigDecimal amt = rs.getBigDecimal("REQ_AMOUNT");
                        if (amt != null) {
                            row.createCell(3).setCellValue(amt.abs().stripTrailingZeros().toPlainString());
                            row.createCell(4).setCellValue(amt.compareTo(BigDecimal.ZERO) < 0 ? "Debit" : "Credit");
                        }

                        row.createCell(5).setCellValue(rs.getString("REQ_NARRATION") != null ? rs.getString("REQ_NARRATION") : "");
                        row.createCell(6).setCellValue(rs.getString("REQ_PRODUCT") != null ? rs.getString("REQ_PRODUCT") : "");
                    },
                    safeBatchId
            );

            if (rowIdx[0] == 1) {
                throw new CustomExceptions.InvalidDataException("No records found for batch.");
            }

            workbook.write(out);
            workbook.dispose();
            return out.toByteArray();

        } catch (Exception e) {
            log.error("EXCEL_GEN_ERROR | Batch: {} | Error: {}", SecuritySanitizer.sanitizeForLog(batchId), e.getMessage(), e);
            throw new CustomExceptions.DatabaseOperationException("Failed to generate Excel file", e);
        }
    }
```

**REPLACE WITH:**
```java
    public boolean hasBatchData(String batchId) {
        String safeBatchId = sanitizeIdLocal(batchId, "batchId");
        List<Integer> found = jdbcTemplate.query(
                "SELECT 1 FROM VOUCHER_POSTING_DATA WHERE BATCH_ID = ? FETCH FIRST 1 ROWS ONLY",
                (rs, rowNum) -> rs.getInt(1),
                safeBatchId
        );
        return !found.isEmpty();
    }

    public void streamBatchExcel(String batchId, java.io.OutputStream outputStream) {
        String safeBatchId = sanitizeIdLocal(batchId, "batchId");
        SXSSFWorkbook workbook = new SXSSFWorkbook(100);

        try {
            Sheet sheet = workbook.createSheet("Batch_" + safeBatchId);
            Row headerRow = sheet.createRow(0);
            String[] columns = {"Branch", "Currency", "CGL", "Amount", "Dr/Cr", "Remarks", "Product Code"};

            for (int i = 0; i < columns.length; i++) {
                org.apache.poi.ss.usermodel.Cell cell = headerRow.createCell(i);
                cell.setCellValue(columns[i]);
            }

            final int[] rowIdx = {1};

            // PERFORMANCE FIX: fetchSize = 5000 cuts 60,000 Oracle round-trips down to 120 for 6L rows
            jdbcTemplate.query(
                    con -> {
                        var ps = con.prepareStatement(
                                "SELECT REQ_BRANCH_CODE, REQ_CURRENCY, REQ_CGL, REQ_AMOUNT, REQ_NARRATION, REQ_PRODUCT " +
                                "FROM VOUCHER_POSTING_DATA WHERE BATCH_ID = ? ORDER BY REQ_ID ASC"
                        );
                        ps.setFetchSize(5000);
                        ps.setString(1, safeBatchId);
                        return ps;
                    },
                    rs -> {
                        Row row = sheet.createRow(rowIdx[0]++);

                        String branch = rs.getString("REQ_BRANCH_CODE");
                        String currency = rs.getString("REQ_CURRENCY");
                        String cgl = rs.getString("REQ_CGL");
                        String narration = rs.getString("REQ_NARRATION");
                        String product = rs.getString("REQ_PRODUCT");

                        row.createCell(0).setCellValue(branch != null ? branch : "");
                        row.createCell(1).setCellValue(currency != null ? currency : "");
                        row.createCell(2).setCellValue(cgl != null ? cgl : "");

                        BigDecimal amt = rs.getBigDecimal("REQ_AMOUNT");
                        if (amt != null) {
                            row.createCell(3).setCellValue(amt.abs().stripTrailingZeros().toPlainString());
                            row.createCell(4).setCellValue(amt.compareTo(BigDecimal.ZERO) < 0 ? "Debit" : "Credit");
                        }

                        row.createCell(5).setCellValue(narration != null ? narration : "");
                        row.createCell(6).setCellValue(product != null ? product : "");
                    }
            );

            workbook.write(outputStream);
            outputStream.flush();

        } catch (Exception e) {
            log.error("EXCEL_GEN_ERROR | Batch: {} | ErrorType: {}", safeBatchId, e.getClass().getSimpleName());
            throw new CustomExceptions.DatabaseOperationException("Failed to generate Excel file", e);
        } finally {
            workbook.dispose();
            try {
                workbook.close();
            } catch (java.io.IOException ignored) {
            }
        }
    }

    public byte[] generateBatchExcel(String batchId) {
        if (!hasBatchData(batchId)) {
            throw new CustomExceptions.InvalidDataException("No records found for batch.");
        }
        try (ByteArrayOutputStream out = new ByteArrayOutputStream(5 * 1024 * 1024)) {
            streamBatchExcel(batchId, out);
            return out.toByteArray();
        } catch (java.io.IOException e) {
            throw new CustomExceptions.DatabaseOperationException("Failed to generate Excel file", e);
        }
    }
```

---

## 2. File 2: `VoucherQueryController.java`

*(If your `downloadBatchExcel` method in `VoucherQueryController.java` looks slightly different, paste it here and I'll give you an exact match for it too.)*

**FIND:**
```java
            byte[] fileData = queryService.generateBatchExcel(batchId);

            // FORTIFY FIX: Header Manipulation (Character-by-character digit whitelist rebuild)
            String safeBatchId = sanitizeDigitsLocal(batchId);

            org.springframework.http.HttpHeaders headers = new org.springframework.http.HttpHeaders();
            headers.setCacheControl(org.springframework.http.CacheControl.noCache().mustRevalidate().sMaxAge(java.time.Duration.ZERO));
            headers.setContentDisposition(
                    org.springframework.http.ContentDisposition.attachment()
                            .filename("Batch_" + safeBatchId + ".xlsx")
                            .build()
            );
            headers.setContentType(org.springframework.http.MediaType.parseMediaType(
                    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"));

            return ResponseEntity.ok().headers(headers).body(fileData);
```

**REPLACE WITH:**
```java
            if (!queryService.hasBatchData(batchId)) {
                throw new CustomExceptions.InvalidDataException("No records found for batch.");
            }

            // FORTIFY FIX: Header Manipulation (Character-by-character digit whitelist rebuild)
            String safeBatchId = sanitizeDigitsLocal(batchId);

            org.springframework.http.HttpHeaders headers = new org.springframework.http.HttpHeaders();
            headers.setCacheControl(org.springframework.http.CacheControl.noCache().mustRevalidate().sMaxAge(java.time.Duration.ZERO));
            headers.setContentDisposition(
                    org.springframework.http.ContentDisposition.attachment()
                            .filename("Batch_" + safeBatchId + ".xlsx")
                            .build()
            );
            headers.setContentType(org.springframework.http.MediaType.parseMediaType(
                    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"));

            org.springframework.web.servlet.mvc.method.annotation.StreamingResponseBody stream =
                    outputStream -> queryService.streamBatchExcel(safeBatchId, outputStream);

            return ResponseEntity.ok().headers(headers).body(stream);
```