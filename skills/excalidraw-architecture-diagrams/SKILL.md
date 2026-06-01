---
name: excalidraw-architecture-diagrams
description: Use when asked to create architecture diagrams, system maps, component graphs, data flow diagrams, sequence diagrams, dependency trees, or any visual documentation of a codebase or technical system in Excalidraw format. Also invoke when a user asks to "visualize", "map", "document the architecture of", or "diagram" any project, system, or workflow.
---

# Excalidraw Architecture Diagrams

## Overview

Produce `.excalidraw` files from deep codebase or system analysis via the Mermaid→Excalidraw pipeline. No browser, no REST API, no React host — just a Node.js script and a JSON file the user opens directly. Always produce **multiple diagrams at different depths** — a single flat diagram never captures a real system.

**Core principle:** Explore first, diagram second. A diagram is only as good as the understanding behind it. Never guess at relationships — trace them.

---

## Depth-First Exploration Strategy

Run all phases before writing a single diagram. The quality difference is enormous.

### Phase 1: Repository Reconnaissance

Read these files first — they reveal the full technical stack instantly:

| File | What to extract |
|------|----------------|
| `package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` | All dependencies, scripts, entrypoints |
| `docker-compose.yml` / `Dockerfile` | Services, ports, volumes, inter-service links |
| `.env.example` / config files | External services, databases, third-party APIs |
| `README.md` | Architecture intent, setup steps, system description |
| CI config (`.github/workflows/`, `.gitlab-ci.yml`) | Build steps, environments, deployment targets |

Then list the top-level directory structure. Identify immediately:
- What type of project is this? (monorepo, monolith, microservices, library, CLI)
- What framework? (React/Next.js, Express, FastAPI, Rails, Spring, etc.)
- What layer(s) are present? (frontend, backend, workers, infrastructure)

### Phase 2: Structural Mapping

Locate and read:

1. **Entry points** — `index.ts`, `main.py`, `app.py`, `server.ts`, `cmd/main.go`
2. **Router/controller layer** — all files defining routes, endpoints, or command handlers
3. **Service/domain layer** — business logic files (services/, domain/, use-cases/, handlers/)
4. **Data layer** — models, schemas, repositories, ORMs (models/, schema/, db/, prisma/)
5. **Shared utilities** — lib/, utils/, helpers/, common/
6. **Configuration** — config/, settings.py, config.ts

Build a mental map of which layers exist and how many files are in each.

### Phase 3: Import/Dependency Graph

Use grep to trace actual dependencies — don't guess:

```bash
# Find all imports in TypeScript/JavaScript
grep -r "^import\|^require\|from '" src/ --include="*.ts" --include="*.js" -h | sort | uniq

# Find all internal imports (what imports what within the project)
grep -r "from '\.\." src/ --include="*.ts" -l

# Python imports
grep -r "^from\|^import" src/ --include="*.py" -h | grep -v "^import os\|^import sys" | sort | uniq

# Find what uses a specific module
grep -r "from.*serviceX\|require.*serviceX" src/ -l
```

Look for:
- Circular dependencies (A→B→A)
- "God modules" imported by everything
- Layer violations (UI importing directly from DB layer)
- External service clients (where HTTP calls are made)

### Phase 4: Data Flow Tracing

Pick the 3 most important user-facing operations and trace them end-to-end:

1. **API request flow:** HTTP entry → router → middleware → controller → service → repository → DB → response
2. **Auth flow:** Login → token generation → middleware check → protected resource
3. **Key business operation:** E.g., order creation, file upload, payment, message send

For each, read the actual files in the chain. Note:
- What data transforms at each step
- What external calls are made (DB, cache, queue, external API)
- What error handling exists
- What async boundaries exist (queues, events, background jobs)

### Phase 5: Infrastructure & Deployment

Read:
- How many services/processes run?
- How do they communicate? (HTTP, gRPC, message queue, shared DB)
- What databases/caches/queues are used?
- What external APIs are called?
- How is it deployed? (K8s, ECS, Lambda, bare VMs)

---

## Diagram Types — Which to Create

Always produce a **suite** of diagrams, not one. Map them to what you found:

| Diagram Type | Use When | Mermaid Syntax |
|---|---|---|
| System Context | Has external services/users | `C4Context` or `graph LR` |
| Component Architecture | Multi-layer codebase | `graph TD` |
| Module Dependency | Complex import graph | `graph LR` |
| Sequence Diagram | Critical user flows | `sequenceDiagram` |
| Data Model | DB schema or domain model | `classDiagram` |
| Deployment Architecture | Multi-service/infrastructure | `graph LR` with clusters |
| State Machine | Complex state transitions | `stateDiagram-v2` |
| Data Flow | ETL, pipelines, event streams | `flowchart LR` |

**Minimum output for any real codebase:** Component architecture + at least one sequence diagram.

---

## Mermaid Syntax Reference

### Component / Dependency Graph

```mermaid
graph TD
  subgraph Frontend["Frontend (React)"]
    UI[App Shell]
    Pages[Pages]
    Components[Components]
    Store[Zustand Store]
  end

  subgraph Backend["Backend (Express)"]
    Router[API Router]
    Middleware[Auth Middleware]
    Controllers[Controllers]
    Services[Services]
    Repos[Repositories]
  end

  subgraph Infra["Infrastructure"]
    DB[(PostgreSQL)]
    Cache[(Redis)]
    Queue[RabbitMQ]
  end

  UI --> Pages --> Components
  Pages --> Store
  Store -->|API calls| Router
  Router --> Middleware --> Controllers --> Services --> Repos
  Repos --> DB
  Services --> Cache
  Services --> Queue
```

### Sequence Diagram (User Flow)

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant FE as Frontend
  participant API as API Gateway
  participant Auth as Auth Service
  participant Svc as Order Service
  participant DB as Database
  participant Queue as Message Queue

  User->>FE: Submit order
  FE->>API: POST /orders (Bearer token)
  API->>Auth: Validate token
  Auth-->>API: User context
  API->>Svc: createOrder(userId, items)
  Svc->>DB: BEGIN TRANSACTION
  Svc->>DB: INSERT order
  Svc->>DB: UPDATE inventory
  Svc->>DB: COMMIT
  Svc->>Queue: publish(order.created)
  Svc-->>API: OrderDTO
  API-->>FE: 201 Created
  FE-->>User: Confirmation screen
```

### Data Model (Class/ER)

```mermaid
classDiagram
  class User {
    +String id
    +String email
    +String passwordHash
    +DateTime createdAt
    +List~Order~ orders
    +login(password) bool
  }

  class Order {
    +String id
    +String userId
    +OrderStatus status
    +Decimal total
    +DateTime placedAt
    +List~OrderItem~ items
    +cancel() void
  }

  class OrderItem {
    +String id
    +String productId
    +Int quantity
    +Decimal unitPrice
  }

  class Product {
    +String id
    +String name
    +Decimal price
    +Int stockQty
  }

  User "1" --> "0..*" Order : places
  Order "1" --> "1..*" OrderItem : contains
  OrderItem "0..*" --> "1" Product : references
```

### Deployment / Infrastructure

```mermaid
graph LR
  subgraph Internet
    User([User Browser])
    MobileApp([Mobile App])
  end

  subgraph CDN["CDN / Edge"]
    CloudFront[CloudFront]
  end

  subgraph VPC["AWS VPC"]
    subgraph PublicSubnet["Public Subnet"]
      ALB[Load Balancer]
    end

    subgraph PrivateSubnet["Private Subnet"]
      API1[API Pod 1]
      API2[API Pod 2]
      Worker[Background Worker]
    end

    subgraph DataLayer["Data Layer"]
      RDS[(RDS PostgreSQL\nprimary)]
      RDSReplica[(RDS Replica\nread-only)]
      ElastiCache[(ElastiCache\nRedis)]
      SQS[SQS Queue]
    end
  end

  subgraph External
    Stripe[Stripe API]
    SendGrid[SendGrid]
    S3[S3 Bucket]
  end

  User --> CloudFront --> ALB
  MobileApp --> ALB
  ALB --> API1 & API2
  API1 & API2 --> RDS
  API1 & API2 --> ElastiCache
  API1 & API2 --> SQS
  API1 & API2 --> Stripe & SendGrid & S3
  SQS --> Worker
  Worker --> RDS
  API1 & API2 -->|reads| RDSReplica
```

### State Machine

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Submitted : submit()
  Submitted --> UnderReview : assign(reviewer)
  UnderReview --> Approved : approve()
  UnderReview --> Rejected : reject()
  UnderReview --> Draft : requestChanges()
  Approved --> Published : publish()
  Rejected --> [*]
  Published --> Archived : archive()
  Archived --> [*]
```

### Monorepo Package Dependencies

```mermaid
graph LR
  subgraph Apps
    Web[apps/web]
    Mobile[apps/mobile]
    API[apps/api]
  end

  subgraph Packages
    UI[packages/ui]
    Auth[packages/auth]
    Config[packages/config]
    Types[packages/types]
    Utils[packages/utils]
    DB[packages/db]
  end

  Web --> UI & Auth & Types & Config
  Mobile --> UI & Auth & Types & Config
  API --> Auth & DB & Types & Utils & Config
  Auth --> Types & Utils
  DB --> Types
  UI --> Types
```

---

## Output Pipeline

### Quick Path — Pure JSON (No npm install needed)

For simple diagrams where you know the element structure, construct `.excalidraw` JSON directly:

```javascript
// generate-diagram.mjs
import { writeFileSync } from "fs";

const diagram = {
  type: "excalidraw",
  version: 2,
  source: "https://excalidraw.com",
  elements: [
    // Rectangle
    {
      id: "rect1", type: "rectangle",
      x: 100, y: 100, width: 200, height: 80,
      strokeColor: "#1971c2", backgroundColor: "#d0ebff",
      fillStyle: "solid", strokeWidth: 2,
      roughness: 1, opacity: 100,
      text: "", fontSize: 16,
    },
    // Text label
    {
      id: "text1", type: "text",
      x: 150, y: 130, width: 100, height: 25,
      text: "API Service",
      fontSize: 16, fontFamily: 1,
      textAlign: "center", verticalAlign: "middle",
      strokeColor: "#1e1e1e",
    },
    // Arrow
    {
      id: "arrow1", type: "arrow",
      x: 300, y: 140, width: 100, height: 0,
      points: [[0, 0], [100, 0]],
      strokeColor: "#1e1e1e", strokeWidth: 2,
      startArrowhead: null, endArrowhead: "arrow",
    }
  ],
  appState: { gridSize: null, viewBackgroundColor: "#ffffff" },
  files: {}
};

writeFileSync("architecture.excalidraw", JSON.stringify(diagram, null, 2));
```

### Full Path — Mermaid → Excalidraw (Recommended for complex diagrams)

```bash
npm install @excalidraw/mermaid-to-excalidraw
```

```javascript
// generate-from-mermaid.mjs
import { parseMermaidToExcalidraw } from "@excalidraw/mermaid-to-excalidraw";
import { writeFileSync } from "fs";

async function mermaidToFile(mermaidCode, outputPath, label = "") {
  const { elements, files } = await parseMermaidToExcalidraw(mermaidCode);

  const excalidrawData = {
    type: "excalidraw",
    version: 2,
    source: "https://excalidraw.com",
    elements,
    appState: {
      gridSize: null,
      viewBackgroundColor: "#ffffff",
      currentItemFontFamily: 1,
    },
    files: files || {},
  };

  writeFileSync(outputPath, JSON.stringify(excalidrawData, null, 2));
  console.log(`✓ ${label || outputPath}`);
}

// Generate multiple diagrams in one run
const diagrams = [
  {
    label: "Component Architecture",
    file: "01-component-architecture.excalidraw",
    mermaid: `
graph TD
  subgraph Frontend
    UI[React App]
    Store[State Store]
  end
  subgraph Backend
    API[Express API]
    Services[Business Logic]
    DB[(PostgreSQL)]
  end
  UI --> Store --> API --> Services --> DB
    `
  },
  {
    label: "Auth Flow",
    file: "02-auth-sequence.excalidraw",
    mermaid: `
sequenceDiagram
  actor User
  participant FE as Frontend
  participant API
  participant DB as Database
  User->>FE: Enter credentials
  FE->>API: POST /auth/login
  API->>DB: SELECT user WHERE email=?
  DB-->>API: User record
  API-->>FE: JWT token
  FE-->>User: Dashboard
    `
  }
];

for (const { label, file, mermaid } of diagrams) {
  await mermaidToFile(mermaid.trim(), file, label);
}
```

Run it: `node generate-from-mermaid.mjs`

### Naming Convention for Output Files

Always number and name diagrams clearly:

```
01-system-context.excalidraw          # highest level: users + system + external deps
02-component-architecture.excalidraw  # layers and components
03-module-dependencies.excalidraw     # import/dependency graph
04-data-model.excalidraw              # DB schema / domain model
05-sequence-[flow-name].excalidraw    # one per key user flow
06-deployment.excalidraw              # infrastructure and hosting
```

---

## Depth Levels — What to Produce at Each Level

| Level | Name | What to Show | Diagram Type |
|-------|------|-------------|--------------|
| L0 | System Context | System as a black box + all external actors and services | `graph LR` with user actors |
| L1 | Container | Major deployable units (web app, API, workers, DBs) | `graph TD` with subgraphs |
| L2 | Component | Internal structure of each container | `graph TD` layered |
| L3 | Data Model | Tables/entities and their relationships | `classDiagram` or `erDiagram` |
| L4 | Sequence | Step-by-step flow for critical operations | `sequenceDiagram` |
| L5 | State | Lifecycle of key domain objects | `stateDiagram-v2` |

**Go to L4 minimum for any real system.** L0–L2 alone are insufficient.

---

## Patterns to Identify in Any Codebase

**Layered architecture** (most common):
```
Presentation → Application → Domain → Infrastructure
```

**Hexagonal / Ports & Adapters:**
```
Core domain ← (port interface) ← Adapters (HTTP, DB, Queue, CLI)
```

**Event-driven:**
```
Producer → Message Broker (Kafka/RabbitMQ/SQS) → Consumers
```

**Microservices:**
```
Services communicate via HTTP/gRPC or events; each owns its DB
```

**Monorepo with shared packages:**
```
apps/* depend on packages/*; packages/* must not depend on apps/*
```

**BFF (Backend for Frontend):**
```
React app → BFF (Next.js API) → Downstream microservices
```

**CQRS:**
```
Commands → Write model → Event store → Projections → Read model → Queries
```

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| One giant diagram with everything | Split by level: context → component → sequence |
| Arrows without labels | Label every arrow with the protocol/data being sent |
| Flat list of boxes, no grouping | Use `subgraph` to show layers, services, namespaces |
| Guessing relationships from filenames | Grep for actual imports before drawing a connection |
| Skipping sequences for "simple" systems | Sequences reveal hidden complexity — always do at least one |
| No external dependencies shown | Show every DB, cache, queue, third-party API |
| Missing error/failure paths in sequences | Add `alt error` blocks to sequence diagrams |
| Forgetting async boundaries | Explicitly mark queues, workers, webhooks, cron jobs |

---

## Worked Example: Express + React + PostgreSQL App

Given a repo with: `client/` (React), `server/` (Express), `db/` (Prisma schema)

**1. Read `package.json` in each directory** → identifies React 18, Express 4, Prisma, JWT, Redis

**2. Grep `server/src/routes/`** → finds `/auth`, `/users`, `/orders`, `/products`

**3. Trace `POST /orders`** → `routes/orders.ts` → `controllers/orderController.ts` → `services/orderService.ts` → `repositories/orderRepository.ts` → Prisma

**4. Read `prisma/schema.prisma`** → User, Order, OrderItem, Product models

**5. Check `docker-compose.yml`** → postgres, redis, and the app itself

**Output: 5 diagrams**

- `01-system-context.excalidraw` — User + Browser + API + PostgreSQL + Redis (L0)
- `02-component-architecture.excalidraw` — React↔Express layers with Prisma and Redis (L2)
- `03-data-model.excalidraw` — User/Order/OrderItem/Product ERD (L3)
- `04-sequence-place-order.excalidraw` — full sequence from React click to DB commit (L4)
- `05-sequence-auth.excalidraw` — login + JWT + refresh flow (L4)

---

## Quick Checklist Before Generating

- [ ] Read all dependency manifests (`package.json`, `pyproject.toml`, etc.)
- [ ] Identified all layers (presentation / application / domain / infrastructure)
- [ ] Traced at least one request end-to-end by reading actual files
- [ ] Found all external services (DB, cache, queues, third-party APIs)
- [ ] Chose one diagram per level (L0–L4 minimum)
- [ ] All arrows have labels
- [ ] `subgraph` groups used to cluster related components
- [ ] Output files named with numeric prefix for ordering
