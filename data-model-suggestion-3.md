# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Learning Management System · Created: 2026-05-12

## Philosophy

This model uses a small set of strongly-typed relational tables for core entities (users, courses, enrollments, assessments) while pushing variable, extensible, and domain-specific data into JSONB columns. The key insight is that an LMS must serve wildly different contexts — a corporate compliance deployment in healthcare has different fields than a university computer science programme — and a single rigid schema cannot anticipate every variation without bloating into hundreds of columns or tables.

PostgreSQL's JSONB support provides indexable, queryable semi-structured storage that lets each organisation customise its data without schema migrations. Custom fields, jurisdiction-specific compliance metadata, SCORM suspend_data, xAPI statement payloads, LTI configuration, and AI model parameters all live in typed JSONB columns with GIN indexes. The relational backbone enforces referential integrity for the relationships that matter most (user-course-enrollment, course-section-content), while JSONB handles the long tail of variation.

This approach is used by modern SaaS platforms like Shopify (metafields), Stripe (metadata objects), and HubSpot (custom properties) where the data model must flex per customer without per-customer schema changes.

**Best for:** Rapid MVP development with a small team, multi-vertical deployment (corporate + academic + NGO), and situations where time-to-market matters more than query optimisation for every possible field.

**Trade-offs:**
- (+) Fewer tables (~30) — dramatically simpler schema than full normalisation
- (+) Custom fields without migrations — organisations can add fields via JSONB without ALTER TABLE
- (+) Fast iteration — new features often just need a new key in an existing JSONB column
- (+) Natural fit for SCORM suspend_data, xAPI payloads, and LTI configurations
- (+) Single table per content type instead of one table per content type
- (-) JSONB queries are slower than indexed relational columns for high-selectivity filters
- (-) No foreign key enforcement inside JSONB — referential integrity is application-level
- (-) Schema validation must happen in application code or via CHECK constraints
- (-) Harder to write ad-hoc SQL reports that span JSONB fields across records
- (-) JSONB columns can accumulate undocumented fields over time without governance

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| SCORM 1.2 / 2004 | All CMI data elements stored as a JSONB document per attempt — no separate table per CMI element |
| xAPI (Experience API) | Full xAPI statement JSON stored as-is in JSONB; key fields extracted via expression indexes |
| cmi5 | Session parameters and state stored as JSONB within the learning_records table |
| IMS LTI 1.3 | Tool configuration, JWKS, and custom parameters stored as JSONB in a single `integrations` table |
| IMS Caliper 1.2 | Caliper envelopes stored as JSONB in the analytics_events table |
| IEEE LOM | LOM metadata stored as a JSONB document aligned to the 9-category hierarchy |
| IMS QTI 3.0 | Question definitions, options, and scoring stored as JSONB with type discriminator |
| Open Badges 3.0 | Full W3C VC JSON-LD stored as JSONB in credentials table |
| ESCO / O*NET | Skills taxonomy stored relationally; per-learner skill profiles use JSONB for flexible proficiency metadata |
| WCAG 2.2 | Accessibility features stored as JSONB array in content metadata |

---

## Core Tables

### Organisation & Identity

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    -- Flexible org-level settings
    settings        JSONB DEFAULT '{}' NOT NULL,
    -- Example settings:
    -- {
    --   "branding": {"logo_url": "...", "primary_color": "#2563eb"},
    --   "features": {"ai_content_gen": true, "scorm_support": true, "lti_enabled": true},
    --   "compliance": {"gdpr_enabled": true, "ferpa_enabled": false},
    --   "defaults": {"language": "en", "timezone": "Europe/London"}
    -- }
    custom_fields   JSONB DEFAULT '{}',
    -- Example custom_fields:
    -- {
    --   "industry": "healthcare",
    --   "regulatory_body": "CQC",
    --   "data_residency_region": "eu-west-1"
    -- }
    subscription_tier VARCHAR(50) DEFAULT 'free',
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    password_hash   VARCHAR(255),
    role            VARCHAR(20) DEFAULT 'learner',      -- 'learner', 'instructor', 'admin', 'org_admin'
    is_active       BOOLEAN DEFAULT true,
    -- Flexible user profile data
    profile         JSONB DEFAULT '{}' NOT NULL,
    -- Example profile:
    -- {
    --   "locale": "en-GB",
    --   "timezone": "Europe/London",
    --   "job_title": "Registered Nurse",
    --   "department": "Emergency Medicine",
    --   "employee_id": "EMP-2026-1234",
    --   "manager_id": "user-uuid",
    --   "hire_date": "2024-03-15",
    --   "hris_source": "workday",
    --   "accessibility_prefs": {"high_contrast": true, "screen_reader": true}
    -- }
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);
CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(org_id, role);
-- GIN index for JSONB profile queries (e.g., find all users in a department)
CREATE INDEX idx_users_profile ON users USING gin(profile jsonb_path_ops);

-- Fine-grained permissions (optional — for orgs that need more than role-based)
CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    scope_type      VARCHAR(50) NOT NULL,               -- 'global', 'course', 'department'
    scope_id        UUID,
    grants          JSONB NOT NULL DEFAULT '[]',
    -- Example grants: ["course.create", "course.enroll", "reports.view"]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_permissions_user ON permissions(user_id);

-- Identity providers (SSO)
CREATE TABLE identity_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    protocol        VARCHAR(20) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL,
    -- SAML config example:
    -- {
    --   "entity_id": "https://idp.example.com",
    --   "sso_url": "https://idp.example.com/sso",
    --   "slo_url": "https://idp.example.com/slo",
    --   "certificate": "MIICpDCCAYwCCQ...",
    --   "attribute_mapping": {"email": "urn:oid:0.9.2342.19200300.100.1.3"}
    -- }
    -- OIDC config example:
    -- {
    --   "discovery_url": "https://accounts.google.com/.well-known/openid-configuration",
    --   "client_id": "...",
    --   "client_secret_encrypted": "...",
    --   "scopes": ["openid", "email", "profile"]
    -- }
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Course & Content

```sql
CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    code            VARCHAR(50),
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    is_published    BOOLEAN DEFAULT false,
    is_self_paced   BOOLEAN DEFAULT true,
    -- Flexible course configuration
    config          JSONB DEFAULT '{}' NOT NULL,
    -- Example config:
    -- {
    --   "language": "en",
    --   "difficulty": "intermediate",
    --   "estimated_duration_minutes": 120,
    --   "passing_score": 80,
    --   "completion_criteria": "all_required",
    --   "certificate_template_id": "...",
    --   "start_date": "2026-06-01",
    --   "end_date": "2026-12-31",
    --   "enrollment_limit": 500,
    --   "tags": ["compliance", "gdpr", "data-privacy"],
    --   "department_id": "...",
    --   "prerequisites": ["course-uuid-1"]
    -- }
    -- IEEE LOM metadata
    metadata        JSONB DEFAULT '{}',
    -- Example LOM-aligned metadata:
    -- {
    --   "lom_general": {"identifier": "...", "language": "en", "keywords": ["privacy", "GDPR"]},
    --   "lom_lifecycle": {"version": "2.0", "status": "final", "author": "Jane Smith"},
    --   "lom_educational": {
    --     "interactivity_type": "mixed",
    --     "learning_resource_type": "course",
    --     "intended_end_user": "learner",
    --     "difficulty": "medium",
    --     "typical_learning_time": "PT2H"
    --   },
    --   "lom_rights": {"cost": false, "copyright": "CC BY-SA 4.0"},
    --   "accessibility": ["captions", "transcript", "alt-text"]
    -- }
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_courses_org ON courses(org_id, is_published);
CREATE INDEX idx_courses_config ON courses USING gin(config jsonb_path_ops);
CREATE INDEX idx_courses_metadata ON courses USING gin(metadata jsonb_path_ops);

-- Course structure: sections and content items in one table (type discriminated)
CREATE TABLE course_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id       UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES course_items(id),   -- null = top-level section; set = child of section
    item_type       VARCHAR(50) NOT NULL,               -- 'section', 'video', 'document', 'quiz', 'scorm', 'h5p', 'lti', 'page', 'assignment'
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    is_required     BOOLEAN DEFAULT true,
    is_visible      BOOLEAN DEFAULT true,
    -- All content-type-specific data in JSONB
    content_data    JSONB DEFAULT '{}' NOT NULL,
    -- Video example:
    -- {
    --   "video_url": "https://cdn.example.com/video.mp4",
    --   "duration_seconds": 600,
    --   "transcript_url": "...",
    --   "captions": [{"lang": "en", "url": "..."}],
    --   "playback_settings": {"autoplay": false, "speed_options": [0.5, 1.0, 1.5, 2.0]}
    -- }
    -- Quiz example:
    -- {
    --   "time_limit_minutes": 30,
    --   "max_attempts": 3,
    --   "passing_score": 70,
    --   "shuffle_questions": true,
    --   "grading_policy": "highest",
    --   "questions": [
    --     {
    --       "id": "q1",
    --       "type": "multiple_choice",
    --       "qti_interaction": "choiceInteraction",
    --       "text": "What does GDPR stand for?",
    --       "points": 1,
    --       "choices": [
    --         {"id": "a", "text": "General Data Protection Regulation", "correct": true},
    --         {"id": "b", "text": "Global Data Privacy Rules", "correct": false}
    --       ],
    --       "feedback": {"correct": "Correct!", "incorrect": "Review Section 1."}
    --     }
    --   ]
    -- }
    -- SCORM example:
    -- {
    --   "scorm_version": "2004_4th",
    --   "entry_point": "index.html",
    --   "package_path": "s3://bucket/scorm/pkg-123/",
    --   "manifest": { ... parsed imsmanifest.xml ... }
    -- }
    -- LTI example:
    -- {
    --   "tool_id": "integration-uuid",
    --   "resource_link_id": "rl-123",
    --   "custom_params": {"assignment_id": "ext-456"},
    --   "launch_url": "https://tool.example.com/launch"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_course_items_course ON course_items(course_id);
CREATE INDEX idx_course_items_parent ON course_items(parent_id);
CREATE INDEX idx_course_items_type ON course_items(item_type);
CREATE INDEX idx_course_items_content ON course_items USING gin(content_data jsonb_path_ops);

-- Media files
CREATE TABLE media_files (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    course_item_id  UUID REFERENCES course_items(id),
    filename        VARCHAR(500) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    size_bytes      BIGINT NOT NULL,
    storage_path    TEXT NOT NULL,
    metadata        JSONB DEFAULT '{}',
    -- Example: {"width": 1920, "height": 1080, "duration_seconds": 600, "checksum_sha256": "..."}
    uploaded_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_media_org ON media_files(org_id);
```

### Enrollment & Progress

```sql
CREATE TABLE enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    status          VARCHAR(20) DEFAULT 'active',       -- 'active', 'completed', 'withdrawn', 'expired'
    enrollment_type VARCHAR(20) DEFAULT 'self',
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    enrolled_by     UUID REFERENCES users(id),
    completed_at    TIMESTAMPTZ,
    -- Flexible enrollment data
    data            JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "due_date": "2026-06-30",
    --   "triggered_by_rule": "rule-uuid",
    --   "compliance_category": "HIPAA",
    --   "manager_id": "user-uuid",
    --   "certificate_url": "https://...",
    --   "certificate_issued_at": "2026-05-01T10:00:00Z"
    -- }
    UNIQUE(user_id, course_id)
);
CREATE INDEX idx_enrollments_user ON enrollments(user_id);
CREATE INDEX idx_enrollments_course ON enrollments(course_id);
CREATE INDEX idx_enrollments_status ON enrollments(status);
CREATE INDEX idx_enrollments_data ON enrollments USING gin(data jsonb_path_ops);

-- Unified learning records (progress, attempts, SCORM state, xAPI — all in one table)
CREATE TABLE learning_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID REFERENCES courses(id),
    course_item_id  UUID REFERENCES course_items(id),
    record_type     VARCHAR(30) NOT NULL,               -- 'progress', 'quiz_attempt', 'scorm_attempt', 'xapi_statement', 'cmi5_session', 'caliper_event'
    -- Common fields extracted for fast filtering
    status          VARCHAR(20),                        -- 'in_progress', 'completed', 'passed', 'failed'
    score           DECIMAL(5,2),                       -- percentage
    time_spent_seconds INTEGER,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- All type-specific data in JSONB
    data            JSONB NOT NULL,
    -- Progress example:
    -- {
    --   "first_accessed_at": "2026-05-01T09:00:00Z",
    --   "last_accessed_at": "2026-05-01T09:30:00Z",
    --   "attempts": 1,
    --   "bookmarks": {"last_page": 15, "notes": []}
    -- }
    -- Quiz attempt example:
    -- {
    --   "attempt_number": 2,
    --   "responses": [
    --     {"question_id": "q1", "selected": "a", "correct": true, "points": 1.0},
    --     {"question_id": "q2", "selected": "c", "correct": false, "points": 0.0}
    --   ],
    --   "questions_total": 10,
    --   "questions_correct": 8,
    --   "graded_at": "2026-05-01T10:05:00Z"
    -- }
    -- SCORM attempt example:
    -- {
    --   "scorm_version": "2004_4th",
    --   "attempt_number": 1,
    --   "cmi": {
    --     "completion_status": "completed",
    --     "success_status": "passed",
    --     "score": {"raw": 85, "min": 0, "max": 100, "scaled": 0.85},
    --     "total_time": "PT25M30S",
    --     "lesson_location": "page-15",
    --     "suspend_data": "base64encodedstring..."
    --   }
    -- }
    -- xAPI statement example:
    -- {
    --   "statement_id": "uuid",
    --   "actor": {"mbox": "mailto:learner@example.com", "name": "Jane Doe"},
    --   "verb": {"id": "http://adlnet.gov/expapi/verbs/completed", "display": {"en-US": "completed"}},
    --   "object": {"id": "https://lms.example.com/activities/module-3", "definition": {...}},
    --   "result": {"score": {"scaled": 0.85}, "success": true, "completion": true},
    --   "context": {"registration": "uuid", "platform": "LMS v1.0"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_lr_user ON learning_records(user_id);
CREATE INDEX idx_lr_course ON learning_records(course_id);
CREATE INDEX idx_lr_item ON learning_records(course_item_id);
CREATE INDEX idx_lr_type ON learning_records(record_type);
CREATE INDEX idx_lr_status ON learning_records(status);
CREATE INDEX idx_lr_occurred ON learning_records(occurred_at);
CREATE INDEX idx_lr_data ON learning_records USING gin(data jsonb_path_ops);

-- Expression indexes for common xAPI queries within learning_records
CREATE INDEX idx_lr_xapi_verb ON learning_records((data->>'verb_id'))
    WHERE record_type = 'xapi_statement';
CREATE INDEX idx_lr_xapi_actor ON learning_records((data->'actor'->>'mbox'))
    WHERE record_type = 'xapi_statement';
CREATE INDEX idx_lr_scorm_status ON learning_records((data->'cmi'->>'completion_status'))
    WHERE record_type = 'scorm_attempt';
```

### Certifications & Credentials

```sql
-- Certification definitions + learner certifications in one table pair
CREATE TABLE certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    config          JSONB DEFAULT '{}' NOT NULL,
    -- Example config:
    -- {
    --   "validity_months": 12,
    --   "renewal_required": true,
    --   "renewal_course_id": "course-uuid",
    --   "compliance_category": "HIPAA",
    --   "required_course_ids": ["course-uuid-1", "course-uuid-2"],
    --   "elective_course_ids": ["course-uuid-3"],
    --   "min_electives": 1
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    certification_id UUID NOT NULL REFERENCES certifications(id),
    status          VARCHAR(20) DEFAULT 'in_progress',
    certified_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    data            JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "certificate_url": "https://...",
    --   "renewal_history": [
    --     {"renewed_at": "2025-05-01", "expires_at": "2026-05-01"}
    --   ],
    --   "completed_courses": ["course-uuid-1", "course-uuid-2"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_user_certs_user ON user_certifications(user_id);
CREATE INDEX idx_user_certs_status ON user_certifications(status);
CREATE INDEX idx_user_certs_expiry ON user_certifications(expires_at);

-- Digital credentials (Open Badges 3.0 / Verifiable Credentials)
CREATE TABLE credentials (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    credential_type VARCHAR(30) NOT NULL,               -- 'open_badge', 'certificate', 'micro_credential'
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20) DEFAULT 'active',       -- 'active', 'revoked', 'expired'
    issued_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ,
    -- Full W3C VC / Open Badge JSON-LD document
    credential_json JSONB NOT NULL,
    -- Example Open Badge 3.0 VC:
    -- {
    --   "@context": ["https://www.w3.org/ns/credentials/v2", "https://purl.imsglobal.org/spec/ob/v3p0/context.json"],
    --   "type": ["VerifiableCredential", "OpenBadgeCredential"],
    --   "issuer": {"id": "did:web:lms.example.com", "type": "Profile", "name": "Example Corp LMS"},
    --   "credentialSubject": {
    --     "type": "AchievementSubject",
    --     "achievement": {
    --       "type": "Achievement",
    --       "name": "GDPR Compliance Certified",
    --       "criteria": {"narrative": "Completed all GDPR modules and passed final assessment with 80%+"}
    --     }
    --   },
    --   "proof": { ... }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_credentials_user ON credentials(user_id);
CREATE INDEX idx_credentials_org ON credentials(org_id);
CREATE INDEX idx_credentials_type ON credentials(credential_type);
```

### Skills & Competency

```sql
-- Skills taxonomy (relational — these are shared reference data)
CREATE TABLE skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES skills(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    skill_type      VARCHAR(20),                        -- 'hard', 'soft', 'knowledge'
    source          VARCHAR(20),                        -- 'esco', 'onet', 'custom'
    external_id     VARCHAR(255),
    external_url    TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_skills_parent ON skills(parent_id);
CREATE INDEX idx_skills_source ON skills(source, external_id);

-- Course-skill alignment
CREATE TABLE course_skills (
    course_id       UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    skill_id        UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    proficiency_level VARCHAR(20) DEFAULT 'basic',
    PRIMARY KEY (course_id, skill_id)
);

-- Learner skill profiles with flexible assessment metadata
CREATE TABLE user_skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    skill_id        UUID NOT NULL REFERENCES skills(id),
    proficiency_level VARCHAR(20),
    assessed_at     TIMESTAMPTZ DEFAULT now(),
    data            JSONB DEFAULT '{}',
    -- Example:
    -- {
    --   "source": "ai_inferred",
    --   "confidence": 0.87,
    --   "evidence": [
    --     {"type": "quiz_score", "course_id": "...", "score": 92, "date": "2026-04-15"},
    --     {"type": "certification", "certification_id": "...", "date": "2026-03-01"}
    --   ],
    --   "history": [
    --     {"level": "basic", "date": "2026-01-15"},
    --     {"level": "intermediate", "date": "2026-04-15"}
    --   ]
    -- }
    UNIQUE(user_id, skill_id)
);
CREATE INDEX idx_user_skills_user ON user_skills(user_id);
CREATE INDEX idx_user_skills_data ON user_skills USING gin(data jsonb_path_ops);

-- Job roles
CREATE TABLE job_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    title           VARCHAR(255) NOT NULL,
    external_id     VARCHAR(255),                       -- O*NET SOC code or ESCO URI
    required_skills JSONB DEFAULT '[]',
    -- Example:
    -- [
    --   {"skill_id": "uuid", "required_level": "advanced", "is_required": true},
    --   {"skill_id": "uuid", "required_level": "intermediate", "is_required": false}
    -- ]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Integrations (Unified)

```sql
-- Single table for all external integrations (LTI, HRIS, content marketplace)
CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    integration_type VARCHAR(30) NOT NULL,              -- 'lti_tool', 'hris', 'content_marketplace', 'sso', 'webhook'
    name            VARCHAR(255) NOT NULL,
    is_active       BOOLEAN DEFAULT true,
    config          JSONB NOT NULL,
    -- LTI 1.3 tool config example:
    -- {
    --   "client_id": "lti-client-123",
    --   "issuer": "https://lms.example.com",
    --   "auth_login_url": "https://tool.example.com/oidc/login",
    --   "auth_token_url": "https://tool.example.com/oauth/token",
    --   "jwks_url": "https://tool.example.com/.well-known/jwks.json",
    --   "redirect_uris": ["https://tool.example.com/launch"],
    --   "services": {"nrps": true, "deep_linking": true, "ags": true},
    --   "deployments": [
    --     {"deployment_id": "dep-1", "course_id": null}
    --   ],
    --   "platform_keys": {
    --     "public_key": "...",
    --     "private_key_encrypted": "..."
    --   }
    -- }
    -- HRIS connector config example:
    -- {
    --   "provider": "workday",
    --   "api_url": "https://wd3-impl-services1.workday.com/ccx/service/...",
    --   "credentials_encrypted": "...",
    --   "sync_schedule": "0 2 * * *",
    --   "field_mapping": {
    --     "employee_id": "Worker_ID",
    --     "email": "Email_Address",
    --     "department": "Supervisory_Organization"
    --   }
    -- }
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_integrations_org ON integrations(org_id);
CREATE INDEX idx_integrations_type ON integrations(integration_type);
```

### Notifications & Automation

```sql
CREATE TABLE automation_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    rule_type       VARCHAR(30) NOT NULL,               -- 'auto_enroll', 'notification', 'cert_reminder', 'inactivity_alert'
    is_active       BOOLEAN DEFAULT true,
    config          JSONB NOT NULL,
    -- Auto-enroll example:
    -- {
    --   "trigger": "user_created",
    --   "conditions": {"department": "Emergency Medicine", "role": "learner"},
    --   "action": {"enroll_in_course": "course-uuid", "due_days_after": 30}
    -- }
    -- Cert reminder example:
    -- {
    --   "trigger": "cert_expiry_approaching",
    --   "conditions": {"days_before": [30, 14, 7]},
    --   "action": {"send_email": true, "send_in_app": true, "template": "cert_expiry_reminder"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    channel         VARCHAR(20) NOT NULL,               -- 'email', 'in_app'
    subject         VARCHAR(500),
    body            TEXT,
    data            JSONB DEFAULT '{}',                 -- links, actions, metadata
    is_read         BOOLEAN DEFAULT false,
    sent_at         TIMESTAMPTZ DEFAULT now(),
    read_at         TIMESTAMPTZ
);
CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);
```

### Analytics Summary

```sql
-- Pre-aggregated analytics (materialised view or cron job)
CREATE TABLE analytics_summary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    user_id         UUID,                               -- null for course-level aggregates
    course_id       UUID,
    period_type     VARCHAR(10) NOT NULL,               -- 'daily', 'weekly', 'monthly'
    period_start    DATE NOT NULL,
    metrics         JSONB NOT NULL,
    -- Example:
    -- {
    --   "time_spent_seconds": 3600,
    --   "content_accessed": 12,
    --   "content_completed": 8,
    --   "quiz_attempts": 3,
    --   "average_score": 82.5,
    --   "xapi_statements": 45,
    --   "active_learners": 150,
    --   "completion_rate": 0.72
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, user_id, course_id, period_type, period_start)
);
CREATE INDEX idx_analytics_org ON analytics_summary(org_id, period_type, period_start);
CREATE INDEX idx_analytics_user ON analytics_summary(user_id, period_type);

-- Audit log for compliance (lightweight — not full event sourcing)
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    actor_id        UUID,
    actor_type      VARCHAR(20) DEFAULT 'user',
    action          VARCHAR(100) NOT NULL,              -- 'course.created', 'user.enrolled', 'grade.updated'
    resource_type   VARCHAR(50),
    resource_id     UUID,
    changes         JSONB,                              -- {"field": "score", "old": 72, "new": 85}
    ip_address      INET,
    user_agent      TEXT,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_org ON audit_log(org_id, occurred_at);
CREATE INDEX idx_audit_actor ON audit_log(actor_id);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

---

## Example Queries

### Find all learners in a department who haven't completed a compliance course
```sql
SELECT u.id, u.display_name, u.email, e.status, e.data->>'due_date' AS due_date
FROM users u
JOIN enrollments e ON e.user_id = u.id
WHERE u.org_id = $1
  AND u.profile @> '{"department": "Emergency Medicine"}'
  AND e.course_id = $2
  AND e.status != 'completed'
ORDER BY e.data->>'due_date';
```

### Get SCORM CMI state for a learner's latest attempt
```sql
SELECT
    lr.data->'cmi'->>'completion_status' AS completion_status,
    lr.data->'cmi'->>'success_status' AS success_status,
    (lr.data->'cmi'->'score'->>'raw')::numeric AS score_raw,
    lr.data->'cmi'->>'lesson_location' AS bookmark,
    lr.data->'cmi'->>'suspend_data' AS suspend_data
FROM learning_records lr
WHERE lr.user_id = $1
  AND lr.course_item_id = $2
  AND lr.record_type = 'scorm_attempt'
ORDER BY lr.occurred_at DESC
LIMIT 1;
```

### xAPI statement query (LRS-compatible)
```sql
SELECT lr.data AS statement
FROM learning_records lr
WHERE lr.record_type = 'xapi_statement'
  AND lr.data->'actor'->>'mbox' = $1
  AND lr.data->>'verb_id' = 'http://adlnet.gov/expapi/verbs/completed'
  AND lr.occurred_at >= $2
ORDER BY lr.occurred_at DESC;
```

### Skills gap analysis using JSONB
```sql
SELECT
    s.name AS skill_name,
    jr_skill->>'required_level' AS required_level,
    COALESCE(us.proficiency_level, 'none') AS current_level,
    us.data->>'confidence' AS ai_confidence
FROM job_roles jr,
     jsonb_array_elements(jr.required_skills) AS jr_skill
JOIN skills s ON s.id = (jr_skill->>'skill_id')::UUID
LEFT JOIN user_skills us ON us.skill_id = s.id AND us.user_id = $1
WHERE jr.id = $2
ORDER BY s.name;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Identity | 4 | organisations, users, permissions, identity_providers |
| Course & Content | 3 | courses, course_items, media_files |
| Enrollment & Progress | 2 | enrollments, learning_records |
| Certifications & Credentials | 3 | certifications, user_certifications, credentials |
| Skills & Competency | 4 | skills, course_skills, user_skills, job_roles |
| Integrations | 1 | integrations (unified) |
| Notifications & Automation | 2 | automation_rules, notifications |
| Analytics & Audit | 2 | analytics_summary, audit_log |
| **Total** | **21** | Dramatically fewer tables; complexity is in JSONB |

---

## Key Design Decisions

1. **Unified `learning_records` table** — progress, quiz attempts, SCORM state, xAPI statements, cmi5 sessions, and Caliper events all share one table with a `record_type` discriminator and type-specific JSONB `data`. This eliminates six separate tables and makes cross-type queries possible with a single scan.

2. **Unified `course_items` table** — sections and all content types (video, quiz, SCORM, LTI, document) share one table with a `parent_id` hierarchy and `item_type` discriminator. Content-type-specific configuration lives in JSONB `content_data`. Adding a new content type requires zero schema changes.

3. **Unified `integrations` table** — LTI tools, HRIS connectors, content marketplaces, and webhooks all share one table. Configuration differences are absorbed by JSONB `config`. This is the Stripe "metadata" pattern — every integration type has different fields, but the schema does not need to know about them.

4. **GIN indexes on JSONB columns** — PostgreSQL `jsonb_path_ops` GIN indexes enable efficient containment queries (`@>` operator) on JSONB data. Expression indexes on frequently queried JSONB paths (e.g., xAPI verb_id, SCORM completion_status) provide relational-speed lookups on semi-structured data.

5. **User profile as JSONB** — employee ID, department, manager, HRIS source, accessibility preferences, and other HR-sourced fields live in `profile` JSONB. This avoids a separate `user_profiles` table and accommodates different HRIS field sets per organisation without schema changes.

6. **IEEE LOM metadata as JSONB** — the 9-category LOM hierarchy maps naturally to a nested JSON document. This preserves the full LOM structure for export while enabling GIN-indexed search on keywords, language, and learning resource type.

7. **Lightweight audit log instead of full event sourcing** — the `audit_log` table captures who-changed-what-when for compliance without the complexity of event sourcing. This is a practical compromise for teams that need audit trails but not temporal query capability.

8. **Skills taxonomy remains relational** — unlike other entities, the skills hierarchy is shared reference data with stable structure (ESCO/O*NET), so it stays normalised with `parent_id` adjacency list. Per-learner skill profiles use JSONB for flexible evidence and history tracking.

9. **Custom fields via `custom_fields` JSONB on organisations** — organisations can define arbitrary metadata fields without schema changes, enabling per-tenant customisation similar to Shopify's metafields or HubSpot's custom properties.

10. **Analytics as pre-aggregated JSONB** — `analytics_summary.metrics` stores flexible metric sets as JSONB, enabling different metric shapes for different report types without separate tables per metric category.
