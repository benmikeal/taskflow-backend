# TaskFlow Backend

Modern SaaS project management platform built to help teams manage projects with unparalleled clarity.

---

## Overview

TaskFlow is a comprehensive project management platform that combines task management, time tracking, team collaboration, reporting, automations, and integrations in a single, intuitive workspace.

**Mission:** Streamline workflows, automate tasks, and help teams hit deadlines every time.

---

## Product Vision

"Manage your projects with unparalleled clarity. TaskFlow brings your team's work into one shared workspace."

Built for:
- **Design teams** coordinating projects across multiple products
- **Engineering teams** tracking velocity and managing sprints
- **Operations teams** automating workflows and eliminating spreadsheets

---

## Core Features

### 1. Task Management
- Multiple views: Lists, Kanban boards, Calendar
- Drag-and-drop task organization
- Custom fields for flexible tracking
- Subtasks and hierarchies

### 2. Time Tracking
- One-click timers
- Manual time entry
- Billable hour tracking
- Invoice generation

### 3. Team Collaboration
- Real-time comments and @mentions
- File attachments with preview
- Activity feeds
- Live presence indicators

### 4. Reporting & Insights
- Visual dashboards
- Team velocity tracking
- Resource allocation heatmaps
- Custom report builder

### 5. Automations
- Visual rule builder (no coding)
- Trigger-based workflows
- Eliminate repetitive tasks
- 25+ pre-built templates

### 6. Integrations
- Slack notifications
- GitHub issue sync
- Google Drive file storage
- Webhook API for custom integrations

---

## Pricing Tiers

| Plan | Price | Target Users |
|------|-------|--------------|
| **Basic** | $0 | Small teams, up to 5 projects |
| **Pro** | $29/user/month | Growing teams, unlimited everything |
| **Enterprise** | $99/user/month | Large organizations, SSO + compliance |

---

## Documentation

Comprehensive Product Requirements Documentation (PRD) is available in the [`docs/`](./docs) directory:

- **[Core Product PRD](./docs/prd-core-product.md)** - Vision, personas, strategy
- **[Feature PRDs](./docs/features/)** - Detailed requirements for all 6 features
- **[Technical Architecture](./docs/prd-technical-architecture.md)** - System design, database, APIs
- **[Implementation Roadmap](./docs/roadmap.md)** - 12-month development plan

See **[Documentation Index](./docs/README.md)** for navigation and quick reference.

---

## Technical Stack

### Backend
- **Runtime:** Node.js 20 (TypeScript)
- **Framework:** Express.js
- **Database:** PostgreSQL 16
- **Cache:** Redis 7
- **Queue:** BullMQ
- **WebSockets:** Socket.io

### Infrastructure
- **Cloud:** AWS (ECS Fargate, RDS, ElastiCache, S3)
- **IaC:** Terraform
- **CI/CD:** GitHub Actions
- **Monitoring:** Datadog + CloudWatch

### Frontend (Reference)
- React 18 + TypeScript
- Tailwind CSS
- Socket.io client

---

## Development Roadmap

### Phase 1: MVP (Months 1-3) ✅ Planned
- Task management (Lists, Kanban, Calendar)
- Team collaboration (Comments, files, real-time sync)
- User authentication and permissions
- **Goal:** 100 teams, 60% DAU

### Phase 2: Power Features (Months 4-6)
- Time tracking and invoicing
- Reporting dashboards
- Automation engine
- Integrations (Slack, GitHub, Google Drive)
- **Goal:** 500 teams, 30% paid conversion

### Phase 3: Enterprise (Months 7-9)
- SSO/SAML authentication
- Advanced security and audit logs
- SOC 2 compliance
- Dedicated support program
- **Goal:** 10+ Enterprise customers

### Phase 4: Optimization (Months 10-12)
- Mobile apps (iOS, Android)
- Internationalization (5 languages)
- GraphQL API
- Global infrastructure
- **Goal:** 5,000 teams, 50% mobile traffic

---

## Architecture Overview

### System Architecture (Phase 1-2: Modular Monolith)

```
Client (React SPA)
    ↓ HTTPS/WebSocket
API Gateway (NGINX/ALB)
    ↓
Application Server (Node.js)
  ├─ REST API (Express)
  ├─ WebSocket Server (Socket.io)
  ├─ Business Logic
  └─ Job Queue (BullMQ)
    ↓
Data Layer
  ├─ PostgreSQL (Primary DB)
  ├─ Redis (Cache/Pub-Sub)
  └─ S3 (File Storage)
```

### Database Schema Highlights

**Core Tables:**
- `organizations` - Multi-tenant isolation
- `users` - Authentication and profiles
- `projects` - Workspaces for tasks
- `tasks` - Main entity with rich metadata
- `comments` - Team communication
- `time_entries` - Billable hour tracking
- `automations` - Rule definitions
- `activity_log` - Audit trail

See [Technical Architecture PRD](./docs/prd-technical-architecture.md) for complete schema.

---

## Getting Started

### Prerequisites
- Node.js 20+
- PostgreSQL 16+
- Redis 7+
- Docker (optional, for local development)

### Installation

```bash
# Clone repository
git clone https://github.com/benmikeal/taskflow-backend.git
cd taskflow-backend

# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Edit .env with your database credentials

# Run database migrations
npm run migrate

# Start development server
npm run dev
```

### Running Tests

```bash
# Unit tests
npm test

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# Coverage report
npm run test:coverage
```

---

## Project Structure

```
taskflow-backend/
├── docs/                   # Product Requirements Documentation
│   ├── features/           # Individual feature PRDs
│   ├── prd-core-product.md
│   ├── prd-technical-architecture.md
│   └── roadmap.md
├── src/                    # Source code (future)
│   ├── api/                # REST API routes
│   ├── services/           # Business logic
│   ├── models/             # Database models
│   ├── websocket/          # Socket.io handlers
│   └── jobs/               # Background jobs
├── tests/                  # Test suites (future)
├── infrastructure/         # Terraform configs (future)
└── README.md               # This file
```

---

## Contributing

We welcome contributions! Please read our contributing guidelines before submitting PRs.

### Development Workflow
1. Create feature branch from `main`
2. Implement feature with tests
3. Submit PR with description
4. Code review + CI checks
5. Merge to `main`

### Coding Standards
- TypeScript strict mode
- ESLint + Prettier
- 80%+ test coverage
- Conventional commits

---

## Security

### Reporting Vulnerabilities
Email security issues to: security@taskflow.com

### Security Features
- Argon2id password hashing
- AES-256-GCM encryption for sensitive data
- TLS 1.3 for all connections
- SOC 2 Type II compliance (planned)

---

## License

Proprietary - All rights reserved

Copyright © 2026 TaskFlow Inc.

---

## Team

**Product:** [TBD]
**Engineering:** [TBD]
**Design:** [TBD]

---

## Status

**Current Status:** Planning & Design Phase
**Next Milestone:** Phase 1 MVP Development (Month 1)
**Launch Target:** Q2 2026

---

## Links

- **Documentation:** [docs/README.md](./docs/README.md)
- **Landing Page:** https://taskflow-demo.com (reference design)
- **GitHub:** https://github.com/benmikeal/taskflow-backend
- **Issues:** https://github.com/benmikeal/taskflow-backend/issues

---

**Built with clarity, designed for teams.**
