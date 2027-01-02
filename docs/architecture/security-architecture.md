# Security Architecture

## Authentication
Use ASP.NET Core Identity. For the first-party Angular web client, issue Secure, HttpOnly cookies with an appropriate SameSite policy and anti-CSRF tokens for state-changing requests. Enforce HTTPS and secure cookie settings in every deployed environment.

## Authorization
- Deny by default.
- Authorize every API operation on the server.
- Scope every teacher-owned query and mutation by authenticated owner ID.
- Never trust owner IDs supplied by the browser.
- Test horizontal privilege escalation and IDOR scenarios.
- Keep future school/tenant roles out of the MVP until that scope is approved.

## Application controls
Input validation at API boundaries; output encoding; parameterized database access; rate limits; request size limits; secure headers; dependency scanning; secret management; structured audit events; safe error responses.

## CSRF and browser security
Use anti-forgery tokens for cookie-authenticated state changes. Restrict CORS to known origins. Avoid wildcard credentialed CORS. Apply a Content Security Policy appropriate to the deployed Angular application.

## File security
Validate extension, MIME type, and file signature; enforce size limits; generate opaque object keys; scan uploads where supported; store files outside the web root; authorize every download; use short-lived signed URLs.

## AI security
Minimize submitted personal data, isolate provider credentials, treat model/retrieved content as untrusted, validate output, and prevent AI from directly executing privileged actions.

## Operations
Centralize secrets in deployment secret stores, rotate credentials, log security-relevant events without tokens/passwords, monitor anomalous access, and maintain incident/backup procedures.
