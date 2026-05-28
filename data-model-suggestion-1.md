# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Learning Management System · Created: 2026-05-12

## Philosophy

This model follows classical third-normal-form relational design, giving every concept its own table with explicit foreign key relationships. Every standard the LMS must speak — SCORM, xAPI, LTI 1.3, IMS Caliper, IEEE LOM, Open Badges 3.0 — maps to dedicated tables whose columns mirror the fields defined by those specifications. The result is a schema where data integrity is enforced at the database level, queries are straightforward JOINs, and reporting can be built with standard SQL.

This approach mirrors how Moodle (400+ tables, `mdl_` prefix) and Canvas (PostgreSQL-backed, hundreds of tables) structure their data. It is the most proven architecture for LMS platforms and the easiest for teams experienced with relational databases to understand, extend, and maintain.

**Best for:** Teams building a standards-compliant LMS that prioritises data integrity, regulatory auditability, and compatibility with existing BI/reporting tools over schema flexibility.

**Trade-offs:**
- (+) Maximum data integrity via foreign keys and constraints
- (+) Standard SQL queries — no specialised query languages or event replay needed
- (+) Straightforward migration path for teams coming from Moodle or Canvas
- (+) Excellent tooling support (ORMs, migration frameworks, query builders)
- (-) High table count (~80–100 tables) increases schema complexity
- (-) Schema changes require migrations — adding a new field means ALTER TABLE
- (-) SCORM suspend_data and xAPI statement JSON stored as TEXT/JSONB columns break normalisation
- (-) Multi-tenant isolation requires careful tenant_id filtering on every query
- (-) Skills ontology hierarchies require recursive CTEs or adjacency list patterns

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| SCORM 1.2 / 2004 | `scorm_packages`, `scorm_attempts`, `scorm_cmi_data` tables store package manifests, per-learner CMI element values, and attempt tracking |
| xAPI (Experience API) | `xapi_statements` table stores the full JSON statement; `xapi_verbs`, `xapi_activities` provide normalised reference data |
| cmi5 | `cmi5_sessions` extends xAPI with launch parameters, session state, and mastery score per cmi5 profile |
| IMS LTI 1.3 | `lti_platforms`, `lti_tools`, `lti_deployments`, `lti_registrations` model the platform-tool trust relationship |
| IMS Caliper 1.2 | `caliper_events` stores emitted sensor events with metric profile classification |
| IMS QTI 3.0 | `assessment_items` stores QTI-compatible question definitions with item type and interaction model |
| IEEE 1484.12.1 LOM | `content_metadata` stores the 9-category LOM hierarchy as normalised columns |
| Open Badges 3.0 | `badges`, `badge_assertions` model the issuer-achievement-credential chain per OB 3.0 / W3C VC |
| ESCO / O*NET | `skills`, `skill_categories`, `occupation_skills` model the competency taxonomy as an adjacency list |
| WCAG 2.2 | Accessibility metadata stored in `content_metadata.accessibility_features` |
| SAML 2.0 / OIDC | `identity_providers`, `sso_sessions` model federated authentication |

---

## Core Platform Tables

### Tenancy & Identity

```sql
-- Multi-tenant organisation
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),               -- custom domain for white-label
    settings        JSONB DEFAULT '{}',          -- org-level config overrides
    subscription_tier VARCHAR(50) DEFAULT 'free',
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_organisations_slug ON organisations(slug);

-- Users (learners, instructors, admins)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(255) NOT NULL,
    username        VARCHAR(100),
    display_name    VARCHAR(255),
    password_hash   VARCHAR(255),               -- null for SSO-only users
    locale          VARCHAR(10) DEFAULT 'en',
    timezone        VARCHAR(50) DEFAULT 'UTC',
    is_active       BOOLEAN DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);
CREATE INDEX idx_users_org_id ON users(org_id);
CREATE INDEX idx_users_email ON users(email);

-- Role-based access control
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID REFERENCES organisations(id), -- null = system role
    name            VARCHAR(100) NOT NULL,              -- 'learner', 'instructor', 'admin', 'org_admin'
    description     TEXT,
    is_system_role  BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE,       -- 'course.create', 'course.enroll', 'reports.view'
    description     TEXT,
    resource_type   VARCHAR(50)                         -- 'course', 'report', 'user', 'org'
);

CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    scope_type      VARCHAR(50),                        -- 'global', 'course', 'department'
    scope_id        UUID,                               -- course_id or department_id
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES users(id),
    PRIMARY KEY (user_id, role_id, COALESCE(scope_type, ''), COALESCE(scope_id, '00000000-0000-0000-0000-000000000000'))
);
CREATE INDEX idx_user_roles_user ON user_roles(user_id);
CREATE INDEX idx_user_roles_scope ON user_roles(scope_type, scope_id);

-- SSO / Identity Provider configuration
CREATE TABLE identity_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    protocol        VARCHAR(20) NOT NULL,               -- 'saml2', 'oidc', 'ldap'
    name            VARCHAR(255) NOT NULL,
    metadata_url    TEXT,                               -- SAML metadata or OIDC discovery URL
    entity_id       VARCHAR(500),                       -- SAML entity ID
    client_id       VARCHAR(255),                       -- OIDC client ID
    client_secret   VARCHAR(500),                       -- encrypted
    certificate     TEXT,                               -- SAML signing certificate
    config          JSONB DEFAULT '{}',
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Course Management

```sql
-- Organisational grouping
CREATE TABLE departments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    parent_id       UUID REFERENCES departments(id),    -- hierarchical departments
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_departments_org ON departments(org_id);
CREATE INDEX idx_departments_parent ON departments(parent_id);

-- Course catalogue
CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    department_id   UUID REFERENCES departments(id),
    code            VARCHAR(50),                        -- 'CS101', 'COMP-TRAIN-2026'
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    language        VARCHAR(10) DEFAULT 'en',           -- ISO 639-1
    difficulty_level VARCHAR(20),                       -- 'beginner', 'intermediate', 'advanced'
    estimated_duration_minutes INTEGER,
    is_published    BOOLEAN DEFAULT false,
    is_self_paced   BOOLEAN DEFAULT true,
    start_date      DATE,
    end_date        DATE,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_courses_org ON courses(org_id);
CREATE INDEX idx_courses_published ON courses(org_id, is_published);
CREATE INDEX idx_courses_department ON courses(department_id);

-- Course sections / modules (ordered)
CREATE TABLE course_sections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id       UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    is_visible      BOOLEAN DEFAULT true,
    unlock_date     TIMESTAMPTZ,                        -- date-based content release
    prerequisite_section_id UUID REFERENCES course_sections(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_course_sections_course ON course_sections(course_id);

-- Content items within sections
CREATE TABLE content_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id      UUID NOT NULL REFERENCES course_sections(id) ON DELETE CASCADE,
    content_type    VARCHAR(50) NOT NULL,               -- 'video', 'document', 'quiz', 'scorm', 'h5p', 'lti', 'page', 'assignment'
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    is_required     BOOLEAN DEFAULT true,               -- required for course completion
    estimated_duration_minutes INTEGER,
    is_visible      BOOLEAN DEFAULT true,
    config          JSONB DEFAULT '{}',                  -- content-type-specific configuration
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_content_items_section ON content_items(section_id);

-- IEEE LOM-aligned content metadata
CREATE TABLE content_metadata (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id) ON DELETE CASCADE UNIQUE,
    -- LOM General
    lom_identifier  VARCHAR(255),                       -- globally unique identifier
    lom_language    VARCHAR(10),                        -- ISO 639-1
    lom_keywords    TEXT[],                             -- LOM 1.5 Keyword
    -- LOM Lifecycle
    lom_version     VARCHAR(50),
    lom_status      VARCHAR(20),                        -- 'draft', 'final', 'revised', 'unavailable'
    lom_contribute_author VARCHAR(255),
    -- LOM Educational
    lom_interactivity_type VARCHAR(20),                 -- 'active', 'expositive', 'mixed'
    lom_learning_resource_type VARCHAR(50),              -- 'exercise', 'simulation', 'lecture', 'exam'
    lom_intended_end_user_role VARCHAR(20),              -- 'teacher', 'learner', 'manager'
    lom_difficulty  VARCHAR(20),                        -- 'very easy' to 'very difficult'
    lom_typical_learning_time VARCHAR(50),               -- ISO 8601 duration
    -- LOM Technical
    lom_format      VARCHAR(100),                       -- MIME type
    lom_size        BIGINT,                             -- bytes
    lom_location    TEXT,                               -- URL or file path
    -- LOM Rights
    lom_cost        BOOLEAN DEFAULT false,
    lom_copyright   TEXT,
    -- Accessibility (WCAG 2.2)
    accessibility_features TEXT[],                       -- 'captions', 'transcript', 'alt-text', 'audio-description'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- File / media storage
CREATE TABLE media_files (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    content_item_id UUID REFERENCES content_items(id),
    filename        VARCHAR(500) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    size_bytes      BIGINT NOT NULL,
    storage_path    TEXT NOT NULL,                       -- S3 key or local path
    storage_backend VARCHAR(20) DEFAULT 's3',           -- 's3', 'gcs', 'local'
    checksum_sha256 VARCHAR(64),
    uploaded_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_media_files_org ON media_files(org_id);
CREATE INDEX idx_media_files_content ON media_files(content_item_id);
```

### Enrolment & Progress

```sql
-- Enrolment
CREATE TABLE enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    enrolled_by     UUID REFERENCES users(id),          -- null = self-enrolled
    enrollment_type VARCHAR(20) DEFAULT 'self',         -- 'self', 'manager', 'rule', 'admin'
    status          VARCHAR(20) DEFAULT 'active',       -- 'active', 'completed', 'withdrawn', 'expired'
    completed_at    TIMESTAMPTZ,
    withdrawn_at    TIMESTAMPTZ,
    due_date        DATE,                               -- compliance deadline
    UNIQUE(user_id, course_id)
);
CREATE INDEX idx_enrollments_user ON enrollments(user_id);
CREATE INDEX idx_enrollments_course ON enrollments(course_id);
CREATE INDEX idx_enrollments_status ON enrollments(status);

-- Per-content-item progress
CREATE TABLE content_progress (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    content_item_id UUID NOT NULL REFERENCES content_items(id),
    status          VARCHAR(20) DEFAULT 'not_started',  -- 'not_started', 'in_progress', 'completed'
    score           DECIMAL(5,2),                       -- percentage 0.00–100.00
    time_spent_seconds INTEGER DEFAULT 0,
    attempts        INTEGER DEFAULT 0,
    first_accessed_at TIMESTAMPTZ,
    last_accessed_at  TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    UNIQUE(user_id, content_item_id)
);
CREATE INDEX idx_content_progress_user ON content_progress(user_id);
CREATE INDEX idx_content_progress_item ON content_progress(content_item_id);

-- Course-level grade
CREATE TABLE course_grades (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    grade_percent   DECIMAL(5,2),                       -- 0.00–100.00
    letter_grade    VARCHAR(5),                         -- 'A', 'B+', 'Pass', etc.
    is_passing      BOOLEAN,
    graded_by       UUID REFERENCES users(id),          -- null = auto-graded
    graded_at       TIMESTAMPTZ,
    UNIQUE(user_id, course_id)
);
CREATE INDEX idx_course_grades_user ON course_grades(user_id);
CREATE INDEX idx_course_grades_course ON course_grades(course_id);
```

### Assessments & Quizzes

```sql
-- Quiz container
CREATE TABLE quizzes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id) ON DELETE CASCADE UNIQUE,
    time_limit_minutes INTEGER,
    max_attempts    INTEGER,                            -- null = unlimited
    passing_score   DECIMAL(5,2) DEFAULT 70.00,
    shuffle_questions BOOLEAN DEFAULT false,
    show_correct_answers BOOLEAN DEFAULT true,
    grading_policy  VARCHAR(20) DEFAULT 'highest',      -- 'highest', 'latest', 'average', 'first'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- QTI 3.0-aligned assessment items
CREATE TABLE assessment_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    quiz_id         UUID NOT NULL REFERENCES quizzes(id) ON DELETE CASCADE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    item_type       VARCHAR(50) NOT NULL,               -- 'multiple_choice', 'true_false', 'fill_blank', 'essay', 'matching', 'ordering', 'hotspot'
    question_text   TEXT NOT NULL,
    question_media_url TEXT,
    points          DECIMAL(5,2) DEFAULT 1.00,
    -- QTI 3.0 interoperability
    qti_identifier  VARCHAR(255),                       -- QTI item identifier for import/export
    qti_interaction_type VARCHAR(50),                   -- QTI interaction type mapping
    options         JSONB,                              -- answer options, correct answers, rubric
    -- Example options for multiple_choice:
    -- {"choices": [{"id": "a", "text": "Answer A", "is_correct": true}, ...], "feedback": {"correct": "...", "incorrect": "..."}}
    explanation     TEXT,                               -- shown after answering
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_assessment_items_quiz ON assessment_items(quiz_id);

-- Quiz attempts
CREATE TABLE quiz_attempts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    quiz_id         UUID NOT NULL REFERENCES quizzes(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    attempt_number  INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(20) DEFAULT 'in_progress',  -- 'in_progress', 'submitted', 'graded'
    score           DECIMAL(5,2),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    submitted_at    TIMESTAMPTZ,
    graded_at       TIMESTAMPTZ,
    time_spent_seconds INTEGER
);
CREATE INDEX idx_quiz_attempts_user_quiz ON quiz_attempts(user_id, quiz_id);

-- Individual question responses
CREATE TABLE quiz_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    attempt_id      UUID NOT NULL REFERENCES quiz_attempts(id) ON DELETE CASCADE,
    item_id         UUID NOT NULL REFERENCES assessment_items(id),
    response        JSONB NOT NULL,                     -- learner's answer
    is_correct      BOOLEAN,
    points_earned   DECIMAL(5,2),
    feedback        TEXT,                               -- auto-generated or instructor feedback
    responded_at    TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_quiz_responses_attempt ON quiz_responses(attempt_id);
```

### Certification & Compliance

```sql
-- Certification definitions
CREATE TABLE certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    validity_months INTEGER,                            -- null = never expires
    renewal_required BOOLEAN DEFAULT false,
    renewal_course_id UUID REFERENCES courses(id),      -- course required for renewal
    compliance_category VARCHAR(100),                   -- 'OSHA', 'HIPAA', 'GDPR', 'custom'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Courses required for a certification
CREATE TABLE certification_courses (
    certification_id UUID NOT NULL REFERENCES certifications(id) ON DELETE CASCADE,
    course_id       UUID NOT NULL REFERENCES courses(id),
    is_required     BOOLEAN DEFAULT true,               -- false = elective
    PRIMARY KEY (certification_id, course_id)
);

-- Learner certification records
CREATE TABLE user_certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    certification_id UUID NOT NULL REFERENCES certifications(id),
    status          VARCHAR(20) DEFAULT 'in_progress',  -- 'in_progress', 'certified', 'expired', 'revoked'
    certified_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    renewal_due_at  TIMESTAMPTZ,
    certificate_url TEXT,                               -- signed PDF or Open Badge URL
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_user_certs_user ON user_certifications(user_id);
CREATE INDEX idx_user_certs_status ON user_certifications(status);
CREATE INDEX idx_user_certs_expiry ON user_certifications(expires_at);

-- Open Badges 3.0 / Verifiable Credentials
CREATE TABLE badges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    image_url       TEXT,
    criteria_url    TEXT,
    -- Open Badges 3.0 fields
    ob_achievement_type VARCHAR(50),                    -- 'Badge', 'Certificate', 'MicroCredential'
    ob_criteria_narrative TEXT,
    alignment_target_name VARCHAR(255),                 -- e.g., ESCO skill name
    alignment_target_url TEXT,                          -- e.g., ESCO URI
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE badge_assertions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    badge_id        UUID NOT NULL REFERENCES badges(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    -- W3C Verifiable Credential fields
    vc_id           VARCHAR(500),                       -- VC identifier URI
    vc_issuance_date TIMESTAMPTZ NOT NULL DEFAULT now(),
    vc_expiration_date TIMESTAMPTZ,
    vc_proof        JSONB,                              -- digital signature / proof
    vc_credential_json JSONB,                           -- full VC JSON-LD document
    is_revoked      BOOLEAN DEFAULT false,
    revoked_at      TIMESTAMPTZ,
    revocation_reason TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_badge_assertions_user ON badge_assertions(user_id);
CREATE INDEX idx_badge_assertions_badge ON badge_assertions(badge_id);
```

### SCORM & xAPI Integration

```sql
-- SCORM content packages
CREATE TABLE scorm_packages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id) ON DELETE CASCADE UNIQUE,
    scorm_version   VARCHAR(20) NOT NULL,               -- '1.2', '2004_4th'
    manifest_data   JSONB,                              -- parsed imsmanifest.xml
    entry_point     TEXT,                               -- launch URL within package
    package_path    TEXT NOT NULL,                       -- storage path to unzipped package
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- SCORM learner attempt data (CMI elements)
CREATE TABLE scorm_attempts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scorm_package_id UUID NOT NULL REFERENCES scorm_packages(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    attempt_number  INTEGER NOT NULL DEFAULT 1,
    -- Core CMI elements
    lesson_status   VARCHAR(20),                        -- 'passed', 'completed', 'failed', 'incomplete', 'browsed', 'not attempted'
    completion_status VARCHAR(20),                      -- SCORM 2004: 'completed', 'incomplete', 'not attempted', 'unknown'
    success_status  VARCHAR(20),                        -- SCORM 2004: 'passed', 'failed', 'unknown'
    score_raw       DECIMAL(5,2),
    score_min       DECIMAL(5,2),
    score_max       DECIMAL(5,2),
    score_scaled    DECIMAL(5,4),                       -- SCORM 2004: -1.0 to 1.0
    total_time      VARCHAR(50),                        -- ISO 8601 duration
    session_time    VARCHAR(50),
    lesson_location VARCHAR(1000),                      -- bookmark
    suspend_data    TEXT,                               -- up to 64KB for SCORM 2004
    exit_type       VARCHAR(20),                        -- 'time-out', 'suspend', 'logout', ''
    entry_type      VARCHAR(20),                        -- 'ab-initio', 'resume', ''
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_accessed_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_scorm_attempts_user_pkg ON scorm_attempts(user_id, scorm_package_id);

-- xAPI statements (LRS-compatible storage)
CREATE TABLE xapi_statements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    statement_id    UUID NOT NULL UNIQUE,                -- xAPI statement id
    actor_ifi       VARCHAR(500) NOT NULL,               -- Inverse Functional Identifier (mbox, account, etc.)
    actor_name      VARCHAR(255),
    verb_id         VARCHAR(500) NOT NULL,               -- IRI e.g. 'http://adlnet.gov/expapi/verbs/completed'
    verb_display    VARCHAR(255),
    object_type     VARCHAR(50) DEFAULT 'Activity',      -- 'Activity', 'Agent', 'SubStatement', 'StatementRef'
    object_id       VARCHAR(500) NOT NULL,               -- Activity IRI
    object_name     VARCHAR(500),
    result_score_raw DECIMAL(10,2),
    result_score_scaled DECIMAL(5,4),
    result_success  BOOLEAN,
    result_completion BOOLEAN,
    result_duration VARCHAR(50),                         -- ISO 8601 duration
    context_registration UUID,                           -- xAPI registration (attempt grouping)
    context_platform VARCHAR(255),
    statement_json  JSONB NOT NULL,                      -- full xAPI statement for conformance
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    timestamp       TIMESTAMPTZ NOT NULL                 -- xAPI timestamp (when the event occurred)
);
CREATE INDEX idx_xapi_actor ON xapi_statements(actor_ifi);
CREATE INDEX idx_xapi_verb ON xapi_statements(verb_id);
CREATE INDEX idx_xapi_object ON xapi_statements(object_id);
CREATE INDEX idx_xapi_timestamp ON xapi_statements(timestamp);
CREATE INDEX idx_xapi_registration ON xapi_statements(context_registration);
CREATE INDEX idx_xapi_statement_json ON xapi_statements USING gin(statement_json);

-- cmi5 session management
CREATE TABLE cmi5_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    registration_id UUID NOT NULL,                       -- cmi5 registration
    session_id      UUID NOT NULL UNIQUE,
    -- cmi5 launch parameters
    fetch_url       TEXT,
    launch_mode     VARCHAR(20),                        -- 'Normal', 'Browse', 'Review'
    move_on         VARCHAR(20),                        -- 'Passed', 'Completed', 'CompletedAndPassed', 'CompletedOrPassed', 'NotApplicable'
    mastery_score   DECIMAL(5,4),
    -- Session state
    is_initialized  BOOLEAN DEFAULT false,
    is_terminated   BOOLEAN DEFAULT false,
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    terminated_at   TIMESTAMPTZ
);
CREATE INDEX idx_cmi5_user ON cmi5_sessions(user_id);
CREATE INDEX idx_cmi5_registration ON cmi5_sessions(registration_id);
```

### LTI 1.3 Integration

```sql
-- LTI 1.3 platform (our LMS is the platform)
CREATE TABLE lti_tools (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    -- Tool configuration (from dynamic registration or manual setup)
    client_id       VARCHAR(255) NOT NULL,
    issuer          VARCHAR(500) NOT NULL,
    auth_login_url  TEXT NOT NULL,                       -- OIDC auth endpoint
    auth_token_url  TEXT NOT NULL,                       -- OAuth 2.0 token endpoint
    jwks_url        TEXT NOT NULL,                       -- tool's public keys
    redirect_uris   TEXT[],
    -- LTI Advantage services
    supports_nrps   BOOLEAN DEFAULT false,               -- Names and Role Provisioning
    supports_deep_linking BOOLEAN DEFAULT false,
    supports_ags    BOOLEAN DEFAULT false,               -- Assignment and Grade Services
    -- Platform keys
    platform_public_key TEXT,
    platform_private_key TEXT,                           -- encrypted
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_lti_tools_org ON lti_tools(org_id);
CREATE INDEX idx_lti_tools_client ON lti_tools(client_id);

-- LTI deployments (tool deployed in specific course contexts)
CREATE TABLE lti_deployments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tool_id         UUID NOT NULL REFERENCES lti_tools(id) ON DELETE CASCADE,
    deployment_id   VARCHAR(255) NOT NULL,              -- LTI deployment_id
    course_id       UUID REFERENCES courses(id),        -- null = org-wide
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tool_id, deployment_id)
);

-- LTI resource links (content placements)
CREATE TABLE lti_resource_links (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deployment_id   UUID NOT NULL REFERENCES lti_deployments(id) ON DELETE CASCADE,
    content_item_id UUID NOT NULL REFERENCES content_items(id) ON DELETE CASCADE,
    resource_link_id VARCHAR(255) NOT NULL,
    title           VARCHAR(500),
    custom_params   JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Skills & Competency Framework

```sql
-- Skills taxonomy (ESCO / O*NET aligned)
CREATE TABLE skill_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES skill_categories(id),  -- adjacency list hierarchy
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    source          VARCHAR(20),                           -- 'esco', 'onet', 'custom'
    external_id     VARCHAR(255),                          -- ESCO concept URI or O*NET element ID
    level           INTEGER DEFAULT 0,                     -- depth in hierarchy
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_skill_categories_parent ON skill_categories(parent_id);
CREATE INDEX idx_skill_categories_source ON skill_categories(source, external_id);

-- Individual skills
CREATE TABLE skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id     UUID REFERENCES skill_categories(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    skill_type      VARCHAR(20) DEFAULT 'hard',            -- 'hard', 'soft', 'knowledge'
    source          VARCHAR(20),                           -- 'esco', 'onet', 'custom'
    external_id     VARCHAR(255),                          -- ESCO URI or O*NET code
    external_url    TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_skills_category ON skills(category_id);
CREATE INDEX idx_skills_source ON skills(source, external_id);

-- Skill prerequisites (directed graph via adjacency list)
CREATE TABLE skill_prerequisites (
    skill_id        UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    prerequisite_id UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    PRIMARY KEY (skill_id, prerequisite_id)
);

-- Course-to-skill alignment
CREATE TABLE course_skills (
    course_id       UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    skill_id        UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    proficiency_level VARCHAR(20) DEFAULT 'basic',         -- 'basic', 'intermediate', 'advanced', 'expert'
    PRIMARY KEY (course_id, skill_id)
);

-- Learner skill profile
CREATE TABLE user_skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    skill_id        UUID NOT NULL REFERENCES skills(id),
    proficiency_level VARCHAR(20),                         -- 'basic', 'intermediate', 'advanced', 'expert'
    assessed_at     TIMESTAMPTZ DEFAULT now(),
    source          VARCHAR(20) DEFAULT 'assessment',      -- 'assessment', 'manager', 'self', 'ai_inferred'
    confidence      DECIMAL(3,2),                          -- 0.00–1.00 AI confidence score
    UNIQUE(user_id, skill_id)
);
CREATE INDEX idx_user_skills_user ON user_skills(user_id);

-- Job roles and their required skills
CREATE TABLE job_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    external_id     VARCHAR(255),                          -- O*NET SOC code or ESCO occupation URI
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE job_role_skills (
    job_role_id     UUID NOT NULL REFERENCES job_roles(id) ON DELETE CASCADE,
    skill_id        UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    required_level  VARCHAR(20) DEFAULT 'intermediate',
    is_required     BOOLEAN DEFAULT true,
    PRIMARY KEY (job_role_id, skill_id)
);
```

### Analytics & Caliper

```sql
-- IMS Caliper 1.2 event storage
CREATE TABLE caliper_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sensor_id       VARCHAR(255) NOT NULL,
    event_type      VARCHAR(100) NOT NULL,               -- 'SessionEvent', 'AssessmentEvent', 'NavigationEvent', etc.
    action          VARCHAR(50) NOT NULL,                -- 'Started', 'Completed', 'Submitted', 'Paused', etc.
    metric_profile  VARCHAR(50),                        -- 'Session', 'Assessment', 'Grading', 'Media', 'Reading', 'ToolUse'
    actor_id        UUID REFERENCES users(id),
    object_type     VARCHAR(100),                       -- Caliper entity type
    object_id       VARCHAR(500),                       -- entity IRI
    target_id       VARCHAR(500),
    generated_id    VARCHAR(500),
    event_time      TIMESTAMPTZ NOT NULL,
    event_json      JSONB NOT NULL,                     -- full Caliper envelope
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_caliper_actor ON caliper_events(actor_id);
CREATE INDEX idx_caliper_type ON caliper_events(event_type, action);
CREATE INDEX idx_caliper_time ON caliper_events(event_time);
CREATE INDEX idx_caliper_profile ON caliper_events(metric_profile);

-- Aggregated analytics (materialised daily)
CREATE TABLE learning_analytics_daily (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    date            DATE NOT NULL,
    time_spent_seconds INTEGER DEFAULT 0,
    content_items_accessed INTEGER DEFAULT 0,
    content_items_completed INTEGER DEFAULT 0,
    quiz_attempts   INTEGER DEFAULT 0,
    average_score   DECIMAL(5,2),
    xapi_statements_count INTEGER DEFAULT 0,
    UNIQUE(user_id, course_id, date)
);
CREATE INDEX idx_analytics_daily_user ON learning_analytics_daily(user_id, date);
CREATE INDEX idx_analytics_daily_course ON learning_analytics_daily(course_id, date);
```

### Notifications & Reminders

```sql
CREATE TABLE notification_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    trigger_type    VARCHAR(50) NOT NULL,                -- 'cert_expiry', 'enrollment_due', 'inactivity', 'completion'
    trigger_config  JSONB NOT NULL,                     -- {"days_before": 30, "repeat_interval_days": 7}
    channel         VARCHAR(20) DEFAULT 'email',        -- 'email', 'in_app', 'both'
    template_subject VARCHAR(500),
    template_body   TEXT,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    rule_id         UUID REFERENCES notification_rules(id),
    channel         VARCHAR(20) NOT NULL,
    subject         VARCHAR(500),
    body            TEXT,
    is_read         BOOLEAN DEFAULT false,
    sent_at         TIMESTAMPTZ DEFAULT now(),
    read_at         TIMESTAMPTZ
);
CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);
```

### Enrolment Rules & Automation

```sql
-- Rule-based automatic enrolment
CREATE TABLE enrollment_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    course_id       UUID NOT NULL REFERENCES courses(id),
    rule_type       VARCHAR(20) NOT NULL,               -- 'department', 'role', 'hire_date', 'custom'
    conditions      JSONB NOT NULL,                     -- {"department_id": "...", "job_role_id": "..."}
    auto_enroll     BOOLEAN DEFAULT true,
    due_days_after_trigger INTEGER,                     -- compliance deadline in days
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- HRIS sync log
CREATE TABLE hris_sync_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    provider        VARCHAR(50) NOT NULL,               -- 'workday', 'sap_sf', 'bamboohr', 'api'
    sync_type       VARCHAR(20) NOT NULL,               -- 'full', 'incremental'
    status          VARCHAR(20) NOT NULL,               -- 'running', 'completed', 'failed'
    records_processed INTEGER DEFAULT 0,
    records_created INTEGER DEFAULT 0,
    records_updated INTEGER DEFAULT 0,
    errors          JSONB DEFAULT '[]',
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);
CREATE INDEX idx_hris_sync_org ON hris_sync_logs(org_id, started_at);
```

---

## Example Queries

### Recursive CTE for skill category hierarchy
```sql
WITH RECURSIVE skill_tree AS (
    SELECT id, name, parent_id, 0 AS depth
    FROM skill_categories
    WHERE parent_id IS NULL AND source = 'esco'
    UNION ALL
    SELECT sc.id, sc.name, sc.parent_id, st.depth + 1
    FROM skill_categories sc
    JOIN skill_tree st ON sc.parent_id = st.id
)
SELECT * FROM skill_tree ORDER BY depth, name;
```

### Skills gap analysis for a user and job role
```sql
SELECT
    jrs.job_role_id,
    s.name AS skill_name,
    jrs.required_level,
    COALESCE(us.proficiency_level, 'none') AS current_level,
    CASE
        WHEN us.proficiency_level IS NULL THEN 'missing'
        WHEN us.proficiency_level < jrs.required_level THEN 'gap'
        ELSE 'met'
    END AS gap_status
FROM job_role_skills jrs
JOIN skills s ON s.id = jrs.skill_id
LEFT JOIN user_skills us ON us.skill_id = jrs.skill_id AND us.user_id = $1
WHERE jrs.job_role_id = $2
ORDER BY gap_status, s.name;
```

### Compliance dashboard — certifications expiring within 30 days
```sql
SELECT
    u.display_name,
    u.email,
    c.name AS certification,
    uc.expires_at,
    uc.expires_at - CURRENT_DATE AS days_remaining
FROM user_certifications uc
JOIN users u ON u.id = uc.user_id
JOIN certifications c ON c.id = uc.certification_id
WHERE uc.status = 'certified'
  AND uc.expires_at BETWEEN now() AND now() + INTERVAL '30 days'
ORDER BY uc.expires_at;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenancy & Identity | 7 | organisations, users, roles, permissions, role_permissions, user_roles, identity_providers |
| Course Management | 5 | departments, courses, course_sections, content_items, content_metadata |
| Media | 1 | media_files |
| Enrolment & Progress | 3 | enrollments, content_progress, course_grades |
| Assessments | 4 | quizzes, assessment_items, quiz_attempts, quiz_responses |
| Certification & Badges | 5 | certifications, certification_courses, user_certifications, badges, badge_assertions |
| SCORM & xAPI | 4 | scorm_packages, scorm_attempts, xapi_statements, cmi5_sessions |
| LTI 1.3 | 3 | lti_tools, lti_deployments, lti_resource_links |
| Skills & Competency | 7 | skill_categories, skills, skill_prerequisites, course_skills, user_skills, job_roles, job_role_skills |
| Analytics | 2 | caliper_events, learning_analytics_daily |
| Notifications | 2 | notification_rules, notifications |
| Automation | 2 | enrollment_rules, hris_sync_logs |
| **Total** | **45** | Core tables; plugins/AI features would add more |

---

## Key Design Decisions

1. **UUID primary keys throughout** — enables distributed ID generation, cross-system references, and avoids sequential ID enumeration attacks.

2. **Tenant isolation via `org_id` foreign keys** — every user-facing table includes `org_id` and all queries must filter by it. This is the "pool" multi-tenant model; row-level security policies should be added to enforce this at the database level.

3. **Full xAPI statement JSON stored alongside normalised columns** — the `xapi_statements` table denormalises the most-queried fields (actor, verb, object, result) for fast filtering while preserving the complete JSON for LRS conformance testing and full-fidelity export.

4. **SCORM CMI elements stored as typed columns, not key-value pairs** — unlike Moodle's key-value approach, this model uses explicit columns for each CMI element, enabling direct SQL queries and type safety at the cost of requiring schema changes if new CMI elements emerge (unlikely given SCORM's maturity).

5. **Skills ontology as adjacency list** — categories form a tree via `parent_id`, skills link to categories, and skill prerequisites form a directed acyclic graph. This supports recursive CTE queries for hierarchy traversal without requiring a graph database.

6. **QTI 3.0 interoperability via `assessment_items`** — question definitions include QTI identifier and interaction type fields for bidirectional import/export, while the actual options and scoring are stored as JSONB for flexibility.

7. **Open Badges 3.0 as first-class entities** — `badge_assertions` stores the full W3C Verifiable Credential JSON alongside normalised fields, supporting both internal badge management and external credential verification.

8. **Caliper events separate from xAPI statements** — rather than trying to unify two different event models, each standard gets its own table, avoiding impedance mismatch and simplifying per-standard conformance.

9. **Aggregated analytics table for performance** — `learning_analytics_daily` is a materialised summary table, avoiding expensive real-time aggregation across millions of xAPI statements or Caliper events for dashboard queries.

10. **Content type flexibility via JSONB `config`** — the `content_items.config` column stores type-specific configuration (video embed URL, H5P parameters, LTI custom params) without requiring a separate table per content type.
