# Software Requirements Specification

## 1. Purpose
TeachNova is a web-first teaching preparation platform for Indian school teachers. It helps teachers plan curriculum-aligned lessons, create written and visual teaching resources, use AI as a drafting assistant, and export editable materials.

## 2. Users and scope
**MVP user:** an individual teacher managing their own workspace and teaching materials.

**Initial curriculum coverage:** CBSE classes 1–12, introduced through verified source datasets. The architecture supports ICSE/CISCE and State Boards, but no board equivalence or unverified syllabus content may be inferred.

**Deferred:** school tenancy/administration, student and parent accounts, subscriptions, public marketplace, payments, and native mobile applications.

## 3. Functional capabilities
- Account registration, authentication, recovery, profile management.
- Teacher dashboard and personal workspace.
- Curriculum browsing by board, academic year, class, subject, unit/topic, and learning outcome.
- Lesson creation with structured content blocks.
- Written and visual/presentation-oriented lesson formats.
- Save, edit, duplicate, version, and archive lessons.
- AI-assisted generation, improvement, and transformation of content.
- Human review and explicit acceptance of AI drafts.
- PDF, DOCX, and PPTX export.
- Search, filtering, and recent-item navigation.

## 4. Quality attributes
- Security: server-side authorization, secure cookies, CSRF protection, validation, rate limits, and audit events for sensitive actions.
- Privacy: collect only necessary teacher data; do not send unrelated personal data to AI providers.
- Reliability: durable background jobs, idempotent operations, retry policies, and observable failures.
- Performance: paginated lists, asynchronous exports/generation, and bounded payloads.
- Accessibility: keyboard operation, semantic controls, readable contrast, and responsive layouts.
- Maintainability: modular monolith, explicit module contracts, automated tests, and versioned API contracts.

## 5. Technology constraints
Angular 22; ASP.NET Core .NET 10 LTS; EF Core; SQL Server; ASP.NET Core Identity; object storage for files; provider-neutral AI adapter.

## 6. Acceptance principles
A feature is complete only when its UI, API, persistence, authorization, tests, documentation, and CI checks are complete. AI content must be clearly identified as generated and must never overwrite teacher-approved content without explicit action.
