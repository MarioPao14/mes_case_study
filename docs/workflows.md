# Workflows & Domain Logic

In a Manufacturing Execution System, state machines are the heart of the domain. This document explores how workflows transit and how tasks are queued.

## 🔁 Production Workflow Lifecycle

The journey of any manufacturing unit (Task) must be deterministic. The system enforces strict state transitions. A task cannot jump from `PENDING` to `COMPLETED` without passing through an active state.

```mermaid
stateDiagram-v2
    [*] --> ORPHAN: Created (Missing Material)
    ORPHAN --> PENDING: Material Arrived
    PENDING --> ASSIGNED: Engine Allocates Task
    ASSIGNED --> IN_PROGRESS: Operator Starts Task
    IN_PROGRESS --> PAUSED: Issue Detected / Break
    PAUSED --> IN_PROGRESS: Resumed
    IN_PROGRESS --> COMPLETED: Operator Finishes
    COMPLETED --> [*]
```

## ⚙️ Task Assignment Logic Overview

The traditional model requires supervisors to manually hand tasks to operators. Our system automates this via the **Assignment Engine**:

1. **Queue Rank Aggregation**: Pending tasks are sorted based on chronological priority, due dates, and special internal flags (e.g., prototype simulations).
2. **Workload Analysis**: The engine checks `WorkCenters` and evaluates the active `Operators` connected to them. 
3. **Availability Filter**: It strictly ignores any operator marked offline, or already burdened with max-capacity `IN_PROGRESS` tasks.
4. **Binding**: Using transaction blocks, the engine pairs the optimal task to an available operator and initiates an Event to alert the floor. 

## 🛡 Concurrency Considerations (Race Conditions)

Because multiple operators or the automated engine might query the task pool at the same exact millisecond, **Race Conditions** are a severe threat. 

If Task A is queried by Operator 1 and Operator 2 simultaneously, both might attempt to claim it.

### Solutions Implemented:
1. **Pessimistic Locking (`SELECT FOR UPDATE`)**: Inside the database transaction, when the assignment engine selects a row to assign, it locks that row. If another process tries to read that row for assignment, it is forced to wait until the lock is released.
2. **Optimistic Concurrency Control**: We utilize a state prerequisite checks in the mutation queries themselves.
   ```sql
   UPDATE tasks 
   SET status = 'IN_PROGRESS', operator_id = 'op-123' 
   WHERE id = 'task-x' AND status = 'PENDING';
   ```
   If Operator 2 triggers this a millisecond after Operator 1, the `WHERE status = 'PENDING'` clause will fail (evaluating to 0 rows affected), safely preventing the collision without database lock contention. The backend then throws an `HttpException(409 Conflict)` gracefully handled by the frontend.
3. **Atomic Operations**: Within NestJS services, `$transaction` blocks via the ORM are utilized everywhere to ensure all database mutations roll back cleanly if intermediate validity checks fail.
