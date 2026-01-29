# Technical Architecture PRD: TaskFlow SaaS Platform

**Version:** 1.0
**Last Updated:** January 30, 2026
**Status:** Draft

---

## System Architecture

### Phase 1-2: Modular Monolith (MVP → Power Features)

```
┌─────────────────────────────────────────────────────────────┐
│                     Client (React SPA)                      │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐  │
│  │   List   │  Kanban  │ Calendar │  Reports │   Time   │  │
│  │   View   │   Board  │   View   │Dashboard │ Tracking │  │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓ HTTPS / WebSocket
┌─────────────────────────────────────────────────────────────┐
│                  API Gateway / Load Balancer                │
│                      (NGINX / AWS ALB)                      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  Application Server (Node.js)               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              REST API Layer (Express)                 │  │
│  │    /tasks  /projects  /users  /reports  /automations │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           WebSocket Server (Socket.io)               │  │
│  │         Real-time sync, presence, notifications      │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                 Business Logic Layer                  │  │
│  │  TaskService  ProjectService  UserService  AuthService│ │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Background Job Queue (Bull)              │  │
│  │   Automations  Scheduled Reports  Email Delivery     │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                     Data Layer                              │
│  ┌──────────────┬──────────────┬──────────────────────────┐│
│  │  PostgreSQL  │    Redis     │    S3 / Cloud Storage    ││
│  │  (Primary DB)│  (Cache/Pub) │     (Files/Uploads)      ││
│  └──────────────┴──────────────┴──────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

**Rationale:**
- Start with modular monolith for speed of development
- Single codebase, single deployment, easier debugging
- Clear module boundaries enable future microservices split
- Shared database simplifies transactions and consistency

---

### Phase 4: Microservices Migration (Optimization)

```
┌─────────────────────────────────────────────────────────────┐
│                  API Gateway (Kong / AWS API Gateway)       │
│          Authentication, Rate Limiting, Routing             │
└─────────────────────────────────────────────────────────────┘
          ↓                ↓              ↓              ↓
┌─────────────┬──────────────┬────────────────┬────────────────┐
│   Task      │   User       │  Reporting     │  Integration   │
│  Service    │  Service     │   Service      │   Service      │
│             │              │                │                │
│ PostgreSQL  │ PostgreSQL   │  ClickHouse    │  PostgreSQL    │
└─────────────┴──────────────┴────────────────┴────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│           Message Bus (Kafka / RabbitMQ)                    │
│         Event-driven communication between services         │
└─────────────────────────────────────────────────────────────┘
```

**Migration Strategy:**
- Extract high-traffic services first (Task Service, Reporting)
- Use API Gateway for routing and backward compatibility
- Event-driven architecture for loose coupling
- Maintain monolith for low-traffic features (settings, billing)

---

## Multi-Tenant Architecture

### Hybrid Tenancy Strategy

**Approach:** Database-per-tenant with shared infrastructure

```
┌─────────────────────────────────────────────────────────────┐
│                   Shared Infrastructure                     │
│  Application Servers, Redis, Message Queue, File Storage   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────┬──────────────┬────────────────┬──────────────┐
│  Tenant A   │  Tenant B    │   Tenant C     │  Tenant D    │
│  Database   │  Database    │   Database     │  Database    │
│             │              │                │              │
│ 10 users    │ 500 users    │  5,000 users   │ 50 users     │
└─────────────┴──────────────┴────────────────┴──────────────┘
```

**Benefits:**
- Data isolation (security, compliance)
- Custom schema per tenant (Enterprise clients)
- Easy backup/restore per tenant
- No noisy neighbor problem

**Challenges:**
- Database proliferation (manage thousands of DBs)
- Schema migrations across all tenants
- Connection pooling complexity

**Solution:**
- Database sharding: group small tenants in shared DB
- Large tenants (Enterprise) get dedicated DB
- Automated migration tool for schema updates
- PgBouncer for connection pooling

---

## Database Design

### Core Schema (PostgreSQL)

```sql
-- Organizations (tenants)
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  plan VARCHAR(50) NOT NULL, -- 'basic', 'pro', 'enterprise'
  storage_quota_gb INTEGER DEFAULT 2,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255), -- NULL for SSO users
  name VARCHAR(255) NOT NULL,
  avatar_url TEXT,
  timezone VARCHAR(50) DEFAULT 'UTC',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Organization memberships
CREATE TABLE organization_users (
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) NOT NULL, -- 'owner', 'admin', 'member'
  PRIMARY KEY (organization_id, user_id),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Projects
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  color VARCHAR(7), -- hex color
  archived BOOLEAN DEFAULT FALSE,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Project memberships
CREATE TABLE project_users (
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) DEFAULT 'member', -- 'admin', 'member', 'viewer'
  PRIMARY KEY (project_id, user_id),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Workflow statuses (customizable per project)
CREATE TABLE statuses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  color VARCHAR(7),
  position INTEGER NOT NULL, -- for ordering
  is_completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Tasks
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  parent_id UUID REFERENCES tasks(id) ON DELETE CASCADE, -- for subtasks
  title VARCHAR(500) NOT NULL,
  description TEXT, -- rich text (HTML)
  status_id UUID REFERENCES statuses(id),
  assignee_id UUID REFERENCES users(id),
  reporter_id UUID REFERENCES users(id),
  priority VARCHAR(20) DEFAULT 'medium', -- 'low', 'medium', 'high', 'urgent'
  due_date DATE,
  completed_at TIMESTAMP,
  position REAL, -- for manual ordering (lexorank-style)
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  -- Indexes
  INDEX idx_project_status (project_id, status_id),
  INDEX idx_assignee (assignee_id),
  INDEX idx_due_date (due_date)
);

-- Custom fields definitions
CREATE TABLE custom_fields (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  field_type VARCHAR(50) NOT NULL, -- 'text', 'number', 'date', 'dropdown', 'checkbox', 'user'
  options JSONB, -- for dropdown: ["option1", "option2"]
  is_required BOOLEAN DEFAULT FALSE,
  position INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Custom field values
CREATE TABLE task_custom_fields (
  task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
  custom_field_id UUID REFERENCES custom_fields(id) ON DELETE CASCADE,
  value TEXT, -- stored as text, typed by field_type
  PRIMARY KEY (task_id, custom_field_id)
);

-- Tags
CREATE TABLE tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  color VARCHAR(7),
  UNIQUE (project_id, name)
);

CREATE TABLE task_tags (
  task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
  tag_id UUID REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (task_id, tag_id)
);

-- Comments
CREATE TABLE comments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  content TEXT NOT NULL, -- rich text (HTML)
  parent_id UUID REFERENCES comments(id), -- for threading
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP, -- soft delete

  INDEX idx_task (task_id)
);

-- File attachments
CREATE TABLE attachments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  filename VARCHAR(255) NOT NULL,
  file_size BIGINT NOT NULL,
  mime_type VARCHAR(100),
  storage_key TEXT NOT NULL, -- S3 key or Drive ID
  storage_provider VARCHAR(50) DEFAULT 's3', -- 's3', 'google_drive'
  version INTEGER DEFAULT 1,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Time entries
CREATE TABLE time_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  description TEXT,
  started_at TIMESTAMP NOT NULL,
  ended_at TIMESTAMP,
  duration_seconds INTEGER, -- computed or manual
  is_billable BOOLEAN DEFAULT FALSE,
  hourly_rate DECIMAL(10, 2), -- USD per hour
  created_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_user_date (user_id, started_at)
);

-- Automations
CREATE TABLE automations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  trigger_type VARCHAR(50) NOT NULL, -- 'task_created', 'task_updated', 'scheduled'
  trigger_config JSONB NOT NULL, -- e.g., {"field": "status", "value": "done"}
  conditions JSONB, -- e.g., [{"field": "priority", "op": "eq", "value": "high"}]
  actions JSONB NOT NULL, -- e.g., [{"type": "assign", "user_id": "..."}]
  is_active BOOLEAN DEFAULT TRUE,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Automation execution logs
CREATE TABLE automation_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  automation_id UUID REFERENCES automations(id) ON DELETE CASCADE,
  task_id UUID REFERENCES tasks(id),
  status VARCHAR(50) NOT NULL, -- 'success', 'failed', 'partial'
  error_message TEXT,
  execution_time_ms INTEGER,
  created_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_automation (automation_id, created_at)
);

-- Activity log (audit trail)
CREATE TABLE activity_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  project_id UUID REFERENCES projects(id) ON DELETE SET NULL,
  user_id UUID REFERENCES users(id),
  entity_type VARCHAR(50) NOT NULL, -- 'task', 'project', 'comment'
  entity_id UUID NOT NULL,
  action VARCHAR(50) NOT NULL, -- 'created', 'updated', 'deleted'
  changes JSONB, -- {"field": "status", "old": "todo", "new": "done"}
  created_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_org_time (organization_id, created_at),
  INDEX idx_project_time (project_id, created_at)
);

-- Webhooks
CREATE TABLE webhooks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  secret VARCHAR(255),
  events VARCHAR(100)[] NOT NULL, -- ['task.created', 'task.updated']
  is_active BOOLEAN DEFAULT TRUE,
  failure_count INTEGER DEFAULT 0,
  last_triggered_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- OAuth integrations
CREATE TABLE integrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  provider VARCHAR(50) NOT NULL, -- 'slack', 'github', 'google'
  access_token TEXT NOT NULL, -- encrypted
  refresh_token TEXT, -- encrypted
  expires_at TIMESTAMP,
  scopes VARCHAR(500)[],
  metadata JSONB, -- provider-specific data
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

---

## Real-time Infrastructure

### WebSocket Architecture

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│  Client A   │         │  Client B   │         │  Client C   │
│ (Browser)   │         │ (Browser)   │         │ (Browser)   │
└──────┬──────┘         └──────┬──────┘         └──────┬──────┘
       │ WebSocket              │ WebSocket              │ WebSocket
       ↓                        ↓                        ↓
┌─────────────────────────────────────────────────────────────┐
│              Load Balancer (Sticky Sessions)                │
└─────────────────────────────────────────────────────────────┘
       ↓                        ↓                        ↓
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│   Server 1   │         │   Server 2   │         │   Server 3   │
│  Socket.io   │←─────→  │  Socket.io   │←─────→  │  Socket.io   │
└──────┬───────┘         └──────┬───────┘         └──────┬───────┘
       │                        │                        │
       └────────────────────────┼────────────────────────┘
                                ↓
                         ┌─────────────┐
                         │    Redis    │
                         │   Pub/Sub   │
                         └─────────────┘
```

**WebSocket Events:**
- `task:created` - New task added
- `task:updated` - Task field changed
- `task:deleted` - Task removed
- `comment:added` - New comment
- `presence:join` - User viewing task
- `presence:leave` - User left task
- `typing:start` - User typing comment
- `typing:stop` - User stopped typing

**Conflict Resolution:**
- Operational Transformation (OT) for rich text editing
- Last-write-wins for simple fields (assignee, status)
- Version vectors for complex objects
- Conflict notification to user if auto-merge fails

---

## Security Architecture

### Authentication & Authorization

**Authentication Methods:**
- Email/Password (Argon2id hashing)
- OAuth (Google, GitHub, Microsoft)
- SSO/SAML (Enterprise tier)
- Magic links (passwordless)

**Authorization Model:**
```
Organization
  ├─ Owner (full control)
  ├─ Admin (manage users, projects)
  └─ Member (view assigned projects)

Project
  ├─ Admin (manage project, users)
  ├─ Member (edit tasks, comment)
  └─ Viewer (read-only)
```

**Permission Checks:**
```typescript
// Middleware checks on every request
async function checkProjectAccess(req, res, next) {
  const { projectId } = req.params;
  const { userId } = req.user;

  const membership = await ProjectUser.findOne({
    project_id: projectId,
    user_id: userId
  });

  if (!membership) {
    return res.status(403).json({ error: 'Access denied' });
  }

  req.projectRole = membership.role;
  next();
}
```

---

### Data Encryption

**Encryption at Rest:**
- PostgreSQL: Transparent Data Encryption (TDE)
- S3: Server-side encryption (SSE-S3 or SSE-KMS)
- Sensitive fields (OAuth tokens): AES-256-GCM application-level encryption

**Encryption in Transit:**
- HTTPS only (TLS 1.3)
- WebSocket over TLS (WSS)
- Certificate pinning for mobile apps

**Key Management:**
- AWS KMS for encryption keys
- Key rotation every 90 days
- Separate keys per environment (dev, staging, prod)

---

### Compliance & Auditing

**SOC 2 Type II Requirements:**
- Audit logs for all sensitive operations
- Data retention policies (7 years for financial data)
- Access control reviews (quarterly)
- Penetration testing (annual)
- Incident response plan
- Business continuity / disaster recovery

**Audit Log Example:**
```json
{
  "id": "log_123",
  "timestamp": "2026-01-30T10:15:00Z",
  "user_id": "user_456",
  "organization_id": "org_789",
  "action": "task.updated",
  "entity_id": "task_abc",
  "changes": {
    "status": { "old": "todo", "new": "done" }
  },
  "ip_address": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "request_id": "req_xyz"
}
```

---

## API Design

### REST API Endpoints

**Base URL:** `https://api.taskflow.com/v1`

**Authentication:** Bearer token in `Authorization` header

**Common Endpoints:**
```
# Tasks
GET    /projects/:id/tasks
POST   /projects/:id/tasks
GET    /tasks/:id
PATCH  /tasks/:id
DELETE /tasks/:id

# Bulk operations
PATCH  /tasks/bulk (update multiple tasks)
DELETE /tasks/bulk (delete multiple tasks)

# Comments
GET    /tasks/:id/comments
POST   /tasks/:id/comments
PATCH  /comments/:id
DELETE /comments/:id

# Time tracking
GET    /time-entries
POST   /time-entries
PATCH  /time-entries/:id
DELETE /time-entries/:id
POST   /time-entries/:id/start (start timer)
POST   /time-entries/:id/stop (stop timer)

# Reports
GET    /projects/:id/reports/velocity
GET    /projects/:id/reports/allocation
POST   /reports/custom (create custom report)

# Automations
GET    /projects/:id/automations
POST   /projects/:id/automations
PATCH  /automations/:id
DELETE /automations/:id
GET    /automations/:id/logs

# Integrations
GET    /integrations
POST   /integrations/:provider/connect (OAuth)
DELETE /integrations/:id/disconnect
GET    /integrations/:id/status
```

---

### GraphQL API (Phase 4)

**Schema:**
```graphql
type Query {
  project(id: ID!): Project
  task(id: ID!): Task
  tasks(
    projectId: ID!,
    filters: TaskFilters,
    orderBy: TaskOrderBy,
    limit: Int,
    offset: Int
  ): TaskConnection

  user(id: ID!): User
  currentUser: User
}

type Mutation {
  createTask(input: CreateTaskInput!): Task
  updateTask(id: ID!, input: UpdateTaskInput!): Task
  deleteTask(id: ID!): Boolean

  addComment(taskId: ID!, content: String!): Comment
  startTimer(taskId: ID!): TimeEntry
  stopTimer(id: ID!): TimeEntry
}

type Subscription {
  taskUpdated(projectId: ID!): Task
  commentAdded(taskId: ID!): Comment
}

type Task {
  id: ID!
  title: String!
  description: String
  status: Status!
  assignee: User
  priority: Priority!
  dueDate: Date
  customFields: [CustomFieldValue]
  comments: [Comment]
  timeEntries: [TimeEntry]
  createdAt: DateTime!
  updatedAt: DateTime!
}
```

---

### Rate Limiting

**Limits by Tier:**
- Basic: 100 requests/minute
- Pro: 500 requests/minute
- Enterprise: 2,000 requests/minute

**Headers:**
```
X-RateLimit-Limit: 500
X-RateLimit-Remaining: 487
X-RateLimit-Reset: 1643673600
```

**429 Response:**
```json
{
  "error": "Rate limit exceeded",
  "retry_after": 60
}
```

---

## Performance Requirements

### Latency Targets (p95)

| Operation | Target | Acceptable |
|-----------|--------|------------|
| Page load | < 1s | < 2s |
| API call | < 200ms | < 500ms |
| WebSocket update | < 500ms | < 1s |
| Search query | < 300ms | < 1s |
| Report generation | < 3s | < 10s |
| File upload (10MB) | < 10s | < 30s |

---

### Throughput Requirements

| Metric | MVP | Growth | Scale |
|--------|-----|--------|-------|
| Concurrent users | 500 | 5,000 | 50,000 |
| API requests/sec | 100 | 1,000 | 10,000 |
| WebSocket connections | 1,000 | 10,000 | 100,000 |
| DB queries/sec | 500 | 5,000 | 50,000 |
| File uploads/hour | 100 | 1,000 | 10,000 |

---

### Scaling Strategy

**Horizontal Scaling:**
- Stateless application servers (easy to scale)
- Session data in Redis (shared across servers)
- Database read replicas (scale reads)
- CDN for static assets and file downloads

**Vertical Scaling:**
- Database (upgrade instance size)
- Redis (increase memory)

**Caching Strategy:**
- Redis for session data, real-time presence
- Application-level cache (in-memory) for hot data
- CDN for static assets (images, CSS, JS)
- Database query cache (PostgreSQL prepared statements)

---

## Infrastructure (AWS)

### Production Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Route 53 (DNS)                          │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                CloudFront (CDN)                             │
│           Static assets, file downloads                     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              Application Load Balancer (ALB)                │
│          HTTPS termination, health checks                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                ECS Fargate (Containers)                     │
│  ┌──────────────┬──────────────┬──────────────────────────┐│
│  │  Web Server  │  Web Server  │    Background Workers    ││
│  │    (Node)    │    (Node)    │   (Automations, Jobs)    ││
│  └──────────────┴──────────────┴──────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
          ↓                    ↓                     ↓
┌──────────────────┬───────────────────┬──────────────────────┐
│  RDS PostgreSQL  │  ElastiCache      │     S3 Buckets       │
│  (Multi-AZ)      │  (Redis)          │  (File storage)      │
│  Primary + Read  │  Cluster mode     │  Versioned, encrypted│
│  Replicas        │  enabled          │                      │
└──────────────────┴───────────────────┴──────────────────────┘
```

---

### Environments

| Environment | Purpose | Infrastructure |
|-------------|---------|----------------|
| Development | Local dev | Docker Compose |
| Staging | Pre-prod testing | AWS (smaller instances) |
| Production | Live users | AWS (full stack) |

---

### Monitoring & Observability

**Metrics (CloudWatch / Datadog):**
- Application: API latency, error rate, throughput
- Infrastructure: CPU, memory, disk, network
- Database: connection pool, query time, locks
- Business: DAU, tasks created, time tracked

**Logging (CloudWatch Logs / ELK):**
- Structured JSON logs
- Correlation IDs for request tracing
- Log levels: DEBUG, INFO, WARN, ERROR
- Retention: 30 days (90 days for Enterprise)

**Alerts:**
- Error rate > 1%
- API latency p95 > 1s
- Database CPU > 80%
- Disk space < 20%
- Failed background jobs > 10/hour

**Dashboards:**
- Real-time system health
- User activity metrics
- Business KPIs (signups, retention, revenue)

---

### Disaster Recovery

**Backup Strategy:**
- Database: automated daily backups (7-day retention)
- Database: WAL archiving for point-in-time recovery
- S3: versioning enabled, lifecycle policies
- Configuration: Infrastructure as Code (Terraform)

**RTO/RPO:**
- Recovery Time Objective (RTO): 4 hours
- Recovery Point Objective (RPO): 1 hour

**Failover Plan:**
1. Detect outage (automated health checks)
2. Promote read replica to primary (RDS multi-AZ auto-failover)
3. Update DNS (Route 53 health checks)
4. Verify application functionality
5. Investigate root cause

---

## Technology Stack Summary

### Frontend
- **Framework:** React 18 with TypeScript
- **State Management:** Zustand or Redux Toolkit
- **Routing:** React Router v6
- **UI Components:** Radix UI or shadcn/ui
- **Styling:** Tailwind CSS
- **Rich Text:** Lexical or Slate.js
- **Charts:** Recharts or Chart.js
- **Drag-and-Drop:** dnd-kit
- **Build Tool:** Vite

---

### Backend
- **Runtime:** Node.js 20 LTS
- **Framework:** Express.js
- **Language:** TypeScript
- **Validation:** Zod or Joi
- **ORM:** Prisma or TypeORM
- **Authentication:** Passport.js
- **WebSocket:** Socket.io
- **Job Queue:** BullMQ
- **Testing:** Jest + Supertest

---

### Database & Storage
- **Primary Database:** PostgreSQL 16
- **Cache & Pub/Sub:** Redis 7
- **File Storage:** AWS S3
- **Search:** PostgreSQL full-text search (Phase 1), Elasticsearch (Phase 4)
- **Analytics DB:** ClickHouse (Phase 3+)

---

### Infrastructure
- **Cloud Provider:** AWS
- **Compute:** ECS Fargate
- **Database:** RDS PostgreSQL (Multi-AZ)
- **Cache:** ElastiCache Redis (Cluster mode)
- **Storage:** S3 + CloudFront CDN
- **Load Balancer:** Application Load Balancer (ALB)
- **DNS:** Route 53
- **Monitoring:** CloudWatch + Datadog
- **Logging:** CloudWatch Logs
- **CI/CD:** GitHub Actions
- **IaC:** Terraform

---

### Third-Party Services
- **Email:** SendGrid or AWS SES
- **OAuth:** Auth0 or native implementation
- **Payments:** Stripe
- **Error Tracking:** Sentry
- **Analytics:** Mixpanel or Amplitude
- **Customer Support:** Intercom or Zendesk

---

## Open Questions

1. Should we use GraphQL from Phase 1 or add in Phase 4?
2. Do we need database sharding strategy for Phase 1 or can we defer?
3. Should we use managed Kubernetes (EKS) or stick with ECS Fargate?
4. Do we need a separate analytics database (ClickHouse) or use PostgreSQL?
5. Should we build real-time collaboration with CRDTs or Operational Transformation?
