# BlockedTokenRepository

`guru.nicks.commons.redis.repository.BlockedTokenRepository` — module `redis-starter`.

Spring Data repository for the JWT deny-list: a `KeyValueRepository<BlockedTokenHash, String>` backed by Redis. It is the persistence layer behind `BlockedJwtServiceImpl`; inject it only for custom deny-list queries or administration tasks.

## Overview

- `interface BlockedTokenRepository extends KeyValueRepository<BlockedTokenHash, String>` — entity `BlockedTokenHash`, ID type `String` (the token checksum).
- Inherited CRUD surface (from `KeyValueRepository`/`CrudRepository`): `save(...)`, `findById(...)`, `existsById(...)`, `findAll()`, `deleteById(...)`, etc.
- `existsById(checksum)` is the hot path for `isJwtBlocked(...)` checks; results are locally cached there to spare Redis.
- Redis mapping (keyspace `blocked-access-token`, `@TimeToLive` expiration) comes from the `BlockedTokenHash` entity, not from this interface.
- Instantiated by Spring Data Redis automatically — no `@Bean` needed.

## Quick Start

```java
import guru.nicks.commons.redis.repository.BlockedTokenRepository;
import org.springframework.stereotype.Service;

@Service
public class DenyListAdmin {

    private final BlockedTokenRepository blockedTokenRepository;

    public DenyListAdmin(BlockedTokenRepository blockedTokenRepository) {
        this.blockedTokenRepository = blockedTokenRepository;
    }

    public boolean isChecksumListed(String tokenChecksum) {
        return blockedTokenRepository.existsById(tokenChecksum);
    }

    public void forget(String tokenChecksum) {
        blockedTokenRepository.deleteById(tokenChecksum);   // un-blocks the token
    }
}
```

## Examples

### Inspect a stored entry

```java
import guru.nicks.commons.auth.domain.BlockedTokenHash;
import java.util.Optional;

Optional<BlockedTokenHash> entry = blockedTokenRepository.findById("d4f1...");
entry.ifPresent(hash ->
        log.info("Blocked for {} more seconds", hash.getTimeToLiveSec()));
```

### Count deny-list usage (administrative)

```java
blockedTokenRepository.findAll().forEach(hash ->
        log.info("checksum={}", hash.getTokenChecksum()));
```

## Notes

- IDs are checksums (produced by `AuthUtils.calculateAccessTokenChecksum(...)` in `BlockedJwtServiceImpl`), never raw token values.
- Entries are self-cleaning: the entity's `@TimeToLive` deletes them from Redis when the TTL elapses, so `deleteById(...)` is only needed for early un-blocking.

## See Also

- [BlockedTokenHash](../../auth/domain/BlockedTokenHash.md) — the entity stored by this repository
- [BlockedJwtServiceImpl](../impl/BlockedJwtServiceImpl.md) — the primary consumer
- [CommonsRedisAutoConfiguration](../config/CommonsRedisAutoConfiguration.md) — wiring of the service that uses it
- [Module README](../../../../../../README.md)
