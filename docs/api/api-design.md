# API Design

## Conventions
Base path: `/api/v1`. JSON request/response contracts use camelCase. Use problem-details responses with stable error codes. Pagination uses `page` and `pageSize`; enforce a maximum page size. All timestamps are ISO 8601 UTC.

## Initial resource groups
- `/auth/register`, `/auth/login`, `/auth/logout`, `/auth/me`, `/auth/forgot-password`, `/auth/reset-password`
- `/teachers/me`
- `/curriculum/boards`, `/curriculum/years`, `/curriculum/classes`, `/curriculum/subjects`, `/curriculum/topics`
- `/lessons`, `/lessons/{lessonId}`, `/lessons/{lessonId}/revisions`
- `/generation-jobs`, `/generation-jobs/{jobId}`, `/generation-jobs/{jobId}/cancel`
- `/lessons/{lessonId}/exports`, `/files/{fileId}`

## Security requirements
Cookie-authenticated state-changing requests require CSRF validation. Server derives teacher identity from the authenticated principal. Do not accept owner identity as an authorization input. Rate-limit authentication and generation endpoints.

## Contract practices
Use DTOs rather than EF entities. Validate all inputs. Return 201 for created resources, 202 for accepted background jobs, 204 for successful no-content operations, and appropriate 400/401/403/404/409/422/429/500 problem responses. Do not reveal whether another teacher owns a requested resource.

## API documentation
Publish OpenAPI/Swagger in development and protected non-production environments. Production exposure requires an explicit security decision. Version breaking contracts and maintain integration tests for authorization and error behavior.
