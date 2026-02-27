# Clarity Enterprise - Requirements
**Version**: 1.0
**Date**: February 27, 2026

---

## v1 Requirements

### Authentication & Multi-Tenancy

- [ ] **AUTH-01**: User can create account with email/password
- [ ] **AUTH-02**: User can log in with Google OAuth
- [ ] **AUTH-03**: User can log out from any page
- [ ] **AUTH-04**: Session persists across browser restarts
- [ ] **AUTH-05**: User can reset password via email link
- [ ] **AUTH-06**: Email verification required for new accounts
- [ ] **ORG-01**: User can create organization with slug (e.g., acme.clarity.ai)
- [ ] **ORG-02**: User can invite team members via email
- [ ] **ORG-03**: Organization members have roles (OWNER, ADMIN, MEMBER)
- [ ] **ORG-04**: Organization members can be removed by Owner/Admin
- [ ] **ORG-05**: Organization slug is unique (no collisions)
- [ ] **ORG-06**: Organization data is isolated (multi-tenancy)

### Integrations

- [ ] **INT-01**: User can connect Slack workspace via OAuth
- [ ] **INT-02**: User can connect Linear workspace via OAuth
- [ ] **INT-03**: User can revoke Slack integration
- [ ] **INT-04**: User can revoke Linear integration
- [ ] **INT-05**: System receives Slack webhooks for new messages
- [ ] **INT-06**: System receives Linear webhooks for new tickets/comments
- [ ] **INT-07**: Webhook processing queue (BullMQ) handles events
- [ ] **INT-08**: Signal normalization extracts entities (Person, Company, Project, Decision, Theme)
- [ ] **INT-09**: Signals are tagged with source tool and timestamp
- [ ] **INT-10**: Duplicate signals are deduplicated

### Data Storage & Graph

- [ ] **DB-01**: PostgreSQL database with Prisma ORM configured
- [ ] **DB-02**: Signal table stores raw data from all tools
- [ ] **DB-03**: Entity table stores Person entities with attributes
- [ ] **DB-04**: Entity table stores Company entities with attributes
- [ ] **DB-05**: Entity table stores Project entities with attributes
- [ ] **DB-06**: Entity table stores Decision entities with attributes
- [ ] **DB-07**: Entity table stores Theme entities with attributes
- [ ] **DB-08**: EntityRelationship table stores graph edges (owns, depends-on, blocked-by, influences, reports-to)
- [ ] **DB-09**: Relationships are bidirectional for graph traversal
- [ ] **DB-10**: All tables have indexes for performant queries

### Morning Memo & Pulse Cards

- [ ] **MEMO-01**: Morning Memo page displays 5-7 curated Pulse Cards
- [ ] **MEMO-02**: Pulse Cards are ranked by severity (critical > warning > info > healthy)
- [ ] **MEMO-03**: Each Pulse Card shows Provenance Block with signal sources
- [ ] **MEMO-04**: Provenance Block shows confidence score (confidence: 0.XX)
- [ ] **MEMO-05**: Provenance Block shows source badges (slack:3, linear:1, github:2)
- [ ] **MEMO-06**: Each Pulse Card has Action Trinity (Snooze, Share, Investigate)
- [ ] **MEMO-07**: Snooze action schedules card to reappear after X hours/days
- [ ] **MEMO-08**: Share action generates link with optional message
- [ ] **MEMO-09**: Investigate action opens AskClarity co-pilot with context
- [ ] **MEMO-10**: Pulse Cards can be marked as False Positive
- [ ] **MEMO-11**: False Positive feedback is stored for learning

### Pulse Card Categories & Financial Impact

- [ ] **PULSE-01**: Drift Detected category cards (misalignment detected)
- [ ] **PULSE-02**: Opportunity Identified category cards (upside opportunity)
- [ ] **PULSE-03**: Risk Alert category cards (emerging risk)
- [ ] **PULSE-04**: Decision Needed category cards (blocking decision)
- [ ] **PULSE-05**: Health Update category cards (system status)
- [ ] **PULSE-06**: Each card shows estimated financial impact ($ value)
- [ ] **PULSE-07**: Financial impact is based on historical data or AI estimation

### Context Tracer

- [ ] **CTX-01**: Context Tracer shows causal chain of events
- [ ] **CTX-02**: Nodes show tool icon, entity type, label
- [ ] **CTX-03**: Edges show relationship type and status (active/problem)
- [ ] **CTX-04**: Problem nodes are highlighted with severity color
- [ ] **CTX-05**: Tracer is horizontally scrollable on mobile

### Semantic Activity Graph

- [ ] **GRAPH-01**: Graph page displays entities as nodes
- [ ] **GRAPH-02**: User can click node to view entity details
- [ ] **GRAPH-03**: User can filter by entity type (Person, Company, Project, Decision, Theme)
- [ ] **GRAPH-04**: Graph shows relationship lines between entities
- [ ] **GRAPH-05**: Graph updates in real-time as new signals arrive (SSE)
- [ ] **GRAPH-06**: Graph has zoom in/out controls
- [ ] **GRAPH-07**: Graph has search functionality
- [ ] **GRAPH-08**: Graph layout is force-directed for natural visualization

### AskClarity Investigation Co-pilot

- [ ] **ASK-01**: AskClarity page provides chat interface
- [ ] **ASK-02**: User can ask natural language questions about business operations
- [ ] **ASK-03**: AI responses stream in real-time (Vercel AI SDK)
- [ ] **ASK-04**: Responses cite evidence from Signal/Entity data
- [ ] **ASK-05**: Context sidebar shows relevant Pulse Cards
- [ ] **ASK-06**: Context sidebar shows relevant entities
- [ ] **ASK-07**: Multi-turn conversation history is maintained
- [ ] **ASK-08**: User can follow-up on previous questions

### Org Health Dashboard

- [ ] **HEALTH-01**: Overall health score displayed (0-100 gauge)
- [ ] **HEALTH-02**: Health score is color-coded (0-40 red, 41-70 amber, 71-100 green)
- [ ] **HEALTH-03**: Velocity metric shows team velocity (tickets/week, commits/week)
- [ ] **HEALTH-04**: Alignment metric shows goal alignment (signal-to-decision ratio)
- [ ] **HEALTH-05**: Risk metric shows active risks count and severity
- [ ] **HEALTH-06**: Coverage metric shows tool integration coverage
- [ ] **HEALTH-07**: Trend indicators show 7-day and 30-day changes
- [ ] **HEALTH-08**: Clicking metric drills down to detail view

### Settings - Integrations

- [ ] **SET-01**: Integrations page lists all available tools
- [ ] **SET-02**: User can initiate OAuth flow for each tool
- [ ] **SET-03**: Composio handles OAuth redirection and token storage
- [ ] **SET-04**: Connected integrations show status (Connected, Error, Pending)
- [ ] **SET-05**: User can test connection after OAuth
- [ ] **SET-06**: User can configure webhook endpoints
- [ ] **SET-07**: Last sync timestamp is displayed

### Settings - Mother Document

- [ ] **SET-08**: Mother Document page allows file upload
- [ ] **SET-09**: Supported formats: PDF, DOCX, TXT, MD
- [ ] **SET-10**: Document content is extracted and stored
- [ ] **SET-11**: Document is used as context for AI queries
- [ ] **SET-12**: Document can be updated/replaced

### Settings - Thresholds

- [ ] **SET-13**: Thresholds page allows configuring severity triggers
- [ ] **SET-14**: Drift threshold (minimum alignment score)
- [ ] **SET-15**: Opportunity threshold (minimum confidence score)
- [ ] **SET-16**: Risk threshold (minimum signal count for severity)
- [ ] **SET-17**: Health threshold (minimum score for alerts)
- [ ] **SET-18**: Threshold changes require confirmation

### Settings - Team

- [ ] **SET-19**: Team page lists organization members
- [ ] **SET-20**: Owner can promote/demote members (OWNER <-> ADMIN <-> MEMBER)
- [ ] **SET-21**: Owner can remove members
- [ ] **SET-22**: Member list shows role badges
- [ ] **SET-23**: RBAC middleware enforces role-based access
- [ ] **SET-24**: Non-admins cannot access Settings pages

### Core Infrastructure

- [ ] **INFRA-01**: Next.js 15 App Router project structure
- [ ] **INFRA-02**: TypeScript configured with strict mode
- [ ] **INFRA-03**: Tailwind CSS v4 configured with OKLCH color space
- [ ] **INFRA-04**: shadcn/ui components installed
- [ ] **INFRA-05**: Inter font configured (variable weights)
- [ ] **INFRA-06**: JetBrains Mono font configured
- [ ] **INFRA-07**: Theme system with CSS custom properties
- [ ] **INFRA-08**: Dark mode default (Midnight preset)
- [ ] **INFRA-09**: Border radius max 8px (infrastructure aesthetic)
- [ ] **INFRA-10**: Body text 14px (information density)

### API & Data Layer

- [ ] **API-01**: API routes follow RESTful conventions
- [ ] **API-02**: API routes validate input with Zod schemas
- [ ] **API-03**: API routes return consistent error responses
- [ ] **API-04**: API routes are protected by RBAC middleware
- [ ] **API-05**: TanStack Query configured for server state
- [ ] **API-06**: TanStack Query cache configured
- [ ] **API-07**: React Query DevTools configured
- [ ] **API-08**: API errors are logged and reported

### Performance & Reliability

- [ ] **PERF-01**: Signal ingestion latency < 2 minutes
- [ ] **PERF-02**: Graph query response < 500ms
- [ ] **PERF-03**: Page load time < 2 seconds
- [ ] **PERF-04**: LLM response streaming starts < 1 second
- [ ] **PERF-05**: Code splitting configured for bundle optimization
- [ ] **PERF-06**: Images are optimized (WebP, lazy loading)
- [ ] **PERF-07**: 99.9% uptime target for signal ingestion

### Security

- [ ] **SEC-01**: All API routes validate CSRF tokens
- [ ] **SEC-02**: Sensitive data is encrypted at rest
- [ ] **SEC-03**: OAuth tokens are stored securely (httpOnly cookies)
- [ ] **SEC-04**: RBAC is enforced at route level
- [ ] **SEC-05**: Tenant data isolation enforced (user_id + org_id filters)
- [ ] **SEC-06**: SQL injection prevented via Prisma (parameterized queries)
- [ ] **SEC-07**: XSS prevention via React auto-escaping
- [ ] **SEC-08**: Rate limiting configured on API routes

### Error Handling & Degraded States

- [ ] **ERR-01**: React Error Boundaries wrap page sections
- [ ] **ERR-02**: Error Boundary shows user-friendly error message
- [ ] **ERR-03**: Error Boundary offers retry functionality where applicable
- [ ] **ERR-04**: Fallback UI shown when Composio is unavailable
- [ ] **ERR-05**: ProcessingState shows real progress (e.g., "Ingested 1,847 signals")
- [ ] **ERR-06**: Skeleton loaders are NOT used (violates Brand Principle 02)
- [ ] **ERR-07**: API errors display actionable guidance

### Testing

- [ ] **TEST-01**: Unit tests for business logic services
- [ ] **TEST-02**: Integration tests for API routes
- [ ] **TEST-03**: E2E tests for critical flows (OAuth, signal ingestion)
- [ ] **TEST-04**: Component tests for UI components
- [ ] **TEST-05**: Visual regression tests for key flows

### Deployment & Operations

- [ ] **DEPLOY-01**: Vercel deployment configured
- [ ] **DEPLOY-02**: Environment variables configured (DATABASE_URL, OPENROUTER_API_KEY, etc.)
- [ ] **DEPLOY-03**: PostgreSQL migrations are version-controlled
- [ ] **DEPLOY-04**: Database seeding script for test data
- [ ] **DEPLOY-05**: Monitoring configured (Vercel Analytics + custom metrics)
- [ ] **DEPLOY-06**: Error tracking configured
- [ ] **DEPLOY-07**: CI/CD pipeline for automated deployments

---

## Traceability

| Requirement ID | Phase | Status |
|---------------|-------|--------|

*Traceability will be populated by ROADMAP.md*

---

## v2 Requirements (Deferred)

- [ ] **V2-INT-05**: GitHub OAuth and signal ingestion
- [ ] **V2-INT-06**: HubSpot OAuth and signal ingestion
- [ ] **V2-INT-07**: Gong OAuth and signal ingestion
- [ ] **V2-INT-08**: Notion OAuth and signal ingestion
- [ ] **V2-INT-09**: Jira OAuth and signal ingestion
- [ ] **V2-GRAPH-09**: Graph layout algorithms (force-directed vs. hierarchical)
- [ ] **V2-GRAPH-10**: Graph filtering by time range
- [ ] **V2-GRAPH-11**: Graph export functionality
- [ ] **V2-HEALTH-09**: Health drill-down shows related Pulse Cards
- [ ] **V2-HEALTH-10**: Health benchmarks by industry/organization size
- [ ] **V2-SET-25**: SAML/SSO for enterprise customers
- [ ] **V2-SET-26**: Custom integrations (user-defined webhooks)
- [ ] **V2-SET-27**: Advanced team management (groups, permissions matrix)
- [ ] **V2-SET-28**: Notification preferences (email, Slack, in-app)
- [ ] **V2-SET-29**: Audit log for settings changes
- [ ] **V2-ASK-09**: AskClarity voice query support
- [ ] **V2-ASK-10**: AskClarity saves conversations
- [ ] **V2-ASK-11**: AskClarity exports insights to reports
- [ ] **V2-GRAPH-12**: Real-time collaboration (multiple users viewing graph)
- [ ] **V2-GRAPH-13**: Graph annotations and shared notes
- [ ] **V2-GRAPH-14**: Graph timeline view (chronological entity activity)
- [ ] **V2-GRAPH-15**: Graph insights (AI-generated summaries)
- [ ] **V2-HEALTH-11**: Health anomaly detection
- [ ] **V2-HEALTH-12**: Health goal tracking vs. actual
- [ ] **V2-MEMO-12**: Memo sharing via email
- [ ] **V2-MEMO-13**: Memo scheduling (custom delivery times)
- [ ] **V2-MEMO-14**: Memo templates (weekly, monthly, custom)
- [ ] **V2-MEMO-15**: Memo filtering by category/time/sender
- [ ] **V2-MEMO-16**: Memo export (PDF, CSV)
- [ ] **V2-MEMO-17**: Pulse Card bulk actions
- [ ] **V2-MEMO-18**: False Positive reporting flow
- [ ] **V2-MEMO-19**: Pulse Card custom views
- [ ] **V2-MEMO-20**: Decision Log page (historical decisions)
- [ ] **V2-DEC-01**: Decision Log captures decisions
- [ ] **V2-DEC-02**: Decisions linked to evidence (Pulse Cards, entities)
- [ ] **V2-DEC-03**: Decision outcome tracking (implemented/deferred)
- [ ] **V2-DEC-04**: Decision impact tracking
- [ ] **V2-DEC-05**: Decision search and filter
- [ ] **V2-SEC-09**: Content Security Policy (CSP) headers
- [ ] **V2-SEC-10**: API rate limiting per organization
- [ ] **V2-SEC-11**: Audit logging for data access
- [ ] **V2-SEC-12**: GDPR compliance features (data export, deletion)
- [ ] **V2-SEC-13**: IP allowlisting for admin users
- [ ] **V2-PERF-08**: Background job monitoring dashboard
- [ ] **V2-PERF-09**: Query performance monitoring
- [ ] **V2-PERF-10**: LLM cost tracking per organization
- [ ] **V2-PERF-11**: LLM cost alerts (budget thresholds)
- [ ] **V2-DEPLOY-08**: Staging environment configuration
- [ ] **V2-DEPLOY-09**: Canary deployments for major features
- [ ] **V2-DEPLOY-10**: Rollback procedures documented
- [ ] **V2-TEST-06**: E2E tests for multi-user scenarios
- [ ] **V2-TEST-07**: Load testing for signal ingestion
- [ ] **V2-TEST-08**: Security penetration testing

---

## Out of Scope

- [ ] **OUT-01**: Mobile apps (iOS, Android) — Web-only for MVP
- [ ] **OUT-02**: Email digest delivery — Web memo only
- [ ] **OUT-03**: Browser extension — Not in MVP scope
- [ ] **OUT-04**: Desktop app — Not in MVP scope
- [ ] **OUT-05**: White-label / multi-tenant SaaS — Single tenant initially
- [ ] **OUT-06**: Free tier — Paid-only from launch
- [ ] **OUT-07**: Public API — Internal use only initially
- [ ] **OUT-08**: Custom branding/theme beyond presets — Presets only initially
- [ ] **OUT-09**: Advanced analytics (funnels, cohorts) — Basic metrics only
- [ ] **OUT-10**: Data export (CSV, PDF) — Not in MVP
- [ ] **OUT-11**: Advanced RBAC (roles beyond 3, permissions matrix) — Simple OWNER/ADMIN/MEMBER for MVP
- [ ] **OUT-12**: Enterprise SSO (SAML, OIDC) — Google OAuth only initially
- [ ] **OUT-13**: Custom integrations beyond Composio catalog — No custom connectors
- [ ] **OUT-14**: Multi-language support — English only initially
- [ ] **OUT-15**: Real-time collaboration features — Not in MVP
- [ ] **OUT-16**: Voice/video features — Not in MVP
- [ ] **OUT-17**: Calendar integration — Not in MVP
- [ ] **OUT-18**: Task management features — Not in MVP
- [ ] **OUT-19**: Document library — Not in MVP
- [ ] **OUT-20**: Advanced AI features (fine-tuning, custom models) — Not in MVP

---

## Success Criteria

All v1 requirements are considered complete when:

1. User can create account and log in with Google OAuth
2. User can connect Slack and Linear
3. Signals are ingested and entities extracted
4. Morning Memo displays 5-7 Pulse Cards
5. Pulse Cards have Provenance Blocks and Action Trinity
6. AskClarity can answer questions with cited evidence
7. Org Health shows 0-100 score with breakdown
8. All pages use infrastructure aesthetic (sharp corners, dark mode)
9. Performance targets met (signal ingestion < 2min, graph query < 500ms)
10. Security measures implemented (RBAC, tenant isolation, rate limiting)

---

*Last Updated: February 27, 2026*
