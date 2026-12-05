# RedisSerializerAdapterImpl

`guru.nicks.commons.redis.RedisSerializerAdapterImpl` — module `redis-starter`.

Adapter that binds the `guru.nicks.commons.serializer.NativeJavaSerializer` bean (utils module) to Spring Data Redis' `RedisSerializer<T>` contract. Use it when you want native Java serialization for Redis values instead of the module's default JSON serializer.

## Overview

- Implements `RedisSerializer<T>` by delegating both operations to the injected `NativeJavaSerializer`:
  - `byte[] serialize(T obj)` → `delegate.serialize(obj)`
  - `T deserialize(byte[] bytes)` → `delegate.deserialize(bytes)`
- Serialization failures surface as Spring's `SerializationException` (per the `RedisSerializer` contract).
- Generic class — instantiate with the value type your `RedisTemplate` uses; the module's auto-configuration does not register it (it prefers the JSON `CustomJsonSerializer`).

## Wiring

Define it as the `RedisSerializer` bean to replace the JSON default (your bean wins over the `@ConditionalOnMissingBean` one in `CommonsRedisAutoConfiguration`):

```java
import guru.nicks.commons.redis.RedisSerializerAdapterImpl;
import guru.nicks.commons.serializer.NativeJavaSerializer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.serializer.RedisSerializer;

@Configuration
public class RedisSerializationConfig {

    @Bean
    public RedisSerializer<Object> redisSerializer(NativeJavaSerializer nativeJavaSerializer) {
        return new RedisSerializerAdapterImpl<>(nativeJavaSerializer);
    }
}
```

The resulting serializer is consumed by the `redisTemplate(...)` and the Redis cache managers, which accept it as a constructor/dependency argument.

## Examples

### Direct (standalone) use

```java
import guru.nicks.commons.redis.RedisSerializerAdapterImpl;
import guru.nicks.commons.serializer.NativeJavaSerializer;

RedisSerializerAdapterImpl<String> serializer = new RedisSerializerAdapterImpl<>(new NativeJavaSerializer());
byte[] bytes = serializer.serialize("payload");
String back = serializer.deserialize(bytes);
// -> "payload"
```

## Notes

- Native Java serialization is binary and not human-readable in Redis — the JSON default exists precisely because cache content stays readable/debuggable (per the source comment).
- The delegate (`NativeJavaSerializer`, utils module) owns the actual encoding rules and any security constraints of Java deserialization.

## See Also

- [CommonsRedisAutoConfiguration](config/CommonsRedisAutoConfiguration.md) — default JSON serializer and template wiring
- [CommonsRedisCacheAutoConfiguration](config/CommonsRedisCacheAutoConfiguration.md) — cache managers that use the same serializer
- [Module README](../../../../../README.md)
