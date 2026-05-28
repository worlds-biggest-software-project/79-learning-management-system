# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Learning Management System · Created: 2026-05-12

## Philosophy

This model treats every meaningful action in the LMS as an immutable event stored in an append-only event store. The event store is the single source of truth. All queryable state — course catalogues, learner progress, compliance dashboards — is derived by replaying events into materialised read models (projections). This is the Command Query Responsibility Segregation (CQRS) pattern: writes go to the event store, reads come from purpose-built projections.

This architecture is used by financial systems (bank ledgers), healthcare records (EHR audit trails), and compliance-heavy platforms where the ability to answer "what was true at time T?" and "who changed what and when?" is a regulatory requirement. In the LMS context, the EU AI Act (Annex III high-risk) demands transparency and human oversight for AI systems that influence learning progression — an event-sourced model provides this by construction.

The xAPI standard is already event-shaped (actor-verb-object statements), making event sourcing a natural fit for LMS data. The event store can serve double duty as an LRS-compatible statement store, and Caliper sensor events map directly to domain events. AI features like adaptive path sequencing and skills inference can replay the event stream to build personalised models without modifying the source data.

**Best for:** Organisations where regulatory compliance (EU AI Act, GDPR right to explanation, FERPA), full audit trails, and temporal querying ("show me this learner's state as of March 15") are primary requirements.

**Trade-offs:**
- (+) Complete, immutable audit trail — every state change is recorded with who, what, when
- (+) Temporal queries are trivial — replay events up to any point in time
- (+) Natural fit for xAPI and Caliper event streams
- (+) AI/ML pipelines can consume the event stream for real-time personalisation
- (+) GDPR "right to explanation" satisfied by event history
- (-) Higher storage requirements — events are never deleted (only soft-tombstoned)
- (-) Eventual consistency between event store and read models
- (-) More complex development — developers must think in events, not CRUD
- (-) Read model rebuilds can be slow if event volume is very high
- (-) Schema evolution requires versioned event deserializers

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| xAPI (Experience API) | xAPI statements are first-class domain events — the event store IS the LRS |
| IMS Caliper 1.2 | Caliper sensor events are ingested as domain events with metric profile tagging |
| SCORM 1.2 / 2004 | SCORM runtime interactions are captured as events; CMI state is a projection |
| cmi5 | cmi5 session lifecycle (launched, initialized, completed, passed, failed, terminated) maps directly to event types |
| EU AI Act (Annex III) | Event history provides the transparency and explainability audit trail required for high-risk AI in education |
| GDPR Art. 15-17 | Event stream supports right of access (replay user events), right to explanation (show decision trail), and controlled erasure (tombstone events) |
| FERPA | Complete activity log satisfies educational record retention requirements |
| Open Badges 3.0 | Badge issuance, revocation, and verification are events with the VC document as event payload |
| IEEE LOM | Metadata changes tracked as events — full version history of content metadata |

---

## Event Store (Source of Truth)

```sql
-- The immutable event log — ALL state changes flow through here
CREATE TABLE domain_events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,                      -- aggregate root ID (course_id, user_id, enrollment_id, etc.)
    stream_type     VARCHAR(50) NOT NULL,               -- 'Course', 'Enrollment', 'QuizAttempt', 'LearnerProfile', etc.
    event_type      VARCHAR(100) NOT NULL,              -- 'CourseCreated', 'LearnerEnrolled', 'QuizSubmitted', etc.
    event_version   INTEGER NOT NULL,                   -- version within the stream (optimistic concurrency)
    org_id          UUID NOT NULL,                      -- tenant partition key
    actor_id        UUID,                               -- who caused this event (user, system, AI agent)
    actor_type      VARCHAR(20) DEFAULT 'user',         -- 'user', 'system', 'ai_agent', 'hris_sync'
    payload         JSONB NOT NULL,                     -- event-specific data
    metadata        JSONB DEFAULT '{}',                 -- correlation_id, causation_id, ip_address, user_agent
    occurred_at     TIMESTAMPTZ NOT NULL,               -- when the real-world event happened
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now(), -- when we recorded it
    schema_version  INTEGER DEFAULT 1,                  -- for event schema evolution
    is_tombstoned   BOOLEAN DEFAULT false,              -- GDPR erasure marker (event becomes opaque)
    UNIQUE(stream_id, event_version)                    -- optimistic concurrency control
);

-- Partition by org for multi-tenant performance
CREATE INDEX idx_events_stream ON domain_events(stream_id, event_version);
CREATE INDEX idx_events_type ON domain_events(event_type);
CREATE INDEX idx_events_org ON domain_events(org_id, stored_at);
CREATE INDEX idx_events_occurred ON domain_events(occurred_at);
CREATE INDEX idx_events_actor ON domain_events(actor_id);
CREATE INDEX idx_events_stream_type ON domain_events(stream_type, org_id);

-- Event type registry for documentation and schema validation
CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    stream_type     VARCHAR(50) NOT NULL,
    description     TEXT,
    payload_schema  JSONB,                              -- JSON Schema for validation
    current_version INTEGER DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Event Type Catalogue

```sql
-- Seed the event type registry with core LMS events
INSERT INTO event_type_registry (event_type, stream_type, description) VALUES
-- Course lifecycle
('CourseCreated',            'Course',       'A new course was created'),
('CourseUpdated',            'Course',       'Course metadata was modified'),
('CoursePublished',          'Course',       'Course was made available to learners'),
('CourseArchived',           'Course',       'Course was archived'),
('SectionAdded',             'Course',       'A section/module was added to the course'),
('SectionReordered',         'Course',       'Section order was changed'),
('ContentItemAdded',         'Course',       'A content item was added to a section'),
('ContentItemUpdated',       'Course',       'Content item was modified'),
('ContentItemRemoved',       'Course',       'Content item was removed from a section'),
-- Enrollment
('LearnerEnrolled',          'Enrollment',   'A learner was enrolled in a course'),
('EnrollmentWithdrawn',      'Enrollment',   'Enrollment was withdrawn'),
('EnrollmentCompleted',      'Enrollment',   'Learner completed all required content'),
('EnrollmentExpired',        'Enrollment',   'Enrollment expired past due date'),
('DueDateSet',               'Enrollment',   'Compliance due date was set or changed'),
-- Learning activity
('ContentAccessed',          'LearnerActivity', 'Learner opened a content item'),
('ContentCompleted',         'LearnerActivity', 'Learner completed a content item'),
('VideoPlayed',              'LearnerActivity', 'Learner played a video'),
('VideoPaused',              'LearnerActivity', 'Learner paused a video'),
('TimeRecorded',             'LearnerActivity', 'Time-on-content was recorded'),
-- Assessment
('QuizStarted',              'QuizAttempt',  'Learner started a quiz attempt'),
('QuestionAnswered',         'QuizAttempt',  'Learner submitted an answer to a question'),
('QuizSubmitted',            'QuizAttempt',  'Learner submitted the quiz for grading'),
('QuizGraded',               'QuizAttempt',  'Quiz was auto-graded or instructor-graded'),
('QuizRetried',              'QuizAttempt',  'Learner started a new attempt'),
-- SCORM
('ScormPackageUploaded',     'ScormRuntime', 'SCORM package was uploaded and parsed'),
('ScormSessionLaunched',     'ScormRuntime', 'Learner launched a SCORM SCO'),
('ScormCmiUpdated',          'ScormRuntime', 'SCORM CMI data element was set by the SCO'),
('ScormSessionCommitted',    'ScormRuntime', 'SCORM LMSCommit was called'),
('ScormSessionFinished',     'ScormRuntime', 'SCORM LMSFinish was called'),
-- xAPI (external statements ingested as events)
('XapiStatementReceived',    'LRS',          'An xAPI statement was received from an external source'),
-- Certification
('CertificationEarned',      'Certification', 'Learner earned a certification'),
('CertificationExpired',     'Certification', 'Certification expired'),
('CertificationRenewed',     'Certification', 'Certification was renewed'),
('CertificationRevoked',     'Certification', 'Certification was revoked'),
-- Badges
('BadgeIssued',              'Badge',        'An Open Badge was issued to a learner'),
('BadgeRevoked',             'Badge',        'An Open Badge was revoked'),
-- Skills
('SkillAssessed',            'LearnerProfile', 'Learner skill proficiency was assessed or updated'),
('SkillInferred',            'LearnerProfile', 'AI inferred a skill proficiency from learning data'),
('LearningPathRecommended',  'LearnerProfile', 'AI recommended a personalised learning path'),
('LearningPathAccepted',     'LearnerProfile', 'Learner accepted a recommended path'),
-- AI decisions (EU AI Act transparency)
('AiDecisionMade',           'AiAudit',      'An AI system made a decision affecting learning progression'),
('AiModelUsed',              'AiAudit',      'Records which AI model version was used for a decision'),
('HumanOverrideApplied',     'AiAudit',      'A human overrode an AI decision');
```

### Event Payload Examples

```json
// CourseCreated
{
    "course_id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "GDPR Compliance Training 2026",
    "description": "...",
    "department_id": "...",
    "language": "en",
    "difficulty_level": "intermediate",
    "created_by": "user-uuid"
}

// LearnerEnrolled
{
    "enrollment_id": "...",
    "user_id": "...",
    "course_id": "...",
    "enrollment_type": "rule",
    "triggered_by_rule_id": "...",
    "due_date": "2026-06-30"
}

// QuizSubmitted
{
    "attempt_id": "...",
    "quiz_id": "...",
    "user_id": "...",
    "attempt_number": 2,
    "responses": [
        {"item_id": "...", "response": {"selected": "b"}, "is_correct": true, "points": 1.0},
        {"item_id": "...", "response": {"selected": "a"}, "is_correct": false, "points": 0.0}
    ],
    "score": 85.0,
    "time_spent_seconds": 342
}

// AiDecisionMade (EU AI Act transparency)
{
    "decision_id": "...",
    "user_id": "...",
    "decision_type": "learning_path_adaptation",
    "model_id": "adaptive-v2.3",
    "model_version": "2026-05-01",
    "input_features": {
        "recent_scores": [72, 85, 68],
        "time_on_content_avg_seconds": 180,
        "skill_proficiency": {"data-privacy": 0.6}
    },
    "output": {
        "action": "insert_remediation",
        "content_item_id": "...",
        "confidence": 0.87
    },
    "explanation": "Score trend declining on data privacy module; inserting remediation content"
}
```

---

## Read Models (Projections)

These tables are rebuilt from the event stream. They can be dropped and rebuilt at any time.

### Course Catalogue Projection

```sql
-- Materialised from CourseCreated, CourseUpdated, CoursePublished, CourseArchived events
CREATE TABLE rm_courses (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    department_id   UUID,
    code            VARCHAR(50),
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    language        VARCHAR(10),
    difficulty_level VARCHAR(20),
    estimated_duration_minutes INTEGER,
    is_published    BOOLEAN DEFAULT false,
    published_at    TIMESTAMPTZ,
    section_count   INTEGER DEFAULT 0,
    content_item_count INTEGER DEFAULT 0,
    created_by      UUID,
    created_at      TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ,
    last_event_version INTEGER NOT NULL                 -- for idempotent projection updates
);
CREATE INDEX idx_rm_courses_org ON rm_courses(org_id, is_published);

-- Materialised course structure
CREATE TABLE rm_course_structure (
    id              UUID PRIMARY KEY,
    course_id       UUID NOT NULL REFERENCES rm_courses(id),
    parent_id       UUID,                               -- section_id for content items, null for sections
    item_type       VARCHAR(20) NOT NULL,               -- 'section', 'content_item'
    content_type    VARCHAR(50),                        -- for content items: 'video', 'quiz', 'scorm', etc.
    title           VARCHAR(500) NOT NULL,
    sort_order      INTEGER NOT NULL,
    is_required     BOOLEAN DEFAULT true,
    is_visible      BOOLEAN DEFAULT true,
    config          JSONB DEFAULT '{}'
);
CREATE INDEX idx_rm_structure_course ON rm_course_structure(course_id);
```

### Learner Progress Projection

```sql
-- Materialised from LearnerEnrolled, ContentAccessed, ContentCompleted, EnrollmentCompleted events
CREATE TABLE rm_enrollments (
    id              UUID PRIMARY KEY,
    user_id         UUID NOT NULL,
    course_id       UUID NOT NULL,
    org_id          UUID NOT NULL,
    enrollment_type VARCHAR(20),
    status          VARCHAR(20) DEFAULT 'active',
    enrolled_at     TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    withdrawn_at    TIMESTAMPTZ,
    due_date        DATE,
    progress_percent DECIMAL(5,2) DEFAULT 0,
    items_completed INTEGER DEFAULT 0,
    items_total     INTEGER DEFAULT 0,
    last_accessed_at TIMESTAMPTZ,
    last_event_version INTEGER NOT NULL,
    UNIQUE(user_id, course_id)
);
CREATE INDEX idx_rm_enrollments_user ON rm_enrollments(user_id);
CREATE INDEX idx_rm_enrollments_course ON rm_enrollments(course_id);
CREATE INDEX idx_rm_enrollments_status ON rm_enrollments(org_id, status);

-- Per-item progress
CREATE TABLE rm_content_progress (
    user_id         UUID NOT NULL,
    content_item_id UUID NOT NULL,
    course_id       UUID NOT NULL,
    status          VARCHAR(20) DEFAULT 'not_started',
    score           DECIMAL(5,2),
    time_spent_seconds INTEGER DEFAULT 0,
    attempts        INTEGER DEFAULT 0,
    first_accessed_at TIMESTAMPTZ,
    last_accessed_at  TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    PRIMARY KEY (user_id, content_item_id)
);
CREATE INDEX idx_rm_progress_course ON rm_content_progress(course_id);
```

### Assessment Projection

```sql
-- Materialised from QuizStarted, QuestionAnswered, QuizSubmitted, QuizGraded events
CREATE TABLE rm_quiz_results (
    attempt_id      UUID PRIMARY KEY,
    quiz_id         UUID NOT NULL,
    user_id         UUID NOT NULL,
    course_id       UUID NOT NULL,
    attempt_number  INTEGER NOT NULL,
    status          VARCHAR(20),
    score           DECIMAL(5,2),
    is_passing      BOOLEAN,
    questions_total INTEGER DEFAULT 0,
    questions_correct INTEGER DEFAULT 0,
    time_spent_seconds INTEGER,
    started_at      TIMESTAMPTZ,
    submitted_at    TIMESTAMPTZ,
    graded_at       TIMESTAMPTZ
);
CREATE INDEX idx_rm_quiz_user ON rm_quiz_results(user_id, quiz_id);
```

### Compliance & Certification Projection

```sql
-- Materialised from CertificationEarned, CertificationExpired, CertificationRenewed events
CREATE TABLE rm_certifications (
    id              UUID PRIMARY KEY,
    user_id         UUID NOT NULL,
    certification_name VARCHAR(255) NOT NULL,
    org_id          UUID NOT NULL,
    status          VARCHAR(20),
    certified_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    renewal_due_at  TIMESTAMPTZ,
    compliance_category VARCHAR(100),
    days_until_expiry INTEGER GENERATED ALWAYS AS
        (EXTRACT(DAY FROM expires_at - now())::INTEGER) STORED
);
CREATE INDEX idx_rm_certs_user ON rm_certifications(user_id);
CREATE INDEX idx_rm_certs_expiry ON rm_certifications(org_id, expires_at);
CREATE INDEX idx_rm_certs_status ON rm_certifications(org_id, status);
```

### Skills Profile Projection

```sql
-- Materialised from SkillAssessed, SkillInferred, LearningPathRecommended events
CREATE TABLE rm_user_skills (
    user_id         UUID NOT NULL,
    skill_id        UUID NOT NULL,
    skill_name      VARCHAR(255),
    category_name   VARCHAR(255),
    proficiency_level VARCHAR(20),
    source          VARCHAR(20),
    confidence      DECIMAL(3,2),
    assessed_at     TIMESTAMPTZ,
    PRIMARY KEY (user_id, skill_id)
);
CREATE INDEX idx_rm_skills_user ON rm_user_skills(user_id);

-- Recommended learning paths
CREATE TABLE rm_learning_paths (
    id              UUID PRIMARY KEY,
    user_id         UUID NOT NULL,
    recommended_at  TIMESTAMPTZ,
    status          VARCHAR(20) DEFAULT 'pending',      -- 'pending', 'accepted', 'rejected', 'completed'
    target_skill_id UUID,
    target_level    VARCHAR(20),
    path_items      JSONB NOT NULL,                     -- ordered list of course/content recommendations
    ai_model_id     VARCHAR(100),
    ai_confidence   DECIMAL(3,2)
);
CREATE INDEX idx_rm_paths_user ON rm_learning_paths(user_id, status);
```

### SCORM State Projection

```sql
-- Materialised from ScormSessionLaunched, ScormCmiUpdated, ScormSessionFinished events
CREATE TABLE rm_scorm_state (
    user_id         UUID NOT NULL,
    scorm_package_id UUID NOT NULL,
    attempt_number  INTEGER NOT NULL,
    -- Current CMI state (rebuilt from events)
    lesson_status   VARCHAR(20),
    completion_status VARCHAR(20),
    success_status  VARCHAR(20),
    score_raw       DECIMAL(5,2),
    score_scaled    DECIMAL(5,4),
    total_time      VARCHAR(50),
    lesson_location VARCHAR(1000),
    suspend_data    TEXT,
    exit_type       VARCHAR(20),
    last_updated_at TIMESTAMPTZ,
    PRIMARY KEY (user_id, scorm_package_id, attempt_number)
);
```

### xAPI / LRS Read Model

```sql
-- xAPI statements are domain events — this read model enables standard LRS query API
CREATE TABLE rm_xapi_statements (
    statement_id    UUID PRIMARY KEY,
    actor_ifi       VARCHAR(500) NOT NULL,
    actor_name      VARCHAR(255),
    verb_id         VARCHAR(500) NOT NULL,
    verb_display    VARCHAR(255),
    object_type     VARCHAR(50),
    object_id       VARCHAR(500) NOT NULL,
    object_name     VARCHAR(500),
    result_score_scaled DECIMAL(5,4),
    result_success  BOOLEAN,
    result_completion BOOLEAN,
    context_registration UUID,
    timestamp       TIMESTAMPTZ NOT NULL,
    stored_at       TIMESTAMPTZ NOT NULL,
    statement_json  JSONB NOT NULL
);
CREATE INDEX idx_rm_xapi_actor ON rm_xapi_statements(actor_ifi);
CREATE INDEX idx_rm_xapi_verb ON rm_xapi_statements(verb_id);
CREATE INDEX idx_rm_xapi_object ON rm_xapi_statements(object_id);
CREATE INDEX idx_rm_xapi_time ON rm_xapi_statements(timestamp);
CREATE INDEX idx_rm_xapi_json ON rm_xapi_statements USING gin(statement_json);
```

### AI Audit Trail Projection (EU AI Act)

```sql
-- Materialised from AiDecisionMade, AiModelUsed, HumanOverrideApplied events
CREATE TABLE rm_ai_decisions (
    decision_id     UUID PRIMARY KEY,
    user_id         UUID NOT NULL,
    org_id          UUID NOT NULL,
    decision_type   VARCHAR(50) NOT NULL,
    model_id        VARCHAR(100),
    model_version   VARCHAR(50),
    input_summary   JSONB,
    output_summary  JSONB,
    explanation     TEXT,
    confidence      DECIMAL(3,2),
    was_overridden  BOOLEAN DEFAULT false,
    overridden_by   UUID,
    override_reason TEXT,
    decided_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_rm_ai_user ON rm_ai_decisions(user_id);
CREATE INDEX idx_rm_ai_type ON rm_ai_decisions(org_id, decision_type);
CREATE INDEX idx_rm_ai_time ON rm_ai_decisions(decided_at);
```

---

## Reference Data Tables

These are NOT projections — they are mutable reference data used by both commands and projections.

```sql
-- Organisations (same as Model 1 — shared reference)
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    settings        JSONB DEFAULT '{}',
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Users (identity is reference data, not event-sourced)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(255) NOT NULL,
    username        VARCHAR(100),
    display_name    VARCHAR(255),
    password_hash   VARCHAR(255),
    locale          VARCHAR(10) DEFAULT 'en',
    timezone        VARCHAR(50) DEFAULT 'UTC',
    is_active       BOOLEAN DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);

-- Skills reference taxonomy
CREATE TABLE skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES skills(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    skill_type      VARCHAR(20),
    source          VARCHAR(20),
    external_id     VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Certification definitions
CREATE TABLE certification_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    validity_months INTEGER,
    compliance_category VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Badge definitions
CREATE TABLE badge_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    image_url       TEXT,
    ob_achievement_type VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- RBAC (reference data)
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID REFERENCES organisations(id),
    name            VARCHAR(100) NOT NULL,
    permissions     JSONB DEFAULT '[]',
    is_system_role  BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id),
    role_id         UUID NOT NULL REFERENCES roles(id),
    scope_type      VARCHAR(50),
    scope_id        UUID,
    PRIMARY KEY (user_id, role_id, COALESCE(scope_type, ''), COALESCE(scope_id, '00000000-0000-0000-0000-000000000000'))
);
```

---

## Event Processing Infrastructure

```sql
-- Projection checkpoint tracking
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    events_processed BIGINT DEFAULT 0,
    status          VARCHAR(20) DEFAULT 'running',      -- 'running', 'paused', 'rebuilding', 'error'
    error_message   TEXT
);

-- Dead letter queue for failed event processing
CREATE TABLE event_dead_letters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID NOT NULL REFERENCES domain_events(event_id),
    projection_name VARCHAR(100) NOT NULL,
    error_message   TEXT NOT NULL,
    retry_count     INTEGER DEFAULT 0,
    max_retries     INTEGER DEFAULT 5,
    next_retry_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Event subscriptions (for external consumers)
CREATE TABLE event_subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscriber_name VARCHAR(100) NOT NULL UNIQUE,
    filter_event_types TEXT[],                          -- null = all events
    filter_org_id   UUID,
    webhook_url     TEXT,
    last_event_id   UUID,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Temporal query — learner state as of a specific date
```sql
-- Rebuild enrollment status as it was on 2026-03-15
SELECT
    de.payload->>'enrollment_id' AS enrollment_id,
    de.payload->>'user_id' AS user_id,
    de.payload->>'course_id' AS course_id,
    de.event_type,
    de.occurred_at
FROM domain_events de
WHERE de.stream_type = 'Enrollment'
  AND de.payload->>'user_id' = $1
  AND de.occurred_at <= '2026-03-15T23:59:59Z'
ORDER BY de.occurred_at, de.event_version;
```

### AI decision audit trail for a specific learner
```sql
SELECT
    decision_id,
    decision_type,
    model_id,
    model_version,
    explanation,
    confidence,
    was_overridden,
    decided_at
FROM rm_ai_decisions
WHERE user_id = $1
  AND org_id = $2
ORDER BY decided_at DESC
LIMIT 50;
```

### Compliance report — all certification events for an org
```sql
SELECT
    de.occurred_at,
    de.event_type,
    de.payload->>'user_id' AS user_id,
    u.display_name,
    de.payload->>'certification_name' AS certification,
    de.actor_type
FROM domain_events de
JOIN users u ON u.id = (de.payload->>'user_id')::UUID
WHERE de.stream_type = 'Certification'
  AND de.org_id = $1
  AND de.occurred_at BETWEEN $2 AND $3
ORDER BY de.occurred_at DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | domain_events, event_type_registry |
| Reference Data | 7 | organisations, users, skills, certification_definitions, badge_definitions, roles, user_roles |
| Read Model — Courses | 2 | rm_courses, rm_course_structure |
| Read Model — Progress | 2 | rm_enrollments, rm_content_progress |
| Read Model — Assessment | 1 | rm_quiz_results |
| Read Model — Compliance | 1 | rm_certifications |
| Read Model — Skills | 2 | rm_user_skills, rm_learning_paths |
| Read Model — SCORM | 1 | rm_scorm_state |
| Read Model — xAPI | 1 | rm_xapi_statements |
| Read Model — AI Audit | 1 | rm_ai_decisions |
| Infrastructure | 3 | projection_checkpoints, event_dead_letters, event_subscriptions |
| **Total** | **23** | Fewer tables, but event store is very high volume |

---

## Key Design Decisions

1. **Single `domain_events` table as the sole source of truth** — all state changes are events. Read models can be dropped and rebuilt from the event stream at any time. This eliminates the risk of read/write inconsistency that plagues traditional CRUD systems.

2. **Stream-based partitioning** — events are grouped by `stream_id` (the aggregate root) and ordered by `event_version`. This enables optimistic concurrency control: if two commands try to modify the same aggregate simultaneously, the second will fail the unique constraint on `(stream_id, event_version)`.

3. **xAPI statements as first-class domain events** — rather than storing xAPI in a separate LRS, `XapiStatementReceived` events enter the same event store. The `rm_xapi_statements` projection provides the standard LRS query API. This unifies internal and external learning data in a single timeline.

4. **AI decision events for EU AI Act compliance** — every AI decision that affects learning progression is recorded as an `AiDecisionMade` event with full input/output data, model version, confidence score, and human-readable explanation. Human overrides are separate events, creating a complete transparency trail.

5. **GDPR erasure via tombstoning** — rather than deleting events (which would break the stream), the `is_tombstoned` flag marks events as opaque. Projections skip tombstoned events, effectively erasing the learner's data from read models without breaking aggregate consistency.

6. **Event schema versioning** — `schema_version` on each event enables backward-compatible deserialization. When event payloads evolve (e.g., adding a new field to `QuizSubmitted`), old events remain readable via upcasters that transform old schemas to current.

7. **Read models are disposable** — every `rm_*` table can be dropped and rebuilt by replaying events from `domain_events`. This makes schema changes to read models trivial: modify the projection code, rebuild, and the new schema is populated.

8. **Projection checkpoints for exactly-once processing** — `projection_checkpoints` tracks the last processed event per projection, enabling restart-safe event consumption and incremental updates.

9. **Dead letter queue for resilience** — failed event processing is captured in `event_dead_letters` with retry logic, preventing a single bad event from halting all projections.

10. **SCORM state as a projection** — SCORM CMI elements are captured as `ScormCmiUpdated` events. The `rm_scorm_state` table is rebuilt from these events, providing full history of every CMI change (useful for debugging SCORM content issues) while presenting the current state for the SCORM runtime API.
