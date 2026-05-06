<p align="center">
  <img src="logo.png" alt="CacheWeave" width="180" />
</p>

# CacheWeave Wiki

Welcome to the CacheWeave documentation. Use the sidebar to navigate between topics.

## Pages

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Installation, registration, first cache attribute |
| [Configuration](Configuration) | All `CacheWeaveOptions` properties explained |
| [Cache Keys](Cache-Keys) | How keys are assembled, versioning, context scoping |
| [Attributes](Attributes) | `[CacheWeave]` and `[CacheWeaveEvict]` reference |
| [Providers](Providers) | All 7 backing store providers with setup samples |
| [Serializers](Serializers) | STJ vs Newtonsoft, custom serializer |
| [Compression](Compression) | GZip compression setup and trade-offs |
| [Stampede Protection](Stampede-Protection) | In-process and distributed lock strategies |
| [Conditional Caching](Conditional-Caching) | `NoCacheWhen`, sliding expiry, body hashing |
| [Eviction](Eviction) | `[CacheWeaveEvict]`, prefix eviction, programmatic invalidation |
| [Programmatic API](Programmatic-API) | `ICacheWeaveService` — `GetOrSetAsync`, `SetAsync`, `InvalidateAsync` |
| [OpenTelemetry](OpenTelemetry) | Metrics, traces, Grafana dashboard setup |
| [Razor Pages](Razor-Pages) | `IAsyncPageFilter` usage |
| [Minimal APIs](Minimal-APIs) | `IEndpointFilter` and `WithCacheWeave()` |
| [Testing](Testing) | How to test cached endpoints and mock providers |
| [Advanced Recipes](Advanced-Recipes) | Tenant isolation, distributed stampede lock, custom compressor |
