# Eviction

CacheWeave provides three eviction mechanisms: attribute-based eviction via `[CacheWeaveEvict]`, programmatic eviction via `ICacheWeaveService`, and global invalidation via key versioning.

## `[CacheWeaveEvict]`

Decorate a mutation action to evict cache entries after it executes successfully.

```csharp
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public sealed class CacheWeaveEvictAttribute : Attribute
```

### Evict by Exact Key

```csharp
[HttpDelete("{id}")]
[CacheWeaveEvict(Key = "products:list")]
public async Task<IActionResult> Delete(Guid id)
{
    await _mediator.Send(new DeleteProductCommand(id));
    return NoContent();
}
```

### Evict by Prefix

Removes all keys that begin with the given prefix. Requires a provider that supports `RemoveByPrefixAsync` (Redis, InMemory, SQLite).

```csharp
[HttpPost]
[CacheWeaveEvict(Prefix = "products:")]
public async Task<IActionResult> Create([FromBody] CreateProductCommand cmd)
{
    var id = await _mediator.Send(cmd);
    return CreatedAtAction(nameof(GetById), new { id }, id);
}
```

### Multiple Evictions

`[CacheWeaveEvict]` is `AllowMultiple = true` — stack as many as needed:

```csharp
[HttpPut("{id}")]
[CacheWeaveEvict(Prefix = "products:")]
[CacheWeaveEvict(Key = "dashboard:stats")]
[CacheWeaveEvict(Key = "dashboard:summary")]
public async Task<IActionResult> Update(Guid id, [FromBody] UpdateProductCommand cmd)
{
    await _mediator.Send(cmd);
    return NoContent();
}
```

### Evict on Failure

By default, eviction only runs when the action succeeds (no exception, 2xx status). Set `EvictOnFailure = true` to evict regardless:

```csharp
[HttpPost("import")]
[CacheWeaveEvict(Prefix = "products:", EvictOnFailure = true)]
public async Task<IActionResult> Import([FromBody] ImportRequest req)
{
    // Even if this throws, the cache is cleared
    await _mediator.Send(new ImportProductsCommand(req));
    return Accepted();
}
```

### Eviction Timing

Eviction runs **after** the action executes and **before** the response is sent:

1. Action executes
2. CacheWeave checks success (no exception + 2xx, or `EvictOnFailure = true`)
3. Eviction runs (all `[CacheWeaveEvict]` attributes, in declaration order)
4. Response is returned to the client

---

## Programmatic Eviction

Use `ICacheWeaveService` for eviction in service-layer code or background jobs.

```csharp
public class ProductService(ICacheWeaveService cache)
{
    public async Task DeleteAsync(Guid id)
    {
        await _db.Products.Where(p => p.Id == id).ExecuteDeleteAsync();

        // Evict exact key
        await cache.InvalidateAsync("products:list");

        // Evict by prefix
        await cache.InvalidateByPrefixAsync("products:");

        // Evict multiple prefixes in one call
        await cache.InvalidateByPrefixesAsync([
            "products:list:",
            "products:search:",
            "dashboard:stats:"
        ]);
    }
}
```

See [Programmatic API](Programmatic-API) for the full reference.

---

## Global Invalidation via Key Version

The fastest way to invalidate all cached entries across all instances and all providers is to bump `CacheWeaveOptions.KeyVersion`:

```json
// appsettings.json
{
  "CacheWeave": {
    "KeyVersion": "v2"
  }
}
```

All new cache reads and writes use the new version segment in the key. Old entries (with `v1` in the key) are never read again and expire naturally according to their TTL.

**Use cases:**
- Deployment with a breaking change to the response shape
- Data migration that invalidates all cached results
- Emergency cache flush without access to Redis CLI

---

## Provider Support for Prefix Eviction

| Provider | `RemoveByPrefixAsync` |
|---|---|
| Redis | Supported (SCAN + DEL in batches of 250) |
| InMemory | Supported (in-process prefix scan) |
| SQLite | Supported (`DELETE WHERE key LIKE 'prefix%'`) |
| DynamoDB | Not supported — throws `NotSupportedException` |
| NCache | Not supported — throws `NotSupportedException` |
| Memcached | Not supported — throws `NotSupportedException` |
| FASTER KV | Not supported — throws `NotSupportedException` |

If you use `[CacheWeaveEvict(Prefix = "...")]` with a provider that does not support prefix eviction, a `NotSupportedException` is thrown at runtime. Use exact key eviction instead, or switch to Redis, InMemory, or SQLite.

---

## Eviction vs Expiry

| Mechanism | When to Use |
|---|---|
| TTL expiry | Data that can tolerate brief staleness |
| `[CacheWeaveEvict]` | Mutation endpoints that must immediately invalidate related cache entries |
| `ICacheWeaveService.InvalidateAsync` | Service-layer or background job invalidation |
| `KeyVersion` bump | Emergency flush or deployment-time invalidation of all entries |
