# Cache Keys

CacheWeave assembles cache keys from multiple segments in a deterministic order. Understanding this lets you predict exactly what key will be used for any request.

## Key Assembly Order

```
{baseKey}{sep}{version?}{sep}{contextSegment?}{sep}{queryParams?}{sep}{bodyHash?}
```

| Segment | Source | Example |
|---|---|---|
| Base key | `[CacheWeave("my-key")]` or derived from controller/action | `products:list` |
| Version | `CacheWeaveOptions.KeyVersion` | `v2` |
| Context | `IKeyContextProvider.GetContextSegmentAsync()` | `tenant=acme` |
| Query params | Sorted, filtered query string | `page=1:pageSize=20` |
| Body hash | SHA-256 of request body (or selected fields) | `a3f9c2d1...` |

### Example — Full Key

```
products:list:v2:tenant=acme:page=1:pageSize=20
```

## Base Key

### Explicit Key

```csharp
[CacheWeave("products:list")]
```

The string `"products:list"` is used verbatim as the first segment.

### Derived Key

```csharp
[CacheWeave]  // no key argument
```

CacheWeave uses the `ControllerActionDescriptor` to derive:

```
{ControllerName}.{ActionName}
```

Examples:

| Controller | Action | Derived Key |
|---|---|---|
| `ProductsController` | `GetAll` | `Products.GetAll` |
| `MaterialCategoriesController` | `GetById` | `MaterialCategories.GetById` |
| `ClientMaterialsController` | `GetStatistics` | `ClientMaterials.GetStatistics` |

## Version Segment

Set `CacheWeaveOptions.KeyVersion` to inject a version after the base key:

```csharp
options.KeyVersion = "v2";
// "products:list" → "products:list:v2"
```

**Invalidation strategy:** bump the version in config/environment variables to instantly invalidate all cached entries across all instances without touching Redis.

## Context Segment (Tenant / User Isolation)

Implement `IKeyContextProvider` to inject a per-request segment:

```csharp
public class TenantKeyContextProvider : IKeyContextProvider
{
    private readonly IHttpContextAccessor _accessor;

    public TenantKeyContextProvider(IHttpContextAccessor accessor)
        => _accessor = accessor;

    public Task<string?> GetContextSegmentAsync(HttpContext context)
    {
        var tenantId = context.User.FindFirst("tenant_id")?.Value;
        return Task.FromResult(tenantId is not null ? $"tenant={tenantId}" : null);
    }
}
```

Register it:

```csharp
services.AddHttpContextAccessor();
services.AddSingleton<IKeyContextProvider, TenantKeyContextProvider>();
```

Result:

```
products:list:v1:tenant=acme:page=1
```

## Query Params

When `IncludeQueryParams = true` (default), all query parameters are sorted alphabetically and appended:

```
GET /api/products?pageSize=20&page=1&category=steel
→ key: products:list:category=steel:page=1:pageSize=20
```

### Excluding Noisy Params

Strip tracking IDs, debug flags, or correlation headers that don't affect the response:

```csharp
[CacheWeave("products:list",
    IncludeQueryParams = true,
    ExcludeParams = ["trackingId", "correlationId", "debug"])]
```

### Disabling Query Params

```csharp
[CacheWeave("products:stats", IncludeQueryParams = false)]
```

## Body Hash (POST Endpoints)

For POST endpoints where the request body determines the response, append a SHA-256 hash:

```csharp
[HttpPost("search")]
[CacheWeave("products:search", HashBody = true)]
public async Task<IActionResult> Search([FromBody] SearchRequest request) { ... }
```

Key: `products:search:a3f9c2d1e4b7...`

### Selective Field Hashing

If the body contains noise fields (request IDs, timestamps) that don't affect the result, hash only the stable fields:

```csharp
[CacheWeave("products:search",
    HashBody = true,
    HashBodyFields = ["term", "categoryId", "filters"])]
```

Only the listed fields are extracted and hashed — the rest are ignored.

## Key Separator

Change the separator globally:

```csharp
options.KeySeparator = ".";
// "products.list.v1.page=1"
```

The default `":"` is recommended for Redis as it enables namespace-based key browsing in RedisInsight and similar tools.
