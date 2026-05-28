# Learning Management System -- Development Plan

> Project: Learning Management System (LMS) -- Candidate #79
> Created: 2026-05-25
> Status: Planning

---

## Technology Decisions

### Decision 1: Data Model -- Hybrid Relational + JSONB (Model 3) with Graph Extension (Model 4)

**Choice:** Start with the Hybrid Relational + JSONB model (Data Model Suggestion 3) for MVP through Phase 4. Introduce the Graph Layer (Data Model Suggestion 4) in Phase 5 when adaptive learning and skills intelligence features begin.

**Rationale:**
- Model 3's 21-table schema enables the fastest path to a working product. The unified `learning_records` table and `course_items` table eliminate dozens of tables from Model 1 without sacrificing standards compliance.
- JSONB columns absorb the variability inherent in SCORM suspend_data, xAPI statement payloads, LTI configuration, and per-organisation custom fields without schema migrations -- critical for multi-vertical deployment (corporate, academic, NGO).
- Model 1 (pure normalised) was rejected because its ~45-table count adds significant migration overhead during rapid iteration. Model 2 (event-sourced CQRS) was rejected for MVP because its eventual consistency model and event replay complexity require senior-level developers and increase time-to-first-feature by an estimated 40-60%.
- The graph layer from Model 4 is deferred, not abandoned. Skills ontology traversal, prerequisite chain validation, and adaptive path sequencing are fundamentally graph problems. Adding `graph_nodes` / `graph_edges` tables in Phase 5 is additive -- it does not require refactoring the relational tables.
- Model 4's pgvector embedding column on graph nodes enables semantic similarity search for content recommendation without a separate vector database.
- Audit logging from Model 3 (`audit_log` table) provides regulatory compliance without the operational complexity of full event sourcing. If temporal query requirements emerge later (EU AI Act, GDPR right to explanation), the audit log can be extended or replaced with event sourcing for specific aggregates.

### Decision 2: Backend Runtime -- Node.js (TypeScript) with NestJS

**Choice:** TypeScript on Node.js using the NestJS framework.

**Rationale:**
- NestJS provides a modular, testable architecture with built-in support for dependency injection, guards (RBAC), interceptors (audit logging), and microservice patterns -- all required for an enterprise LMS.
- TypeScript gives type safety across the full stack (shared types between API and frontend) and strong tooling for API contract validation (zod, class-validator).
- The xAPI and LTI 1.3 ecosystems have mature Node.js libraries (`xapi-js`, `ltijs`) that would require custom reimplementation in other languages.
- SCORM runtime API is JavaScript-native (the SCORM API adapter runs in the browser and communicates with a backend endpoint); a Node.js backend minimises impedance mismatch.
- NestJS's module system maps naturally to the bounded contexts of an LMS: CourseModule, EnrollmentModule, AssessmentModule, ScormModule, LtiModule, SkillsModule, AnalyticsModule.

### Decision 3: Database -- PostgreSQL 16+ with pgvector

**Choice:** PostgreSQL 16 as the sole database for MVP through Phase 4. Add pgvector extension in Phase 5 for embedding storage.

**Rationale:**
- PostgreSQL's JSONB support with GIN indexes, expression indexes, and `jsonb_path_ops` makes it the strongest single-database choice for the Hybrid JSONB model.
- Row-level security (RLS) policies enforce multi-tenant isolation at the database level without application-layer filtering on every query.
- pgvector (Phase 5) enables vector similarity search for content recommendation without adding a separate vector database to the deployment.
- PostgreSQL is the database used by Canvas (Instructure) and Open edX in production at scale, validating its suitability for LMS workloads.
- Avoids operational complexity of running multiple data stores (e.g., PostgreSQL + Neo4j + Redis) during MVP. Redis can be added for session caching and job queues when needed.

### Decision 4: Frontend -- Next.js (App Router) with React

**Choice:** Next.js 15+ with React, server components, and Tailwind CSS.

**Rationale:**
- Server-side rendering (SSR) improves first-contentful-paint for learner dashboard and course catalogue -- important for mobile and low-bandwidth field workers.
- App Router with React Server Components reduces client-side JavaScript bundle size for content-heavy pages (course viewer, reading materials).
- Next.js API routes can serve as a lightweight BFF (backend-for-frontend) layer for the learner-facing UI, while NestJS handles the core API.
- Tailwind CSS with a component library (shadcn/ui) enables WCAG 2.2 AA-compliant theming with minimal custom CSS.
- The same codebase can produce both the learner-facing and admin UIs via route groups.

### Decision 5: Content Standards Runtime -- SCORM Adapter + xAPI LRS + cmi5 Profile

**Choice:** Implement SCORM 1.2 and 2004 runtime adapters as client-side JavaScript libraries communicating with NestJS API endpoints. Implement a conformant xAPI LRS as a NestJS module. Implement cmi5 launch and session management on top of the xAPI LRS.

**Rationale:**
- SCORM runtime is a browser-side JavaScript API (window.API / window.API_1484_11); the adapter translates SCORM calls to REST API calls. This is the pattern used by every LMS.
- A conformant xAPI LRS built into the platform (rather than requiring an external LRS) reduces deployment complexity and enables direct querying of learning data for analytics and AI.
- cmi5 is implemented as a profile on top of xAPI, so supporting xAPI first makes cmi5 support incremental.

### Decision 6: Authentication -- Passport.js with SAML 2.0, OIDC, and Local Strategies

**Choice:** Passport.js integrated with NestJS guards for multi-strategy authentication.

**Rationale:**
- `passport-saml` and `passport-openidconnect` are the most battle-tested Node.js implementations for institutional SSO.
- SAML 2.0 is mandatory for higher-education buyers (Shibboleth federations) and government deployments.
- OIDC is required for LTI 1.3 platform-tool authentication and for corporate SSO (Azure AD / Google Workspace).
- Local email/password strategy serves SMBs and development/testing.

### Decision 7: AI Infrastructure -- LLM-agnostic via Provider Abstraction

**Choice:** Abstract AI capabilities behind a provider interface (LLMProvider, EmbeddingProvider) that can be backed by OpenAI, Anthropic, local models (Ollama/vLLM), or cloud-hosted open-weight models.

**Rationale:**
- Data sovereignty requirements (government, healthcare, finance) mandate the ability to run AI inference on-premises or in a private cloud without sending learner data to external APIs.
- An AI provider abstraction enables customers to choose their AI backend based on their security posture, budget, and regulatory environment.
- The EU AI Act requires documentation of which AI model produced a decision; the provider interface naturally captures model ID and version metadata.

### Decision 8: Licence -- AGPL-3.0

**Choice:** GNU Affero General Public License v3.0.

**Rationale:**
- AGPL-3.0 is the strongest copyleft licence for SaaS-delivered software, requiring that modifications to the platform be released as open source even when served over a network. This is the same licence used by Open edX and Canvas community edition.
- Prevents commercial competitors from forking the project, adding proprietary features, and offering a competing SaaS without contributing back.
- Enables a managed cloud offering under the same licence (the project itself can offer a hosted version).
- Compatible with a dual-licensing model if a commercial licence is needed for enterprise buyers who cannot accept AGPL.

---

## Project Structure

```
lms/
  packages/
    core/                     # Shared types, constants, utilities
      src/
        types/                # TypeScript interfaces shared between API and frontend
        constants/            # xAPI verbs, SCORM CMI elements, role permissions
        validators/           # Zod schemas for API payloads
    api/                      # NestJS backend
      src/
        modules/
          auth/               # Passport strategies, guards, JWT, SSO
          users/              # User CRUD, profile management, RBAC
          organisations/      # Multi-tenancy, settings, branding
          courses/            # Course CRUD, sections, content items
          content/            # Media upload, content type handlers
          enrollment/         # Enrollment engine, rules, automation
          assessment/         # Quiz engine, question types, grading
          scorm/              # SCORM 1.2/2004 runtime adapter API
          xapi/               # xAPI LRS (statement storage, query API)
          cmi5/               # cmi5 session management
          lti/                # LTI 1.3 platform (tool registration, launch, AGS)
          certifications/     # Certification tracking, expiry, renewal
          badges/             # Open Badges 3.0 issuance and verification
          skills/             # Skills taxonomy, course-skill alignment
          notifications/      # Email and in-app notification engine
          analytics/          # Aggregated reporting, analytics API
          hris/               # HRIS connector (Workday, SAP SF, BambooHR)
          ai/                 # AI provider abstraction, content generation, adaptive engine
          graph/              # Graph layer (Phase 5+)
        common/
          database/           # TypeORM/Drizzle config, migrations, RLS policies
          middleware/         # Tenant resolution, request logging
          interceptors/       # Audit log interceptor
          filters/            # Exception filters, error mapping
          decorators/         # @CurrentUser, @Permissions, @TenantId
        config/               # Environment configuration, feature flags
      test/
        unit/
        integration/
        e2e/
    web/                      # Next.js frontend
      src/
        app/
          (learner)/          # Learner-facing routes
            dashboard/
            courses/
            my-learning/
            certificates/
          (instructor)/       # Instructor-facing routes
            course-builder/
            gradebook/
            assessments/
          (admin)/            # Admin routes
            users/
            settings/
            reports/
            integrations/
          api/                # Next.js API routes (BFF)
        components/
          ui/                 # shadcn/ui base components
          course/             # Course viewer, content renderer
          assessment/         # Quiz player, question components
          scorm/              # SCORM player wrapper (iframe + adapter)
          dashboard/          # Charts, progress indicators
          admin/              # Admin-specific components
        lib/
          api-client/         # Typed API client for NestJS backend
          scorm-adapter/      # Client-side SCORM runtime adapter (JS)
        hooks/
        styles/
    db/                       # Database migrations, seeds, RLS policies
      migrations/
      seeds/
      policies/
  docker/
    docker-compose.yml        # PostgreSQL, Redis, MinIO (S3-compatible)
    Dockerfile.api
    Dockerfile.web
  docs/
    api/                      # OpenAPI 3.1 specification
    architecture/
    deployment/
  .github/
    workflows/
      ci.yml
      release.yml
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    |
    v
Phase 2: Course Delivery
    |
    v
Phase 3: Assessment & Compliance ------+
    |                                   |
    v                                   |
Phase 4: Content Standards (SCORM/xAPI) |
    |                                   |
    v                                   v
Phase 5: AI Content Authoring      Phase 6: Integrations (LTI, HRIS, SSO)
    |                                   |
    +-----------------------------------+
    |
    v
Phase 7: Adaptive Learning & Skills Graph
    |
    v
Phase 8: Analytics & Reporting
    |
    v
Phase 9: Mobile & Offline
    |
    v
Phase 10: Extended Enterprise & Multi-Tenancy Hardening
    |
    v
Phase 11: Credentials & Badges
    |
    v
Phase 12: Production Hardening & Compliance Certification
```

**Critical path:** Phases 1 -> 2 -> 3 -> 4 -> 7 (adaptive learning depends on SCORM/xAPI data flowing through the system).

**Parallelisable:** Phase 6 (Integrations) can run in parallel with Phases 4 and 5 if a second team is available. Phase 8 (Analytics) can overlap with Phase 7.

---

## Phase 1: Foundation (Weeks 1-4)

### Definition of Done
- A developer can register, log in, and access a dashboard. Multi-tenant organisation isolation is enforced at the database level. The API is documented via OpenAPI 3.1. CI pipeline runs unit and integration tests on every push.

### Task 1.1: Project Scaffolding and Monorepo Setup

**What:** Initialise the monorepo with Turborepo or Nx. Create the `core`, `api`, `web`, and `db` packages. Configure TypeScript, ESLint, Prettier, and shared tsconfig. Set up Docker Compose for PostgreSQL 16 and Redis.

**Design:**
```typescript
// packages/core/src/types/user.ts
export interface User {
  id: string;           // UUID
  orgId: string;
  email: string;
  displayName: string;
  role: 'learner' | 'instructor' | 'admin' | 'org_admin';
  isActive: boolean;
  profile: Record<string, unknown>;  // JSONB
  createdAt: Date;
  updatedAt: Date;
}

// turbo.json
{
  "pipeline": {
    "build": { "dependsOn": ["^build"] },
    "test": { "dependsOn": ["build"] },
    "lint": {},
    "dev": { "cache": false, "persistent": true }
  }
}
```

**Testing:**
- `npm run build` succeeds across all packages with zero errors.
- `docker compose up` starts PostgreSQL and Redis; health checks pass.
- `npm run lint` passes with zero warnings.
- TypeScript strict mode enabled; no `any` types in shared types.

### Task 1.2: Database Schema, Migrations, and Row-Level Security

**What:** Create the initial database migration for the core tables: `organisations`, `users`, `permissions`, `identity_providers`. Implement PostgreSQL row-level security (RLS) policies to enforce multi-tenant isolation. Seed the database with a default organisation and admin user.

**Design:**
```sql
-- migrations/001_foundation.sql

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    settings        JSONB DEFAULT '{}' NOT NULL,
    custom_fields   JSONB DEFAULT '{}',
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
    role            VARCHAR(20) DEFAULT 'learner',
    is_active       BOOLEAN DEFAULT true,
    profile         JSONB DEFAULT '{}' NOT NULL,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(org_id, email)
);

-- Row-level security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY users_tenant_isolation ON users
    USING (org_id = current_setting('app.current_org_id')::UUID);

-- Seed
INSERT INTO organisations (name, slug) VALUES ('Default Organisation', 'default');
```

**Testing:**
- Migration runs forward and backward (up/down) without errors.
- RLS policy test: Set `app.current_org_id` to Org A's ID, query users -- only Org A users returned. Insert a user with Org B's ID -- verify the RLS policy blocks it (or the query only returns Org A's data).
- Seed data creates the default org and admin user; admin can authenticate.
- `SELECT * FROM users` without setting `app.current_org_id` returns zero rows (RLS enforced).

### Task 1.3: NestJS API Skeleton with Auth Module

**What:** Scaffold the NestJS application with the AuthModule implementing local email/password authentication using Passport.js and JWT. Create registration, login, token refresh, and logout endpoints. Implement the TenantMiddleware that reads the org context from JWT claims and sets `app.current_org_id` on the database connection.

**Design:**
```typescript
// packages/api/src/modules/auth/auth.controller.ts
@Controller('auth')
export class AuthController {
  @Post('register')
  async register(@Body() dto: RegisterDto): Promise<{ user: User; token: string }> { ... }

  @Post('login')
  async login(@Body() dto: LoginDto): Promise<{ accessToken: string; refreshToken: string }> { ... }

  @Post('refresh')
  async refresh(@Body() dto: RefreshDto): Promise<{ accessToken: string }> { ... }

  @Post('logout')
  @UseGuards(JwtAuthGuard)
  async logout(@CurrentUser() user: User): Promise<void> { ... }
}

// packages/api/src/common/middleware/tenant.middleware.ts
@Injectable()
export class TenantMiddleware implements NestMiddleware {
  async use(req: Request, res: Response, next: NextFunction) {
    const orgId = req.user?.orgId;
    if (orgId) {
      await this.dataSource.query(`SET LOCAL app.current_org_id = '${orgId}'`);
    }
    next();
  }
}
```

**Testing:**
- `POST /auth/register` with valid payload returns 201 and a JWT containing `orgId` and `userId` claims.
- `POST /auth/register` with duplicate email returns 409 Conflict.
- `POST /auth/login` with valid credentials returns 200 with access and refresh tokens.
- `POST /auth/login` with invalid password returns 401 Unauthorized.
- `POST /auth/refresh` with valid refresh token returns new access token.
- `POST /auth/refresh` with expired refresh token returns 401.
- JWT tokens expire after configured TTL (e.g., 15 minutes for access, 7 days for refresh).
- TenantMiddleware sets `app.current_org_id` correctly -- verified by querying the database within the request context.

### Task 1.4: User and Organisation Management API

**What:** Implement CRUD endpoints for users and organisations. Implement role-based access control (RBAC) with the `@Permissions` decorator and `PermissionsGuard`. Implement user profile update (JSONB `profile` field).

**Design:**
```typescript
// packages/api/src/modules/users/users.controller.ts
@Controller('users')
@UseGuards(JwtAuthGuard, PermissionsGuard)
export class UsersController {
  @Get()
  @Permissions('users.list')
  async list(@Query() query: PaginationDto): Promise<PaginatedResponse<User>> { ... }

  @Get(':id')
  @Permissions('users.read')
  async findOne(@Param('id') id: string): Promise<User> { ... }

  @Patch(':id')
  @Permissions('users.update')
  async update(@Param('id') id: string, @Body() dto: UpdateUserDto): Promise<User> { ... }

  @Delete(':id')
  @Permissions('users.delete')
  async remove(@Param('id') id: string): Promise<void> { ... }
}
```

**Testing:**
- Admin can list all users in their org; learner cannot.
- Admin can create a user; the user is assigned to the admin's org automatically.
- Update user profile with JSONB data (department, job title); verify it persists and is queryable via `profile @> '{"department": "Engineering"}'`.
- Delete user sets `is_active = false` (soft delete); user no longer appears in list queries.
- Cross-tenant access denied: Admin from Org A cannot read/update users in Org B.
- Pagination returns correct page_size, total, and next_cursor values.

### Task 1.5: Next.js Frontend Skeleton with Auth Flow

**What:** Scaffold the Next.js application with App Router. Implement login and registration pages. Create the authenticated layout with sidebar navigation. Implement the API client with automatic token refresh and tenant context.

**Design:**
```typescript
// packages/web/src/lib/api-client/index.ts
class ApiClient {
  private baseUrl: string;
  private accessToken: string | null = null;

  async request<T>(method: string, path: string, body?: unknown): Promise<T> {
    const res = await fetch(`${this.baseUrl}${path}`, {
      method,
      headers: {
        'Content-Type': 'application/json',
        ...(this.accessToken ? { Authorization: `Bearer ${this.accessToken}` } : {}),
      },
      body: body ? JSON.stringify(body) : undefined,
    });
    if (res.status === 401) {
      await this.refreshToken();
      return this.request(method, path, body);  // retry once
    }
    if (!res.ok) throw new ApiError(res.status, await res.json());
    return res.json();
  }
}
```

**Testing:**
- `/login` page renders; submitting valid credentials redirects to `/dashboard`.
- `/register` page creates a new org and user; redirects to `/dashboard`.
- Unauthenticated access to `/dashboard` redirects to `/login`.
- Token refresh works transparently: expire the access token, make an API call, verify the client refreshes and retries.
- Sidebar navigation renders correct links based on user role (learner sees "My Learning"; admin sees "Users", "Settings").

### Task 1.6: CI/CD Pipeline

**What:** Create GitHub Actions workflows for CI (lint, type-check, test on every PR) and CD (build Docker images, push to registry on merge to main). Include database migration check in CI.

**Design:**
```yaml
# .github/workflows/ci.yml
name: CI
on: [pull_request]
jobs:
  lint-and-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck

  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_DB: lms_test, POSTGRES_USER: test, POSTGRES_PASSWORD: test }
        ports: ['5432:5432']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci
      - run: npm run db:migrate -- --env test
      - run: npm run test:unit
      - run: npm run test:integration
```

**Testing:**
- CI workflow runs on a test PR and passes all jobs.
- Intentionally failing lint rule triggers CI failure.
- Database migration runs in CI against ephemeral PostgreSQL container.
- Unit test coverage report is generated and uploaded as artifact.

---

## Phase 2: Course Delivery (Weeks 5-8)

### Definition of Done
- An instructor can create a course with sections and content items (text pages, uploaded documents, embedded video). A learner can enrol, navigate course content, and see their progress. The course builder provides a drag-and-drop interface for organising content.

### Task 2.1: Course CRUD API and Database Tables

**What:** Create the `courses` and `course_items` tables (using Model 3's unified table with `parent_id` hierarchy and `item_type` discriminator). Implement CRUD endpoints for courses, sections, and content items. Implement course publishing workflow (draft -> published -> archived).

**Design:**
```typescript
// packages/api/src/modules/courses/courses.controller.ts
@Controller('courses')
@UseGuards(JwtAuthGuard, PermissionsGuard)
export class CoursesController {
  @Post()
  @Permissions('course.create')
  async create(@Body() dto: CreateCourseDto, @CurrentUser() user: User): Promise<Course> { ... }

  @Get()
  async list(@Query() query: CourseFilterDto): Promise<PaginatedResponse<Course>> { ... }

  @Get(':id')
  async findOne(@Param('id') id: string): Promise<CourseWithStructure> { ... }

  @Patch(':id')
  @Permissions('course.update')
  async update(@Param('id') id: string, @Body() dto: UpdateCourseDto): Promise<Course> { ... }

  @Post(':id/publish')
  @Permissions('course.publish')
  async publish(@Param('id') id: string): Promise<Course> { ... }

  @Post(':courseId/items')
  @Permissions('course.update')
  async addItem(@Param('courseId') courseId: string, @Body() dto: CreateCourseItemDto): Promise<CourseItem> { ... }

  @Patch(':courseId/items/reorder')
  @Permissions('course.update')
  async reorderItems(@Param('courseId') courseId: string, @Body() dto: ReorderDto): Promise<void> { ... }
}
```

**Testing:**
- Create a course; verify it defaults to `is_published = false`.
- Add three sections with content items; verify `sort_order` is assigned correctly.
- Reorder sections; verify `sort_order` values update and the API returns items in the new order.
- Publish a course; verify `is_published = true`. Attempt to publish a course with zero content items; verify a 422 validation error.
- Learner can see published courses in the catalogue; draft courses are hidden.
- Course structure endpoint returns nested sections and content items as a tree.

### Task 2.2: Media Upload and Content Types

**What:** Implement file upload endpoint with S3-compatible storage (MinIO for development, S3/GCS for production). Support video, PDF, image, and document uploads. Implement content type handlers for: `page` (rich text), `video` (embed URL or uploaded file), `document` (uploaded PDF/DOCX).

**Design:**
```typescript
// packages/api/src/modules/content/content.service.ts
@Injectable()
export class ContentService {
  async uploadMedia(file: Express.Multer.File, orgId: string, userId: string): Promise<MediaFile> {
    const key = `${orgId}/${uuidv4()}/${file.originalname}`;
    await this.s3Client.putObject({ Bucket: this.bucket, Key: key, Body: file.buffer, ContentType: file.mimetype });
    return this.mediaRepo.save({
      orgId, filename: file.originalname, mimeType: file.mimetype,
      sizeBytes: file.size, storagePath: key, uploadedBy: userId,
    });
  }
}
```

**Testing:**
- Upload a 5 MB PDF; verify it is stored in MinIO/S3 and the `media_files` record is created.
- Upload a file exceeding the size limit (e.g., 500 MB); verify a 413 error is returned.
- Upload a file with a disallowed MIME type (e.g., `.exe`); verify a 422 error.
- Create a `page` content item with rich text HTML; verify it renders correctly in the frontend.
- Create a `video` content item with an embed URL; verify the player renders in the frontend.
- Create a `document` content item; verify the PDF viewer renders.

### Task 2.3: Enrollment Engine

**What:** Implement the enrollment API supporting self-enrollment, manager-assigned enrollment, and admin-assigned enrollment. Create the `enrollments` table. Implement enrollment status lifecycle: `active` -> `completed` | `withdrawn` | `expired`.

**Design:**
```typescript
// packages/api/src/modules/enrollment/enrollment.service.ts
@Injectable()
export class EnrollmentService {
  async enroll(userId: string, courseId: string, enrolledBy: string | null, type: EnrollmentType): Promise<Enrollment> {
    const course = await this.courseRepo.findOneOrFail(courseId);
    if (!course.isPublished) throw new BadRequestException('Cannot enrol in unpublished course');
    const existing = await this.enrollmentRepo.findOne({ where: { userId, courseId } });
    if (existing) throw new ConflictException('Already enrolled');
    return this.enrollmentRepo.save({
      userId, courseId, enrolledBy, enrollmentType: type, status: 'active',
    });
  }

  async withdraw(userId: string, courseId: string): Promise<void> { ... }

  async checkCompletion(userId: string, courseId: string): Promise<boolean> {
    // Check if all required content items are completed
    const requiredItems = await this.courseItemRepo.count({ where: { courseId, isRequired: true, itemType: Not('section') } });
    const completedItems = await this.learningRecordRepo.count({ where: { userId, courseId, recordType: 'progress', status: 'completed' } });
    return completedItems >= requiredItems;
  }
}
```

**Testing:**
- Self-enrol in a published course; verify enrollment record created with `type = 'self'`.
- Attempt to self-enrol in an unpublished course; verify 400 error.
- Attempt to enrol twice in the same course; verify 409 Conflict.
- Manager enrols a learner; verify `enrolled_by` is set to the manager's ID.
- Withdraw from a course; verify status changes to `withdrawn` and `withdrawn_at` is set.
- Complete all required items; verify `checkCompletion` returns true and enrollment status updates to `completed`.

### Task 2.4: Content Progress Tracking

**What:** Implement the `learning_records` table (from Model 3). Track learner progress per content item: first access, last access, time spent, completion status. Automatically update enrollment completion when all required items are done.

**Design:**
```typescript
// packages/api/src/modules/enrollment/progress.service.ts
@Injectable()
export class ProgressService {
  async recordAccess(userId: string, courseItemId: string): Promise<LearningRecord> {
    const existing = await this.recordRepo.findOne({
      where: { userId, courseItemId, recordType: 'progress' },
    });
    if (existing) {
      existing.data = { ...existing.data, last_accessed_at: new Date().toISOString() };
      if (existing.status === 'not_started') existing.status = 'in_progress';
      return this.recordRepo.save(existing);
    }
    return this.recordRepo.save({
      userId, courseItemId, courseId: await this.getCourseId(courseItemId),
      recordType: 'progress', status: 'in_progress',
      data: { first_accessed_at: new Date().toISOString(), last_accessed_at: new Date().toISOString() },
    });
  }

  async markComplete(userId: string, courseItemId: string): Promise<LearningRecord> { ... }
}
```

**Testing:**
- Access a content item for the first time; verify `learning_records` entry created with `status = 'in_progress'` and `first_accessed_at` set.
- Access the same item again; verify `last_accessed_at` is updated, no duplicate record created.
- Mark a content item as complete; verify `status = 'completed'` and `completed_at` set.
- Complete all required items in a course; verify enrollment status automatically updates to `completed`.
- Progress API returns percentage: `items_completed / items_required * 100`.

### Task 2.5: Learner Dashboard and Course Viewer (Frontend)

**What:** Build the learner dashboard showing enrolled courses with progress bars. Build the course viewer with sidebar navigation showing sections and content items with completion checkmarks. Implement the content renderer that displays the appropriate player based on content type.

**Design:**
```tsx
// packages/web/src/app/(learner)/courses/[courseId]/page.tsx
export default async function CourseViewerPage({ params }: { params: { courseId: string } }) {
  const course = await apiClient.getCourse(params.courseId);
  const progress = await apiClient.getCourseProgress(params.courseId);

  return (
    <div className="flex h-full">
      <CourseSidebar course={course} progress={progress} />
      <div className="flex-1 overflow-y-auto p-6">
        <ContentRenderer item={course.currentItem} />
      </div>
    </div>
  );
}

// packages/web/src/components/course/ContentRenderer.tsx
function ContentRenderer({ item }: { item: CourseItem }) {
  switch (item.itemType) {
    case 'page':    return <RichTextViewer html={item.contentData.html} />;
    case 'video':   return <VideoPlayer url={item.contentData.video_url} />;
    case 'document': return <PDFViewer url={item.contentData.document_url} />;
    default:        return <div>Unsupported content type: {item.itemType}</div>;
  }
}
```

**Testing:**
- Learner dashboard shows all enrolled courses with correct progress percentages.
- Course viewer sidebar shows sections and content items in the correct order.
- Clicking a content item loads the appropriate renderer (rich text, video player, PDF viewer).
- Completing a content item shows a checkmark in the sidebar.
- Completing all required items shows a "Course Complete" notification.
- Dashboard card shows 100% progress after course completion.

### Task 2.6: Course Builder (Instructor Frontend)

**What:** Build the instructor-facing course builder with drag-and-drop section and content item ordering. Implement inline editing for page content (rich text editor). Implement media upload flow for video and document content items.

**Design:**
```tsx
// packages/web/src/app/(instructor)/course-builder/[courseId]/page.tsx
// Uses @dnd-kit/sortable for drag-and-drop reordering
export default function CourseBuilderPage({ params }: { params: { courseId: string } }) {
  const { course, mutate } = useCourse(params.courseId);

  async function handleReorder(items: SortableItem[]) {
    await apiClient.reorderItems(params.courseId, items.map((i, idx) => ({ id: i.id, sortOrder: idx })));
    mutate();
  }

  return (
    <CourseBuilderLayout>
      <CourseSettingsPanel course={course} />
      <SortableSectionList sections={course.sections} onReorder={handleReorder}>
        {(section) => (
          <SortableContentList items={section.items} onReorder={handleReorder}>
            {(item) => <ContentItemCard item={item} />}
          </SortableContentList>
        )}
      </SortableSectionList>
      <AddContentButton courseId={course.id} />
    </CourseBuilderLayout>
  );
}
```

**Testing:**
- Instructor creates a new course; the builder opens with an empty structure.
- Add a section; it appears in the builder. Rename the section; the new name persists.
- Add a page content item; a rich text editor opens. Save content; verify it persists.
- Upload a video file; verify it appears in the content item list after upload completes.
- Drag a section to a new position; verify the order persists after page reload.
- Publish the course from the builder; verify the course appears in the learner catalogue.

---

## Phase 3: Assessment & Compliance (Weeks 9-12)

### Definition of Done
- Instructors can create quizzes with multiple question types. Learners can take quizzes with timed attempts and receive immediate feedback. Certification tracking with expiry and renewal reminders is operational. Compliance dashboards show team status.

### Task 3.1: Quiz Engine API

**What:** Implement quiz creation within the `course_items` table using `item_type = 'quiz'` and storing question definitions in `content_data` JSONB. Support question types: multiple choice, true/false, fill-in-the-blank, matching, ordering, and essay. Implement QTI 3.0-compatible question structure for future import/export.

**Design:**
```typescript
// Quiz content_data JSONB structure
interface QuizContentData {
  time_limit_minutes: number | null;
  max_attempts: number | null;
  passing_score: number;
  shuffle_questions: boolean;
  grading_policy: 'highest' | 'latest' | 'average' | 'first';
  show_correct_answers: boolean;
  questions: Array<{
    id: string;
    type: 'multiple_choice' | 'true_false' | 'fill_blank' | 'matching' | 'ordering' | 'essay';
    qti_interaction: string;    // QTI 3.0 interaction type for import/export
    text: string;
    media_url?: string;
    points: number;
    choices?: Array<{ id: string; text: string; correct: boolean }>;
    matching_pairs?: Array<{ left: string; right: string }>;
    ordering_items?: Array<{ id: string; text: string; correct_position: number }>;
    correct_answer?: string;    // for fill_blank
    feedback: { correct: string; incorrect: string };
    explanation?: string;
  }>;
}
```

**Testing:**
- Create a quiz with 5 multiple-choice questions; verify the JSONB structure is stored correctly.
- Create questions of each supported type; verify they validate against the schema.
- Retrieve quiz with questions; verify questions are returned in correct order.
- Verify `shuffle_questions = true` returns questions in randomised order (test with >20 requests, verify not all same order).
- Update a question; verify only that question's data changes.
- Delete a question from a quiz; verify it is removed from the `questions` array.

### Task 3.2: Quiz Attempt and Grading System

**What:** Implement quiz attempt lifecycle: start -> answer questions -> submit -> grade. Store attempts in `learning_records` with `record_type = 'quiz_attempt'`. Implement auto-grading for all objective question types. Support manual grading for essay questions.

**Design:**
```typescript
// packages/api/src/modules/assessment/assessment.service.ts
@Injectable()
export class AssessmentService {
  async startAttempt(userId: string, quizItemId: string): Promise<LearningRecord> {
    const quiz = await this.getQuizData(quizItemId);
    const attemptCount = await this.getAttemptCount(userId, quizItemId);
    if (quiz.max_attempts && attemptCount >= quiz.max_attempts) {
      throw new BadRequestException('Maximum attempts reached');
    }
    return this.recordRepo.save({
      userId, courseItemId: quizItemId, recordType: 'quiz_attempt', status: 'in_progress',
      data: { attempt_number: attemptCount + 1, started_at: new Date().toISOString(), responses: [] },
    });
  }

  async submitAttempt(attemptId: string, responses: QuizResponse[]): Promise<LearningRecord> {
    const attempt = await this.recordRepo.findOneOrFail(attemptId);
    const quiz = await this.getQuizData(attempt.courseItemId);
    const graded = this.gradeResponses(quiz.questions, responses);
    const score = (graded.totalPoints / graded.maxPoints) * 100;
    attempt.status = score >= quiz.passing_score ? 'passed' : 'failed';
    attempt.score = score;
    attempt.data = { ...attempt.data, responses: graded.responses, submitted_at: new Date().toISOString() };
    return this.recordRepo.save(attempt);
  }
}
```

**Testing:**
- Start a quiz attempt; verify `learning_records` entry with `status = 'in_progress'`.
- Submit responses; verify auto-grading assigns correct `points_earned` for each question.
- Score calculation: 8/10 correct = 80%; with `passing_score = 70`, verify `status = 'passed'`.
- Score calculation: 5/10 correct = 50%; with `passing_score = 70`, verify `status = 'failed'`.
- Attempt limit enforcement: set `max_attempts = 3`, complete 3 attempts, verify 4th attempt is rejected with 400.
- Grading policy `highest`: complete 3 attempts with scores 60, 80, 70; verify course grade records 80.
- Timer enforcement: start attempt, wait beyond `time_limit_minutes`, submit; verify attempt is auto-submitted or rejected.
- Essay question: submit text response; verify `status = 'pending_review'` until instructor grades.

### Task 3.3: Certification and Compliance Tracking

**What:** Create `certifications` and `user_certifications` tables. Implement certification definitions with validity periods, required courses, and compliance categories. Implement automatic certification award when all required courses are completed. Implement expiry tracking and renewal workflows.

**Design:**
```typescript
// packages/api/src/modules/certifications/certification.service.ts
@Injectable()
export class CertificationService {
  async checkAndAwardCertification(userId: string, courseId: string): Promise<void> {
    const certs = await this.certRepo.find(); // certifications requiring this course
    for (const cert of certs) {
      const requiredCourseIds = cert.config.required_course_ids || [];
      if (!requiredCourseIds.includes(courseId)) continue;
      const completedCourses = await this.enrollmentRepo.find({
        where: { userId, courseId: In(requiredCourseIds), status: 'completed' },
      });
      if (completedCourses.length === requiredCourseIds.length) {
        const expiresAt = cert.config.validity_months
          ? addMonths(new Date(), cert.config.validity_months) : null;
        await this.userCertRepo.save({
          userId, certificationId: cert.id, status: 'certified',
          certifiedAt: new Date(), expiresAt,
        });
      }
    }
  }

  @Cron(CronExpression.EVERY_DAY_AT_6AM)
  async checkExpiringCertifications(): Promise<void> {
    const expiring = await this.userCertRepo.find({
      where: { status: 'certified', expiresAt: LessThan(addDays(new Date(), 30)) },
    });
    for (const uc of expiring) {
      await this.notificationService.send(uc.userId, 'cert_expiry_reminder', { ... });
    }
  }
}
```

**Testing:**
- Define a certification requiring courses A and B, with 12-month validity.
- Complete course A only; verify no certification awarded.
- Complete course B; verify certification automatically awarded with `certified_at` and `expires_at` = 12 months from now.
- Verify expiry check cron job identifies certifications expiring within 30 days and sends notifications.
- Manually expire a certification; verify status changes to `expired`.
- Renew a certification by completing the renewal course; verify new `expires_at` is set.

### Task 3.4: Notification System

**What:** Implement the notification engine supporting email (via SendGrid/SES) and in-app notifications. Create `automation_rules` and `notifications` tables. Implement notification templates for: enrollment confirmation, quiz results, certification earned, certification expiring, course due date approaching.

**Design:**
```typescript
// packages/api/src/modules/notifications/notification.service.ts
@Injectable()
export class NotificationService {
  async send(userId: string, templateKey: string, data: Record<string, unknown>): Promise<void> {
    const template = this.templates.get(templateKey);
    const user = await this.userRepo.findOneOrFail(userId);
    const rendered = this.render(template, { ...data, user });
    // In-app notification
    await this.notificationRepo.save({
      userId, channel: 'in_app', subject: rendered.subject, body: rendered.body,
    });
    // Email notification (if user preferences allow)
    if (user.profile?.notification_preferences?.email !== false) {
      await this.emailService.send(user.email, rendered.subject, rendered.htmlBody);
    }
  }
}
```

**Testing:**
- Enrollment triggers an enrollment confirmation notification (in-app and email).
- Quiz submission triggers a results notification with score.
- Certification earned triggers a congratulatory notification.
- In-app notification appears in the notification bell; marking it read sets `read_at`.
- Email notification is sent via the configured provider (verify in test with mock).
- User with email notifications disabled receives only in-app notifications.

### Task 3.5: Manager and Compliance Dashboard (Frontend)

**What:** Build the manager dashboard showing direct reports' learning progress, certification status, and compliance deadlines. Implement red/amber/green status indicators. Build the compliance report view showing organisation-wide certification status by department.

**Design:**
```tsx
// packages/web/src/app/(admin)/reports/compliance/page.tsx
export default async function ComplianceDashboard() {
  const report = await apiClient.getComplianceReport();

  return (
    <div>
      <ComplianceOverviewCards
        certified={report.certifiedCount}
        expiringSoon={report.expiringSoonCount}
        expired={report.expiredCount}
        inProgress={report.inProgressCount}
      />
      <CertificationStatusTable
        certifications={report.certifications}
        columns={['user', 'certification', 'status', 'expiresAt', 'daysRemaining']}
        statusColors={{ certified: 'green', expiring: 'amber', expired: 'red' }}
      />
    </div>
  );
}
```

**Testing:**
- Manager sees only their direct reports (filtered by `profile.manager_id`).
- Status cards show correct counts: 10 certified, 3 expiring soon (< 30 days), 1 expired.
- Table rows are colour-coded: green for certified, amber for expiring within 30 days, red for expired.
- Filter by department shows only users in that department.
- Export to CSV downloads the compliance report data.
- Clicking a user row shows their detailed certification history.

### Task 3.6: Quiz Player Frontend

**What:** Build the quiz-taking interface with question rendering, timer display, navigation between questions, and results review. Support all question types defined in Task 3.1.

**Testing:**
- Quiz player renders questions correctly for each type (multiple choice shows radio buttons, matching shows drag-and-drop, etc.).
- Timer counts down and auto-submits when time expires.
- Navigation between questions preserves answers.
- Submitting the quiz shows results page with score, pass/fail status, and per-question feedback.
- Review mode (if `show_correct_answers = true`) highlights correct and incorrect answers with explanations.

---

## Phase 4: Content Standards -- SCORM and xAPI (Weeks 13-17)

### Definition of Done
- SCORM 1.2 and SCORM 2004 content packages can be uploaded, launched, and tracked. The LMS implements the SCORM runtime API. An xAPI-conformant LRS stores and queries learning activity statements. cmi5 launch and session management works on top of the xAPI LRS.

### Task 4.1: SCORM Package Upload and Manifest Parser

**What:** Implement SCORM package upload: accept a ZIP file, extract it to object storage, parse `imsmanifest.xml` to identify SCOs, entry points, and sequencing rules. Store package metadata in `course_items` with `item_type = 'scorm'`.

**Design:**
```typescript
// packages/api/src/modules/scorm/scorm.service.ts
@Injectable()
export class ScormService {
  async uploadPackage(file: Express.Multer.File, courseId: string, sectionId: string): Promise<CourseItem> {
    const tempDir = await this.extractZip(file.buffer);
    const manifest = await this.parseManifest(path.join(tempDir, 'imsmanifest.xml'));
    const storagePath = await this.uploadToStorage(tempDir, courseId);
    return this.courseItemRepo.save({
      courseId, sectionId, itemType: 'scorm', title: manifest.title,
      contentData: {
        scorm_version: manifest.version, // '1.2' or '2004_4th'
        entry_point: manifest.entryPoint,
        package_path: storagePath,
        manifest: manifest.raw,
        scos: manifest.scos,
      },
    });
  }
}
```

**Testing:**
- Upload a valid SCORM 1.2 package; verify manifest is parsed, entry point is identified, files are stored.
- Upload a valid SCORM 2004 package; verify sequencing rules are extracted.
- Upload an invalid ZIP (not a SCORM package -- missing imsmanifest.xml); verify 422 error.
- Upload a ZIP with nested SCOs; verify all SCOs are identified.
- SCORM package files are accessible via storage URL for iframe launch.

### Task 4.2: SCORM Runtime API (1.2 and 2004)

**What:** Implement the SCORM runtime API endpoints that the client-side SCORM adapter calls. For SCORM 1.2: `LMSInitialize`, `LMSGetValue`, `LMSSetValue`, `LMSCommit`, `LMSFinish`, `LMSGetLastError`. For SCORM 2004: `Initialize`, `GetValue`, `SetValue`, `Commit`, `Terminate`, `GetLastError`, `GetErrorString`, `GetDiagnostic`. Store CMI data in `learning_records` with `record_type = 'scorm_attempt'`.

**Design:**
```typescript
// packages/web/src/lib/scorm-adapter/ScormAdapter.ts
// This runs in the browser and is injected as window.API (1.2) or window.API_1484_11 (2004)
class ScormAdapter {
  private cmiData: Record<string, string> = {};
  private apiUrl: string;

  LMSInitialize(param: string): string {
    // POST /api/scorm/{itemId}/initialize
    this.cmiData = await this.api.post(`/scorm/${this.itemId}/initialize`);
    return 'true';
  }

  LMSGetValue(element: string): string {
    return this.cmiData[element] || '';
  }

  LMSSetValue(element: string, value: string): string {
    this.cmiData[element] = value;
    return 'true';
  }

  LMSCommit(param: string): string {
    // POST /api/scorm/{itemId}/commit  body: { cmi: this.cmiData }
    await this.api.post(`/scorm/${this.itemId}/commit`, { cmi: this.cmiData });
    return 'true';
  }

  LMSFinish(param: string): string {
    // POST /api/scorm/{itemId}/finish  body: { cmi: this.cmiData }
    await this.api.post(`/scorm/${this.itemId}/finish`, { cmi: this.cmiData });
    return 'true';
  }
}
```

**Testing:**
- Launch a SCORM 1.2 SCO in an iframe; verify `window.API` is available and `LMSInitialize` succeeds.
- SCO calls `LMSSetValue('cmi.core.lesson_status', 'completed')`; verify the value persists after `LMSCommit`.
- SCO calls `LMSFinish`; verify `learning_records` entry is created with full CMI state in JSONB.
- Resume a previously suspended SCORM session; verify `suspend_data` and `lesson_location` are restored.
- Launch a SCORM 2004 SCO; verify `window.API_1484_11` is available and all 2004 API methods work.
- SCORM 2004: set `cmi.completion_status` and `cmi.success_status` separately; verify both are stored.
- Error handling: `LMSGetValue` on an invalid element returns '' and sets error code 201.

### Task 4.3: xAPI Learning Record Store (LRS)

**What:** Implement an xAPI-conformant LRS as a NestJS module. Support the xAPI statement API: `PUT /statements` (single), `POST /statements` (batch), `GET /statements` (query with filtering). Store statements in `learning_records` with `record_type = 'xapi_statement'`. Implement statement validation against the xAPI specification.

**Design:**
```typescript
// packages/api/src/modules/xapi/xapi.controller.ts
@Controller('xapi')
export class XapiController {
  @Put('statements')
  async putStatement(@Query('statementId') statementId: string, @Body() statement: XapiStatement): Promise<void> {
    await this.xapiService.storeStatement({ ...statement, id: statementId });
  }

  @Post('statements')
  async postStatements(@Body() statements: XapiStatement[]): Promise<string[]> {
    return this.xapiService.storeStatements(statements);
  }

  @Get('statements')
  async getStatements(@Query() query: XapiQueryDto): Promise<XapiStatementResult> {
    // Supports: agent, verb, activity, registration, since, until, limit, ascending
    return this.xapiService.queryStatements(query);
  }
}
```

**Testing:**
- Store a valid xAPI statement via PUT; verify it is retrievable by statement ID.
- Store a batch of 10 statements via POST; verify all are stored and IDs returned.
- Store a statement with an invalid verb IRI; verify 400 validation error.
- Query by agent (mbox): returns only statements for that agent.
- Query by verb ID: returns only statements with that verb.
- Query by activity ID: returns only statements about that activity.
- Query by `since` and `until`: returns statements within the time range.
- Query with `limit = 5`: returns exactly 5 statements with a `more` URL for pagination.
- Voiding: store a voiding statement; verify the voided statement is excluded from default queries.

### Task 4.4: cmi5 Session Management

**What:** Implement cmi5 launch protocol on top of the xAPI LRS. Handle the cmi5 lifecycle: LMS generates launch URL with fetch URL and registration -> content fetches auth token -> content sends xAPI statements (Initialized, Completed, Passed, Failed, Terminated) -> LMS validates against cmi5 statement requirements.

**Design:**
```typescript
// packages/api/src/modules/cmi5/cmi5.service.ts
@Injectable()
export class Cmi5Service {
  async launchContent(userId: string, contentItemId: string): Promise<Cmi5LaunchData> {
    const registrationId = uuidv4();
    const sessionId = uuidv4();
    const fetchUrl = `${this.baseUrl}/cmi5/fetch/${sessionId}`;
    const launchUrl = new URL(contentData.launch_url);
    launchUrl.searchParams.set('fetch', fetchUrl);
    launchUrl.searchParams.set('endpoint', `${this.baseUrl}/xapi/`);
    launchUrl.searchParams.set('registration', registrationId);
    launchUrl.searchParams.set('activityId', contentData.activity_id);
    await this.sessionRepo.save({ sessionId, registrationId, userId, contentItemId, launchMode: 'Normal' });
    return { launchUrl: launchUrl.toString(), sessionId, registrationId };
  }

  @Get('fetch/:sessionId')
  async fetchAuthToken(@Param('sessionId') sessionId: string): Promise<{ 'auth-token': string }> {
    const session = await this.sessionRepo.findOneOrFail(sessionId);
    const token = await this.xapiService.generateToken(session.userId, session.registrationId);
    return { 'auth-token': token };
  }
}
```

**Testing:**
- Launch cmi5 content; verify the launch URL contains valid `fetch`, `endpoint`, `registration`, and `activityId` parameters.
- Content fetches auth token from the fetch URL; verify a valid bearer token is returned.
- Content sends `Initialized` xAPI statement; verify it is stored and session is marked as initialized.
- Content sends `Completed` and `Passed` statements; verify session status updates accordingly.
- Content sends `Terminated` statement; verify session is closed and progress is recorded.
- Attempt to send statements after `Terminated`; verify they are rejected.
- Verify cmi5-required statement properties (contextTemplate, registration) are present; reject non-conformant statements.

### Task 4.5: SCORM Player Frontend Component

**What:** Build the SCORM player React component that renders a SCORM package in an iframe, injects the appropriate SCORM adapter (`window.API` for 1.2, `window.API_1484_11` for 2004), and manages communication between the iframe and the LMS API.

**Testing:**
- SCORM 1.2 package launches in iframe; SCO communicates with the LMS via `window.API`.
- SCORM 2004 package launches in iframe; SCO communicates via `window.API_1484_11`.
- SCO completion is reflected in the learner's progress dashboard.
- Navigating away from the SCORM player triggers `LMSCommit` to save state.
- Returning to a suspended SCORM session restores the previous state.
- Full-screen mode works correctly.

---

## Phase 5: AI Content Authoring (Weeks 18-22)

### Definition of Done
- An instructor can generate a complete course structure (sections, pages, quizzes) from a competency description or uploaded document using AI. AI-generated content includes assessments calibrated to difficulty level. The AI provider is configurable (OpenAI, Anthropic, or local model).

### Task 5.1: AI Provider Abstraction Layer

**What:** Design and implement the AI provider interface supporting text generation, structured output, and embedding generation. Implement providers for OpenAI (GPT-4o), Anthropic (Claude), and local models (Ollama). Include model versioning metadata for EU AI Act transparency.

**Design:**
```typescript
// packages/api/src/modules/ai/providers/ai-provider.interface.ts
export interface AiProvider {
  readonly providerId: string;
  readonly modelId: string;
  readonly modelVersion: string;

  generateText(prompt: string, options?: GenerateOptions): Promise<AiTextResult>;
  generateStructured<T>(prompt: string, schema: ZodSchema<T>, options?: GenerateOptions): Promise<AiStructuredResult<T>>;
  generateEmbedding(text: string): Promise<number[]>;
}

export interface AiTextResult {
  text: string;
  modelId: string;
  modelVersion: string;
  tokensUsed: { input: number; output: number };
  latencyMs: number;
}

// packages/api/src/modules/ai/ai.module.ts
@Module({
  providers: [
    {
      provide: 'AI_PROVIDER',
      useFactory: (config: ConfigService) => {
        switch (config.get('AI_PROVIDER')) {
          case 'openai':    return new OpenAiProvider(config);
          case 'anthropic': return new AnthropicProvider(config);
          case 'ollama':    return new OllamaProvider(config);
          default:          throw new Error(`Unknown AI provider: ${config.get('AI_PROVIDER')}`);
        }
      },
      inject: [ConfigService],
    },
  ],
})
export class AiModule {}
```

**Testing:**
- Configure OpenAI provider; call `generateText`; verify response includes `modelId`, `modelVersion`, and `tokensUsed`.
- Configure Anthropic provider; call `generateStructured` with a Zod schema; verify response conforms to the schema.
- Configure Ollama provider; verify it connects to a local model endpoint.
- AI provider metadata (model ID, version) is attached to every AI-generated artefact for audit.
- Invalid provider configuration throws a clear error at startup.
- Rate limiting is applied per provider to prevent cost overruns.

### Task 5.2: AI Course Generation Engine

**What:** Implement the course generation pipeline: (1) Accept a competency description or uploaded document, (2) Generate a course outline (sections, learning objectives per section), (3) Generate content for each section (page text, key concepts), (4) Generate quiz questions per section calibrated to difficulty level. Output is a complete `CourseWithStructure` that can be reviewed and edited before publishing.

**Design:**
```typescript
// packages/api/src/modules/ai/course-generator.service.ts
@Injectable()
export class CourseGeneratorService {
  async generateCourse(input: CourseGenerationInput): Promise<GeneratedCourse> {
    // Step 1: Generate outline
    const outline = await this.aiProvider.generateStructured(
      this.buildOutlinePrompt(input), CourseOutlineSchema,
    );

    // Step 2: Generate content per section
    const sections = await Promise.all(
      outline.sections.map(section =>
        this.generateSectionContent(section, input.difficulty, input.language)
      )
    );

    // Step 3: Generate assessments per section
    const assessments = await Promise.all(
      outline.sections.map(section =>
        this.generateQuizQuestions(section, input.difficulty, input.questionsPerSection)
      )
    );

    // Step 4: Create draft course
    return this.courseService.createFromGenerated({
      title: outline.title,
      description: outline.description,
      sections: sections.map((s, i) => ({ ...s, quiz: assessments[i] })),
      metadata: {
        generated_by: this.aiProvider.modelId,
        generated_at: new Date().toISOString(),
        source: input.sourceType,
      },
    });
  }
}
```

**Testing:**
- Generate a course from the prompt "GDPR Data Protection Training for Healthcare Workers"; verify the output contains 4-8 sections with titles, content, and quiz questions.
- Generated quiz questions include correct answers and distractor explanations.
- Generated content difficulty matches the requested level (beginner vs. advanced).
- Upload a PDF document; verify the AI extracts key topics and generates sections covering them.
- Generated course is saved as draft (not published) for instructor review.
- AI model metadata (model ID, version, generation timestamp) is stored in the course metadata JSONB.
- Language parameter produces content in the specified language (test with English, Spanish, French).

### Task 5.3: AI Assessment Generation

**What:** Implement standalone assessment generation that creates quiz questions calibrated to a learner's performance history. Generate formative assessments (practice questions) that target weak areas identified from previous quiz attempts.

**Design:**
```typescript
// packages/api/src/modules/ai/assessment-generator.service.ts
@Injectable()
export class AssessmentGeneratorService {
  async generateFormativeAssessment(userId: string, courseId: string): Promise<QuizContentData> {
    const history = await this.getPerformanceHistory(userId, courseId);
    const weakTopics = this.identifyWeakTopics(history);
    const questions = await this.aiProvider.generateStructured(
      this.buildAssessmentPrompt(weakTopics, history.averageScore),
      QuizQuestionsSchema,
    );
    return {
      time_limit_minutes: null,
      max_attempts: null,
      passing_score: 0,       // formative -- no pass/fail
      questions: questions,
    };
  }
}
```

**Testing:**
- Learner scores 50% on a quiz about "Data Subject Rights"; generate a formative assessment; verify >60% of questions target that topic.
- Learner scores 95% on all topics; generate formative assessment; verify it includes advanced-difficulty questions.
- Generated questions do not duplicate previously asked questions (checked against quiz history).
- Each generated question has a valid `correct` answer and meaningful feedback.

### Task 5.4: AI Content Generation Frontend

**What:** Build the AI course generation UI: a form for entering a competency description or uploading a document, progress indicator during generation, and a review/edit interface for the generated course before publishing.

**Testing:**
- Instructor enters a competency description and clicks "Generate"; progress bar shows generation steps.
- Generated course outline appears in the course builder for review.
- Instructor can edit, delete, or reorder generated sections and questions before publishing.
- Instructor can regenerate individual sections or questions without regenerating the entire course.
- Clear attribution: generated content shows "AI-generated" label with model information.

---

## Phase 6: Integrations -- LTI, HRIS, SSO (Weeks 18-23)

*Note: This phase can run in parallel with Phase 5 if team capacity allows.*

### Definition of Done
- LTI 1.3 tools can be registered and launched from within courses. SAML 2.0 and OIDC SSO is operational. HRIS roster sync imports users from Workday, SAP SuccessFactors, or BambooHR via API.

### Task 6.1: LTI 1.3 Platform Implementation

**What:** Implement the LMS as an LTI 1.3 platform (tool consumer). Support dynamic tool registration, OIDC-based launch flow, and LTI Advantage services: Names and Role Provisioning (NRPS), Deep Linking 2.0, and Assignment and Grade Services (AGS). Use the `ltijs` library as the foundation.

**Design:**
```typescript
// packages/api/src/modules/lti/lti.module.ts
// Using ltijs (https://cvmcosta.me/ltijs/)
@Module({
  providers: [
    {
      provide: 'LTI_PROVIDER',
      useFactory: async () => {
        const lti = new Provider('LTI_KEY', {
          url: process.env.LTI_PLATFORM_URL,
          connection: { database: process.env.LTI_DB_URL },
          cookies: { secure: true, sameSite: 'None' },
        });
        await lti.deploy({ serverless: true });
        return lti;
      },
    },
    LtiService,
  ],
})
export class LtiModule {}
```

**Testing:**
- Register an LTI 1.3 tool via dynamic registration; verify `client_id`, JWKS URL, and redirect URIs are stored.
- Launch an LTI tool from a course; verify the OIDC login flow completes and the tool receives a valid ID token.
- LTI Advantage NRPS: tool requests the course roster; verify it receives the correct list of enrolled learners with roles.
- LTI Advantage Deep Linking: tool returns a deep link response; verify the linked content item is created in the course.
- LTI Advantage AGS: tool submits a grade; verify it updates the learner's score in `learning_records`.
- Cross-site cookies are configured correctly for iframe-based LTI launches.

### Task 6.2: SAML 2.0 SSO

**What:** Implement SAML 2.0 Service Provider (SP) using `passport-saml`. Support both SP-initiated and IdP-initiated login flows. Support attribute mapping to extract user email, display name, and department from SAML assertions. Store IdP configuration in the `identity_providers` table per organisation.

**Design:**
```typescript
// packages/api/src/modules/auth/strategies/saml.strategy.ts
@Injectable()
export class SamlStrategy extends PassportStrategy(Strategy, 'saml') {
  constructor(private readonly idpService: IdentityProviderService) {
    super({
      callbackUrl: `${process.env.APP_URL}/auth/saml/callback`,
      passReqToCallback: true,
    });
  }

  async validate(req: Request, profile: SamlProfile): Promise<User> {
    const idp = await this.idpService.findByEntityId(profile.issuer);
    const mapping = idp.config.attribute_mapping;
    const email = profile[mapping.email];
    let user = await this.userService.findByEmail(idp.orgId, email);
    if (!user) {
      user = await this.userService.create({
        orgId: idp.orgId, email,
        displayName: profile[mapping.display_name],
        profile: { department: profile[mapping.department] },
      });
    }
    return user;
  }
}
```

**Testing:**
- Configure a SAML IdP (use `saml-idp` mock for testing); initiate SP-initiated login; verify the browser redirects to the IdP login page.
- Complete SAML assertion; verify the user is created/updated in the LMS and a JWT session is established.
- IdP-initiated login works: IdP sends an unsolicited assertion to the ACS URL; verify the user is logged in.
- Attribute mapping: SAML assertion contains `urn:oid:0.9.2342.19200300.100.1.3` (email); verify it maps to `user.email`.
- User from Org A's IdP is assigned to Org A; user from Org B's IdP is assigned to Org B.
- Invalid SAML signature is rejected with 401.

### Task 6.3: OIDC SSO

**What:** Implement OpenID Connect authentication using `passport-openidconnect`. Support Google Workspace, Microsoft Entra ID, and generic OIDC providers. Share the same `identity_providers` table and user provisioning logic as SAML.

**Testing:**
- Configure an OIDC provider (Google Workspace); initiate login; verify redirect to Google sign-in.
- Complete OIDC flow; verify ID token is validated, user is created/matched, and JWT session is established.
- Test with Microsoft Entra ID (Azure AD) OIDC discovery URL; verify it works without manual endpoint configuration.
- User info claims (`email`, `name`, `preferred_username`) are mapped to user fields.

### Task 6.4: HRIS Roster Sync

**What:** Implement HRIS integration for automated user provisioning and deprovisioning. Support Workday, SAP SuccessFactors, and BambooHR via REST APIs. Implement scheduled sync (cron) and on-demand sync. Log sync operations in `audit_log`.

**Design:**
```typescript
// packages/api/src/modules/hris/hris.service.ts
@Injectable()
export class HrisService {
  @Cron(CronExpression.EVERY_DAY_AT_2AM)
  async scheduledSync(): Promise<void> {
    const integrations = await this.integrationRepo.find({
      where: { integrationType: 'hris', isActive: true },
    });
    for (const integration of integrations) {
      await this.syncOrg(integration);
    }
  }

  async syncOrg(integration: Integration): Promise<HrisSyncResult> {
    const provider = this.getProvider(integration.config.provider);
    const employees = await provider.fetchEmployees(integration.config);
    let created = 0, updated = 0, deactivated = 0;
    for (const emp of employees) {
      const mapped = this.mapFields(emp, integration.config.field_mapping);
      const existing = await this.userRepo.findOne({
        where: { orgId: integration.orgId, email: mapped.email },
      });
      if (existing) {
        await this.userRepo.update(existing.id, { profile: { ...existing.profile, ...mapped.profile } });
        updated++;
      } else {
        await this.userRepo.save({ orgId: integration.orgId, ...mapped });
        created++;
      }
    }
    // Deactivate users not in HRIS
    // ... (compare existing users with HRIS list)
    return { created, updated, deactivated };
  }
}
```

**Testing:**
- Mock Workday API returns 100 employees; sync creates 100 users in the correct organisation.
- Second sync with 1 new employee and 1 updated department; verify 1 created, 1 updated, 98 unchanged.
- Employee removed from HRIS; verify user is deactivated (not deleted) in the LMS.
- Field mapping: Workday's `Worker_ID` maps to `profile.employee_id`; verify it persists.
- Sync log records: start time, end time, records processed/created/updated, errors.
- Malformed API response is handled gracefully; error is logged, sync continues for remaining records.

---

## Phase 7: Adaptive Learning & Skills Graph (Weeks 23-28)

### Definition of Done
- The graph layer is operational with skills taxonomy imported from ESCO/O*NET. Courses are mapped to skills. Learner skill profiles are maintained. The adaptive engine recommends personalised learning paths based on quiz performance, content engagement, and skill gaps. AI decisions are logged for EU AI Act compliance.

### Task 7.1: Graph Layer Tables and ESCO/O*NET Import

**What:** Create the `graph_nodes`, `graph_edges`, `graph_paths`, and `graph_sync_state` tables from Data Model Suggestion 4. Install pgvector extension. Import ESCO skills taxonomy (concepts, broader/narrower/related relationships) and O*NET knowledge/skills/abilities as graph nodes and edges.

**Design:**
```sql
-- Migration: add graph layer
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    node_type       VARCHAR(50) NOT NULL,
    org_id          UUID,
    external_id     VARCHAR(500),
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    properties      JSONB DEFAULT '{}' NOT NULL,
    embedding       VECTOR(384),
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       VARCHAR(50) NOT NULL,
    weight          DECIMAL(5,4) DEFAULT 1.0,
    properties      JSONB DEFAULT '{}',
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(source_node_id, target_node_id, edge_type)
);
```

**Testing:**
- ESCO import: import the ESCO skills taxonomy; verify >13,000 skill concepts are created as graph nodes.
- ESCO relationships: verify `broader`/`narrower` edges form a valid tree (no cycles).
- O*NET import: import O*NET knowledge, skills, and abilities; verify nodes are created with correct `external_id` (SOC codes).
- Cross-taxonomy mapping: verify `exact_match` edges link equivalent ESCO and O*NET skills.
- Graph node count matches expected ESCO/O*NET counts.
- pgvector extension is installed and embedding column accepts 384-dimensional vectors.

### Task 7.2: Course-Skill Alignment and Skill Profile Management

**What:** Build the API for aligning courses to skills (creating `teaches` edges between course nodes and skill nodes in the graph). Build the learner skill profile API that maintains `mastered`/`in_progress` edges between learner nodes and skill/concept nodes. Implement AI-inferred skill assessment based on quiz performance.

**Design:**
```typescript
// packages/api/src/modules/skills/skills.service.ts
@Injectable()
export class SkillsService {
  async alignCourseToSkills(courseId: string, skillIds: string[], proficiencyLevels: Record<string, string>): Promise<void> {
    const courseNode = await this.getOrCreateCourseNode(courseId);
    for (const skillId of skillIds) {
      await this.graphEdgeRepo.save({
        sourceNodeId: courseNode.id, targetNodeId: skillId, edgeType: 'teaches',
        weight: this.proficiencyToWeight(proficiencyLevels[skillId]),
      });
    }
  }

  async updateLearnerSkillProfile(userId: string, courseId: string): Promise<void> {
    const learnerNode = await this.getOrCreateLearnerNode(userId);
    const courseSkills = await this.getCourseSkills(courseId);
    const performance = await this.getPerformanceData(userId, courseId);
    for (const skill of courseSkills) {
      const proficiency = this.calculateProficiency(performance, skill);
      await this.upsertEdge(learnerNode.id, skill.id, 'mastered', proficiency);
      await this.logAiDecision(userId, 'skill_assessment', { skillId: skill.id, proficiency });
    }
  }
}
```

**Testing:**
- Align a course to 3 skills; verify `teaches` edges are created with correct weights.
- Complete a course with 90% quiz scores; verify learner skill profile is updated with proficiency reflecting strong performance.
- Complete a course with 60% quiz scores; verify proficiency reflects weaker performance.
- AI decision log: verify every skill inference is recorded with model ID, input data, and output.
- Remove a course-skill alignment; verify the `teaches` edge is deactivated.

### Task 7.3: Adaptive Learning Path Engine

**What:** Implement the adaptive learning engine that recommends personalised learning paths based on: (1) learner's current skill profile (graph edges), (2) target role or certification requirements, (3) recent quiz performance trends, (4) content engagement signals. Store recommendations in `learning_recommendations` table with full AI audit metadata.

**Design:**
```typescript
// packages/api/src/modules/ai/adaptive-engine.service.ts
@Injectable()
export class AdaptiveEngineService {
  async recommendPath(userId: string, targetSkillId: string): Promise<LearningRecommendation> {
    const learnerNode = await this.getLearnerNode(userId);
    const gaps = await this.findSkillGaps(learnerNode.id, targetSkillId);
    const candidateCourses = await this.findCoursesTeachingSkills(gaps.map(g => g.skillId));
    const rankedPath = await this.rankAndSequence(candidateCourses, gaps, learnerNode);
    const recommendation = await this.recommendationRepo.save({
      userId, learnerNodeId: learnerNode.id,
      recommendationType: 'skill_path', targetSkillId,
      recommendedPath: rankedPath.map(c => c.nodeId),
      modelId: this.aiProvider.modelId, modelVersion: this.aiProvider.modelVersion,
      confidence: rankedPath.confidence,
      explanation: rankedPath.explanation,
    });
    await this.auditService.logAiDecision({
      userId, decisionType: 'learning_path_recommendation',
      modelId: this.aiProvider.modelId, input: { gaps, candidateCourses: candidateCourses.length },
      output: { pathLength: rankedPath.length, confidence: rankedPath.confidence },
      explanation: rankedPath.explanation,
    });
    return recommendation;
  }
}
```

**Testing:**
- Learner has proficiency 0.3 in "Data Privacy" and 0.8 in "Data Security"; target is "Data Protection Officer" role requiring 0.9 in both; verify recommended path prioritises "Data Privacy" courses.
- Recommended path respects prerequisite chains: if Course B requires Course A, Course A appears before Course B.
- AI audit log contains the decision with model ID, version, input features, output path, confidence score, and human-readable explanation.
- Learner accepts a recommendation; verify status changes to `accepted`.
- Learner completes the recommended path; verify skill profile is updated and recommendation status is `completed`.

### Task 7.4: Skills Gap Analysis API and Dashboard

**What:** Build the skills gap analysis API that compares a learner's skill profile against a target job role's requirements and returns the gaps with recommended courses. Build the frontend dashboard showing the skills radar chart and recommended learning path.

**Testing:**
- Skills gap analysis for "Registered Nurse" role shows 3 missing skills and 2 skills below required proficiency.
- Each gap includes recommended courses sorted by relevance.
- Radar chart correctly renders the learner's current proficiency vs. required proficiency per skill.
- Recommended path card shows course titles with estimated time and skill coverage.
- Manager can view skills gap analysis for their direct reports.

---

## Phase 8: Analytics & Reporting (Weeks 27-30)

### Definition of Done
- Pre-aggregated analytics dashboards show learning activity, course effectiveness, and compliance status. A reporting API enables downstream data warehouse integration. IMS Caliper sensor events are emitted for compatible analytics pipelines. Natural-language analytics querying is available for L&D managers.

### Task 8.1: Analytics Aggregation Pipeline

**What:** Implement the daily analytics aggregation job that materialises summary metrics from `learning_records` into `analytics_summary`. Support aggregation dimensions: per-user-per-course, per-course (org-wide), per-department, per-organisation. Implement incremental aggregation (only process new records since last run).

**Testing:**
- Run aggregation job; verify `analytics_summary` contains correct metrics for each user-course combination.
- Metrics include: time_spent_seconds, content_accessed, content_completed, quiz_attempts, average_score.
- Incremental: add new learning records, re-run; verify only new records are processed.
- Department-level aggregation: verify metrics are correctly summed across users in the department.

### Task 8.2: IMS Caliper 1.2 Sensor Emission

**What:** Implement Caliper event emission for key learning activities: Session (login/logout), Navigation (course access), Assessment (quiz start/submit/grade), Media (video play/pause/complete). Emit events to a configurable Caliper endpoint.

**Testing:**
- Learner logs in; verify a Caliper `SessionEvent` with action `LoggedIn` is emitted.
- Learner starts a quiz; verify a Caliper `AssessmentEvent` with action `Started` is emitted.
- Learner plays a video; verify a Caliper `MediaEvent` with action `Started` is emitted.
- Caliper events conform to the Caliper 1.2 JSON-LD envelope format.
- Events are routed to the configured endpoint (test with a mock HTTP receiver).

### Task 8.3: Reporting API

**What:** Implement a REST API for querying analytics data with filtering, grouping, and date range parameters. Publish the API as an OpenAPI 3.1 specification. Support export to CSV and JSON. Enable API key authentication for machine-to-machine access (data warehouse connectors).

**Testing:**
- `GET /api/reports/course-completion?courseId=X&from=2026-01-01&to=2026-06-01` returns completion rate, average score, and time spent.
- `GET /api/reports/learner-activity?userId=X` returns daily activity summary.
- CSV export matches the JSON response data.
- API key authentication works for external data warehouse connectors.

### Task 8.4: Analytics Dashboard Frontend

**What:** Build the analytics dashboard with charts: course completion rates (bar chart), learner activity over time (line chart), quiz score distribution (histogram), compliance status (pie chart). Use a charting library (Recharts or Chart.js).

**Testing:**
- Course completion bar chart shows correct rates for top 10 courses.
- Learner activity line chart shows daily active learners over the selected date range.
- Date range picker filters all charts correctly.
- Dashboard loads within 2 seconds with 10,000+ learning records.

### Task 8.5: Natural Language Analytics Querying

**What:** Implement an AI-powered analytics query interface where L&D managers can ask questions in natural language (e.g., "How many people completed GDPR training last month?" or "Which department has the lowest compliance rate?"). The AI translates the question to an analytics API query and presents the results.

**Testing:**
- Query: "How many learners completed GDPR training in May?"; verify the response matches the actual count from the database.
- Query: "Show me the compliance rate by department"; verify a table is returned with department names and rates.
- Query with ambiguous terms: "What's our pass rate?"; verify the AI asks for clarification (which course? which time period?).
- All queries are logged with the AI model metadata for audit.

---

## Phase 9: Mobile & Offline (Weeks 29-32)

### Definition of Done
- The web application is fully mobile-responsive and functions as a PWA. Learners can download course content for offline access and sync progress when reconnected. Push notifications work on mobile devices.

### Task 9.1: Progressive Web App (PWA) Configuration

**What:** Configure Next.js as a PWA with service worker, manifest.json, and offline fallback pages. Implement responsive layouts for all learner-facing pages.

**Testing:**
- "Add to Home Screen" prompt appears on mobile Chrome/Safari.
- Application launches from home screen in standalone mode.
- All learner pages render correctly on 375px (mobile), 768px (tablet), and 1280px (desktop) viewports.
- WCAG 2.2 AA: touch targets are at least 24x24px; text is readable without zooming.

### Task 9.2: Offline Content Download and Sync

**What:** Implement content download using service worker cache. Learners can mark courses for offline access. Downloaded content (videos, documents, pages) is stored in IndexedDB/Cache API. Progress made offline is queued and synced when connectivity is restored.

**Testing:**
- Mark a course for offline; verify all content items are cached (service worker cache or IndexedDB).
- Disconnect network; navigate the course; verify content renders from cache.
- Complete a content item offline; verify progress is queued locally.
- Reconnect network; verify queued progress syncs to the server.
- Conflict resolution: progress made offline and online is merged correctly.

### Task 9.3: Push Notifications

**What:** Implement web push notifications for: certification expiry reminders, enrollment due dates, new course assignments, quiz results.

**Testing:**
- Subscribe to push notifications; verify the browser permission prompt appears.
- Receive a push notification for a certification expiring in 7 days; clicking it navigates to the certification details page.
- Notification preferences: disable quiz result notifications; verify they are no longer sent.

---

## Phase 10: Extended Enterprise & Multi-Tenancy Hardening (Weeks 31-34)

### Definition of Done
- An organisation can create separate branded learner portals for customers, partners, or contractors. Each portal has its own catalogue, branding, and user base while sharing the same course library. Multi-tenant isolation is hardened with penetration testing.

### Task 10.1: Extended Enterprise Portals

**What:** Implement sub-tenant portals within an organisation. Each portal has: custom domain/subdomain, logo and colour theme, filtered course catalogue, separate user registration. Portal users are scoped to their portal; org admins can see all portals.

**Testing:**
- Create a portal "Partner Training" with a custom logo and colour scheme.
- Assign 3 courses to the portal catalogue; verify portal learners see only those 3 courses.
- Register a user on the portal; verify they are scoped to the portal and cannot access the main org catalogue.
- Org admin sees all portals and can manage courses across them.
- Custom domain (partner.example.com) resolves to the portal with correct branding.

### Task 10.2: Multi-Tenant Security Hardening

**What:** Conduct a security review of multi-tenant isolation. Verify RLS policies on all tables. Implement penetration testing scenarios for cross-tenant data access. Add rate limiting, input validation hardening, and OWASP ASVS Level 2 controls.

**Testing:**
- Attempt to access Org B's users from Org A's admin session; verify 403 or empty result.
- Attempt SQL injection via search parameters; verify input sanitisation blocks it.
- Attempt to guess user IDs (UUID enumeration); verify no information leakage.
- Rate limiting: 100 API calls per minute per user; verify 429 response after limit exceeded.
- OWASP ASVS Level 2 checklist reviewed and documented.

---

## Phase 11: Credentials & Badges (Weeks 33-36)

### Definition of Done
- The LMS issues Open Badges 3.0-compliant digital credentials as W3C Verifiable Credentials. Badges are cryptographically signed and verifiable by third parties. Badge criteria are linked to course completion and skill proficiency.

### Task 11.1: Open Badges 3.0 Issuance

**What:** Implement badge definition, criteria mapping, and issuance. Generate W3C Verifiable Credential JSON-LD documents signed with the organisation's key pair. Store issued credentials in the `credentials` table. Implement `did:web` DID method for institutional issuance.

**Design:**
```typescript
// packages/api/src/modules/badges/badge-issuer.service.ts
@Injectable()
export class BadgeIssuerService {
  async issueBadge(userId: string, badgeDefinitionId: string): Promise<Credential> {
    const badge = await this.badgeDefRepo.findOneOrFail(badgeDefinitionId);
    const user = await this.userRepo.findOneOrFail(userId);
    const vc = this.buildVerifiableCredential(badge, user);
    const signed = await this.signCredential(vc, badge.orgId);
    return this.credentialRepo.save({
      orgId: badge.orgId, userId, credentialType: 'open_badge',
      name: badge.name, status: 'active', credentialJson: signed,
    });
  }
}
```

**Testing:**
- Issue a badge; verify the credential JSON-LD document conforms to Open Badges 3.0 specification.
- Verify the credential contains a valid `proof` (digital signature).
- Third-party verifier can validate the credential using the issuer's public key (fetched from `did:web`).
- Revoke a badge; verify the credential status updates and the revocation is discoverable.

### Task 11.2: QTI 3.0 Import/Export

**What:** Implement import and export of assessment items in IMS QTI 3.0 format. Import: parse QTI XML packages and create quiz questions. Export: generate QTI XML from the quiz `content_data` JSONB.

**Testing:**
- Import a QTI 3.0 package with 20 multiple-choice items; verify all are created as quiz questions with correct options and scoring.
- Export a quiz to QTI 3.0; re-import it; verify the round-trip preserves all question data.
- Import a QTI package with unsupported interaction types; verify they are skipped with a warning log.

---

## Phase 12: Production Hardening & Compliance Certification (Weeks 35-40)

### Definition of Done
- The platform passes WCAG 2.2 AA accessibility audit. EU AI Act transparency requirements are met for all AI features. Performance benchmarks are met: <200ms API response time at P95, support for 10,000 concurrent users. Deployment documentation covers on-premises, private cloud, and managed cloud configurations.

### Task 12.1: WCAG 2.2 AA Accessibility Audit and Remediation

**What:** Conduct a full accessibility audit using automated tools (axe-core, Lighthouse) and manual testing (keyboard navigation, screen reader). Remediate all Level A and AA failures. Document accessibility conformance.

**Testing:**
- axe-core reports zero critical or serious violations on all pages.
- Keyboard navigation: tab through every interactive element; verify all are reachable and operable.
- Screen reader (VoiceOver/NVDA): navigate the course viewer; verify all content is announced correctly.
- Focus indicators are visible on all interactive elements.
- Colour contrast ratios meet 4.5:1 for normal text, 3:1 for large text.
- SCORM player iframe has appropriate ARIA attributes and focus management.

### Task 12.2: EU AI Act Compliance Documentation

**What:** Document all AI systems in the platform that affect learning progression or assessment decisions (high-risk under Annex III). Create the risk management documentation, training data governance records, transparency mechanisms (explanation UI), and human oversight controls (admin override for AI decisions).

**Testing:**
- Every AI decision (adaptive path, skill inference, content generation) is logged with model ID, version, input, output, and explanation.
- Admin can view the AI decision log for any learner.
- Admin can override any AI decision (e.g., reject a recommended path, manually set skill proficiency); the override is logged as a separate event.
- Transparency UI: learner can view "Why was this recommended to me?" for every AI-generated recommendation.
- Risk management documentation covers: intended purpose, technical limitations, known biases, accuracy metrics.

### Task 12.3: Performance Testing and Optimisation

**What:** Conduct load testing with k6 or Artillery targeting 10,000 concurrent users. Optimise database queries (add missing indexes, optimise slow queries), implement connection pooling (PgBouncer), and add Redis caching for hot paths (course catalogue, learner dashboard).

**Testing:**
- Load test: 10,000 concurrent users browsing courses, accessing content, and submitting quizzes.
- API response time P95 < 200ms for read endpoints; P95 < 500ms for write endpoints.
- Database connection pool handles 10,000 concurrent connections without exhaustion.
- Course catalogue page loads in < 1 second with 10,000 courses.
- SCORM runtime API `LMSSetValue` / `LMSCommit` P95 < 100ms (critical for SCORM content responsiveness).

### Task 12.4: Deployment Guides and Infrastructure-as-Code

**What:** Create deployment documentation and IaC (Terraform/Pulumi) for three deployment models: (1) Docker Compose for single-server on-premises, (2) Kubernetes (Helm chart) for private cloud / managed cloud, (3) Managed cloud with CI/CD pipeline. Include backup/restore procedures, monitoring (Prometheus + Grafana), and log aggregation.

**Testing:**
- Docker Compose deployment: `docker compose up` on a fresh machine starts the full stack; run smoke tests.
- Kubernetes deployment: Helm chart installs on a 3-node cluster; all pods healthy; smoke tests pass.
- Backup: take a database backup; destroy the database; restore from backup; verify all data is intact.
- Monitoring: Prometheus scrapes API metrics; Grafana dashboard shows request rate, latency, and error rate.
- Log aggregation: application logs are collected and searchable.

### Task 12.5: Security Audit and Penetration Testing

**What:** Engage a third-party security audit (or conduct internal pen-testing) covering OWASP Top 10, authentication bypass, authorisation escalation, injection attacks, and multi-tenant isolation. Remediate all critical and high findings.

**Testing:**
- OWASP Top 10 checklist: all categories addressed and documented.
- No critical or high severity findings remain after remediation.
- Multi-tenant isolation: verified through automated cross-tenant access tests.
- Dependency vulnerability scan (npm audit, Snyk): zero known critical vulnerabilities.
- Security headers configured: CSP, HSTS, X-Content-Type-Options, X-Frame-Options.

---

## Summary

| Phase | Name | Weeks | Key Deliverables |
|-------|------|-------|-----------------|
| 1 | Foundation | 1-4 | Auth, RBAC, multi-tenancy, CI/CD |
| 2 | Course Delivery | 5-8 | Course builder, enrollment, progress tracking |
| 3 | Assessment & Compliance | 9-12 | Quiz engine, certifications, notifications |
| 4 | Content Standards | 13-17 | SCORM 1.2/2004, xAPI LRS, cmi5 |
| 5 | AI Content Authoring | 18-22 | AI course generation, assessment generation |
| 6 | Integrations | 18-23 | LTI 1.3, SAML 2.0, OIDC, HRIS sync |
| 7 | Adaptive Learning & Skills | 23-28 | Graph layer, ESCO/O*NET, adaptive engine |
| 8 | Analytics & Reporting | 27-30 | Dashboards, Caliper, reporting API, NL queries |
| 9 | Mobile & Offline | 29-32 | PWA, offline sync, push notifications |
| 10 | Extended Enterprise | 31-34 | Branded portals, security hardening |
| 11 | Credentials & Badges | 33-36 | Open Badges 3.0, QTI 3.0 import/export |
| 12 | Production Hardening | 35-40 | WCAG 2.2, EU AI Act, performance, deployment |

**Total estimated duration:** 40 weeks (10 months) with a core team of 3-5 engineers.

**Critical dependencies:**
- Phase 4 (SCORM/xAPI) must complete before Phase 7 (Adaptive Learning) -- the adaptive engine consumes xAPI data.
- Phase 5 (AI Content) requires Phase 2 (Course Delivery) -- generated content is stored as courses.
- Phase 7 (Skills Graph) requires Phase 3 (Assessment) -- skill inference is based on quiz performance.
- Phase 12 (Production Hardening) is a release gate -- the platform must pass accessibility, security, and performance benchmarks before production launch.
