# Problem #2: Upload File Size (60 MB) & Apache POI Zip Limits (1 GB) for 6-Lakh Files

---

## 1. Why We Are Making This Change
For up to **6 lakh (600,000) rows** across 7 columns:
* The compressed `.xlsx` file size is typically **25 MB – 45 MB**, so setting the upload cap to **60 MB** gives a safe buffer while keeping tight security bounds.
* Inside the `.xlsx` zip archive, the uncompressed `xl/worksheets/sheet1.xml` expands to **500 MB – 750 MB**, which will trip your current **500 MB** `ZipSecureFile.setMaxEntrySize` limit and cause an Apache POI `Zip bomb detected` failure. Raising it to **1 GB** prevents this cleanly.

---

## 2. What Happens When We Apply This Fix
1. **Smooth 6-Lakh Uploads:** Files up to **60 MB** pass both Tomcat multipart validation and your service-level security check.
2. **No False Zip-Bomb Crashes:** Raising `ZipSecureFile.setMaxEntrySize` to **1 GB** lets Apache POI stream 6-lakh-row worksheets without crashing.
3. **Low RAM & Zero Logic Changes:** Combined with Problem #1's 5,000-row streaming chunks, peak RAM stays around ~30–40 MB, and all existing filename, extension, and MIME checks stay unchanged.

---

## 3. Exact Find & Replace Changes (2 Java Files + Config)

### File 1: `VoucherBulkValidationService.java`

#### Change 1A — Increase `ZipSecureFile` Max Entry Size (500 MB $\rightarrow$ 1 GB)
**FIND:**
```java
    static {
        // 1. Lowered the ratio to allow massive compression rates
        setMinInflateRatio(0.0001);

        // 2. INCREASED from 100MB to 500MB to allow massive sheet1.xml extractions!
        setMaxEntrySize(500L * 1024 * 1024);
    }
```

**REPLACE WITH:**
```java
    static {
        // 1. Lowered the ratio to allow massive compression rates (up to 6L rows)
        setMinInflateRatio(0.0001);

        // 2. INCREASED from 500MB to 1GB to allow 6-lakh row sheet1.xml extractions
        setMaxEntrySize(1024L * 1024 * 1024);
    }
```

#### Change 1B — Increase Max Upload File Size (50 MB $\rightarrow$ 60 MB)
**FIND:**
```java
        if (fileSize > 50 * 1024 * 1024) {
            log.error("UPLOAD_SECURITY_DENIED | Status: File size out of bounds (Size: {} bytes)", fileSize);
            throw new CustomExceptions.FileProcessingException("File size cannot exceed 50MB.");
        }
```

**REPLACE WITH:**
```java
        if (fileSize > 60L * 1024 * 1024) {
            log.error("UPLOAD_SECURITY_DENIED | Status: File size out of bounds (Size: {} bytes)", fileSize);
            throw new CustomExceptions.FileProcessingException("File size cannot exceed 60MB.");
        }
```

---

### File 2: `ValidationReportGenerator.java`

Keep the `static` block identical so class-loading order never resets the limit back to 500 MB.

**FIND:**
```java
    static {
        // 1. Lowered the ratio to allow massive compression rates
        setMinInflateRatio(0.0001);

        // 2. INCREASED from 100MB to 500MB to allow massive sheet1.xml extractions!
        setMaxEntrySize(500L * 1024 * 1024);
    }
```

**REPLACE WITH:**
```java
    static {
        // 1. Lowered the ratio to allow massive compression rates (up to 6L rows)
        setMinInflateRatio(0.0001);

        // 2. INCREASED from 500MB to 1GB to allow 6-lakh row sheet1.xml extractions
        setMaxEntrySize(1024L * 1024 * 1024);
    }
```

---

### File 3: `application.properties` (and `application-local.properties` / Prod Config)

Update (or add) your Spring multipart limits to **60 MB**:

```properties
spring.servlet.multipart.max-file-size=60MB
spring.servlet.multipart.max-request-size=60MB
```

> **Production Infrastructure Reminder:** Ensure any **API Gateway / Nginx / Load Balancer** in front of `VoucherService` also allows at least **60 MB** (e.g., `client_max_body_size 65M;` in Nginx).