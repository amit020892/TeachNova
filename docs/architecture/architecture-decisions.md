# Architecture Decision Records

## ADR-001: Modular monolith
**Decision:** Start with one deployable ASP.NET Core application organized into modules.  
**Reason:** Fast delivery and simpler operations while preserving clear boundaries. Split services only when scale, team ownership, or deployment independence justify the cost.

## ADR-002: Angular web client
**Decision:** Angular 22 for the teacher web application.  
**Reason:** Strong structure, typed components, routing, forms, and maintainable enterprise workflows.

## ADR-003: .NET 10 LTS backend
**Decision:** ASP.NET Core on .NET 10 LTS with EF Core.  
**Reason:** Supported platform, mature identity/security ecosystem, and shared C# domain/application code.

## ADR-004: SQL Server persistence
**Decision:** SQL Server is the target relational database.  
**Reason:** Relational integrity and mature operational tooling. Local development may use a documented developer instance, but production compatibility must be tested against SQL Server.

## ADR-005: Cookie authentication for first-party web
**Decision:** Secure, HttpOnly, SameSite cookies with anti-CSRF protection.  
**Reason:** Avoid exposing long-lived bearer tokens to browser JavaScript. Any future external/mobile client requires a separately reviewed token strategy.

## ADR-006: AI provider abstraction
**Decision:** Application code depends on a provider-neutral AI interface.  
**Reason:** Provider changes, model upgrades, and failover must not leak through business modules.

## ADR-007: Human approval of AI content
**Decision:** AI output is an editable draft and never overwrites saved content automatically.  
**Reason:** Teachers remain accountable for curriculum accuracy and classroom suitability.

## ADR-008: Durable asynchronous jobs
**Decision:** Long-running generation and export work executes through durable background jobs.  
**Reason:** Requests must survive restarts, support retries, and expose status to users.

## ADR-009: Manual release and deployment
**Decision:** CI and merge validation are automated; release and deployment are manual with approvals.  
**Reason:** Prevent accidental publication while the product and operational controls mature.
