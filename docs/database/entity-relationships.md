# Entity Relationships

- Identity user 1 — 1 Teacher profile.
- Teacher 1 — many Lessons.
- CurriculumBoard 1 — many CurriculumVersions.
- AcademicYear 1 — many CurriculumVersions.
- CurriculumVersion 1 — many CurriculumUnits.
- ClassLevel 1 — many CurriculumUnits.
- Subject 1 — many CurriculumUnits.
- CurriculumUnit 1 — many CurriculumTopics.
- CurriculumTopic 1 — many child CurriculumTopics (self-reference).
- CurriculumTopic 1 — many LearningOutcomes.
- Lesson 1 — many LessonRevisions.
- Teacher 1 — many GenerationJobs.
- GenerationJob 1 — 0..many GeneratedDrafts (normally one accepted output per attempt).
- Teacher 1 — many StoredFiles.
- Lesson 1 — 0..many StoredFiles.
- GenerationJob 1 — 0..many UsageEvents.

Every teacher-owned entity must have an ownership path that can be checked in the application layer. Curriculum entities are shared reference data and must be immutable/versioned after publication; corrections create a new version or an auditable correction record.
