# DistributedLockServiceImpl

`guru.nicks.commons.redis.impl.DistributedLockServiceImpl` — module `redis-starter`.

Redisson `RLock`-based implementation of the `guru.nicks.commons.service.DistributedLockService` interface (utils module): runs code under an exclusive lock visible to all microservice instances sharing the same Redis. Auto-registered by `CommonsRedisAutoConfiguration` unless you define your own `DistributedLockService` bean.

## Overview

- Single method: `<T> T withExclusiveLock(String lockName, Duration lockTtl, Supplier<T> code)`.
- Acquires a **fair lock** (`redissonClient.getFairLock(lockName)`), waiting if necessary until the current holder releases it.
- The lock TTL (smallest unit: milliseconds) bounds how long the lock survives if the holder dies; `lock.lock(lockTtl.toMillis(), TimeUnit.MILLISECONDS)` sets it.
- The lock is released in a `finally` block — it is unlocked whether the code succeeds or throws.
- Ideal when multiple instances of the same microservice must not run a job concurrently (in-memory locks would be visible to one instance only).

## Wiring

```java
// auto-configured by CommonsRedisAutoConfiguration; to replace it:
import guru.nicks.commons.redis.impl.DistributedLockServiceImpl;
import guru.nicks.commons.service.DistributedLockService;
import org.redisson.api.RedissonClient;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class LockConfig {

    @Bean
    public DistributedLockService distributedLockService(RedissonClient redissonClient) {
        return new DistributedLockServiceImpl(redissonClient);
    }
}
```

## Examples

### Mutual exclusion for a scheduled job

```java
import guru.nicks.commons.service.DistributedLockService;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.time.Duration;

@Component
public class OutboxPump {

    private final DistributedLockService locks;

    public OutboxPump(DistributedLockService locks) {
        this.locks = locks;
    }

    @Scheduled(fixedDelay = 10_000)
    public void pump() {
        Integer processed = locks.withExclusiveLock("outbox-pump", Duration.ofSeconds(30), () -> {
            // only one instance across the cluster runs this at a time
            return drainOutbox();
        });
    }
}
```

### Exceptions release the lock

```java
locks.withExclusiveLock("report", Duration.ofMinutes(5), () -> {
    throw new IllegalStateException("boom");
});
// IllegalStateException propagates to the caller, but the lock is unlocked in 'finally'
```

## Notes

- Lock acquisition blocks the calling thread until the lock is free — long waits are possible under contention; keep the supplier fast or tune the TTL.
- The TTL applies to the **new** lock: if your code can legitimately run longer than the TTL, the lock may expire mid-execution (by design, as a deadlock guard).

## See Also

- [CommonsRedisAutoConfiguration](../config/CommonsRedisAutoConfiguration.md) — bean registration and Redisson setup
- [Module README](../../../../../../README.md)
- Cucumber tests: [DistributedLockService.feature](../../../../../../src/test/resources/cucumber/DistributedLockService.feature)
