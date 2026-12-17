# Problem #2: Upload File Size & Apache POI Zip Limits for 10-Lakh Files

---

## 1. Why We Are Making This Change
An Excel `.xlsx` file is actually a compressed `.zip` archive containing an XML file (`xl/worksheets/sheet1.xml`).
* For **10 lakh (1,000,000) rows** across 7 columns:
  * The compressed `.xlsx` upload size is typically **50 MB – 90 MB** (which breaches your current **50 MB** check).
  * The uncompressed `sheet1.xml` inside the zip expands to **650 MB – 1.3 GB** (which breaches your current **500 MB** `ZipSecureFile.setMaxEntrySize` limit and triggers an Apache POI `Zip bomb detected / Entry size exceeds max` crash).
* Spring Boot's default multipart upload limit (or a 50 MB property) will also reject the HTTP request with `413 Payload Too Large` before it even reaches your controller.

---

## 2. What Happens When We Apply This Fix
1. **10-Lakh Files Pass Upload Validation:** Raising the upload cap to **150 MB** and `ZipSecureFile.setMaxEntrySize` to **2 GB** lets 10-lakh-row Excel files upload and stream cleanly without hitting false-positive zip bomb errors.
2. **Server Stays Protected:** Because Problem #1 now streams the file in 5,000-row chunks (~30 MB RAM), accepting a 150 MB file will **not** spike JVM memory. The 150 MB / 2 GB ceilings still block genuinely malicious multi-gigabyte uploads.
3. **Zero Business Logic Changes:** All existing filename, extension, and MIME-type security checks remain completely intact.

---

## 3. Exact Find & Replace Changes (2 Java Files + Config)

### File 1: `VoucherBulkValidationService.java`

#### Change 1A — Increase `ZipSecureFile` Max Entry Size (500 MB $\rightarrow$ 2 GB)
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
        // 1. Lowered the ratio to allow massive compression rates (10L+ rows)
        setMinInflateRatio(0.0001);

        // 2. INCREASED from 500MB to 2GB to allow 10-lakh row sheet1.xml extractions
        setMaxEntrySize(2L * 1024 * 1024 * 1024);
    }
```

#### Change 1B — Increase Max Upload File Size (50 MB $\rightarrow$ 150 MB)
**FIND:**
```java
        if (fileSize > 50 * 1024 * 1024) {
            log.error("UPLOAD_SECURITY_DENIED | Status: File size out of bounds (Size: {} bytes)", fileSize);
            throw new CustomExceptions.FileProcessingException("File size cannot exceed 50MB.");
        }
```

**REPLACE WITH:**
```java
        if (fileSize > 150L * 1024 * 1024) {
            log.error("UPLOAD_SECURITY_DENIED | Status: File size out of bounds (Size: {} bytes)", fileSize);
            throw new CustomExceptions.FileProcessingException("File size cannot exceed 150MB.");
        }
```

---

### File 2: `ValidationReportGenerator.java`

Keep the `static` block consistent so class-loading order never resets the limit back down to 500 MB!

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
        // 1. Lowered the ratio to allow massive compression rates (10L+ rows)
        setMinInflateRatio(0.0001);

        // 2. INCREASED from 500MB to 2GB to allow 10-lakh row sheet1.xml extractions
        setMaxEntrySize(2L * 1024 * 1024 * 1024);
    }
```

---

### File 3: `application.properties` (and `application-local.properties` / Prod Config)

Update (or add) your Spring multipart limits so Tomcat accepts up to 150 MB:

```properties
spring.servlet.multipart.max-file-size=150MB
spring.servlet.multipart.max-request-size=150MB
```

> **Production Infrastructure Reminder:** If you have an **API Gateway, Nginx, or Load Balancer** in front of `VoucherService`, ask your DevOps team to ensure its max body size (e.g., `client_max_body_size 150M;` in Nginx) is also bumped to **150 MB**, otherwise the gateway will reject the upload before it reaches Spring Boot.