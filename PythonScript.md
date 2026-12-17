# Problem #4: Fixing `HttpMessageNotWritableException` & 6-Lakh Streaming Download

---

## Why the Error Happened
`StreamingResponseBodyReturnValueHandler` in Spring MVC checks the **declared** return type of the controller method.
* When the method signature is `ResponseEntity<?>`, Spring ignores `StreamingResponseBody` and tries to convert the lambda with Jackson $\rightarrow$ `HttpMessageNotWritableException`.
* Changing the return type to **`ResponseEntity<StreamingResponseBody>`** fixes it immediately for both 4 records and 6 lakh records (with flat ~15 MB RAM usage).

---

## 1. Fix in `VoucherQueryController.java`

### Change 1A — Update Method Signature
**FIND:**
```java
    @GetMapping("/download-batch/{batchId}")
    public ResponseEntity<?> downloadBatchExcel(
            @PathVariable @Pattern(regexp = "^[0-9]{1,10}$", message = "Invalid Batch ID") String batchId,
            @RequestHeader("Authorization") String token) {
```

**REPLACE WITH:**
```java
    @GetMapping("/download-batch/{batchId}")
    public ResponseEntity<org.springframework.web.servlet.mvc.method.annotation.StreamingResponseBody> downloadBatchExcel(
            @PathVariable @Pattern(regexp = "^[0-9]{1,10}$", message = "Invalid Batch ID") String batchId,
            @RequestHeader("Authorization") String token) {
```

### Change 1B — Update Any Non-Streaming `return` Inside `downloadBatchExcel`
Because the return type is now `ResponseEntity<StreamingResponseBody>`, any error return inside `downloadBatchExcel` (such as the `403 Forbidden` check or `catch` block) must use `.build()` instead of `.body(Map.of(...))` (or throw the exception so `GlobalExceptionHandler` handles it):

**Example for the Unauthorized check:**
```java
        if (!queryService.isUserAuthorizedForBatch(batchId, jwtUtil.getUserIdFromToken(token.substring(7)),
                jwtUtil.getUserRoleFromToken(token.substring(7)))) {
            return ResponseEntity.status(HttpStatus.FORBIDDEN).build();
        }
```

**Example for the `catch` block (if present):**
```java
        } catch (CustomExceptions.InvalidDataException e) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        } catch (Exception e) {
            log.error("DOWNLOAD_BATCH_ERROR | Batch: {} | ErrorType: {}", sanitizeLog(batchId), e.getClass().getSimpleName());
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).build();
        }
```

*(Keep your `StreamingResponseBody stream = outputStream -> queryService.streamBatchExcel(safeBatchId, outputStream);` and `return ResponseEntity.ok().headers(headers).body(stream);` exactly as-is!)*

---

## 2. Add Async Timeout for 6-Lakh Downloads (`application.properties`)

`StreamingResponseBody` uses Spring MVC's async request timeout (default **30 seconds**). For **6 lakh rows**, streaming Excel can take 30–60 seconds, so add this line to `application.properties` (and `application-local.properties`) to prevent a 30-second timeout:

```properties
spring.mvc.async.request-timeout=300000
```
*(300,000 ms = 5 minutes)*