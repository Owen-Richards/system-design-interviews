# Distributed Task Scheduler Architecture Diagrams

## High-Level Architecture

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

## Task State Machine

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

## Task Dispatch Algorithm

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

## Worker Execution Model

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

## Workflow DAG Example

```mermaid
flowchart LR
    A[validate_order] --> B[charge_payment]
    B --> C[send_confirmation]
    B --> D[update_inventory]
```

## Workflow Orchestration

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

## Exactly-Once Execution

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

## Cron Scheduler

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

## Task Submission Flow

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

## Workflow Execution Flow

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

## Retry Flow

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

## Horizontal Scaling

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

## Queue Partitioning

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

## Timeout Detection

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

## Data Model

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
