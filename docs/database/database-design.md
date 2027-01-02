# Database Design

## Conventions
Use singular or plural naming consistently across the model; primary keys are opaque GUIDs; UTC timestamps; optimistic concurrency tokens on frequently edited content. EF Core migrations are version-controlled and reviewed.

## Core entities

### Teacher
- Id (PK), IdentityUserId (unique FK), DisplayName, PreferredLanguage, TimeZone, CreatedAtUtc, UpdatedAtUtc.

### CurriculumBoard
- Id, Code (CBSE/ICSE/STATE), Name, IsActive.

### AcademicYear
- Id, Code, StartDate, EndDate, IsCurrent.

### ClassLevel
- Id, GradeNumber, DisplayName.

### Subject
- Id, Code, Name, LanguageCode.

### CurriculumVersion
- Id, BoardId, AcademicYearId, VersionLabel, SourceName, SourceUri, PublishedAt, RetrievedAtUtc, VerificationStatus, VerifiedBy, VerifiedAtUtc, Checksum.

### CurriculumUnit
- Id, CurriculumVersionId, ClassLevelId, SubjectId, Code, Title, SortOrder.

### CurriculumTopic
- Id, CurriculumUnitId, ParentTopicId nullable, Code, Title, Description, SortOrder.

### LearningOutcome
- Id, CurriculumTopicId, Code, Statement, SourceReference, VerificationStatus.

### Lesson
- Id, OwnerTeacherId, Title, BoardId nullable, AcademicYearId nullable, ClassLevelId nullable, SubjectId nullable, CurriculumTopicId nullable, Status, Format, CreatedAtUtc, UpdatedAtUtc, ArchivedAtUtc nullable, RowVersion.

### LessonRevision
- Id, LessonId, RevisionNumber, ContentJson, CreatedByTeacherId, CreatedAtUtc, ChangeSummary, IsApproved.

### ContentBlock
Represent blocks inside a revision's versioned JSON document initially. Promote to relational rows only if querying/reporting requirements justify it. Each block has stable ID, type, order, content, and optional provenance.

### GenerationJob
- Id, OwnerTeacherId, LessonId nullable, Status, RequestJson, PromptTemplateId, PromptVersion, Provider, Model, AttemptCount, CreatedAtUtc, StartedAtUtc nullable, CompletedAtUtc nullable, ErrorCode nullable, CorrelationId.

### GeneratedDraft
- Id, GenerationJobId, LessonId nullable, ContentJson, ValidationStatus, SourceMetadataJson, CreatedAtUtc, AcceptedAtUtc nullable, AcceptedRevisionId nullable.

### StoredFile
- Id, OwnerTeacherId, RelatedLessonId nullable, ObjectKey, FileName, MediaType, SizeBytes, Sha256, Status, CreatedAtUtc, ExpiresAtUtc nullable.

### UsageEvent
- Id, OwnerTeacherId, GenerationJobId nullable, EventType, Provider, Model, Units, EstimatedCost, CreatedAtUtc.

## Integrity and indexing
Index lesson owner/status/updated time; curriculum board/year/class/subject; topic parent/order; generation owner/status/created time; stored file owner/created time. Use FKs and unique constraints for board code, curriculum version identity, lesson revision number, and subject/class catalog codes.

## Data lifecycle
Soft archive lessons; retain revision history according to published retention policy; expire temporary export files; define deletion/export procedures for teacher accounts. Do not store AI provider secrets in the database.
