# Relational Data Model

The data model for the MES is built securely within PostgreSQL. This document highlights the entity design, relationship patterns, and indexing strategies used to keep data consistent while the plant runs thousands of projects with a high flow of work.

## 🧊 Core Entities
1. **Projects/Orders**: The macro-container representing an end customer's deliverable. Has a global timeline.
2. **Tasks (Operations)**: A sub-unit of a Project. Represent discrete manufacturing steps (e.g., cutting, assembly, finishing).
3. **WorkCenters/Stations**: Physical or logical zones in the factory where particular Task types can be executed.
4. **Operators (Users)**: The factory floor personnel assigned or manually picking up Tasks.
5. **Events (Audit Log)**: Immutable records tracing state transitions of a Task over time, providing traceability.

## 📏 Relational Database Design
The schema adheres to 3rd Normal Form (3NF) to eliminate data anomalies. We favor strictly typed columns, explicit non-nullable configurations for core fields, and database-level constraints.

### Primary and Foreign Key Strategy
* **UUIDv4 Primary Keys**: Replacing sequential IDs with UUIDv4 masks business volume from competitors and supports future distributed multi-master setups cleanly.
* **Strict Foreign Keys**: Ensures complete referential integrity. (e.g., A task cannot reference a non-existent Project). `ON DELETE RESTRICT` is used aggressively to prevent accidental data purging of active tasks.
* **Compound Unique Constraints**: To enforce idempotency on state transitions, some associative tables use compound keys (e.g. `(task_id, assigned_operator_id)`).

## 🗺 Entity Relationship Diagram

```mermaid
erDiagram
    PROJECT {
        uuid id PK
        string serial_number UK
        string customer_name
        datetime created_at
        string status
    }
    
    TASK {
        uuid id PK
        uuid project_id FK
        uuid workcenter_id FK
        uuid operator_id FK
        string operation_type
        string current_status
        datetime estimated_duration
    }
    
    WORK_CENTER {
        uuid id PK
        string center_code UK
        int capacity
    }
    
    OPERATOR {
        uuid id PK
        string email UK
        string full_name
        boolean is_active
    }
    
    EVENT_LOG {
        uuid id PK
        uuid task_id FK
        uuid operator_id FK
        string previous_state
        string new_state
        datetime transition_time
    }

    PROJECT ||--|{ TASK : contains
    WORK_CENTER ||--|{ TASK : processes
    OPERATOR |o--|{ TASK : assigned_to
    TASK ||--|{ EVENT_LOG : tracks
    OPERATOR ||--|{ EVENT_LOG : triggers
```

## 🔍 Indexing & Query Optimization
Given the scale, queries without indexes scan tables completely.
* **B-Tree Indexes** are applied to all Foreign Keys to accelerate `JOIN` queries.
* **Partial Indexes** are used natively in Postgres. For example, indexing only pending tasks: `CREATE INDEX idx_pending_tasks ON tasks(workcenter_id) WHERE current_status = 'PENDING';` This keeps the index incredibly small and extremely fast for the Assignment Engine.
