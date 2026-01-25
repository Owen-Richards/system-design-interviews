# Distributed Task Scheduler

A comprehensive system design for a distributed task scheduling system similar to Apache Airflow, Celery, or Temporal, capable of managing millions of tasks with complex dependencies, retries, and exactly-once execution guarantees.

## Table of Contents
1. [Requirements](#1-requirements)
2. [API Design](#2-api-design)
3. [Database Schema](#3-database-schema)
4. [High-Level Architecture](#4-high-level-architecture)
5. [Component Deep Dives](#5-component-deep-dives)
6. [Data Flow](#6-data-flow)
7. [Scalability](#7-scalability)
8. [Trade-offs](#8-trade-offs)
9. [Capacity Estimation](#9-capacity-estimation)
10. [Failure Handling](#10-failure-handling)

---

## 1. Requirements

### 1.1 Functional Requirements
- **FR1:** Schedule one-time tasks for future execution
- **FR2:** Schedule recurring tasks (cron expressions)
- **FR3:** Define task dependencies (DAG workflows)
- **FR4:** Support task priorities
- **FR5:** Automatic retries with configurable backoff
- **FR6:** Task cancellation and timeout handling
- **FR7:** Real-time task status monitoring
- **FR8:** Support for task arguments and results

### 1.2 Non-Functional Requirements
- **NFR1:** At-least-once execution guarantee (configurable to exactly-once)
- **NFR2:** Handle 1M+ tasks per day
- **NFR3:** Task pickup latency < 1 second
- **NFR4:** 99.99% scheduler availability
- **NFR5:** Horizontal scalability
- **NFR6:** No single point of failure

### 1.3 Out of Scope
- Task code deployment/management
- Workflow visualization UI
- Cost optimization/resource management
- Multi-tenancy isolation

### 1.4 Scale Estimates
| Metric | Value |
|--------|-------|
| Tasks scheduled/day | 10M |
| Concurrent tasks | 100K |
| Unique workflows | 50K |
| Task retention | 30 days |
| Average task duration | 30 seconds |

---

## 2. API Design

### 2.1 Submit Task

#### POST /api/v1/tasks
Submit a new task for execution.

**Request:**
```json
{
  "task_id": "task_uuid",  // idempotency key
  "task_type": "send_email",
  "payload": {
    "to": "user@example.com",
    "template": "welcome",
    "vars": { "name": "John" }
  },
  "options": {
    "priority": "high",
    "scheduled_at": "2024-01-15T10:00:00Z",
    "timeout_seconds": 300,
    "retry_policy": {
      "max_attempts": 3,
      "backoff": "exponential",
      "initial_delay_seconds": 60
    },
    "queue": "email_queue",
    "tags": ["user_123", "onboarding"]
  }
}
```

**Response:**
```json
{
  "task_id": "task_uuid",
  "status": "scheduled",
  "scheduled_at": "2024-01-15T10:00:00Z",
  "created_at": "2024-01-14T15:30:00Z"
}
```

### 2.2 Submit Workflow (DAG)

#### POST /api/v1/workflows
Submit a workflow with dependencies.

**Request:**
```json
{
  "workflow_id": "workflow_uuid",
  "name": "order_processing",
  "tasks": [
    {
      "task_id": "validate_order",
      "task_type": "validate_order",
      "payload": { "order_id": "ORD-123" },
      "dependencies": []
    },
    {
      "task_id": "charge_payment",
      "task_type": "process_payment",
      "payload": { "order_id": "ORD-123" },
      "dependencies": ["validate_order"]
    },
    {
      "task_id": "send_confirmation",
      "task_type": "send_email",
      "payload": { "order_id": "ORD-123", "type": "confirmation" },
      "dependencies": ["charge_payment"]
    },
    {
      "task_id": "update_inventory",
      "task_type": "inventory_update",
      "payload": { "order_id": "ORD-123" },
      "dependencies": ["charge_payment"]
    }
  ],
  "options": {
    "timeout_seconds": 3600,
    "on_failure": "cancel_remaining"
  }
}
```

**Workflow DAG Visualization:**
```mermaid
flowchart LR
    A[validate_order] --> B[charge_payment]
    B --> C[send_confirmation]
    B --> D[update_inventory]
```

### 2.3 Schedule Recurring Task

#### POST /api/v1/schedules
Create a recurring schedule.

**Request:**
```json
{
  "schedule_id": "schedule_uuid",
  "name": "daily_report",
  "cron": "0 9 * * *",
  "timezone": "America/New_York",
  "task_template": {
    "task_type": "generate_report",
    "payload": { "report_type": "daily_summary" },
    "options": {
      "timeout_seconds": 600,
      "retry_policy": { "max_attempts": 2 }
    }
  },
  "enabled": true
}
```

### 2.4 Get Task Status

#### GET /api/v1/tasks/{task_id}

**Response:**
```json
{
  "task_id": "task_uuid",
  "task_type": "send_email",
  "status": "completed",
  "result": { "message_id": "msg_123" },
  "attempts": [
    {
      "attempt": 1,
      "status": "failed",
      "error": "SMTP timeout",
      "started_at": "2024-01-15T10:00:00Z",
      "finished_at": "2024-01-15T10:00:30Z",
      "worker_id": "worker_1"
    },
    {
      "attempt": 2,
      "status": "completed",
      "started_at": "2024-01-15T10:01:30Z",
      "finished_at": "2024-01-15T10:01:35Z",
      "worker_id": "worker_3"
    }
  ],
  "created_at": "2024-01-14T15:30:00Z",
  "scheduled_at": "2024-01-15T10:00:00Z",
  "completed_at": "2024-01-15T10:01:35Z"
}
```

### 2.5 Cancel Task

#### POST /api/v1/tasks/{task_id}/cancel

**Response:**
```json
{
  "task_id": "task_uuid",
  "status": "cancelled",
  "cancelled_at": "2024-01-15T09:55:00Z"
}
```

---

## 3. Database Schema

### 3.1 Entity Relationship Diagram

```mermaid
erDiagram
    WORKFLOWS ||--o{ TASKS : contains
    TASKS ||--o{ TASK_ATTEMPTS : has
    TASKS ||--o{ TASK_DEPENDENCIES : has
    SCHEDULES ||--o{ TASKS : generates

    WORKFLOWS {
        string workflow_id PK
        string name
        string status
        jsonb metadata
        timestamp created_at
        timestamp completed_at
    }

    TASKS {
        string task_id PK
        string workflow_id FK
        string task_type
        string status
        int priority
        jsonb payload
        jsonb result
        timestamp scheduled_at
        timestamp created_at
        timestamp started_at
        timestamp completed_at
        int attempt_count
        string assigned_worker
    }

    TASK_ATTEMPTS {
        string attempt_id PK
        string task_id FK
        int attempt_number
        string status
        string error
        string worker_id
        timestamp started_at
        timestamp finished_at
    }

    TASK_DEPENDENCIES {
        string task_id FK
        string depends_on_task_id FK
    }

    SCHEDULES {
        string schedule_id PK
        string name
        string cron_expression
        string timezone
        jsonb task_template
        boolean enabled
        timestamp last_run
        timestamp next_run
    }
```

### 3.2 Table Definitions

#### Table: tasks
| Column | Type | Constraints |
|--------|------|-------------|
| task_id | VARCHAR(36) | PRIMARY KEY |
| workflow_id | VARCHAR(36) | INDEX, NULLABLE |
| task_type | VARCHAR(100) | NOT NULL, INDEX |
| status | VARCHAR(20) | NOT NULL, INDEX |
| priority | INT | DEFAULT 0, INDEX |
| queue | VARCHAR(50) | INDEX |
| payload | JSONB | |
| result | JSONB | |
| error | TEXT | |
| scheduled_at | TIMESTAMP | INDEX |
| created_at | TIMESTAMP | NOT NULL |
| started_at | TIMESTAMP | |
| completed_at | TIMESTAMP | |
| timeout_at | TIMESTAMP | INDEX |
| attempt_count | INT | DEFAULT 0 |
| max_attempts | INT | DEFAULT 3 |
| assigned_worker | VARCHAR(100) | |
| version | INT | DEFAULT 0 |

**Indexes:**
```sql
-- For polling pending tasks
CREATE INDEX idx_tasks_pending ON tasks (scheduled_at, priority DESC)
WHERE status = 'pending';

-- For finding tasks to retry
CREATE INDEX idx_tasks_retry ON tasks (scheduled_at)
WHERE status = 'retry_pending';

-- For timeout detection
CREATE INDEX idx_tasks_timeout ON tasks (timeout_at)
WHERE status = 'running' AND timeout_at IS NOT NULL;
```

**Partitioning:**
- Range partition by `created_at` (daily)
- Retention: 30 days in hot storage, archive to cold

### 3.3 Redis Data Structures

```
# Task queues (sorted by priority * scheduled_at)
queue:{queue_name} -> Sorted Set (task_id, score)

# Running tasks (for heartbeat tracking)
running_tasks -> Hash (task_id -> {worker_id, started_at, heartbeat})

# Worker registry
workers -> Hash (worker_id -> {queues, capacity, last_heartbeat})

# Rate limiting per task type
rate_limit:{task_type} -> Counter with TTL

# Distributed locks
lock:task:{task_id} -> String (worker_id) with TTL

# Workflow state
workflow:{workflow_id}:pending -> Set of pending task_ids
workflow:{workflow_id}:completed -> Set of completed task_ids
```

---

## 4. High-Level Architecture

```mermaid
flowchart TB
    subgraph "API Layer"
        API[API Gateway]
    end

    subgraph "Scheduler Services"
        SS[Schedule Service<br/>Cron evaluation]
        DS[Dispatch Service<br/>Task routing]
        WM[Workflow Manager<br/>DAG orchestration]
    end

    subgraph "Queue Layer"
        subgraph "Priority Queues"
            HQ[High Priority Queue]
            NQ[Normal Priority Queue]
            LQ[Low Priority Queue]
        end
        DLQ[Dead Letter Queue]
    end

    subgraph "Worker Pool"
        W1[Worker 1<br/>email, notification]
        W2[Worker 2<br/>payment, order]
        W3[Worker 3<br/>generic]
        WN[Worker N]
    end

    subgraph "Storage"
        PG[(PostgreSQL<br/>Task State)]
        RD[(Redis<br/>Queues, Locks)]
    end

    subgraph "Monitoring"
        MET[Metrics Collector]
        ALERT[Alerting]
    end

    API --> SS & DS & WM
    SS --> DS
    WM --> DS
    DS --> HQ & NQ & LQ
    HQ & NQ & LQ --> W1 & W2 & W3 & WN
    W1 & W2 & W3 & WN --> DLQ
    DS & WM --> PG
    DS --> RD
    W1 & W2 & W3 & WN --> PG & RD
    W1 & W2 & W3 & WN --> MET
    MET --> ALERT
```

### 4.1 Component Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| API Gateway | Kong/Envoy | Request routing, auth |
| Schedule Service | Go | Cron evaluation, task creation |
| Dispatch Service | Go | Task routing, queue management |
| Workflow Manager | Go | DAG execution, dependency resolution |
| Task Queues | Redis Streams | Reliable message delivery |
| Workers | Go/Python | Task execution |
| PostgreSQL | PostgreSQL 15 | Task state, workflow state |
| Redis | Redis Cluster | Queues, locks, caching |

---

## 5. Component Deep Dives

### 5.1 Task State Machine

```mermaid
stateDiagram-v2
    [*] --> Pending: Task created
    Pending --> Scheduled: Has future scheduled_at
    Scheduled --> Pending: Time reached
    Pending --> Running: Worker picks up
    Running --> Completed: Success
    Running --> Failed: Error (max retries reached)
    Running --> RetryPending: Error (retries remaining)
    RetryPending --> Pending: After backoff delay
    Running --> TimedOut: Timeout exceeded
    TimedOut --> RetryPending: Retries remaining
    TimedOut --> Failed: Max retries reached
    Pending --> Cancelled: Cancel requested
    Running --> Cancelled: Cancel requested
    Completed --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

### 5.2 Task Dispatch Algorithm

```mermaid
flowchart TB
    subgraph "Dispatch Loop"
        CHECK[Check pending tasks]
        FILTER[Filter by scheduled_at <= now]
        SORT[Sort by priority, created_at]
        LOCK[Acquire task lock]
        ASSIGN[Assign to queue]
        UPDATE[Update task status]
    end

    CHECK --> FILTER --> SORT --> LOCK
    LOCK -->|Success| ASSIGN --> UPDATE
    LOCK -->|Fail| CHECK
```

**Dispatch Service Pseudocode:**
```go
func (d *Dispatcher) DispatchLoop(ctx context.Context) {
    ticker := time.NewTicker(100 * time.Millisecond)
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            d.dispatchBatch(ctx)
        }
    }
}

func (d *Dispatcher) dispatchBatch(ctx context.Context) {
    // Fetch pending tasks
    tasks, err := d.db.GetPendingTasks(ctx, 100)
    if err != nil {
        log.Error("Failed to fetch tasks", err)
        return
    }

    for _, task := range tasks {
        // Try to acquire lock
        acquired, err := d.redis.SetNX(ctx,
            "lock:task:"+task.ID,
            d.instanceID,
            30*time.Second)

        if !acquired {
            continue // Another instance got it
        }

        // Update status and enqueue
        err = d.db.UpdateTaskStatus(ctx, task.ID, "running", d.instanceID)
        if err != nil {
            d.redis.Del(ctx, "lock:task:"+task.ID)
            continue
        }

        // Add to appropriate queue
        queue := d.selectQueue(task)
        d.redis.ZAdd(ctx, queue, redis.Z{
            Score:  float64(task.Priority),
            Member: task.ID,
        })
    }
}
```

### 5.3 Worker Execution Model

```mermaid
flowchart TB
    subgraph "Worker Process"
        POLL[Poll queue]
        FETCH[Fetch task details]
        EXEC[Execute handler]
        HB[Heartbeat thread]
        RESULT[Report result]
    end

    POLL --> FETCH --> EXEC
    EXEC --> RESULT
    HB -.->|Every 10s| EXEC
```

**Worker Implementation:**
```go
type Worker struct {
    id       string
    handlers map[string]TaskHandler
    redis    *redis.Client
    db       *sql.DB
}

type TaskHandler func(ctx context.Context, payload json.RawMessage) (json.RawMessage, error)

func (w *Worker) Run(ctx context.Context, queues []string) {
    for {
        select {
        case <-ctx.Done():
            return
        default:
            task, err := w.pollTask(ctx, queues)
            if err != nil || task == nil {
                time.Sleep(100 * time.Millisecond)
                continue
            }
            w.executeTask(ctx, task)
        }
    }
}

func (w *Worker) executeTask(ctx context.Context, task *Task) {
    // Start heartbeat
    heartbeatCtx, cancel := context.WithCancel(ctx)
    defer cancel()
    go w.heartbeat(heartbeatCtx, task.ID)

    // Get handler
    handler, ok := w.handlers[task.TaskType]
    if !ok {
        w.failTask(ctx, task, "Unknown task type")
        return
    }

    // Execute with timeout
    execCtx, execCancel := context.WithTimeout(ctx, task.Timeout)
    defer execCancel()

    result, err := handler(execCtx, task.Payload)

    if err != nil {
        w.handleError(ctx, task, err)
    } else {
        w.completeTask(ctx, task, result)
    }
}

func (w *Worker) heartbeat(ctx context.Context, taskID string) {
    ticker := time.NewTicker(10 * time.Second)
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            w.redis.HSet(ctx, "running_tasks", taskID,
                fmt.Sprintf("%s:%d", w.id, time.Now().Unix()))
        }
    }
}
```

### 5.4 Workflow Orchestration (DAG Execution)

```mermaid
flowchart TB
    subgraph "Workflow Manager"
        WF[Workflow Created]
        INIT[Initialize DAG]
        READY[Find ready tasks<br/>no pending dependencies]
        DISPATCH[Dispatch ready tasks]
        WAIT[Wait for completion]
        CHECK[Check workflow status]
    end

    WF --> INIT --> READY --> DISPATCH --> WAIT
    WAIT -->|Task completed| CHECK
    CHECK -->|More tasks| READY
    CHECK -->|All done| COMPLETE[Workflow Complete]
    CHECK -->|Task failed| HANDLE[Handle failure]
```

**DAG Resolution Algorithm:**
```go
func (m *WorkflowManager) GetReadyTasks(workflow *Workflow) []string {
    readyTasks := []string{}

    for _, task := range workflow.Tasks {
        if task.Status != "pending" {
            continue
        }

        allDependenciesMet := true
        for _, depID := range task.Dependencies {
            depTask := workflow.TaskMap[depID]
            if depTask.Status != "completed" {
                allDependenciesMet = false
                break
            }
        }

        if allDependenciesMet {
            readyTasks = append(readyTasks, task.ID)
        }
    }

    return readyTasks
}
```

### 5.5 Exactly-Once Execution

**Challenge:** Ensure task executes exactly once despite failures.

**Solution: Outbox Pattern + Idempotency**

```mermaid
flowchart LR
    subgraph "Task Execution"
        START[Start Task]
        CHECK[Check idempotency key]
        EXEC[Execute]
        WRITE[Write result + outbox]
        COMMIT[Commit transaction]
    end

    START --> CHECK
    CHECK -->|Not seen| EXEC --> WRITE --> COMMIT
    CHECK -->|Seen| RETURN[Return cached result]
```

**Implementation:**
```sql
-- Single transaction ensures atomicity
BEGIN;

-- Check if already processed
SELECT result FROM task_results
WHERE idempotency_key = $1;

-- If not found, execute and store
INSERT INTO task_results (idempotency_key, result, created_at)
VALUES ($1, $2, NOW())
ON CONFLICT (idempotency_key) DO NOTHING;

-- Update task status
UPDATE tasks SET status = 'completed', result = $2
WHERE task_id = $3 AND version = $4;

COMMIT;
```

### 5.6 Cron Scheduler

```mermaid
flowchart TB
    subgraph "Schedule Evaluation"
        TICK[Every minute tick]
        LOAD[Load active schedules]
        EVAL[Evaluate cron expressions]
        CREATE[Create task instances]
        UPDATE[Update next_run]
    end

    TICK --> LOAD --> EVAL --> CREATE --> UPDATE
```

**Cron Evaluation with Leader Election:**
```go
func (s *ScheduleService) Run(ctx context.Context) {
    ticker := time.NewTicker(1 * time.Minute)
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            // Only leader processes schedules
            if !s.isLeader(ctx) {
                continue
            }
            s.evaluateSchedules(ctx)
        }
    }
}

func (s *ScheduleService) evaluateSchedules(ctx context.Context) {
    now := time.Now()
    schedules, _ := s.db.GetDueSchedules(ctx, now)

    for _, schedule := range schedules {
        // Create task from template
        task := schedule.TaskTemplate
        task.ID = uuid.New().String()
        task.ScheduleID = schedule.ID

        // Insert task
        s.db.CreateTask(ctx, task)

        // Calculate and update next run
        nextRun := s.calculateNextRun(schedule.CronExpr, schedule.Timezone, now)
        s.db.UpdateScheduleNextRun(ctx, schedule.ID, nextRun)
    }
}
```

---

## 6. Data Flow

### 6.1 Task Submission Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API
    participant DS as Dispatch Service
    participant PG as PostgreSQL
    participant RD as Redis
    participant W as Worker

    C->>API: POST /tasks
    API->>PG: INSERT task (status=pending)
    PG-->>API: Confirm
    API-->>C: 201 Created

    Note over DS: Dispatch loop (100ms)
    DS->>PG: SELECT pending tasks
    PG-->>DS: Task list
    DS->>RD: SETNX lock:task:{id}
    RD-->>DS: OK
    DS->>PG: UPDATE status=queued
    DS->>RD: ZADD queue:{name} task_id

    W->>RD: BZPOPMIN queue:{name}
    RD-->>W: task_id
    W->>PG: SELECT task details
    PG-->>W: Task payload
    W->>W: Execute handler
    W->>PG: UPDATE status=completed, result
    W->>RD: DEL lock:task:{id}
```

### 6.2 Workflow Execution Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API
    participant WM as Workflow Manager
    participant PG as PostgreSQL
    participant W as Workers

    C->>API: POST /workflows
    API->>PG: INSERT workflow + tasks
    API->>WM: Notify new workflow
    API-->>C: 201 Created

    loop Until workflow complete
        WM->>PG: Find ready tasks (deps met)
        WM->>PG: UPDATE ready tasks status=pending

        par Parallel task execution
            W->>W: Execute task A
            W->>W: Execute task B
        end

        W->>PG: UPDATE task status=completed
        W->>WM: Notify task completed
        WM->>WM: Check for new ready tasks
    end

    WM->>PG: UPDATE workflow status=completed
```

### 6.3 Retry Flow

```mermaid
sequenceDiagram
    participant W as Worker
    participant PG as PostgreSQL
    participant DS as Dispatch Service
    participant RD as Redis

    W->>W: Task execution fails
    W->>PG: Check attempt_count < max_attempts

    alt Retries remaining
        W->>PG: UPDATE status=retry_pending, attempt_count++
        W->>PG: SET scheduled_at = now + backoff
        Note over DS: Next dispatch cycle
        DS->>PG: SELECT retry_pending, scheduled_at <= now
        DS->>RD: Re-enqueue task
    else No retries left
        W->>PG: UPDATE status=failed
        W->>RD: LPUSH dead_letter_queue task_id
    end
```

---

## 7. Scalability

### 7.1 Horizontal Scaling Architecture

```mermaid
flowchart TB
    subgraph "API Tier"
        API1[API 1]
        API2[API 2]
        APIN[API N]
    end

    subgraph "Scheduler Tier"
        SS1[Scheduler 1<br/>Leader]
        SS2[Scheduler 2<br/>Standby]
    end

    subgraph "Dispatch Tier"
        DS1[Dispatch 1]
        DS2[Dispatch 2]
        DSN[Dispatch N]
    end

    subgraph "Worker Tier"
        subgraph "Email Workers"
            WE1[Worker]
            WE2[Worker]
        end
        subgraph "Payment Workers"
            WP1[Worker]
            WP2[Worker]
        end
        subgraph "Generic Workers"
            WG1[Worker]
            WGN[Worker]
        end
    end
```

### 7.2 Scaling Dimensions

| Component | Scaling Metric | Strategy |
|-----------|---------------|----------|
| API Servers | RPS | Horizontal, stateless |
| Schedulers | N/A | Active-standby (leader election) |
| Dispatchers | Task queue depth | Horizontal (partition queues) |
| Workers | Queue depth per type | Horizontal, auto-scale |
| PostgreSQL | Write TPS | Vertical + read replicas |
| Redis | Memory, ops/sec | Cluster sharding |

### 7.3 Queue Partitioning

```mermaid
flowchart LR
    subgraph "Partitioned Queues"
        Q1[queue:email:0]
        Q2[queue:email:1]
        Q3[queue:email:2]
    end

    subgraph "Workers"
        W1[Worker 1<br/>Partition 0]
        W2[Worker 2<br/>Partition 1]
        W3[Worker 3<br/>Partition 2]
    end

    Q1 --> W1
    Q2 --> W2
    Q3 --> W3
```

**Partition Assignment:**
```go
func getPartition(taskID string, numPartitions int) int {
    hash := fnv.New32a()
    hash.Write([]byte(taskID))
    return int(hash.Sum32()) % numPartitions
}
```

### 7.4 Database Scaling

**Write Path Optimization:**
```sql
-- Batch inserts for high-throughput submission
INSERT INTO tasks (task_id, task_type, payload, scheduled_at)
VALUES
    ($1, $2, $3, $4),
    ($5, $6, $7, $8),
    ...
ON CONFLICT (task_id) DO NOTHING;
```

**Read Path Optimization:**
- Read replicas for status queries
- Materialized views for dashboards
- Partitioning by created_at

---

## 8. Trade-offs

### 8.1 CAP Theorem Analysis

**Chosen: CP (Consistency + Partition Tolerance)**

**Rationale:**
- Task execution must be consistent (no duplicate execution)
- During partitions, prefer rejecting new tasks over inconsistent execution
- Workers can buffer locally during brief partitions

### 8.2 At-Least-Once vs Exactly-Once

| Guarantee | Implementation | Overhead | Use Case |
|-----------|---------------|----------|----------|
| At-least-once | Simple ack | Low | Idempotent tasks |
| Exactly-once | Outbox + idempotency | High | Financial transactions |

**Default:** At-least-once (handlers should be idempotent)
**Optional:** Exactly-once for specific task types

### 8.3 Push vs Pull Model

| Model | Latency | Complexity | Scaling |
|-------|---------|------------|---------|
| Push (dispatcher assigns) | Lower | Higher | Harder |
| Pull (workers poll) | Higher | Lower | Easier |

**Chosen:** Hybrid
- Dispatcher pushes to queues
- Workers pull from queues

### 8.4 Key Trade-offs

| Decision | Option A | Option B | Chosen | Rationale |
|----------|----------|----------|--------|-----------|
| Queue | Redis | Kafka | Redis | Simpler, priority support |
| Task state | DB only | DB + Redis | DB + Redis | Performance + durability |
| Scheduling | Per-task timers | Polling loop | Polling | Simpler at scale |
| Workflow state | In-memory | Database | Database | Durability, recovery |

---

## 9. Capacity Estimation

### 9.1 Traffic Estimates

```
Tasks per day: 10M
Average task duration: 30 seconds
Peak multiplier: 3x

Average task submission rate:
10M / 86400 = 116 tasks/second

Peak submission rate:
116 * 3 = 348 tasks/second

Concurrent tasks at peak:
348 * 30 = 10,440 concurrent
(Round up to 15,000 for safety)
```

### 9.2 Storage Estimates

```
Per task storage:
- Task record: 2 KB
- Attempt records: 500 bytes * 3 = 1.5 KB
- Total: ~3.5 KB

Daily storage:
10M * 3.5 KB = 35 GB/day

Monthly storage (30-day retention):
35 GB * 30 = 1.05 TB

With indexes and overhead: ~1.5 TB
```

### 9.3 Queue Sizing

```
Peak concurrent tasks: 15,000
Average queue time: 5 seconds
Queue depth: 15,000 * (5/30) = 2,500 tasks

Redis memory per queued task: 200 bytes
Queue memory: 2,500 * 200 = 500 KB

With running task tracking: ~5 MB total
```

### 9.4 Worker Capacity

```
Target throughput: 348 tasks/second
Task duration: 30 seconds
Tasks per worker: 1 concurrent

Workers needed: 348 * 30 = 10,440 workers

With 10 tasks/worker (async):
10,440 / 10 = 1,044 workers

With 50% headroom: ~1,500 workers
```

### 9.5 Infrastructure Summary

| Component | Specification | Count |
|-----------|--------------|-------|
| API Servers | 4 vCPU, 8GB RAM | 10 |
| Dispatchers | 8 vCPU, 16GB RAM | 5 |
| Schedulers | 4 vCPU, 8GB RAM | 2 (active-standby) |
| Workers | 2 vCPU, 4GB RAM | 1,500 |
| PostgreSQL | db.r6g.4xlarge | 1 primary + 2 replicas |
| Redis | r6g.xlarge | 3-node cluster |

---

## 10. Failure Handling

### 10.1 Failure Scenarios

| Scenario | Impact | Detection | Recovery |
|----------|--------|-----------|----------|
| Worker crash | Running tasks orphaned | Heartbeat timeout | Reassign to other workers |
| Dispatcher crash | New tasks not dispatched | Health check | Other dispatchers take over |
| Database failure | Task state unavailable | Connection errors | Failover to replica |
| Redis failure | Queue unavailable | Connection errors | Fallback to DB polling |
| Network partition | Workers isolated | Heartbeat failure | Pause execution, rejoin |

### 10.2 Heartbeat and Timeout Detection

```mermaid
flowchart TB
    subgraph "Timeout Detector"
        SCAN[Scan running tasks]
        CHECK[Check heartbeat age]
        TIMEOUT[Mark as timed out]
        REQUEUE[Requeue for retry]
    end

    SCAN --> CHECK
    CHECK -->|Heartbeat stale| TIMEOUT --> REQUEUE
    CHECK -->|Heartbeat fresh| SCAN
```

**Timeout Detection Service:**
```go
func (d *TimeoutDetector) Run(ctx context.Context) {
    ticker := time.NewTicker(10 * time.Second)
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            d.detectTimeouts(ctx)
        }
    }
}

func (d *TimeoutDetector) detectTimeouts(ctx context.Context) {
    // Find tasks with stale heartbeats
    threshold := time.Now().Add(-30 * time.Second)

    runningTasks, _ := d.redis.HGetAll(ctx, "running_tasks").Result()

    for taskID, heartbeatStr := range runningTasks {
        lastHeartbeat := parseHeartbeat(heartbeatStr)
        if lastHeartbeat.Before(threshold) {
            d.handleTimeout(ctx, taskID)
        }
    }
}

func (d *TimeoutDetector) handleTimeout(ctx context.Context, taskID string) {
    task, _ := d.db.GetTask(ctx, taskID)

    if task.AttemptCount < task.MaxAttempts {
        // Requeue for retry
        nextAttempt := time.Now().Add(calculateBackoff(task.AttemptCount))
        d.db.UpdateTaskForRetry(ctx, taskID, nextAttempt)
    } else {
        // Move to failed
        d.db.UpdateTaskStatus(ctx, taskID, "failed")
        d.redis.LPush(ctx, "dead_letter_queue", taskID)
    }

    // Clean up
    d.redis.HDel(ctx, "running_tasks", taskID)
    d.redis.Del(ctx, "lock:task:"+taskID)
}
```

### 10.3 Retry Policies

```yaml
retry_policies:
  default:
    max_attempts: 3
    backoff: exponential
    initial_delay: 60s
    max_delay: 3600s
    multiplier: 2
    jitter: 0.1

  critical:
    max_attempts: 10
    backoff: exponential
    initial_delay: 10s
    max_delay: 7200s

  idempotent_quick:
    max_attempts: 5
    backoff: linear
    delay: 30s
```

**Backoff Calculation:**
```go
func calculateBackoff(attempt int, policy RetryPolicy) time.Duration {
    var delay time.Duration

    switch policy.Backoff {
    case "exponential":
        delay = policy.InitialDelay * time.Duration(math.Pow(policy.Multiplier, float64(attempt)))
    case "linear":
        delay = policy.Delay * time.Duration(attempt)
    case "fixed":
        delay = policy.Delay
    }

    // Apply max delay cap
    if delay > policy.MaxDelay {
        delay = policy.MaxDelay
    }

    // Apply jitter
    jitter := time.Duration(rand.Float64() * policy.Jitter * float64(delay))
    return delay + jitter
}
```

### 10.4 Dead Letter Queue Processing

```mermaid
flowchart LR
    subgraph "DLQ Processing"
        DLQ[(Dead Letter Queue)]
        INSPECT[Manual Inspection]
        FIX[Fix & Resubmit]
        DISCARD[Discard]
        ALERT[Alert]
    end

    DLQ --> INSPECT
    INSPECT --> FIX
    INSPECT --> DISCARD
    DLQ --> ALERT
```

### 10.5 Monitoring and Alerting

**Key Metrics:**
```yaml
metrics:
  throughput:
    - tasks_submitted_per_second
    - tasks_completed_per_second
    - tasks_failed_per_second

  latency:
    - task_queue_time_p99
    - task_execution_time_p99
    - task_total_time_p99

  queue:
    - queue_depth_by_type
    - dead_letter_queue_size

  workers:
    - active_workers
    - worker_utilization

alerts:
  - name: HighFailureRate
    condition: failed_rate > 5%
    severity: warning

  - name: QueueBacklog
    condition: queue_depth > 10000
    severity: warning

  - name: WorkerStarvation
    condition: active_workers < expected * 0.5
    severity: critical

  - name: DLQGrowing
    condition: dlq_size_increase > 100/hour
    severity: warning
```

---

## Appendix

### A. Cron Expression Parser

```go
type CronSchedule struct {
    Minute     []int
    Hour       []int
    DayOfMonth []int
    Month      []int
    DayOfWeek  []int
}

func (c *CronSchedule) NextRun(from time.Time, tz *time.Location) time.Time {
    t := from.In(tz).Truncate(time.Minute).Add(time.Minute)

    for i := 0; i < 366*24*60; i++ { // Max 1 year lookahead
        if c.matches(t) {
            return t
        }
        t = t.Add(time.Minute)
    }

    return time.Time{} // No match found
}

func (c *CronSchedule) matches(t time.Time) bool {
    return contains(c.Minute, t.Minute()) &&
           contains(c.Hour, t.Hour()) &&
           contains(c.DayOfMonth, t.Day()) &&
           contains(c.Month, int(t.Month())) &&
           contains(c.DayOfWeek, int(t.Weekday()))
}
```

### B. Leader Election with Redis

```go
type LeaderElection struct {
    redis      *redis.Client
    key        string
    instanceID string
    ttl        time.Duration
}

func (l *LeaderElection) TryBecomeLeader(ctx context.Context) bool {
    acquired, err := l.redis.SetNX(ctx, l.key, l.instanceID, l.ttl).Result()
    if err != nil {
        return false
    }

    if acquired {
        return true
    }

    // Check if we're already the leader
    current, _ := l.redis.Get(ctx, l.key).Result()
    return current == l.instanceID
}

func (l *LeaderElection) RenewLeadership(ctx context.Context) bool {
    current, _ := l.redis.Get(ctx, l.key).Result()
    if current != l.instanceID {
        return false
    }

    return l.redis.Expire(ctx, l.key, l.ttl).Val()
}

func (l *LeaderElection) ReleaseLeadership(ctx context.Context) {
    // Only release if we're the leader
    script := `
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        end
        return 0
    `
    l.redis.Eval(ctx, script, []string{l.key}, l.instanceID)
}
```

### C. Interview Discussion Points

1. **How to handle task that runs longer than expected?**
   - Heartbeat mechanism for running tasks
   - Configurable timeouts
   - Graceful cancellation

2. **How to ensure task priority fairness?**
   - Weighted fair queuing
   - Priority aging
   - Priority queue per tenant

3. **How to handle large payload tasks?**
   - Store payload in object storage
   - Pass reference in task
   - Lazy loading by worker

4. **How to implement rate limiting for task types?**
   - Token bucket per task type
   - Configurable limits
   - Backpressure to submitters

### D. References

- [Temporal Architecture](https://docs.temporal.io/docs/concepts/what-is-a-temporal-cluster)
- [Apache Airflow](https://airflow.apache.org/docs/apache-airflow/stable/concepts/index.html)
- [Celery Best Practices](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
- [Sidekiq](https://github.com/mperham/sidekiq/wiki)
