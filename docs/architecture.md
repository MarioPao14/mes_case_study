# System Architecture

This document describes the high-level architecture, module responsibilities, and key design patterns for the MES (Manufacturing Execution System).

## 🏙 High-Level Architecture

The system follows a classic N-tier structure but leans heavily into a well-defined modular monolith pattern to support maintainability. 

```mermaid
graph TD
    Client[React SPA] --> |HTTPS / WSS| CDN[Load Balancer / Cloudflare]
    CDN --> API[NestJS API Gateway & Controllers]
    
    subgraph Backend [Backend Services]
        API --> Auth[Authentication Module]
        API --> Core[MES Core Services]
        API --> Sched[Task Scheduler & Assignment Engine]
        API --> Tele[Telemetry & Stats]
        Core --> EventHub[Event Publisher/Subscriber]
    end
    
    Backend --> |Read/Write| DB[(PostgreSQL)]
    Backend --> |Cache & PubSub| Redis[(Redis)]
    EventHub -.-> |Push Updates| Client
```

## 🧩 Component Responsibilities

1. **Frontend Application (React)**: Handles UI rendering, local state management, and real-time visualization. It operates statelessly regarding core business rules.
2. **NestJS API Layer**: Intercepts requests, validates DTOs, enforcing strict shape matching to avoid corrupted payloads, and manages JWT authentication.
3. **Core Services**: Encapsulates the domain logic (Project management, Workflow tracking, Work Center operations). 
4. **Assignment Engine**: A background or trigger-based service that evaluates machine or operator capacities against pending task queues.
5. **Event Hub Wrapper**: Abstracts the complexity of Websockets/SSE and Redis Pub/Sub, exposing a clean `.publish()` interface to the rest of the application.

## 🔌 API Layer Design
We utilized REST semantics for standard CRUD operations and query retrieval. To ensure absolute data consistency, incoming traffic goes through **Validation Pipes** using `class-validator`. Any payload carrying unspecified properties or invalid types is instantly rejected, protecting the Core Services.

## ⚡ Caching Strategy
Due to the computationally heavy nature of the Flightboard (which aggregates statuses from multiple active tables) and the Statistics module, these computations cannot run against PostgreSQL on every page load.
* **Write-through approach**: Core write operations mutate PostgreSQL and immediately invalidate or update the specific Redis keys affected.
* **Short-lived aggregations**: Dashboards read primarily from Redis, resulting in `< 50ms` payload delivery compared to `> 800ms` raw Database analytical queries.

## 🔄 Event-Driven Updates
A defining architectural shift was moving away from HTTP polling toward an event-driven architecture to keep connected operators in sync.

```mermaid
sequenceDiagram
    actor Operator 1
    actor Operator 2
    participant API as NestJS Server
    participant DB as PostgreSQL
    participant R as Redis Pub/Sub
    
    Operator 2->>API: Subscribe to SSE stream
    Operator 1->>API: Move Task X to "In Progress"
    API->>DB: UPDATE task_status = 'IN_PROGRESS'
    DB-->>API: Row updated successfully
    API->>R: Publish Event(TaskX, 'IN_PROGRESS')
    R-->>API: Emit to local node listeners
    API-->>Operator 2: Push SSE Event: { task: X, state: 'IN_PROGRESS' }
```
This paradigm freed up the Node.js event loop massively and ensured zero-lag updates on the factory floor.

## ☁️ Deployment Model
The application is deployed on **Render**:
* **Web Services**: Stateless Node.js dockerized containers, capable of horizontal scaling.
* **Managed Database**: Render Managed PostgreSQL.
* **Managed Redis**: Used for cross-instance Pub/Sub messaging and high-speed key-value storage.
* **CI/CD Pipeline**: GitHub Actions runs the Jest automated test suite, strictly enforcing that unit tests pass before promoting to production. Semantic Versioning is fully automated based on semantic commit structures.
