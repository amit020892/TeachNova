# Functional Requirements

## Identity and workspace
- FR-001: A teacher can register, sign in, sign out, and recover account access.
- FR-002: A teacher can edit their profile and preferences.
- FR-003: A teacher can view a dashboard of recent lessons, drafts, and quick actions.
- FR-004: A teacher can access only resources they own unless a future sharing feature explicitly grants access.

## Curriculum catalogue
- FR-010: A teacher can select board, academic year, class, and subject.
- FR-011: A teacher can browse units, topics, and learning outcomes.
- FR-012: Every curriculum record carries provenance and a verification state.
- FR-013: Unverified or missing curriculum content is labelled; the system must not fabricate official syllabus statements.

## Lesson authoring
- FR-020: A teacher can create a lesson from a blank canvas or curriculum topic.
- FR-021: A lesson supports ordered blocks such as title, objective, explanation, activity, example, assessment, homework, and references.
- FR-022: A teacher can edit, save, duplicate, archive, and restore their own lessons.
- FR-023: Changes preserve revision history for recoverability.
- FR-024: A teacher can create written and presentation-oriented lesson variants.

## AI assistance
- FR-030: A teacher can request a draft using class, subject, topic, learning goals, duration, language, and output format.
- FR-031: Generation runs as a durable background job with visible status.
- FR-032: The UI identifies generated sections and displays source/provenance information when available.
- FR-033: A teacher can edit, accept, reject, or regenerate a draft.
- FR-034: AI output never silently replaces saved or approved lesson content.
- FR-035: Provider failures, limits, and usage are recorded without exposing secrets.

## Export and files
- FR-040: A teacher can export approved lesson content to PDF, DOCX, or PPTX.
- FR-041: Export jobs are asynchronous for larger documents.
- FR-042: Download links are time-limited and authorized against the owning teacher.
- FR-043: File metadata records owner, media type, size, checksum, and lifecycle state.

## Search and navigation
- FR-050: Teachers can search and filter their lessons.
- FR-051: The workspace presents recent, draft, and archived content distinctly.
- FR-052: Empty, loading, validation, and failure states are designed explicitly.
