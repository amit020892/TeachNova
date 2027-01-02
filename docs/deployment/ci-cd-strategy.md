# CI/CD Strategy

## Continuous integration

GitHub Actions runs on pushes to `main`, pull requests targeting `main`, and manual workflow dispatch.

The CI workflow is `.github/workflows/ci.yml`. It provisions .NET 10 and Node.js 22, restores dependencies, runs .NET unit tests, runs Angular unit tests, and performs a production frontend build when the corresponding project exists.

Once application code is present, CI deliberately fails if a .NET solution has no unit-test project or if a frontend has no reproducible npm lockfile/test/build scripts.

## Merge policy

- Work on short-lived feature branches.
- Open a pull request for every vertical slice.
- Require CI success and review before merge.
- Do not merge failing or unverified changes.
- Keep `main` buildable.

## Release and deployment

Release packaging and deployment are separate, manually triggered workflows. A normal merge must never deploy automatically. Add environment approvals and secret-scoped credentials before enabling deployment.

## Test expectations

- Unit tests for domain rules, application services, validators, and mapping.
- API/integration tests for persistence, authorization, and HTTP contracts.
- Angular component/service tests for UI logic and API interactions.
- Critical user journeys receive end-to-end coverage as the product matures.
