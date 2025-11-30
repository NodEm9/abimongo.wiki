# 📍 Abimongo Roadmap

Welcome to the official Abimongo Roadmap — a transparent look at what’s planned, what’s in progress, and what’s coming next for the ecosystem.

Abimongo’s mission is simple:

> **Deliver the most flexible, framework-agnostic, multi-tenant MongoDB ORM/ODM for modern applications.**

This roadmap evolves with community feedback, real-world use cases, and contributions.  
If you want to participate or influence direction, open a discussion or issue on GitHub.

---

## **Recently Released**

### ✔️ v1.0 — Abimongo Core
- Schema & model engine  
- Multi-tenancy pipeline  
- Hook system (pre/post operations)  
- Redis caching integration  
- GraphQL utilities & schema builder  
- CLI project scaffolding (REST, MERN, GraphQL, Next.js templates)  
- TypeDoc API documentation  
- Docusaurus documentation site  
- GitHub Actions CI/CD with Changesets  
- Package publishing workflow  

---

## **In Progress**

### v1.5 — Enhancements & Quality of Life
- Improved error messages & exception formatting  
- Additional built-in hooks (transactional guards, field transforms)  
- Extended garbage collector options  
- Better developer logging & diagnostics  
- Type normalization & stricter model safety  
- CLI UX upgrades (flags, prompts, auto-detection)  

---

## **v2 — Universal Adapter Architecture (Major Update)**  
This is the main focus of the next major release.

### Official Abimongo Adapters
| Package | Framework / Runtime |
|--------|---------------------|
| `@abimongo/adapter-express` | Express REST APIs |
| `@abimongo/adapter-fastify` | Fastify microservices |
| `@abimongo/adapter-nestjs` | NestJS (HTTP + GraphQL) |
| `@abimongo/adapter-graphql` | Apollo, Yoga, Mercurius |
| `@abimongo/adapter-koa` | Koa |
| `@abimongo/adapter-hapi` | hapi enterprise servers |

### New Shared Foundation
- `@abimongo/adapter-types`  
  - Defines the universal tenancy context contract  
  - Standardizes request → tenant mapping  
  - Ensures adapters behave consistently  
  - Enables community-built adapters  

### Additional v2 Features
- Better multi-tenant testing utilities  
- Context-aware caching API  
- Model lifecycle debugging tools  
- High-performance connection manager  
- GraphQL resolver auto-generation templates  
- Internal performance profiling tools  

---

## **Future (Long-Term Vision)**

### v3 — Distributed & Cloud-Native Features
- Multi-database tenant routing (sharding across clusters)  
- Edge runtime support (Cloudflare, Vercel Edge, Deno)  
- Durable queue integration (Kafka, NATS, SQS)  
- Temporal workflows for background jobs  
- Integrated role-based policy engine  

### Ecosystem Plans
- Abimongo Playground (browser-based REPL for models & queries)  
- Abimongo Studio (visual schema & tenant explorer)  
- Managed cloud service (long-term research)  

---

## **How to Influence the Roadmap**

You can shape Abimongo by:

- Opening feature discussions  
- Proposing adapters  
- Submitting RFCs  
- Contributing code  
- Sharing real-world use cases  
- Voting on issues  

Join us in building the future of MongoDB development.

---

<div align="center">

**Abimongo — Adapt. Scale. Evolve.**  
https://github.com/NodEm9/abimongo

</div>
