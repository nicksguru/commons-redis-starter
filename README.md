# [Nicks.Guru](https://nicks.guru) Commons Redis Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/redis-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/redis-starter?label=&color=orange&cacheSeconds=10800)

Redis starter.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>guru.nicks.commons</groupId>
        <artifactId>redis-starter</artifactId>
    </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-redis-starter/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.auth.domain` — auth domain entities

| Class                                                                       | Purpose                                                            |
|-----------------------------------------------------------------------------|--------------------------------------------------------------------|
| [BlockedTokenHash](docs/guru/nicks/commons/auth/domain/BlockedTokenHash.md) | Redis entity of a blocked access token: checksum ID + time-to-live |

#### `guru.nicks.commons.redis` — Redis adapters

| Class                                                                                     | Purpose                                                                    |
|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| [RedisSerializerAdapterImpl](docs/guru/nicks/commons/redis/RedisSerializerAdapterImpl.md) | Binds the `NativeJavaSerializer` bean to Redis' `RedisSerializer` contract |

#### `guru.nicks.commons.redis.config` — auto-configuration

| Class                                                                                                            | Purpose                                                                                          |
|------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [CommonsRedisAutoConfiguration](docs/guru/nicks/commons/redis/config/CommonsRedisAutoConfiguration.md)           | JSON `RedisTemplate<String, Object>`, JWT deny-list + distributed lock services, Redisson tuning |
| [CommonsRedisCacheAutoConfiguration](docs/guru/nicks/commons/redis/config/CommonsRedisCacheAutoConfiguration.md) | Redis-backed `persistent-*` cache managers per TTL for `@Cacheable`                              |

#### `guru.nicks.commons.redis.domain` — configuration properties

| Class                                                                      | Purpose                                                                                     |
|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [RedisProperties](docs/guru/nicks/commons/redis/domain/RedisProperties.md) | `spring.redis.*` connection settings: host, port, database, password, SSL scheme, pool size |

#### `guru.nicks.commons.redis.impl` — service implementations

| Class                                                                                          | Purpose                                                                     |
|------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [BlockedJwtServiceImpl](docs/guru/nicks/commons/redis/impl/BlockedJwtServiceImpl.md)           | Redis-backed JWT deny-list with per-instance Caffeine cache for fast checks |
| [DistributedLockServiceImpl](docs/guru/nicks/commons/redis/impl/DistributedLockServiceImpl.md) | Exclusive cluster-wide locks via Redisson fair locks with TTL               |

#### `guru.nicks.commons.redis.repository` — Spring Data repositories

| Class                                                                                        | Purpose                                              |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|
| [BlockedTokenRepository](docs/guru/nicks/commons/redis/repository/BlockedTokenRepository.md) | Redis key-value CRUD for the blocked-token deny-list |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
