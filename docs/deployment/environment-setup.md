# Environment Setup

## Prerequisites
- .NET 10 SDK.
- Node.js 22 LTS and npm.
- SQL Server Developer/Express or an approved SQL Server container.
- Git and a supported editor.
- AI provider credentials only when running live generation locally.

## Configuration
Use ASP.NET Core user secrets for local development and environment/secret stores for CI and deployment. Never commit appsettings files containing credentials. Keep a safe example configuration with placeholders only.

## Local workflow
1. Clone the repository.
2. Restore backend dependencies.
3. Install frontend dependencies from the committed lockfile.
4. Configure a local SQL Server connection string.
5. Apply EF Core migrations.
6. Run API and Angular app using the documented scripts.
7. Run all unit and integration tests before opening a PR.

## Environment separation
Development, test, staging, and production use separate databases, storage containers, AI credentials, and cookie domains. Production secrets are not copied into developer environments.

## Operational readiness
Document health/readiness endpoints, database migration procedure, backup/restore verification, log/metric access, incident contacts, and rollback steps before production deployment.
