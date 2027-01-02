# Development Guidelines

## Repository structure
Keep the repository organized by deployable application and bounded module. Proposed backend structure:
- `src/TeachNova.Api`
- `src/Modules/Identity`
- `src/Modules/TeacherWorkspace`
- `src/Modules/Curriculum`
- `src/Modules/Lessons`
- `src/Modules/AiGeneration`
- `src/Modules/Exports`
- `tests/...`

Frontend uses feature-oriented Angular folders with shared UI primitives and typed API clients.

## Engineering practices
- Prefer small vertical PRs over large framework scaffolds.
- Keep domain rules independent from HTTP and persistence.
- Use dependency injection and explicit module interfaces.
- Avoid generic repositories that hide useful EF Core capabilities.
- Use async I/O and cancellation tokens.
- Use structured logs with correlation IDs; never log credentials.
- Add migrations with tests and review generated SQL for destructive changes.
- Keep configuration in environment variables/secret stores.

## Testing
Unit-test domain and application behavior. Integration-test database constraints, authentication, authorization, and APIs. Component-test Angular behavior. Use deterministic fake AI providers for tests; never make paid external AI calls in normal CI.

## Definition of done
Acceptance criteria met; accessibility and responsive states reviewed; authorization enforced; tests added; migration reviewed; docs updated; CI green; no secrets committed; telemetry/error handling added where relevant.

## Windows developer experience
Provide PowerShell scripts and BAT wrappers for bootstrap, restore, test, build, and local run. Generated dependencies, build outputs, local secrets, and IDE state must be gitignored.
