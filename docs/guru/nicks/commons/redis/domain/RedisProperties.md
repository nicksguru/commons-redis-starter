# RedisProperties

`guru.nicks.commons.redis.domain.RedisProperties` — module `redis-starter`.

Configuration properties binding for the Redis connection (`spring.redis.*` prefix): host, port, database, credentials, SSL scheme and pool sizing. Consumed by `CommonsRedisAutoConfiguration` to tune Redisson; immutable (`@Value` + `@Builder(toBuilder = true)`) and validated with Jakarta constraints.

## Overview

- Bound via `@ConfigurationProperties(prefix = "spring.redis")` and `@Validated` — the application fails to start on constraint violations.
- All properties (relaxed binding, kebab-case shown):

| Property | Field | Constraints / meaning |
|---|---|---|
| `spring.redis.host` | `String host` | `@NotBlank`; Redis host |
| `spring.redis.port` | `int port` | `@Positive`; Redis port |
| `spring.redis.database` | `Integer database` | `@Min(0)`, `@NotNull`; usually 0–16; explicit to make the choice deliberate |
| `spring.redis.password` | `String password` | nullable — Redis isn't always password-protected; excluded from `toString()` |
| `spring.redis.scheme` | `String scheme` | `@NotBlank`; `redis` = no SSL, `rediss` = SSL |
| `spring.redis.trust-any-certificate` | `boolean trustAnyCertificate` | disables Redisson SSL verification when `true` |
| `spring.redis.connection-minimum-idle-size` | `int connectionMinimumIdleSize` | `@Min(1)`; the Redisson default (24) may be rejected when many microservices share Redis |

## Quick Start

```yaml
spring:
  redis:
    host: localhost
    port: 6379
    database: 0
    scheme: redis
    connection-minimum-idle-size: 5
```

## Examples

### Full production-style configuration

```yaml
spring:
  redis:
    host: redis.internal.example.com
    port: 6379
    database: 3
    scheme: rediss
    password: ${REDIS_PASSWORD}
    trust-any-certificate: false
    connection-minimum-idle-size: 10
```

### Inject the properties bean

```java
import guru.nicks.commons.redis.domain.RedisProperties;
import org.springframework.stereotype.Service;

@Service
public class RedisStatusReporter {

    private final RedisProperties redisProperties;

    public RedisStatusReporter(RedisProperties redisProperties) {
        this.redisProperties = redisProperties;
    }

    public String describe() {
        return redisProperties.getScheme() + "://" + redisProperties.getHost() + ":" + redisProperties.getPort();
    }
}
```

## Notes

- The password is annotated `@ToString.Exclude` to avoid accidentally exposing it in logs.
- Passing a password when the server expects none causes an error — leave `spring.redis.password` unset for unprotected servers (the auto-configuration skips blank passwords).
- `trustAnyCertificate=true` triggers a loud warning at startup (`'don't use this mode in production!'`).

## See Also

- [CommonsRedisAutoConfiguration](../config/CommonsRedisAutoConfiguration.md) — where these properties are applied
- [CommonsRedisCacheAutoConfiguration](../config/CommonsRedisCacheAutoConfiguration.md) — cache managers (use `cache.*` + `spring.cache.*` properties, not these)
- [Module README](../../../../../../README.md)
