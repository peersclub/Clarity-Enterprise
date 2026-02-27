# Clarity Enterprise - Project Manifest
## The Business Operating System for Scaling Companies

---

## Project Overview

**Clarity Enterprise** builds the most accurate real-time map of how a business actually works — decisions, relationships, and context — and uses that map as the fabric on which every intelligence layer is built.

### Core Value Proposition

- **Real-time Business Intelligence**: Automatically ingest signals from 7+ tools (Slack, Linear, GitHub, HubSpot, Gong, Notion, Jira)
- **Semantic Activity Graph**: Map business operations as entities, relationships, and causal chains
- **Proactive Detection**: Identify drift, risks, and opportunities before they impact outcomes
- **AI-Native Investigation**: AskClarity co-pilot for deep dives into business questions
- **Capital Protection**: $150K-$2M ARR customers need confidence in their business operations

### Target Market

- **ICP**: Series A+ companies (50-500 employees)
- **Arr Range**: $150K - $2M ARR
- **Pain Point**: Executive teams lack visibility into real business operations
- **Competition**: Linear (product operations), Gong (revenue intelligence), Mixpanel (analytics)
- **Differentiation**: Only platform unifying all tools in semantic graph with proactive intelligence

---

## The Mental Model

> **"The Central Idea"**
>
> Clarity builds the most accurate real-time map of how a business actually works — decisions, relationships, and context — and uses that map as the fabric on which every intelligence layer is built.

### Five Things That Must Always Be True

| Principle | What It Means |
|-----------|---------------|
| **No Magic AI** | Every insight is traceable to source signals with provenance |
| **Show the Engine** | Processing states, confidence scores, signal counts visible |
| **Signal Notation** | Explicit confidence ranges, never opaque "AI found..." |
| **Infrastructure Aesthetic** | Sharp corners, dense UI, dark mode default |
| **System Over Software** | Feels like Datadog/Linear, not Notion/Asana |

---

## Technology Stack

### Frontend
```
Framework:    Next.js 15 (App Router)
UI:           shadcn/ui + Tailwind CSS v4
State:        Zustand
Data Fetching: TanStack Query (React Query v5)
Auth:         NextAuth.js v5 (Google OAuth)
Real-time:    SSE (Server-Sent Events)
Charts:       Recharts + React Flow (graph viz)
Icons:        Lucide React
```

### Backend
```
Language:     TypeScript
Runtime:      Node.js 18+
Database:     PostgreSQL 16+
ORM:          Prisma 7.x
Queue:        BullMQ + Redis
Auth:         NextAuth.js v5
API Routes:   Next.js API routes
```

---

## Key Features

### 1. Morning Memo (Primary Surface)
- Daily delivery of 5-7 curated Pulse Cards
- Severity ranking (critical, warning, info, healthy)
- Provenance blocks showing signal sources and confidence
- Action Trinity on every card (Snooze, Share, Investigate)

### 2. Pulse Cards
- **Categories**: Drift Detected, Opportunity Identified, Risk Alert, Decision Needed, Health Update
- **Financial Impact**: Estimated dollar value of opportunity/risk
- **Context Tracer**: Visual causal chain showing breakdown points
- **Confidence Scores**: Explicit notation (confidence: 0.87)
- **Tool Attribution**: Source badges (slack:3, linear:1, github:2)

### 3. Semantic Activity Graph
- Node-based visualization of business entities
- Entity types: People, Companies, Projects, Decisions, Themes
- Edge types: owns, depends-on, blocked-by, influences, reports-to
- Interactive exploration (click to zoom, filter by entity type)
- Real-time updates as new signals arrive

### 4. AskClarity Investigation Co-pilot
- Natural language queries about business operations
- Streaming responses with cited evidence
- Context sidebar with pre-loaded relevant artifacts
- Multi-turn conversations with state management

---

## MVP Scope

### Phase 1 (MVP - 6 weeks)
- ✅ Core infrastructure (Next.js, Prisma, PostgreSQL)
- ✅ Authentication (NextAuth v5, Google OAuth)
- ✅ Signal ingestion from 2 tools (Slack, Linear)
- ✅ Entity extraction and graph building
- ✅ Morning Memo with Pulse Cards
- ✅ Basic Pulse Cards (ProvenanceBlock, ActionTrinity)
- ✅ AskClarity investigation co-pilot (basic)

### Phase 2 (Expansion - 4 weeks)
- ✅ 5 additional integrations (GitHub, HubSpot, Gong, Notion, Jira)
- ✅ Semantic Activity Graph visualization
- ✅ Org Health dashboard
- ✅ Decision log
- ✅ Settings pages (integrations, mother doc, thresholds, team)

### Phase 3 (Production - 2 weeks)
- ✅ RBAC middleware
- ✅ Tenant data isolation
- ✅ Background job monitoring
- ✅ Error boundaries and fallback UI
- ✅ Performance optimization
- ✅ Production deployment

---

## Success Metrics

### Technical
- Signal ingestion latency < 2 minutes
- Graph query response < 500ms
- 99.9% uptime for signal ingestion
- Zero data loss across tool integrations

### Business
- 5 pilot customers in 3 months
- $150K ARR from pilot customers
- NPS > 70
- < 10% churn in first 90 days

---

## Non-Goals (Explicit Out of Scope)

- Mobile apps (web-only initially)
- Email digest (web memo only)
- Custom integrations beyond Composio catalog
- White-label / multi-tenant SaaS platform
- Enterprise features beyond RBAC (SAML, SSO)
- Free tier (paid-only initially)

---

## Requirements

### Validated

(None yet — ship to validate)

### Active

Based on the comprehensive documentation provided, the following requirements are hypothesized:

#### Core Infrastructure
- [ ] **INFRA-01**: Set up Next.js 15 project with App Router
- [ ] **INFRA-02**: Configure shadcn/ui + Tailwind CSS v4
- [ ] **INFRA-03**: Set up Prisma 7.x with PostgreSQL connection
- [ ] **INFRA-04**: Configure NextAuth.js v5 with Google OAuth
- [ ] **INFRA-05**: Set up BullMQ + Redis for background jobs
- [ ] **INFRA-06**: Configure TanStack Query for data fetching
- [ ] **INFRA-07**: Set up OpenRouter gateway for LLM calls

#### Integrations
- [ ] **INT-01**: Configure Composio SDK
- [ ] **INT-02**: Implement Slack OAuth and signal ingestion
- [ ] **INT-03**: Implement Linear OAuth and signal ingestion
- [ ] **INT-04**: Create webhook processing pipeline
- [ ] **INT-05**: Implement entity extraction from signals

#### Database Schema
- [ ] **DB-01**: Define User model
- [ ] **DB-02**: Define Organization model
- [ ] **DB-03**: Define OrgMember model with RBAC
- [ ] **DB-04**: Define Integration model
- [ ] **DB-05**: Define Signal model
- [ ] **DB-06**: Define Entity model (Person, Company, Project, Decision, Theme)
- [ ] **DB-07**: Define EntityRelationship model for graph edges
- [ ] **DB-08**: Define PulseCard model
- [ ] **DB-09**: Define ProvenanceBlock model
- [ ] **DB-10**: Define ContextTrace model

#### Morning Memo & Pulse Cards
- [ ] **MEMO-01**: Implement Morning Memo page layout
- [ ] **MEMO-02**: Create PulseCard component
- [ ] **MEMO-03**: Implement ProvenanceBlock component
- [ ] **MEMO-04**: Implement ActionTrinity (Snooze/Share/Investigate)
- [ ] **MEMO-05**: Implement PulseCard severity ranking

#### Semantic Activity Graph
- [ ] **GRAPH-01**: Set up React Flow for graph visualization
- [ ] **GRAPH-02**: Create EntityNode component
- [ ] **GRAPH-03**: Create SemanticEdge component
- [ ] **GRAPH-04**: Implement graph query API

#### AskClarity Co-pilot
- [ ] **ASK-01**: Implement AskClarity chat interface
- [ ] **ASK-02**: Implement streaming responses (Vercel AI SDK)

### Out of Scope
- **Mobile apps** — Web-only initially
- **Email digest** — Web memo only
- **Custom integrations** — Beyond Composio catalog
- **Free tier** — Paid-only initially

---

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Next.js 15 App Router | Latest stable, performance, server components | — Pending |
| shadcn/ui + Tailwind v4 | Full theme control, infrastructure aesthetic | — Pending |
| Prisma + PostgreSQL | Type-safe, mature, supports complex relations | — Pending |
| Composio for integrations | Replaces 6+ months of connector engineering | — Pending |
| Rowboat for orchestration | Multi-agent pipeline, already proven | — Pending |
| OpenRouter for LLM | Model routing, cost control, fallback | — Pending |

---

*Last updated: February 27, 2026 after initialization*
