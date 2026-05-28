# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Learning Management System · Created: 2026-05-12

## Philosophy

This model combines a relational backbone for operational CRUD (courses, enrollments, assessments, compliance) with a property graph layer for the relationship-heavy parts of the LMS: skills ontology, prerequisite chains, adaptive learning paths, knowledge graphs, and competency mapping. The insight is that an AI-native LMS's most valuable features — adaptive path sequencing, skills gap analysis, competency-based progression, and content recommendation — are fundamentally graph problems that are awkward to express in relational SQL but natural in a graph model.

The relational tables handle what relational databases do best: transactional CRUD, foreign key integrity, aggregation, and standard reporting. The graph layer (implemented via dedicated `graph_nodes` and `graph_edges` tables in PostgreSQL, or optionally backed by Neo4j/Apache AGE for production deployments) handles what graphs do best: traversal queries, shortest-path algorithms, pattern matching, and relationship-centric analytics.

This pattern is used by LinkedIn (skills graph + relational member data), Coursera (knowledge graph for content recommendation), and modern skills-intelligence platforms like Lightcast and Gloat that map occupations, skills, and learning resources as interconnected graphs. The ESCO taxonomy itself is published as a SKOS (Simple Knowledge Organization System) graph, and O*NET's structure is inherently hierarchical/relational — both are natural fits for graph representation.

**Best for:** Teams building sophisticated AI-driven adaptive learning, skills graph automation, prerequisite chain validation, and knowledge-graph-powered content recommendation where traversal query performance is critical.

**Trade-offs:**
- (+) Natural representation of skills ontologies, prerequisite chains, and learner knowledge states
- (+) Graph traversal queries (shortest path, reachability, pattern matching) are orders of magnitude faster than recursive CTEs
- (+) AI/ML pipelines can consume graph embeddings for recommendation engines
- (+) Supports ESCO/O*NET taxonomies natively as SKOS-style concept schemes
- (+) Prerequisite validation and competency gap analysis are single graph queries
- (-) Two query paradigms (SQL + graph/Cypher) increases cognitive load for developers
- (-) Graph layer adds operational complexity (sync, consistency, indexing)
- (-) Fewer off-the-shelf ORM integrations for the graph portion
- (-) Graph database licensing costs if using Neo4j Enterprise (Apache AGE / PostgreSQL tables avoid this)
- (-) Risk of over-modelling simple relationships as graph edges when a foreign key would suffice

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ESCO | ESCO concepts (occupations, skills, qualifications) imported as graph nodes with SKOS relationships (broader/narrower/related) as edges |
| O*NET | O*NET knowledge, skills, abilities, and work activities modelled as graph nodes linked to occupation nodes |
| SCORM 2004 Sequencing | SCORM 2004 sequencing rules (prerequisites, pre/post-conditions) modelled as directed edges between content nodes |
| xAPI (Experience API) | xAPI activity trees modelled as graph hierarchies; statement actor-object relationships as edges |
| IMS LTI 1.3 | Tool-course-deployment relationships as graph edges for multi-tool integration visualisation |
| IEEE LOM | LOM relation category (isPartOf, isVersionOf, references) modelled as typed graph edges between content nodes |
| Open Badges 3.0 | Achievement-skill alignment as graph edges; badge prerequisite chains as directed paths |
| W3C SKOS | Skills taxonomy uses SKOS vocabulary (broader, narrower, related, exactMatch) for edge types |
| IMS Caliper 1.2 | Learning path traversal analytics derived from graph structure |

---

## Relational Tables (Operational CRUD)

### Core Platform

```sql
-- Standard relational tables for operational data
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

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    password_hash   VARCHAR(255),
    role            VARCHAR(20) DEFAULT 'learner',
    locale          VARCHAR(10) DEFAULT 'en',
    timezone        VARCHAR(50) DEFAULT 'UTC',
    is_active       BOOLEAN DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);
CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_users_email ON users(email);

-- RBAC
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID REFERENCES organisations(id),
    name            VARCHAR(100) NOT NULL,
    permissions     JSONB DEFAULT '[]',
    is_system_role  BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    scope_type      VARCHAR(50),
    scope_id        UUID,
    PRIMARY KEY (user_id, role_id, COALESCE(scope_type, ''), COALESCE(scope_id, '00000000-0000-0000-0000-000000000000'))
);
CREATE INDEX idx_user_roles_user ON user_roles(user_id);

-- Identity providers
CREATE TABLE identity_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    protocol        VARCHAR(20) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Courses & Content

```sql
CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    code            VARCHAR(50),
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    language        VARCHAR(10) DEFAULT 'en',
    difficulty_level VARCHAR(20),
    estimated_duration_minutes INTEGER,
    is_published    BOOLEAN DEFAULT false,
    is_self_paced   BOOLEAN DEFAULT true,
    metadata        JSONB DEFAULT '{}',                 -- IEEE LOM metadata
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_courses_org ON courses(org_id, is_published);

CREATE TABLE course_sections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id       UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    is_visible      BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_sections_course ON course_sections(course_id);

CREATE TABLE content_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id      UUID NOT NULL REFERENCES course_sections(id) ON DELETE CASCADE,
    content_type    VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    is_required     BOOLEAN DEFAULT true,
    is_visible      BOOLEAN DEFAULT true,
    config          JSONB DEFAULT '{}',
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_content_section ON content_items(section_id);

CREATE TABLE media_files (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    content_item_id UUID REFERENCES content_items(id),
    filename        VARCHAR(500) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    size_bytes      BIGINT NOT NULL,
    storage_path    TEXT NOT NULL,
    uploaded_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Enrollment, Progress & Assessment

```sql
CREATE TABLE enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    course_id       UUID NOT NULL REFERENCES courses(id),
    status          VARCHAR(20) DEFAULT 'active',
    enrollment_type VARCHAR(20) DEFAULT 'self',
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    enrolled_by     UUID REFERENCES users(id),
    completed_at    TIMESTAMPTZ,
    due_date        DATE,
    UNIQUE(user_id, course_id)
);
CREATE INDEX idx_enrollments_user ON enrollments(user_id);
CREATE INDEX idx_enrollments_course ON enrollments(course_id);

CREATE TABLE content_progress (
    user_id         UUID NOT NULL REFERENCES users(id),
    content_item_id UUID NOT NULL REFERENCES content_items(id),
    status          VARCHAR(20) DEFAULT 'not_started',
    score           DECIMAL(5,2),
    time_spent_seconds INTEGER DEFAULT 0,
    attempts        INTEGER DEFAULT 0,
    completed_at    TIMESTAMPTZ,
    last_accessed_at TIMESTAMPTZ,
    PRIMARY KEY (user_id, content_item_id)
);

CREATE TABLE quiz_attempts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    attempt_number  INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(20) DEFAULT 'in_progress',
    score           DECIMAL(5,2),
    time_spent_seconds INTEGER,
    responses       JSONB,
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    submitted_at    TIMESTAMPTZ,
    graded_at       TIMESTAMPTZ
);
CREATE INDEX idx_quiz_user ON quiz_attempts(user_id, content_item_id);

-- SCORM runtime state
CREATE TABLE scorm_attempts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    scorm_version   VARCHAR(20) NOT NULL,
    attempt_number  INTEGER DEFAULT 1,
    cmi_data        JSONB NOT NULL DEFAULT '{}',        -- all CMI elements as JSON
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_updated_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_scorm_user ON scorm_attempts(user_id, content_item_id);

-- xAPI statements
CREATE TABLE xapi_statements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    statement_id    UUID NOT NULL UNIQUE,
    statement_json  JSONB NOT NULL,
    actor_ifi       VARCHAR(500) NOT NULL,
    verb_id         VARCHAR(500) NOT NULL,
    object_id       VARCHAR(500) NOT NULL,
    timestamp       TIMESTAMPTZ NOT NULL,
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_xapi_actor ON xapi_statements(actor_ifi);
CREATE INDEX idx_xapi_verb ON xapi_statements(verb_id);
CREATE INDEX idx_xapi_object ON xapi_statements(object_id);
CREATE INDEX idx_xapi_time ON xapi_statements(timestamp);
```

### Certifications & Credentials

```sql
CREATE TABLE certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    validity_months INTEGER,
    compliance_category VARCHAR(100),
    config          JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    certification_id UUID NOT NULL REFERENCES certifications(id),
    status          VARCHAR(20) DEFAULT 'in_progress',
    certified_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    credential_json JSONB,                             -- Open Badge 3.0 / VC
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_user_certs_user ON user_certifications(user_id);
CREATE INDEX idx_user_certs_expiry ON user_certifications(expires_at);

-- Integrations
CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    integration_type VARCHAR(30) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Notifications
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    channel         VARCHAR(20) NOT NULL,
    subject         VARCHAR(500),
    body            TEXT,
    is_read         BOOLEAN DEFAULT false,
    sent_at         TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);

-- Audit log
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    actor_id        UUID,
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(50),
    resource_id     UUID,
    changes         JSONB,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_org ON audit_log(org_id, occurred_at);
```

---

## Graph Layer

The graph layer represents knowledge, skills, learning paths, and relationships as a property graph stored in PostgreSQL. For production deployments with millions of nodes, this can be backed by Neo4j or Apache AGE (a PostgreSQL extension that adds Cypher query support).

### Graph Schema

```sql
-- Graph nodes: every entity that participates in graph relationships
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    node_type       VARCHAR(50) NOT NULL,
    -- Node types:
    -- 'skill'            — a competency from ESCO, O*NET, or custom taxonomy
    -- 'skill_category'   — a grouping in the skills hierarchy
    -- 'occupation'       — a job role / occupation from ESCO or O*NET
    -- 'course'           — a course in the catalogue
    -- 'content_item'     — a specific piece of learning content
    -- 'learning_outcome' — a measurable learning outcome
    -- 'knowledge_concept'— a concept in the knowledge graph (e.g., "GDPR Article 17")
    -- 'badge'            — an Open Badge / credential definition
    -- 'certification'    — a certification program
    -- 'learner'          — a learner's position in the knowledge graph
    org_id          UUID,                               -- null for global taxonomy nodes (ESCO, O*NET)
    external_id     VARCHAR(500),                       -- ESCO URI, O*NET code, etc.
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    -- Flexible properties per node type
    properties      JSONB DEFAULT '{}' NOT NULL,
    -- Skill node example:
    -- {
    --   "source": "esco",
    --   "esco_uri": "http://data.europa.eu/esco/skill/abc123",
    --   "skill_type": "knowledge",
    --   "reuse_level": "sector-specific",
    --   "alt_labels": ["data protection", "privacy regulation"]
    -- }
    -- Knowledge concept example:
    -- {
    --   "domain": "data-privacy",
    --   "difficulty": 0.7,
    --   "bloom_level": "application",
    --   "estimated_mastery_time_minutes": 45
    -- }
    -- Learner node example:
    -- {
    --   "user_id": "user-uuid",
    --   "mastery_state": {
    --     "concept-uuid-1": {"level": 0.85, "last_assessed": "2026-05-01"},
    --     "concept-uuid-2": {"level": 0.42, "last_assessed": "2026-04-28"}
    --   }
    -- }
    -- Vector embedding for AI similarity search
    embedding       VECTOR(384),                        -- pgvector; for content/skill similarity
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_gn_type ON graph_nodes(node_type);
CREATE INDEX idx_gn_org ON graph_nodes(org_id);
CREATE INDEX idx_gn_external ON graph_nodes(external_id);
CREATE INDEX idx_gn_name ON graph_nodes USING gin(to_tsvector('english', name));
CREATE INDEX idx_gn_props ON graph_nodes USING gin(properties jsonb_path_ops);
-- Vector similarity index (requires pgvector extension)
-- CREATE INDEX idx_gn_embedding ON graph_nodes USING ivfflat(embedding vector_cosine_ops) WITH (lists = 100);

-- Graph edges: typed, directed, weighted relationships between nodes
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       VARCHAR(50) NOT NULL,
    -- Edge types (SKOS-aligned where applicable):
    -- Skills taxonomy:
    --   'broader'         — SKOS broader (child → parent in hierarchy)
    --   'narrower'        — SKOS narrower (parent → child)
    --   'related'         — SKOS related (non-hierarchical association)
    --   'exact_match'     — SKOS exactMatch (cross-taxonomy equivalence, e.g., ESCO ↔ O*NET)
    --   'close_match'     — SKOS closeMatch
    -- Learning structure:
    --   'prerequisite'    — source must be completed/mastered before target
    --   'teaches'         — course/content teaches a skill/concept
    --   'assesses'        — content item assesses a skill/concept
    --   'part_of'         — content is part of a course; skill is part of a category
    --   'version_of'      — content is a version of another content
    -- Career & roles:
    --   'requires_skill'  — occupation requires a skill at a given proficiency
    --   'optional_skill'  — occupation optionally benefits from a skill
    -- Learner state:
    --   'mastered'        — learner has mastered a concept
    --   'in_progress'     — learner is working on a concept
    --   'recommended'     — AI recommends this content/path to this learner
    -- Credentials:
    --   'earns_badge'     — completing this course/path earns this badge
    --   'aligned_to'      — badge is aligned to this skill/standard
    weight          DECIMAL(5,4) DEFAULT 1.0,           -- edge weight for path algorithms
    -- For prerequisite: minimum required score/proficiency
    -- For requires_skill: proficiency level as decimal (0.0–1.0)
    -- For teaches: strength of skill coverage (0.0–1.0)
    -- For recommended: AI confidence score
    properties      JSONB DEFAULT '{}',
    -- Prerequisite edge example:
    -- {
    --   "min_score": 70,
    --   "min_proficiency": "intermediate",
    --   "is_hard_prerequisite": true
    -- }
    -- requires_skill edge example:
    -- {
    --   "proficiency_level": "advanced",
    --   "source_framework": "esco",
    --   "importance": "essential"
    -- }
    -- recommended edge example:
    -- {
    --   "model_id": "adaptive-v2.3",
    --   "reason": "Score decline on related concepts",
    --   "expires_at": "2026-06-01"
    -- }
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(source_node_id, target_node_id, edge_type)
);
CREATE INDEX idx_ge_source ON graph_edges(source_node_id);
CREATE INDEX idx_ge_target ON graph_edges(target_node_id);
CREATE INDEX idx_ge_type ON graph_edges(edge_type);
CREATE INDEX idx_ge_source_type ON graph_edges(source_node_id, edge_type);
CREATE INDEX idx_ge_target_type ON graph_edges(target_node_id, edge_type);
CREATE INDEX idx_ge_weight ON graph_edges(weight);
CREATE INDEX idx_ge_props ON graph_edges USING gin(properties jsonb_path_ops);

-- Materialised path cache for frequently-traversed hierarchies
CREATE TABLE graph_paths (
    ancestor_id     UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    descendant_id   UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       VARCHAR(50) NOT NULL,               -- 'broader', 'prerequisite', 'part_of'
    depth           INTEGER NOT NULL,
    path_ids        UUID[] NOT NULL,                    -- ordered array of node IDs in the path
    PRIMARY KEY (ancestor_id, descendant_id, edge_type)
);
CREATE INDEX idx_gp_descendant ON graph_paths(descendant_id, edge_type);
CREATE INDEX idx_gp_depth ON graph_paths(edge_type, depth);
```

### Learner Knowledge State (Graph-Native)

```sql
-- Learner mastery state as graph relationships
-- Each learner has a 'learner' node connected to 'knowledge_concept' nodes
-- via 'mastered' or 'in_progress' edges with proficiency as weight

-- This view combines learner identity with their graph state
CREATE VIEW v_learner_knowledge AS
SELECT
    u.id AS user_id,
    u.display_name,
    ln.id AS learner_node_id,
    kc.id AS concept_node_id,
    kc.name AS concept_name,
    kc.properties->>'domain' AS domain,
    ge.edge_type AS mastery_status,
    ge.weight AS proficiency,
    ge.properties->>'last_assessed' AS last_assessed,
    ge.updated_at
FROM users u
JOIN graph_nodes ln ON ln.node_type = 'learner'
    AND ln.properties->>'user_id' = u.id::TEXT
JOIN graph_edges ge ON ge.source_node_id = ln.id
    AND ge.edge_type IN ('mastered', 'in_progress')
JOIN graph_nodes kc ON kc.id = ge.target_node_id
    AND kc.node_type = 'knowledge_concept';

-- Adaptive learning recommendations
CREATE TABLE learning_recommendations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    learner_node_id UUID NOT NULL REFERENCES graph_nodes(id),
    recommendation_type VARCHAR(30) NOT NULL,           -- 'next_content', 'remediation', 'skill_path', 'assessment'
    -- The recommended items as graph paths
    recommended_path UUID[] NOT NULL,                   -- ordered node IDs to traverse
    target_concept_id UUID REFERENCES graph_nodes(id),
    target_skill_id UUID REFERENCES graph_nodes(id),
    -- AI model metadata
    model_id        VARCHAR(100),
    model_version   VARCHAR(50),
    confidence      DECIMAL(3,2),
    explanation     TEXT,
    -- State
    status          VARCHAR(20) DEFAULT 'pending',      -- 'pending', 'accepted', 'rejected', 'completed'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    acted_on_at     TIMESTAMPTZ
);
CREATE INDEX idx_lr_user ON learning_recommendations(user_id, status);
```

---

## Example Graph Queries

### SQL: Find all prerequisite skills for a course (recursive CTE via graph tables)

```sql
-- Given a course, find all skills it teaches, then find all prerequisite
-- skills transitively (skills you must know before taking this course)
WITH RECURSIVE course_skills AS (
    -- Skills this course teaches
    SELECT ge.target_node_id AS skill_id, gn.name AS skill_name, 0 AS depth
    FROM graph_nodes cn
    JOIN graph_edges ge ON ge.source_node_id = cn.id AND ge.edge_type = 'teaches'
    JOIN graph_nodes gn ON gn.id = ge.target_node_id
    WHERE cn.node_type = 'course'
      AND cn.properties->>'course_id' = $1::TEXT
),
prereq_chain AS (
    -- Direct prerequisites of taught skills
    SELECT ge.source_node_id AS skill_id, gn.name AS skill_name, 1 AS depth
    FROM course_skills cs
    JOIN graph_edges ge ON ge.target_node_id = cs.skill_id AND ge.edge_type = 'prerequisite'
    JOIN graph_nodes gn ON gn.id = ge.source_node_id
    UNION ALL
    -- Transitive prerequisites
    SELECT ge.source_node_id, gn.name, pc.depth + 1
    FROM prereq_chain pc
    JOIN graph_edges ge ON ge.target_node_id = pc.skill_id AND ge.edge_type = 'prerequisite'
    JOIN graph_nodes gn ON gn.id = ge.source_node_id
    WHERE pc.depth < 10
)
SELECT DISTINCT skill_id, skill_name, MIN(depth) AS min_depth
FROM prereq_chain
ORDER BY min_depth, skill_name;
```

### SQL: Skills gap analysis using graph traversal

```sql
-- Find skills a learner is missing for a target occupation
SELECT
    s.name AS skill_name,
    s.properties->>'skill_type' AS skill_type,
    req.weight AS required_proficiency,
    COALESCE(has.weight, 0) AS current_proficiency,
    req.weight - COALESCE(has.weight, 0) AS gap
FROM graph_nodes occ
-- Skills required by the occupation
JOIN graph_edges req ON req.source_node_id = occ.id
    AND req.edge_type = 'requires_skill'
JOIN graph_nodes s ON s.id = req.target_node_id
-- Learner's current mastery
LEFT JOIN graph_edges has ON has.target_node_id = s.id
    AND has.edge_type = 'mastered'
    AND has.source_node_id = (
        SELECT id FROM graph_nodes
        WHERE node_type = 'learner'
          AND properties->>'user_id' = $1::TEXT
    )
WHERE occ.id = $2  -- target occupation node
  AND (has.weight IS NULL OR has.weight < req.weight)
ORDER BY gap DESC;
```

### SQL: Find shortest learning path between two skills

```sql
-- BFS to find the shortest path from current skill level to target skill
-- through 'teaches' and 'prerequisite' edges
WITH RECURSIVE path_search AS (
    -- Start from the target skill
    SELECT
        ge.source_node_id AS current_node,
        ge.target_node_id AS next_node,
        ARRAY[ge.source_node_id, ge.target_node_id] AS path,
        1 AS depth,
        ge.weight AS total_weight
    FROM graph_edges ge
    WHERE ge.target_node_id = $2  -- target skill node
      AND ge.edge_type IN ('teaches', 'prerequisite')
    UNION ALL
    SELECT
        ge.source_node_id,
        ps.current_node,
        ge.source_node_id || ps.path,
        ps.depth + 1,
        ps.total_weight + ge.weight
    FROM path_search ps
    JOIN graph_edges ge ON ge.target_node_id = ps.current_node
        AND ge.edge_type IN ('teaches', 'prerequisite')
    WHERE ps.depth < 8
      AND NOT ge.source_node_id = ANY(ps.path)  -- prevent cycles
)
SELECT
    path,
    depth,
    total_weight,
    ARRAY(
        SELECT gn.name FROM unnest(path) WITH ORDINALITY AS p(node_id, ord)
        JOIN graph_nodes gn ON gn.id = p.node_id
        ORDER BY p.ord
    ) AS path_names
FROM path_search
WHERE current_node = $1  -- start skill node
ORDER BY total_weight ASC
LIMIT 5;
```

### SQL: Content recommendation based on learner knowledge state

```sql
-- Find content items that teach concepts the learner hasn't mastered yet,
-- whose prerequisites the learner HAS mastered
WITH learner_mastered AS (
    SELECT ge.target_node_id AS concept_id, ge.weight AS proficiency
    FROM graph_nodes ln
    JOIN graph_edges ge ON ge.source_node_id = ln.id AND ge.edge_type = 'mastered'
    WHERE ln.node_type = 'learner' AND ln.properties->>'user_id' = $1::TEXT
),
unmastered_concepts AS (
    SELECT gn.id AS concept_id, gn.name, gn.properties->>'difficulty' AS difficulty
    FROM graph_nodes gn
    WHERE gn.node_type = 'knowledge_concept'
      AND gn.id NOT IN (SELECT concept_id FROM learner_mastered WHERE proficiency >= 0.8)
),
ready_to_learn AS (
    -- Concepts whose prerequisites are all mastered
    SELECT uc.concept_id, uc.name, uc.difficulty
    FROM unmastered_concepts uc
    WHERE NOT EXISTS (
        SELECT 1
        FROM graph_edges prereq
        WHERE prereq.target_node_id = uc.concept_id
          AND prereq.edge_type = 'prerequisite'
          AND prereq.source_node_id NOT IN (
              SELECT concept_id FROM learner_mastered WHERE proficiency >= 0.6
          )
    )
)
SELECT
    ci.id AS content_item_id,
    ci.title,
    ci.content_type,
    rtl.name AS teaches_concept,
    rtl.difficulty,
    teaches.weight AS coverage_strength
FROM ready_to_learn rtl
JOIN graph_edges teaches ON teaches.target_node_id = rtl.concept_id
    AND teaches.edge_type = 'teaches'
JOIN graph_nodes cn ON cn.id = teaches.source_node_id AND cn.node_type = 'content_item'
JOIN content_items ci ON ci.id = (cn.properties->>'content_item_id')::UUID
ORDER BY rtl.difficulty ASC, teaches.weight DESC
LIMIT 10;
```

### Cypher (for Neo4j/Apache AGE deployment): Adaptive path recommendation

```cypher
// Find a personalised learning path for a learner to reach a target skill
MATCH (learner:Learner {user_id: $userId})
MATCH (target:Skill {id: $targetSkillId})

// Find concepts the learner hasn't mastered
MATCH path = shortestPath((learner)-[:IN_PROGRESS|MASTERED*0..1]->(known:KnowledgeConcept)
  -[:PREREQUISITE*0..5]->(unknown:KnowledgeConcept)<-[:TEACHES]-(content:ContentItem)
  -[:TEACHES]->(target))
WHERE NOT (learner)-[:MASTERED {proficiency: 0.8}]->(unknown)

// Return the recommended path with content items
RETURN [node IN nodes(path) WHERE node:ContentItem | node.title] AS learning_path,
       length(path) AS steps,
       reduce(w = 0, r IN relationships(path) | w + r.weight) AS total_effort
ORDER BY total_effort ASC
LIMIT 3
```

---

## Graph Sync Infrastructure

```sql
-- Track sync state between relational entities and graph nodes
CREATE TABLE graph_sync_state (
    entity_type     VARCHAR(50) NOT NULL,               -- 'course', 'content_item', 'skill', 'user'
    entity_id       UUID NOT NULL,
    node_id         UUID NOT NULL REFERENCES graph_nodes(id),
    last_synced_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    sync_hash       VARCHAR(64),                        -- SHA-256 of entity state for change detection
    PRIMARY KEY (entity_type, entity_id)
);
CREATE INDEX idx_gs_node ON graph_sync_state(node_id);

-- Graph analytics cache (precomputed metrics)
CREATE TABLE graph_analytics (
    node_id         UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    metric_type     VARCHAR(50) NOT NULL,               -- 'pagerank', 'betweenness', 'degree', 'cluster_id'
    metric_value    DECIMAL(10,6),
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (node_id, metric_type)
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 4 | organisations, users, roles, user_roles |
| Identity | 1 | identity_providers |
| Courses & Content | 4 | courses, course_sections, content_items, media_files |
| Enrollment & Progress | 2 | enrollments, content_progress |
| Assessment | 1 | quiz_attempts |
| SCORM & xAPI | 2 | scorm_attempts, xapi_statements |
| Certifications | 3 | certifications, user_certifications, integrations |
| Notifications & Audit | 2 | notifications, audit_log |
| **Graph Layer** | **4** | **graph_nodes, graph_edges, graph_paths, graph_sync_state** |
| Graph Analytics | 1 | graph_analytics |
| AI Recommendations | 1 | learning_recommendations |
| **Total** | **25** | Relational CRUD + graph intelligence layer |

---

## Key Design Decisions

1. **Property graph in PostgreSQL tables** — the `graph_nodes` / `graph_edges` pattern avoids Neo4j licensing costs while keeping all data in one database. For production deployments needing sub-millisecond graph traversal at scale, the same schema can be mirrored to Neo4j or Apache AGE (a PostgreSQL extension adding Cypher support) without changing the relational tables.

2. **SKOS-aligned edge types** — the graph uses W3C SKOS vocabulary (broader, narrower, related, exactMatch, closeMatch) for taxonomy relationships. This means ESCO and O*NET data can be imported directly from their published SKOS distributions without mapping.

3. **Learner knowledge state as graph edges** — rather than storing learner skills in a flat table, each learner is a graph node connected to knowledge concept nodes via weighted edges. The edge weight represents proficiency (0.0–1.0), enabling graph traversal algorithms to find optimal learning paths.

4. **Vector embeddings on graph nodes** — `graph_nodes.embedding` stores a 384-dimensional vector (via pgvector) for semantic similarity search. This enables "find similar skills," "find content that covers related concepts," and AI-powered content recommendation without leaving the database.

5. **Materialised path cache** — `graph_paths` stores pre-computed transitive closures for frequently traversed hierarchies (skill taxonomy, prerequisite chains). This trades storage for query speed: instead of recursive CTEs at query time, path lookups are simple JOINs. The cache is rebuilt incrementally when edges change.

6. **Graph sync infrastructure** — `graph_sync_state` tracks which relational entities have corresponding graph nodes, enabling incremental synchronisation. When a course is updated in the relational tables, the sync process updates the corresponding graph node and its edges.

7. **Separation of concerns: CRUD vs. intelligence** — relational tables handle the operational LMS (enrollment, grading, compliance tracking). The graph layer handles the intelligence layer (adaptive paths, skills graphs, prerequisite validation). This separation means teams can build the MVP with relational-only features and add graph intelligence incrementally.

8. **AI recommendation as first-class entity** — `learning_recommendations` connects the AI output (recommended paths through the graph) to the learner identity (relational user), with full model metadata for EU AI Act transparency.

9. **Graph analytics cache** — pre-computed graph metrics (PageRank for concept importance, betweenness centrality for bottleneck detection, community detection for skill clusters) are cached in `graph_analytics`. These metrics feed into the adaptive learning engine without requiring expensive real-time graph computation.

10. **Content items as graph nodes AND relational rows** — content items exist in both the relational `content_items` table (for CRUD, enrollment, progress tracking) and as `graph_nodes` of type 'content_item' (for teaches/assesses relationships, prerequisite chains, and recommendation algorithms). The `graph_sync_state` table keeps them in sync.
