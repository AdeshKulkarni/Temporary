# Exact Find & Replace Guide: Kubernetes & Production Smoothness Fixes

Apply these 3 small code updates and 2 properties before building your production Docker image. All changes are **Fortify-clean** and use fully qualified class names where needed so you won't hit missing-import errors.

---

## 1. `CacheConfig.java` — Prevent `ClassCastException` on Redis Cache Hit

Because `JacksonJsonRedisSerializer<>(Object.class)` deserializes JSON into a `LinkedHashMap`, `PermissionConfigService.getConfig()` (`@Cacheable("notification_configs")`) will throw a `ClassCastException` on the 2nd call unless `notification_configs` uses its exact DTO type (`NotificationConfigDto.class`).

**FIND:**
```java
        return org.springframework.data.redis.cache.RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(config)
                .withCacheConfiguration("notification_configs",
                        config.entryTtl(java.time.Duration.ofHours(1)))
                .build();
```

**REPLACE WITH:**
```java
        // Typed serializer for notification_configs prevents LinkedHashMap ClassCastException while staying Fortify-safe
        org.springframework.data.redis.cache.RedisCacheConfiguration notificationConfig =
                org.springframework.data.redis.cache.RedisCacheConfiguration.defaultCacheConfig()
                        .entryTtl(java.time.Duration.ofHours(1))
                        .disableCachingNullValues()
                        .serializeValuesWith(
                                org.springframework.data.redis.serializer.RedisSerializationContext.SerializationPair
                                        .fromSerializer(new org.springframework.data.redis.serializer.JacksonJsonRedisSerializer<>(
                                                com.fincore.VoucherService.Dto.NotificationConfigDto.class)));

        return org.springframework.data.redis.cache.RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(config)
                .withCacheConfiguration("notification_configs", notificationConfig)
                .build();
```

---

## 2. `VoucherEscalationScheduler.java` — Prevent Duplicate Alerts Across K8s Pods

Adds a Redis distributed lock (`setIfAbsent`) matching `VoucherExecutionScheduler` and `HdfsRecoveryService`, ensuring only **1 pod** runs the SLA escalation check every minute.

### Change 2A — Inject `StringRedisTemplate`
**FIND:**
```java
    private final JdbcTemplate jdbcTemplate;
    private final NotificationWriterService notificationWriterService;
```

**REPLACE WITH:**
```java
    private final JdbcTemplate jdbcTemplate;
    private final NotificationWriterService notificationWriterService;
    private final org.springframework.data.redis.core.StringRedisTemplate stringRedisTemplate;
```

### Change 2B — Wrap `checkAndTriggerEscalations` with the Redis Distributed Lock
**FIND:**
```java
    @Scheduled(fixedRate = 60000)
    public void checkAndTriggerEscalations() {

        // --- THE ESCALATION QUERY ---
```

**REPLACE WITH:**
```java
    @Scheduled(fixedRate = 60000)
    public void checkAndTriggerEscalations() {
        String lockKey = "SYSTEM_LOCK_VOUCHER_ESCALATION";
        boolean lockAcquired = false;

        try {
            Boolean acquired = stringRedisTemplate.opsForValue()
                    .setIfAbsent(lockKey, "LOCKED", 50, java.util.concurrent.TimeUnit.SECONDS);
            lockAcquired = Boolean.TRUE.equals(acquired);

            if (!lockAcquired) {
                return;
            }
        } catch (Exception e) {
            log.error("ESCALATION_LOCK_FAIL | Cannot acquire distributed lock | ErrorType: {}", e.getClass().getSimpleName());
            return;
        }

        // --- THE ESCALATION QUERY ---
```

### Change 2C — Release the Lock in a `finally` Block
**FIND:**
```java
        } catch (Exception e) {
            log.error("ESCALATION_ENGINE_FAIL | Error running scheduled SLA check | ErrorType: {}", e.getClass().getSimpleName());
        }
    }
```

**REPLACE WITH:**
```java
        } catch (Exception e) {
            log.error("ESCALATION_ENGINE_FAIL | Error running scheduled SLA check | ErrorType: {}", e.getClass().getSimpleName());
        } finally {
            if (lockAcquired) {
                try {
                    stringRedisTemplate.delete(lockKey);
                } catch (Exception e) {
                    log.warn("ESCALATION_LOCK_RELEASE_FAIL | ErrorType: {}", e.getClass().getSimpleName());
                }
            }
        }
    }
```

---

## 3. `AsyncConfig.java` — Graceful Shutdown for K8s Rolling Deployments

Prevents Kubernetes from killing in-flight 6-lakh batch inserts or `PROCESS_JOURNAL_BATCH` approvals during rolling updates or pod scale-downs.

**FIND:**
```java
    @Bean(name = "progressExecutor")
    public Executor progressExecutor() {
        log.info("ASYNC_CONFIG_INIT | Initializing Dedicated Progress Thread Pool");
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(2000);
        executor.setThreadNamePrefix("Progress-");
        executor.initialize();
        return executor;
    }

    /**
     * Dedicated executor for high-volume journal operations (Coordinator pool).
     * Logic for pool sizing and queue capacity is preserved exactly as established.
     */
    @Bean(name = "bulkExecutor")
    public Executor bulkExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("BulkCoord-");
        executor.initialize();
        return executor;
    }
    /**
     * Dedicated worker pool specifically for processing inner batch chunks.
     * Prevents deadlock by separating chunk processing from the main coordinator threads.
     */
    @Bean(name = "chunkWorkerExecutor")
    public Executor chunkWorkerExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(25);
        executor.setMaxPoolSize(50);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("BulkWriter-");
        executor.setRejectedExecutionHandler(new java.util.concurrent.ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
```

**REPLACE WITH:**
```java
    @Bean(name = "progressExecutor")
    public Executor progressExecutor() {
        log.info("ASYNC_CONFIG_INIT | Initializing Dedicated Progress Thread Pool");
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(2000);
        executor.setThreadNamePrefix("Progress-");
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }

    /**
     * Dedicated executor for high-volume journal operations (Coordinator pool).
     * Logic for pool sizing and queue capacity is preserved exactly as established.
     */
    @Bean(name = "bulkExecutor")
    public Executor bulkExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("BulkCoord-");
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(120);
        executor.initialize();
        return executor;
    }

    /**
     * Dedicated worker pool specifically for processing inner batch chunks.
     * Prevents deadlock by separating chunk processing from the main coordinator threads.
     */
    @Bean(name = "chunkWorkerExecutor")
    public Executor chunkWorkerExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(25);
        executor.setMaxPoolSize(50);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("BulkWriter-");
        executor.setRejectedExecutionHandler(new java.util.concurrent.ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(120);
        executor.initialize();
        return executor;
    }
```

---

## 4. `application.properties` (Production Config)

Ensure these properties are present in your production `application.properties` (or K8s ConfigMap):

```properties
# 60 MB Upload Cap (supports up to 6 lakh rows)
spring.servlet.multipart.max-file-size=60MB
spring.servlet.multipart.max-request-size=60MB

# 5-Minute Async Stream Timeout (for 6-lakh Excel downloads)
spring.mvc.async.request-timeout=300000

# Graceful Shutdown for Kubernetes Rolling Deployments
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=120s
```