# BlockedTokenHash

`guru.nicks.commons.auth.domain.BlockedTokenHash` — module `redis-starter`.

Redis entity representing a blocked (revoked) access token, presumably a JWT. It is the record stored by `BlockedJwtServiceImpl` in the token deny-list; you normally do not create it yourself — only when inspecting or pre-populating the deny-list.

## Overview

- Mapped to the Redis hash key space `blocked-access-token` via `@RedisHash("blocked-access-token")`.
- `@Id String tokenChecksum` — the Redis key/id; implementations store a crypto-grade checksum of the token (never the token itself).
- `@TimeToLive Long timeToLiveSec` — seconds until the record (and thus the block) expires; validated `@NotNull` and `@Min(0)`.
- Lombok-generated: `@Data` (getters/setters/equals/hashCode/toString), no-args and all-args constructors, `@Builder(toBuilder = true)`.

## Quick Start

```java
import guru.nicks.commons.auth.domain.BlockedTokenHash;

BlockedTokenHash blocked = BlockedTokenHash.builder()
        .tokenChecksum("d4f1...")   // checksum produced by AuthUtils.calculateAccessTokenChecksum(...)
        .timeToLiveSec(3600L)       // the block disappears after one hour
        .build();

// toBuilder() lets you derive variants without re-typing all fields
BlockedTokenHash extended = blocked.toBuilder().timeToLiveSec(7200L).build();
```

## Examples

### Persisting through the repository

```java
import guru.nicks.commons.auth.domain.BlockedTokenHash;
import guru.nicks.commons.redis.repository.BlockedTokenRepository;
import org.springframework.stereotype.Service;

@Service
public class DenyListInspector {

    private final BlockedTokenRepository repository;

    public DenyListInspector(BlockedTokenRepository repository) {
        this.repository = repository;
    }

    public boolean isKnownBlocked(String checksum) {
        return repository.existsById(checksum);
    }
}
```

### Reading back an entry

```java
import java.util.Optional;

Optional<BlockedTokenHash> found = repository.findById(tokenChecksum);
found.ifPresent(hash -> log.info("Blocked for {} more seconds", hash.getTimeToLiveSec()));
```

## Notes

- The `@TimeToLive` field must be set before saving — Redis deletes the entry when the TTL elapses; a `null` value violates the `@NotNull` constraint.
- `timeToLiveSec` should be the token's remaining lifetime (plus a safety margin) so the deny-list entry outlives the token itself and never lingers longer.
- The class lives in the `guru.nicks.commons.auth.domain` package (shared auth domain), not under `redis` — imports come from there.

## See Also

- [BlockedTokenRepository](../../redis/repository/BlockedTokenRepository.md) — persistence for this entity
- [BlockedJwtServiceImpl](../../redis/impl/BlockedJwtServiceImpl.md) — the service that saves/checks it
- [Module README](../../../../../../README.md)
- Cucumber tests: [BlockedAccessTokenService.feature](../../../../../../src/test/resources/cucumber/BlockedAccessTokenService.feature)
