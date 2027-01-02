# MVP Scope and Release Gates

## Included in the teacher MVP
1. Responsive Angular web application shell.
2. Teacher identity and personal workspace.
3. Curriculum catalogue with verified CBSE data only.
4. Structured lesson authoring and revision history.
5. AI-assisted draft generation and teacher review.
6. PDF/DOCX/PPTX export.
7. Search, recent lessons, and basic usage visibility.
8. Automated tests, secure configuration, and operational logging.

## Explicitly deferred
School administration and multi-tenant school accounts; student/parent access; subscriptions, billing, and payments; public content marketplace; collaboration/sharing; mobile apps; live classes and attendance.

## Release gates
- All critical user journeys pass automated tests.
- Authorization tests prove teachers cannot read or modify another teacher's resources.
- No critical/high unresolved security findings.
- Curriculum seed records have source, date/version, and verification metadata.
- AI output is marked as draft and requires teacher action.
- Export output opens successfully in target formats.
- CI is green on the release candidate.
- Backup/restore and incident runbooks are documented before production launch.
