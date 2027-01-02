# AI Integration Architecture

## Design
Define an application-owned interface such as `IContentGenerationProvider`. Provider adapters handle authentication, request formatting, response parsing, timeout, retry classification, and provider-specific telemetry. Domain and authoring modules must not reference vendor SDKs.

## Generation request
Persist a generation request containing:
- Owner/teacher ID and authorization context.
- Board, academic year, class, subject, topic, and learning outcomes.
- Requested language, lesson duration, teaching style, and output format.
- Prompt template ID/version and model/provider metadata.
- Status, timestamps, retry count, and correlation ID.

Do not include unrelated profile data or secrets in prompts.

## Workflow
1. Validate the teacher's request and curriculum references.
2. Create a durable job and return its identifier.
3. Worker loads the versioned prompt and approved context.
4. Provider adapter calls the configured model with bounded timeout and retry policy.
5. Validate the structured response against a versioned schema.
6. Persist the generated result as a separate draft revision.
7. Notify the UI of completion/failure; teacher reviews and explicitly accepts or edits.

## Safety and quality
- Treat retrieved documents and model output as untrusted data.
- Enforce schema, length, content, and source validation.
- Never let model output invoke tools or mutate records directly.
- Display uncertainty and missing-source warnings.
- Require teacher review for correctness, age suitability, and local curriculum alignment.
- Keep prompt injection defenses at retrieval and tool boundaries.

## Operations
Track provider/model, prompt version, token/usage estimates, latency, retries, outcome, and cost where available. Redact credentials and sensitive prompt fields from logs. Support provider disablement and configurable per-user quotas.
