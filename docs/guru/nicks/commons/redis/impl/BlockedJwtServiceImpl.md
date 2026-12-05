# BlockedJwtServiceImpl

`guru.nicks.commons.redis.impl.BlockedJwtServiceImpl` — module `redis-starter`.

Redis-backed implementation of the `guru.nicks.commons.service.BlockedJwtService` interface (utils module): maintains a deny-list of revoked JWTs in Redis and answers `isJwtBlocked(...)` checks through a per-instance Caffeine cache. Auto-registered by `CommonsRedisAutoConfiguration` unless you define your own `BlockedJwtService` bean.

## Overview

- `void blockJwt(Jwt jwt)` — saves a `BlockedTokenHash` (key = access-token checksum, TTL = seconds until the JWT expires **plus 60** to account for expiration-time precision) into `BlockedTokenRepository` and pre-warms the local cache.
- `boolean isJwtBlocked(Jwt jwt)` — checks the in-memory Caffeine cache first (max 2000 entries, `IS_JWT_BLOCKED_CACHE_TTL_MINUTES` = 10 minutes TTL), falling back to `BlockedTokenRepository.existsById(...)`.
- `<T> T ifBelongsToUser(Jwt jwt, String userId, Function<? super Jwt, T> mapper)` — throws `ForbiddenException` (`'Auth token not owned by user'`) unless `jwt.getSubject()` equals `userId`, then applies the mapper.
- `protected String generateCacheKey(Jwt jwt)` — computes the checksum via `AuthUtils.calculateAccessTokenChecksum(jwt.getTokenValue())`; override to change the keying scheme.

## Wiring

```java
// auto-configured by CommonsRedisAutoConfiguration; to replace it:
import guru.nicks.commons.redis.impl.BlockedJwtServiceImpl;
import guru.nicks.commons.redis.repository.BlockedTokenRepository;
import guru.nicks.commons.service.BlockedJwtService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AuthConfig {

    @Bean
    public BlockedJwtService blockedJwtService(BlockedTokenRepository blockedTokenRepository) {
        return new BlockedJwtServiceImpl(blockedTokenRepository);
    }
}
```

## Examples

### Revoke and check a token

```java
import guru.nicks.commons.service.BlockedJwtService;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Service;

@Service
public class LogoutHandler {

    private final BlockedJwtService blockedJwtService;

    public LogoutHandler(BlockedJwtService blockedJwtService) {
        this.blockedJwtService = blockedJwtService;
    }

    public void logout() {
        Jwt jwt = (Jwt) SecurityContextHolder.getContext().getAuthentication().getPrincipal();
        blockedJwtService.blockJwt(jwt);          // deny-list until the token's natural expiry (+60s)
    }

    public boolean isTokenStillAccepted() {
        Jwt jwt = (Jwt) SecurityContextHolder.getContext().getAuthentication().getPrincipal();
        return !blockedJwtService.isJwtBlocked(jwt);
    }
}
```

### Guard a mapper with an ownership check

```java
import org.springframework.security.oauth2.jwt.Jwt;
import java.util.function.Function;

String email = blockedJwtService.ifBelongsToUser(jwt, "user-123", Jwt::getSubject);
// throws ForbiddenException if jwt.getSubject() is not "user-123"
```

## Notes

- The Caffeine cache is per application instance by design: each app keeps its own 10-minute view of the deny-list for speed — a just-blocked token may still pass `isJwtBlocked(...)` on other instances for up to 10 minutes.
- The Javadoc cites ~50 ms p99 for `KeyValueRepository#existsById(...)` as the reason for the local cache.
- Callers must pass an already-parsed `Jwt` (e.g. from a `JwtDecoder`); this service does not parse or verify token signatures.
- Token values are never stored — only their checksums (`AuthUtils.calculateAccessTokenChecksum(...)`).

## See Also

- [BlockedTokenRepository](../repository/BlockedTokenRepository.md) — the Spring Data repository behind the deny-list
- [BlockedTokenHash](../../auth/domain/BlockedTokenHash.md) — the stored entity
- [CommonsRedisAutoConfiguration](../config/CommonsRedisAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
- Cucumber tests: [BlockedAccessTokenService.feature](../../../../../../src/test/resources/cucumber/BlockedAccessTokenService.feature)
