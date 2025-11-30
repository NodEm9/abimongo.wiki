# Understanding the Multi-Tenancy Engine

Abimongo’s multi-tenancy system is one of its defining features.  
This page explains how it works at a deeper level and how Abimongo ensures **isolation, performance, and safety** for tenant-aware applications.

---

## What Is Multi-Tenancy?

In multi-tenant systems:

- Many customers (“tenants”) share the same infrastructure  
- But **their data must remain isolated**  
- And the application must dynamically route requests to the correct tenant  

Abimongo provides this out of the box.

---

## Multi-Tenancy Architecture Overview

Abimongo’s engine relies on three core concepts:

### **Tenant Resolver**
A function that determines *which tenant is currently active* for a request.

By default, Abimongo resolves from:

- `x-tenant-id` header  
- URL params (future)  
- Session/context (adapters in v2)

Example:
```ts
const tenantId = req.headers['x-tenant-id'];
```

### **Tenant Context**

A runtime object that stores the active tenant:

```ts
{
  tenantId: "tenant-a"
}
```

This context is injected into:

- Models

- Cache layers

- Query resolvers

- Hooks

- GraphQL schema builders

- CLI operations

### **Tenant-Aware Database Routing**

Every model operation is transparently routed through a tenant layer:

```rust
Model -> TenantContext -> ConnectionManager -> MongoDB
```

The engine guarantees:

- Data only affects the active tenant

- Models are automatically namespaced

- Hooks and cache operations are tenant-scoped

### **Lifecycle of a Multi-Tenant Request**

```sql
Incoming Request
   ↓
TenantResolver reads request → extract tenantId
   ↓
TenantContext created
   ↓
Abimongo Client attaches context to models
   ↓
All model operations become tenant-specific
   ↓
Response returned
```

Example in Express:

```ts
Copy code
app.post('/users', async (req, res) => {
  const tenant = req.context.tenantId;
  const user = await User.create({ name: "John", tenantId: tenant });
  res.send(user);
});
```

### **Why This Matters**

- Traditional ORMs require:

- Manual filtering

- Repeated { tenantId } conditions

- Risk of cross-tenant leaks

- Complex query middleware

Abimongo solves all of this automatically.

Benefits:

- Zero boilerplate

- Guaranteed isolation

- Safe query enforcement

- Works in REST + GraphQL

- Extremely scalable for SaaS applications

### **Multi-Tenancy in v2 (Adapters)** 
With the universal adapter system:

- Tenant resolution becomes framework-aware

- Context is unified across:

   - Express

   - Fastify

   - NestJS

   - Koa

   - GraphQL servers

- Tenant extraction logic becomes pluggable

Example (future syntax):

```ts

const adapter = createExpressAdapter();
const client = new AbimongoClient({ adapter });
```

### **Safety Guarantees**
Abimongo enforces:

- Tenant isolation at the model level

- Automatic enforcement of tenantId in queries

- Tenant-scoped caching

- Tenant-aware garbage collector

- Sanitized resolver middleware for GraphQL

### **What’s Next**
Future improvements:

- Multi-database tenant routing

- Tenant pools (resource-limited sandboxes)

- Tenant snapshot tools for backups & debugging

- Tenant-level activity analytics

<div align="center">
Next:
- Roadmap
- Architecture
- Back to Wiki Home

</div>