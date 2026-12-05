# CommonsRedisCacheAutoConfiguration

`guru.nicks.commons.redis.config.CommonsRedisCacheAutoConfiguration` — module `redis-starter`.

Auto-configuration that creates a fleet of Redis-backed cache managers — one per predefined TTL (`persistent-5minutes`, `persistent-1hours`, `persistent-30days`, ...) — so `@Cacheable` methods can pick a persistent cache just by naming the manager. It also enables Spring caching (`@EnableCaching`).

## Overview

- Registered in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`; binds `CacheProperties` (`@EnableConfigurationProperties`).
- Cache manager names follow `CacheConstants.PERSISTENT_CACHE_MANAGER_PREFIX` (`persistent-`) + TTL value + suffix, generated from `CacheProperties.getDurations()` lists (minutes/hours/days); created names are logged at startup.
- The default (unqualified) cache manager stays in-memory — only `@Cacheable` calls that name a `cacheManager = "persistent-..."` hit Redis.
- Values are serialized with the module's `RedisSerializer` bean (JSON); keys honor the optional Spring-native prefix `spring.cache.redis.key-prefix`.
- When `cache.transaction-aware=true`, put/evict operations are synchronized with ongoing Spring-managed transactions (`transactionAware()` on the builder).

## Quick Start

```java
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

@Service
public class ExchangeRateService {

    @Cacheable(cacheNames = "exchangeRates", key = "#currency", cacheManager = "persistent-1hours")
    public BigDecimal getRate(String currency) {
        // expensive remote call, cached in Redis for 1 hour
        return fetchRateFromProvider(currency);
    }
}
```

The `cacheManager` values available by default are logged at startup, e.g. `persistent-1minutes`, `persistent-5minutes`, `persistent-30minutes`, `persistent-1hours`, `persistent-24hours`, `persistent-30days`, `persistent-365days`.

## Examples

### Programmatic access to a named manager

Cache manager beans are registered dynamically and can also be injected by qualifier:

```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.cache.CacheManager;
import org.springframework.stereotype.Service;

@Service
public class CacheJanitor {

    private final CacheManager persistentCacheManager;

    public CacheJanitor(@Qualifier("persistent-30days") CacheManager persistentCacheManager) {
        this.persistentCacheManager = persistentCacheManager;
    }

    public void drop(String cacheName, String key) {
        var cache = persistentCacheManager.getCache(cacheName);
        if (cache != null) {
            cache.evict(key);
        }
    }
}
```

### Transaction-aware caching

```yaml
cache:
  transaction-aware: true   # cache puts/evicts wait for transaction commit
```

## Notes

- Only results of public bean methods can be cached with `@Cacheable` (proxy limitation, stated in the class Javadoc).
- With `transactionAware` enabled the Javadoc warns about counter-intuitive side effects: results of remote calls/heavy computations are not cached until the surrounding transaction commits.
- The TTL lists come from `CacheProperties` (package `guru.nicks.commons.cache.domain`, utils module) and are hardcoded to match `CacheConstants` TTL constants.

## See Also

- [CommonsRedisAutoConfiguration](CommonsRedisAutoConfiguration.md) — connection setup and the shared `RedisSerializer`
- [Module README](../../../../../../README.md)
- Cucumber tests: [Cache.feature](../../../../../../src/test/resources/cucumber/Cache.feature)
