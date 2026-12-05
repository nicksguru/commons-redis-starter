# CommonsRedisAutoConfiguration

`guru.nicks.commons.redis.config.CommonsRedisAutoConfiguration` — module `redis-starter`.

Spring Boot auto-configuration for Redis: wires a JSON-serializing `RedisTemplate<String, Object>`, JWT deny-list and distributed lock services, and tunes Redisson from `spring.redis.*` properties. Add the starter, set the connection properties, and inject `RedisTemplate<String, Object>`, `BlockedJwtService` or `DistributedLockService`.

## Overview

- Registered in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`; binds `RedisProperties` (`@EnableConfigurationProperties`).
- Conditional beans (all `@ConditionalOnMissingBean`, so your own beans win):
  - `blockedJwtService(BlockedTokenRepository)` → `BlockedJwtServiceImpl`
  - `distributedLockService(RedissonClient)` → `DistributedLockServiceImpl`
  - `redisSerializer()` → `CustomJsonSerializer` (a `GenericJackson2JsonRedisSerializer` subclass aware of Java 8 dates, non-null inclusion)
  - `redisTemplate(connectionFactory, redisSerializer)` → `RedisTemplate<String, Object>` with string keys and hash keys, JSON values
- Unconditional `RedissonAutoConfigurationCustomizer` bean that feeds `RedisProperties` into Redisson's config (single server: address, database, password when present, min idle connections, keep-alive, SSL verification mode).
- Why Redisson: see the comparison linked in the class Javadoc; it powers the distributed locks.

## Quick Start

```yaml
spring:
  redis:
    host: redis.example.com
    port: 6379
    database: 0
    scheme: rediss          # 'redis' = no SSL, 'rediss' = SSL
    password: ${REDIS_PASSWORD}
    trust-any-certificate: false
    connection-minimum-idle-size: 24
```

```java
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
public class SessionCache {

    private final RedisTemplate<String, Object> redisTemplate;

    public SessionCache(RedisTemplate<String, Object> redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public void remember(String sessionId, Object payload) {
        redisTemplate.opsForValue().set("session:" + sessionId, payload, Duration.ofMinutes(30));
    }
}
```

## Examples

### Inject the deny-list service

```java
import guru.nicks.commons.service.BlockedJwtService;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.stereotype.Service;

@Service
public class TokenRevocation {

    private final BlockedJwtService blockedJwtService;

    public TokenRevocation(BlockedJwtService blockedJwtService) {
        this.blockedJwtService = blockedJwtService;
    }

    public void revoke(Jwt jwt) {
        blockedJwtService.blockJwt(jwt);
    }

    public boolean isRevoked(Jwt jwt) {
        return blockedJwtService.isJwtBlocked(jwt);
    }
}
```

### Inject the distributed lock service

```java
import guru.nicks.commons.service.DistributedLockService;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
public class ReportBuilder {

    private final DistributedLockService locks;

    public ReportBuilder(DistributedLockService locks) {
        this.locks = locks;
    }

    public String buildDailyReport() {
        return locks.withExclusiveLock("daily-report", Duration.ofMinutes(5), () -> "report");
    }
}
```

## Notes

- The customizer is needed because Redisson's own `RedissonAutoConfiguration#redisson()` builds its internal `Config` (not a bean) from basic parameters — a custom `Config` bean would never be honored; the customizer patches it instead.
- `password` is only passed to Redisson when not blank — sending credentials to a server that expects none causes an error.
- Startup warnings are deliberate: a non-`rediss` scheme logs `'Redis is not SSL protected...'`, and `trustAnyCertificate=true` logs `'Any certificate presented by Redis is trusted...'`.
- JSON serialization is ~2x slower than a binary serializer (per the source comment) but keeps cache content readable/debuggable.

## See Also

- [RedisProperties](../domain/RedisProperties.md) — all `spring.redis.*` knobs
- [CommonsRedisCacheAutoConfiguration](CommonsRedisCacheAutoConfiguration.md) — `@Cacheable` cache managers on top of this setup
- [BlockedJwtServiceImpl](../impl/BlockedJwtServiceImpl.md), [DistributedLockServiceImpl](../impl/DistributedLockServiceImpl.md) — the created services
- [RedisSerializerAdapterImpl](../RedisSerializerAdapterImpl.md) — alternative (native Java) serialization
- [Module README](../../../../../../README.md)
- Cucumber tests: [Cache.feature](../../../../../../src/test/resources/cucumber/Cache.feature)
