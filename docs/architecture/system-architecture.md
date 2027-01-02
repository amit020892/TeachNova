# TeachNova System Architecture

## Architecture baseline

TeachNova is a web-first modular monolith for Indian school teachers.

- Frontend: Angular 22.
- Backend: ASP.NET Core on .NET 10 LTS.
- Persistence: Entity Framework Core with SQL Server.
- Identity: ASP.NET Core Identity.
- AI: provider abstraction with asynchronous, durable jobs.
- Files: object storage for uploaded/exported files; SQL stores metadata and ownership.

## Initial modules

1. Identity and Access
2. Teacher Workspace
3. Curriculum Catalogue
4. Lesson and Content Authoring
5. AI Generation and Review
6. Export and File Management
7. Usage and Operational Telemetry

Modules should own their application logic and contracts. Avoid cross-module database coupling; communicate through explicit interfaces and application services. Keep the first release deployable as one application and split services only when measurable needs justify it.

## Key principles

- Teacher ownership and authorization are enforced by the backend.
- AI output is a draft; teacher edits and explicit approval control publication/export.
- Curriculum data must have board, class, subject, academic year, source, and verification status.
- Background work must be durable, retry-safe, observable, and idempotent.
- External AI providers are accessed only through an application-owned abstraction.
- Automated tests accompany each vertical feature slice.
