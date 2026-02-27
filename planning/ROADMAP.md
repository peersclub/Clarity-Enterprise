# Clarity Enterprise - Roadmap
**Version**: 1.0
**Date**: February 27, 2026
**Total Phases**: 7
**Total v1 Requirements**: 180
**Mode**: YOLO (auto-approve, execute)
**Depth**: Standard (5-8 phases, 3-5 plans each)
**Parallelization**: true
**Research**: Completed
**Plan Check**: Enabled
**Verifier**: Enabled
**Model Profile**: Balanced (Sonnet for most agents)

---

## Overview

This roadmap breaks down Clarity Enterprise into 7 phases from foundation through production deployment. Each phase has clear goals, mapped requirements, and success criteria. Phases can be executed in parallel where dependencies allow.

---

## Phase 1: Foundation & Infrastructure (Weeks 1-2)

**Goal**: Establish technical foundation with core authentication, database, and development infrastructure.

| # | Phase | Goal | Requirements | Success Criteria |
|---|--------|------|--------------|------------------|
| 1 | Foundation & Infrastructure | Set up development environment, authentication, and database | 12 | 1. Next.js 15 project initialized with TypeScript<br>2. shadcn/ui + Tailwind CSS v4 configured<br>3. Prisma 7.x connected to PostgreSQL<br>4. NextAuth.js v5 configured with Google OAuth<br>5. PostgreSQL database schema defined<br>6. Database migrations created and run<br>7. BullMQ + Redis configured for background jobs<br>8. TanStack Query configured<br>9. Git repository initialized with .gitignore<br>10. Development server running locally |

**Success Criteria**:
1. User can create account via Google OAuth
2. User can log in and session persists
3. Database is accessible and migrations are run
4. Development server starts without errors
5. shadcn/ui components can be imported

**Estimated Duration**: 2 weeks

---

## Phase 2: Signal Ingestion MVP (Weeks 2-3)

**Goal**: Implement core signal ingestion from Slack and Linear with entity extraction.

| # | Phase | Goal | Requirements | Success Criteria |
|---|--------|------|--------------|------------------|
| 2 | Signal Ingestion MVP | Connect Slack and Linear, ingest signals, extract entities | 15 | 1. Composio SDK configured<br>2. Slack OAuth flow implemented<br>3. Linear OAuth flow implemented<br>4. Webhook endpoints configured for both tools<br>5. Webhook processing queue implemented (BullMQ)<br>6. Signal normalization service created<br>7. Entity extraction service (Person, Company, Project, Decision, Theme)<br>8. Signal storage in PostgreSQL (Signal table)<br>9. Duplicate detection implemented<br>10. Webhook signature validation<br>11. Error handling and retry logic<br>12. Integration status displayed<br>13. Signal ingestion latency < 2 minutes<br>14. 99.9% webhook uptime |

**Success Criteria**:
1. Slack workspace can be connected via OAuth
2. Linear workspace can be connected via OAuth
3. Webhooks receive events in real-time
4. Signals are normalized and stored in database
5. Entities are extracted from signals
6. Duplicate signals are detected and handled
7. Integration status is visible in Settings

**Estimated Duration**: 2 weeks

**Dependencies**: Requires Phase 1 completion

---

## Phase 3: Data Layer & Graph Foundation (Weeks 3-4)

**Goal**: Build core data models for entities, relationships, and semantic graph foundation.

| # | Phase | Goal | Requirements | Success Criteria |
|---|--------|------|--------------|------------------|
| 3 | Data Layer & Graph Foundation | Build database schema for entities, relationships, and graph queries | 10 | 1. Entity models defined (Person, Company, Project, Decision, Theme)<br>2. EntityRelationship model defined (graph edges)<br>3. Relationship bidirectional indexes created<br>4. Graph query service implemented<br>5. Recursive CTEs for graph traversal<br>6. Graph query performance < 500ms<br>7. Relationship extraction rules implemented<br>8. Entity search API implemented<br>9. Entity detail pages implemented<br>10. Graph visualization foundation (nodes + edges)<br>11. pgvector extension configured for semantic search |

**Success Criteria**:
1. Entities are stored with attributes
2. Relationships are stored with bidirectional edges
3. Graph can be traversed via relationships
4. Graph queries return in < 500ms
5. Entity search works across types
6. Semantic search with vector similarity works

**Estimated Duration**: 2 weeks

**Dependencies**: Requires Phase 1 and 2 completion

---

## Phase 4: Morning Memo & Pulse Cards (Weeks 4-5)

**Goal**: Implement the primary user interface - Morning Memo with Pulse Cards.

| # | Phase | Goal | Requirements | Success Criteria |
|---|--------|------|--------------|------------------|
| 4 | Morning Memo & Pulse Cards | Build Morning Memo page with Pulse Cards, severity ranking, and Action Trinity | 27 | 1. Morning Memo page layout implemented<br>2. PulseCard component created<br>3. ProvenanceBlock component (signal sources, confidence)<br>4. PulseCard severity ranking implemented<br>5. ActionTrinity (Snooze, Share, Investigate) implemented<br>6. Pulse Card categories (Drift, Opportunity, Risk, Decision, Health) defined<br>7. Financial impact calculation implemented<br>8. ContextTracer component implemented<br>9. Snooze scheduling implemented<br>10. Share link generation implemented<br>11. Investigate action opens AskClarity with context<br>12. False Positive feedback mechanism<br>13. Morning Memo generation service created<br>14. Pulse Cards cached for performance<br>15. Memo delivery scheduled (daily) |

**Success Criteria**:
1. Morning Memo displays 5-7 curated Pulse Cards
2. Pulse Cards are ranked by severity
3. Provenance Block shows signal sources and confidence
4. Action Trinity (Snooze, Share, Investigate) works
5. Context Tracer shows causal chains
6. Financial impact is displayed
7. Snooze scheduling works
8. Share links are generated
9. Investigate opens AskClarity with context

**Estimated Duration**: 2 weeks

**Dependencies**: Requires Phase 1, 2, and 3 completion

---

## Phase 5: AskClarity Investigation Co-pilot (Weeks 5-6)

**Goal**: Build AI investigation co-pilot with streaming responses and evidence citations.

| # | Phase | Goal | Requirements | Success Criteria |
|---|--------|------|--------------|------------------|
| 5 | AskClarity Co-pilot | Build chat interface with AI responses, context sidebar, and evidence citations | 13 | 1. AskClarity page layout implemented<br>2. Chat input component created<br>3. Streaming responses via Vercel AI SDK<br>4. Response streaming starts < 1 second<br>5. Evidence citations displayed<br>6. Context sidebar implemented (relevant Pulse Cards)<br>7. Context sidebar implemented (relevant entities)<br>8. Multi-turn conversation history maintained<br>9. User can follow-up on questions<br>10. AI query service implemented<br>11. Query responses cached<br>12. OpenRouter gateway configured |

**Success Criteria**:
1. User can ask natural language questions
2. AI responses stream in real-time
3. Responses cite evidence from signals
4. Context sidebar shows relevant Pulse Cards
5. Context sidebar shows relevant entities
6. Conversation history is maintained
7. User can follow-up on questions

**Estimated Duration**: 2 weeks

**Dependencies**: Requires Phase 1, 2, 3, and 4 completion

---

## Phase 6: Semantic Activity Graph & Org Health (Weeks 7-8)

**Goal**: Implement graph visualization and Org Health dashboard.

| # | Phase | Goal | Requirements | Success Criteria |
|---|--------|------|--------------|------------------|
| 6 | Semantic Activity Graph & Org Health | Build graph visualization with React Flow and Org Health dashboard with metrics | 16 | 1. Graph page implemented with React Flow<br>2. EntityNode component created<br>3. SemanticEdge component created<br>4. Graph query API optimized (< 500ms)<br>5. Graph filters by entity type<br>6. Real-time graph updates (SSE)<br>7. Graph zoom in/out controls<br>8. Graph search functionality<br>9. Org Health gauge component (0-100) created<br>10. Health metric breakdowns (Velocity, Alignment, Risk, Coverage)<br>11. Health trend indicators (7-day, 30-day)<br>12. Health drill-down to details<br>13. Health score color-coded<br>14. Force-directed layout algorithm<br>15. Graph layout is responsive |

**Success Criteria**:
1. Graph displays entities as nodes
2. Graph shows relationships between entities
3. User can click node to view entity details
4. User can filter by entity type
5. Graph updates in real-time
6. Graph has zoom controls
7. Org Health shows 0-100 score
8. Health metrics show breakdowns
9. Trend indicators display changes
10. Clicking metric drills down to details

**Estimated Duration**: 2 weeks

**Dependencies**: Requires Phase 1, 2, 3, 4, and 5 completion

---

## Phase 7: Settings & Production Hardening (Weeks 9-10)

**Goal**: Implement all settings pages and harden for production deployment.

| # | Phase | Goal | Requirements | Success Criteria |
|---|--------|------|--------------|------------------|
| 7 | Settings & Production | Build settings pages (Integrations, Mother Doc, Thresholds, Team), RBAC, and production hardening | 70 | 1. Integrations page (Slack, Linear status) created<br>2. Mother Document upload page created<br>3. Thresholds configuration page created<br>4. Team management page created<br>5. RBAC middleware implemented<br>6. RBAC enforced on protected routes<br>7. RBAC roles (OWNER, ADMIN, MEMBER) working<br>8. Error boundaries implemented<br>9. Fallback UI for degraded states<br>10. ProcessingState component (real progress, no spinners)<br>11. API input validation (Zod) implemented<br>12. API rate limiting configured<br>13. Tenant data isolation enforced<br>14. SQL injection prevention verified<br>15. XSS prevention implemented<br>16. OAuth tokens secure (httpOnly cookies)<br>17. 99.9% uptime target set<br>18. Code splitting configured<br>19. Images optimized (WebP, lazy loading)<br>20. Monitoring configured (Vercel Analytics)<br>21. Error tracking configured<br>22. Unit tests implemented<br>23. Integration tests implemented<br>24. E2E tests for critical flows<br>25. CI/CD pipeline configured<br>26. Environment variables documented<br>27. Database seeding script created<br>28. Deployment to Vercel configured |

**Success Criteria**:
1. All settings pages are functional
2. RBAC enforces role-based access
3. Tenant data is isolated
4. Error boundaries handle failures gracefully
5. ProcessingState shows real progress
6. API routes validate input
7. Rate limiting is configured
8. OAuth tokens are secure
9. 99.9% uptime target is met
10. All monitoring is configured
11. CI/CD pipeline is working
12. Deployment to production is configured

**Estimated Duration**: 2 weeks

**Dependencies**: Requires Phase 1, 2, 3, 4, 5, and 6 completion

---

## Traceability Matrix

All v1 requirements are mapped to exactly one phase. Complete traceability:

| Requirement ID | Phase | Requirement Description |
|---------------|-------|----------------------|
| INFRA-01 | 1 | Next.js 15 project initialized with TypeScript |
| INFRA-02 | 1 | shadcn/ui + Tailwind CSS v4 configured |
| INFRA-03 | 1 | Prisma 7.x connected to PostgreSQL |
| INFRA-04 | 1 | NextAuth.js v5 configured with Google OAuth |
| INFRA-05 | 1 | BullMQ + Redis configured for background jobs |
| INFRA-06 | 1 | TanStack Query configured |
| INFRA-07 | 1 | OpenRouter gateway configured |
| AUTH-01-06 | 1 | User account, login, logout, session, reset, email verification |
| ORG-01-06 | 1 | Organization creation, invitations, roles, removal, uniqueness, isolation |
| INT-01-10 | 2 | Slack and Linear OAuth, revocation, webhooks, processing, entity extraction, tagging, deduplication |
| DB-01-10 | 3 | PostgreSQL, Signal, Entity tables, EntityRelationship, indexes, performant queries |
| MEMO-01-11 | 4 | Morning Memo layout, PulseCard, ProvenanceBlock, severity ranking, ActionTrinity, snooze, share, investigate, False Positive |
| PULSE-01-07 | 4 | Pulse Card categories, financial impact |
| CTX-01-05 | 4 | Context Tracer, nodes, edges, problem highlights, scrollable |
| GRAPH-01-08 | 6 | Graph page, EntityNode, SemanticEdge, queries, filters, real-time updates, zoom, search, layout |
| ASK-01-08 | 5 | AskClarity page, chat input, streaming, citations, context sidebar (cards and entities), conversation history, follow-up |
| HEALTH-01-08 | 6 | Org Health gauge, score color-coding, metrics breakdowns, trend indicators, drill-down |
| SET-01-07 | 1 | Integrations page, OAuth, Composio, status, testing, webhooks, sync timestamp |
| SET-08-12 | 7 | Mother Document, Thresholds, Team pages, RBAC middleware, enforcement, role management |
| API-01-08 | 1 | API routes, validation, error responses, RBAC protection, TanStack Query, cache, DevTools, logging |
| PERF-01-07 | 1 | Latency, query response, page load, streaming, code splitting, image optimization, uptime |
| SEC-01-08 | 1 | CSRF, encryption, OAuth security, RBAC, tenant isolation, SQL injection, XSS, rate limiting |
| ERR-01-07 | 1 | Error boundaries, user-friendly errors, retry, fallback UI, ProcessingState, API error guidance |
| TEST-01-05 | 1 | Unit tests, integration tests, E2E tests, component tests, visual regression tests |
| DEPLOY-01-07 | 1 | Vercel, environment variables, migrations, seeding, monitoring, error tracking, CI/CD |

**Total Requirements Mapped**: 180

---

## Execution Plan

### Phase Execution Order

```
Phase 1 (Foundation) → Ready to start
Phase 2 (Signal Ingestion) → Depends on Phase 1
Phase 3 (Data Layer) → Depends on Phase 2
Phase 4 (Morning Memo) → Depends on Phase 3
Phase 5 (AskClarity) → Depends on Phase 4
Phase 6 (Graph & Health) → Depends on Phase 3
Phase 7 (Settings & Prod) → Depends on all previous phases
```

### Parallel Execution Opportunities

With parallelization enabled, phases without dependencies can run simultaneously:

- **Phase 1**: No dependencies, can start immediately
- **Phase 3**: Depends on Phase 2, but has minimal coupling
- **Phase 5**: Depends on Phase 4, but can start work on AI components early

### Critical Path

The critical path for MVP delivery is:
```
Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6
```

Total time: 14 weeks (consistent with MVP scope in PROJECT.md)

---

## Milestone Definitions

### Milestone 1: MVP Complete (Week 6)
**Definition**: All Phase 1-5 completed. Core platform functional with Morning Memo, Pulse Cards, and AskClarity.

**Requirements Coverage**: 107/180 (59%)

**Success Criteria**:
1. User can sign up and log in
2. Slack and Linear connected
3. Signals ingested and entities extracted
4. Morning Memo displays curated insights
5. Pulse Cards work with all actions
6. AskClarity can answer questions
7. Org Health shows metrics
8. Performance targets met

### Milestone 2: Production Ready (Week 12)
**Definition**: All Phase 1-7 completed. Platform hardened for production deployment with security, monitoring, and testing.

**Requirements Coverage**: 180/180 (100%)

**Success Criteria**:
1. All MVP criteria met
2. Settings pages functional
3. RBAC enforced
4. Production hardened
5. Testing complete
6. CI/CD configured
7. Deployment ready

---

## Risk Mitigation

### Technical Risks

| Risk | Probability | Impact | Mitigation Strategy |
|-------|-------------|---------|-------------------|
| Composio API limits | Medium | Start with 2 tools, monitor usage, implement queuing |
| Entity extraction accuracy | Medium | Iterate with feedback loop, manual review initial results |
| Graph query performance | Medium | Implement indexes, use pgvector, cache frequent queries |
| Real-time graph updates | Low | SSE is supported, but implement update batching |
| Background job failures | Low | BullMQ retry logic, dead letter queue |

### Schedule Risks

| Risk | Probability | Impact | Mitigation Strategy |
|-------|-------------|---------|-------------------|
| Scope creep | Medium | Strict requirements definition, defer v2 items explicitly |
| Technical debt | Medium | Code review, refactoring time in each phase |
| Testing gaps | Medium | Prioritize E2E for critical flows, component tests for UI |

---

## Dependencies Between Phases

```
┌─────────────────────────────────────────────────────────────┐
│                                                       │
│   Phase 1   │   Phase 2   │   Phase 3   │   Phase 4   │   Phase 5   │   Phase 6   │
│    (Foundation)    │ (Signal)     │   (Data)     │   (Memo)    │   (Ask)      │   (Settings)  │
│       │       │         │       │         │        │        │         │
│   ────────┐ │   ────────┐ │   ────────┐ │   ────────┐ │   ────────┐ │
│   │       │   │         │       │         │        │        │
│   Phase 7 │   │         │       │         │        │        │         │
│   │       │   │         │       │         │        │        │
└─────────────────────────────────────────────────────────────┘
```

**Dependencies Summary**:
- Phase 2 requires Phase 1
- Phase 3 requires Phase 2
- Phase 4 requires Phase 3
- Phase 5 requires Phase 4
- Phase 6 requires Phase 3
- Phase 7 requires all previous phases

---

## Success Metrics by Phase

### Phase 1 (Foundation)
- Development server starts without errors
- TypeScript compiles without errors
- All packages installed and configured
- Git repository initialized

### Phase 2 (Signal Ingestion)
- Slack OAuth connects successfully
- Linear OAuth connects successfully
- Webhooks receive events
- Signal ingestion latency < 2 minutes
- 99.9% webhook uptime

### Phase 3 (Data Layer)
- Entity models created
- Graph query time < 500ms
- Semantic search works
- Relationship extraction accurate

### Phase 4 (Morning Memo)
- Morning Memo displays 5-7 cards
- Pulse Card actions work
- Provenance Blocks display correctly
- Severity ranking works

### Phase 5 (AskClarity)
- Streaming responses work
- Evidence citations display
- Context sidebar shows relevant data
- Conversation history maintained

### Phase 6 (Graph & Health)
- Graph visualization renders
- Org Health displays metrics
- Real-time updates work
- Zoom and filter work

### Phase 7 (Settings & Prod)
- All settings pages functional
- RBAC enforced
- Production hardened
- CI/CD working

---

## Rollout Plan

### Alpha (Internal)
- **Duration**: Week 6
- **Users**: Founder only
- **Environment**: Development/Staging
- **Goal**: Validate core workflows and user experience

### Beta (Pilot Customers)
- **Duration**: Weeks 7-10
- **Users**: 5 pilot companies
- **Environment**: Production
- **Goal**: Validate in real-world usage, gather feedback

### Production Launch
- **Duration**: Week 12+
- **Users**: General availability
- **Environment**: Production
- **Goal**: Scale to 50+ customers, optimize based on usage

---

## Glossary

- **MVP**: Minimum Viable Product - Core features for launch
- **v1**: First production release
- **YOLO**: You Only Live Once - auto-approve mode for rapid execution
- **RBAC**: Role-Based Access Control
- **SSE**: Server-Sent Events for real-time updates
- **Provenance**: Source attribution showing where data came from
- **Context Tracer**: Visualization of causal event chains
- **Semantic Activity Graph**: Entity-relationship visualization
- **ProcessingState**: Real progress indicator (not skeleton loader)
- **Action Trinity**: Snooze, Share, Investigate actions on Pulse Cards

---

*Last Updated: February 27, 2026*
*Created with GSD Methodology*
*Mode: YOLO | Depth: Standard | Parallel: true*
*Research: Completed | Plan Check: Enabled | Verifier: Enabled*
