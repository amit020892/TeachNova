# Implementation Backlog

Deliver one vertical slice at a time. Each slice includes UI/API/persistence as applicable, unit tests, documentation, and a passing CI run.

## Foundation
1. Repository structure, coding standards, CI, test conventions.
2. ASP.NET Core solution and modular project boundaries.
3. Angular workspace and application shell.
4. Local development scripts for Windows PowerShell and BAT.

## Identity and workspace
5. Teacher registration, sign-in, sign-out, and account recovery.
6. Secure cookie authentication, CSRF protection, and authorization policies.
7. Teacher profile and workspace dashboard.

## Curriculum
8. Curriculum catalogue model and verified CBSE seed data.
9. Class, subject, academic year, unit, and learning outcome browsing.
10. Curriculum source provenance and verification workflow.

## Authoring
11. Lesson workspace and structured content blocks.
12. Save, edit, version, and duplicate lesson content.
13. Written lesson content and visual/presentation content.
14. PDF, DOCX, and PPTX export.

## AI
15. Provider abstraction and configuration.
16. Durable generation jobs, status, retry, and cancellation.
17. Prompt versioning, source provenance, validation, and usage/cost tracking.
18. Teacher review, edit, accept, and regenerate workflows.

## Later, outside initial MVP
School administration, student/parent access, subscriptions, and a content marketplace are intentionally deferred.
