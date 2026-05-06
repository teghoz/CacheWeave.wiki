# Configuration

All CacheWeave settings are configured via `AddCacheWeave(options => ...)` in `Program.cs`.

```csharp
builder.Services.AddCacheWeave(options =>
{
    options.Enabled             = true;
    options.KeySeparator        = ":";
    options.KeyVersion          = "v1";
    options.DefaultExpiry       = TimeSpan.FromMinutes(5);
    options.DefaultNoCacheCondition = NoCacheCondition.OnErrorOrEmpty;
    options.Serializer          = CacheWeaveSerializerType.SystemTextJson;
    options.EnableCompression   = false;
    options.EnableMetrics       = true;
    options.DiagnosticLogLevel  = LogLevel.Debug;
});
```

## Property Reference

### `Enabled` — `bool`, default `true`

Master runtime toggle. When `false`, CacheWeave resolves a no-op `DisabledCacheProvider` — all reads return `null` (cache miss), all writes and evictions are silently skipped. The rest of the pipeline (filters, key building, stampede protection) is bypassed entirely.

```csharp
// Disable caching in development without removing the registration
builder.Services.AddCacheWeave(options =>
{
    options.Enabled = builder.Environment.IsProduction();
});
```

Can also be driven from configuration:

```json
{
  "CacheWeave": {
    "Enabled": false
  }
}
```

---

### `KeySeparator` — `string`, default `":"`

The character(s) placed between each segment of a cache key.

```
products:v1:tenant=acme:page=1:pageSize=20
         ^  ^            ^
         |  |            query params
         |  context segment
         version
```

Redis users should keep the default `":"` — it aligns with Redis namespace conventions and is recognised by tools like RedisInsight.

---

### `KeyVersion` — `string?`, default `null`

A global version string injected as the second segment of every key. Bump this to instantly invalidate all cached entries without touching the backing store.

```csharp
options.KeyVersion = "v2"; // all keys become "base:v2:..."
```

Useful for deployments where the response shape changes and stale cached data would cause errors.

---

### `DefaultExpiry` — `TimeSpan?`, default `TimeSpan.FromSeconds(300)`

The TTL applied to all cache entries when `ExpirySeconds` is not set on the attribute.

```csharp
options.DefaultExpiry = TimeSpan.FromHours(1);
```

Set to `null` for no default expiry (entries persist until evicted by the provider's own policy).

---

### `DefaultNoCacheCondition` — `NoCacheCondition`, default `OnErrorOrEmpty`

Controls when CacheWeave skips writing to the cache globally. Individual attributes can override this.

| Value | Behaviour |
|---|---|
| `Never` | Always cache, regardless of status code or content |
| `OnError` | Skip caching when the response status is non-2xx |
| `OnEmpty` | Skip caching when the response body is null, empty string, or empty collection |
| `OnErrorOrEmpty` | Skip on either condition (default) |

---

### `Serializer` — `CacheWeaveSerializerType`, default `SystemTextJson`

Selects the JSON serializer used to serialize and deserialize cached values.

```csharp
// Use Newtonsoft.Json (requires Newtonsoft.Json package)
options.Serializer = CacheWeaveSerializerType.NewtonsoftJson;
```

See [Serializers](Serializers) for custom serializer registration.

---

### `EnableCompression` — `bool`, default `false`

When `true`, values are GZip-compressed before storage and decompressed on retrieval. Reduces Redis memory usage and network bandwidth at the cost of CPU.

```csharp
options.EnableCompression = true; // recommended for large JSON payloads
```

See [Compression](Compression) for details and benchmarks.

---

### `EnableMetrics` — `bool`, default `true`

When `true`, CacheWeave emits OpenTelemetry metrics (hits, misses, sets, evictions, duration) and starts `Activity` spans for each cache operation.

```csharp
// Disable in environments where OTel is not configured
options.EnableMetrics = false;
```

See [OpenTelemetry](OpenTelemetry) for wiring metrics into your OTel pipeline.

---

### `DiagnosticLogLevel` — `LogLevel`, default `LogLevel.Debug`

The log level used for CacheWeave's internal diagnostic messages (key resolution, hit/miss, write, eviction).

```csharp
// Surface cache activity in production logs without changing host log filters
options.DiagnosticLogLevel = LogLevel.Information;
```

Messages are emitted under the `CacheWeave.Core.Filters.CacheWeaveFilter` and `CacheWeave.Core.Filters.CacheWeaveEvictFilter` categories.

## Reading from appsettings.json

You can bind `CacheWeaveOptions` from configuration:

```json
{
  "CacheWeave": {
    "KeyVersion": "v1",
    "DefaultExpirySeconds": 300,
    "EnableMetrics": true,
    "DiagnosticLogLevel": "Information",
    "Redis": {
      "ConnectionString": "my-redis.cache.windows.net:6380,ssl=true,password=..."
    }
  }
}
```

```csharp
builder.Services.AddCacheWeave(options =>
{
    builder.Configuration.GetSection("CacheWeave").Bind(options);
    // Override specific values programmatically if needed
    options.Serializer = CacheWeaveSerializerType.NewtonsoftJson;
});
```
