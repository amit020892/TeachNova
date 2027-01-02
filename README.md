# TeachNova

AI-powered online teaching and lesson creation platform for Indian school teachers.

## Product direction

TeachNova helps teachers create, edit, organize, and export curriculum-aligned teaching materials. The first release is a teacher-focused MVP for Indian schools, with verified CBSE curriculum data seeded first. AI-generated content remains editable and requires teacher review.

## Technology baseline

- Angular 22 web application
- ASP.NET Core on .NET 10 LTS
- Entity Framework Core and SQL Server
- Modular monolith architecture
- ASP.NET Core Identity; secure HttpOnly/Secure cookies and CSRF protection for the first-party Angular client
- Provider-independent AI integration with durable background jobs, prompt versioning, provenance, validation, and usage tracking

## Delivery rules

- Deliver one vertical feature slice at a time: UI, API, persistence, tests, and documentation.
- Every feature must include appropriate automated unit tests.
- Pull requests must pass CI before merge; keep `main` buildable.
- Build/test CI is automatic. Release and deployment remain manual.
- Never silently overwrite teacher-saved content with AI output.

## Documentation

See [the documentation index](docs/README.md) for requirements, architecture, database, API, security, AI integration, backlog, development, and CI/CD guidance. Website messaging drafts are in [website/content](website/content/).
