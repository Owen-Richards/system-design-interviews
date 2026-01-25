# System Design Template: [System Name]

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
- [ ] FR1: [Description]
- [ ] FR2: [Description]
- [ ] FR3: [Description]

### 1.2 Non-Functional Requirements
- [ ] NFR1: High Availability (99.9% uptime)
- [ ] NFR2: Low Latency (p99 < X ms)
- [ ] NFR3: Scalability (handle X users)
- [ ] NFR4: Durability (no data loss)

### 1.3 Out of Scope
- [Feature 1]
- [Feature 2]

### 1.4 Scale Estimates
| Metric | Value |
|--------|-------|
| Daily Active Users | X |
| Read QPS | X |
| Write QPS | X |
| Storage per year | X TB |

---

## 2. API Design

### 2.1 Endpoints

#### POST /api/v1/resource
Create a new resource.

**Request:**
```json
{
  "field1": "value1",
  "field2": "value2"
}
```

**Response:**
```json
{
  "id": "resource_id",
  "field1": "value1",
  "field2": "value2",
  "created_at": "2024-01-01T00:00:00Z"
}
```

**Status Codes:**
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid input
- `429 Too Many Requests` - Rate limited

#### GET /api/v1/resource/{id}
Retrieve a resource by ID.

**Response:**
```json
{
  "id": "resource_id",
  "field1": "value1",
  "field2": "value2"
}
```

**Status Codes:**
- `200 OK` - Success
- `404 Not Found` - Resource not found

### 2.2 Error Response Format
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {}
  }
}
```

---

## 3. Database Schema

### 3.1 Entity Relationship Diagram

```mermaid
erDiagram
    TABLE1 ||--o{ TABLE2 : has
    TABLE1 {
        string id PK
        string field1
        timestamp created_at
    }
    TABLE2 {
        string id PK
        string table1_id FK
        string field2
    }
```

### 3.2 Table Definitions

#### Table: table1
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | VARCHAR(36) | PRIMARY KEY | UUID |
| field1 | VARCHAR(255) | NOT NULL | Description |
| created_at | TIMESTAMP | NOT NULL | Creation time |

**Indexes:**
- `idx_table1_field1` on `field1` - For lookups by field1

### 3.3 Partitioning Strategy
- Partition by: [date/hash/range]
- Partition key: [column]
- Rationale: [explanation]

---

## 4. High-Level Architecture

```mermaid
flowchart TB
    subgraph Clients
        C1[Web Client]
        C2[Mobile Client]
    end

    subgraph "Load Balancing"
        LB[Load Balancer]
    end

    subgraph "Application Layer"
        AS1[App Server 1]
        AS2[App Server 2]
    end

    subgraph "Caching Layer"
        RC[(Redis Cluster)]
    end

    subgraph "Data Layer"
        DB[(Primary DB)]
        DB_R[(Read Replica)]
    end

    C1 & C2 --> LB
    LB --> AS1 & AS2
    AS1 & AS2 --> RC
    AS1 & AS2 --> DB
    DB --> DB_R
```

### 4.1 Component Overview
| Component | Technology | Purpose |
|-----------|------------|---------|
| Load Balancer | AWS ALB | Traffic distribution |
| App Servers | Node.js | Business logic |
| Cache | Redis | Reduce DB load |
| Database | PostgreSQL | Persistent storage |

---

## 5. Component Deep Dives

### 5.1 Caching Strategy

**Cache Aside Pattern:**
```mermaid
sequenceDiagram
    participant Client
    participant App
    participant Cache
    participant DB

    Client->>App: Request data
    App->>Cache: Check cache
    alt Cache hit
        Cache-->>App: Return data
    else Cache miss
        App->>DB: Query database
        DB-->>App: Return data
        App->>Cache: Store in cache
    end
    App-->>Client: Return data
```

**Cache Invalidation:**
- Strategy: [Write-through / Write-behind / TTL]
- TTL: X seconds
- Invalidation triggers: [list events]

### 5.2 Load Balancing
- Algorithm: [Round Robin / Least Connections / Weighted]
- Health checks: Every X seconds
- Session affinity: [Yes/No - reason]

### 5.3 Message Queue (if applicable)
- Technology: [Kafka / RabbitMQ / SQS]
- Use case: [async processing description]
- Consumer groups: [description]

---

## 6. Data Flow

### 6.1 Write Path

```mermaid
sequenceDiagram
    participant Client
    participant LB
    participant App
    participant Cache
    participant DB
    participant Queue

    Client->>LB: POST /resource
    LB->>App: Forward request
    App->>App: Validate input
    App->>DB: Write data
    DB-->>App: Confirm write
    App->>Cache: Invalidate cache
    App->>Queue: Publish event
    App-->>Client: 201 Created
```

### 6.2 Read Path

```mermaid
sequenceDiagram
    participant Client
    participant LB
    participant App
    participant Cache
    participant DB

    Client->>LB: GET /resource/{id}
    LB->>App: Forward request
    App->>Cache: Check cache
    alt Cache Hit
        Cache-->>App: Return data
    else Cache Miss
        App->>DB: Query data
        DB-->>App: Return data
        App->>Cache: Update cache
    end
    App-->>Client: 200 OK with data
```

---

## 7. Scalability

### 7.1 Horizontal Scaling

| Component | Scaling Strategy | Trigger |
|-----------|-----------------|---------|
| App Servers | Auto-scaling group | CPU > 70% |
| Cache | Redis Cluster | Memory > 80% |
| Database | Read replicas | Read QPS > X |

### 7.2 Database Scaling

**Sharding Strategy:**
- Shard key: [column]
- Number of shards: X
- Shard mapping: [consistent hashing / range-based]

```mermaid
flowchart LR
    subgraph "Shard Router"
        R[Router]
    end

    subgraph "Shards"
        S1[(Shard 1<br/>keys 0-99)]
        S2[(Shard 2<br/>keys 100-199)]
        S3[(Shard 3<br/>keys 200-299)]
    end

    R --> S1 & S2 & S3
```

### 7.3 Geographic Distribution
- CDN for static content
- Regional deployments for latency
- Data replication strategy

---

## 8. Trade-offs

### 8.1 CAP Theorem Analysis
- **Chosen:** [CP / AP]
- **Rationale:** [explanation]

### 8.2 Consistency Model
- Type: [Strong / Eventual / Causal]
- Acceptable staleness: X seconds
- Conflict resolution: [Last-write-wins / Vector clocks / Custom]

### 8.3 Key Trade-offs

| Decision | Option A | Option B | Chosen | Rationale |
|----------|----------|----------|--------|-----------|
| Database | SQL | NoSQL | SQL | ACID needed |
| Caching | Redis | Memcached | Redis | Data structures |
| Protocol | REST | gRPC | REST | Simplicity |

---

## 9. Capacity Estimation

### 9.1 Traffic Estimates
```
DAU = X users
Actions per user per day = Y
Total requests per day = X * Y = Z

Read:Write ratio = 10:1
Write QPS = Z / 86400 = W
Read QPS = W * 10 = R
Peak QPS = R * 3 = P (3x peak factor)
```

### 9.2 Storage Estimates
```
Data per record = X bytes
Records per day = Y
Daily storage = X * Y = Z bytes

Storage per year = Z * 365 = A
With 3x replication = A * 3 = B
5-year storage = B * 5 = C
```

### 9.3 Bandwidth Estimates
```
Average request size = X KB
Average response size = Y KB

Ingress = Write QPS * X KB = A MB/s
Egress = Read QPS * Y KB = B MB/s
```

### 9.4 Memory/Cache Estimates
```
Cache hit ratio target = 80%
Hot data = 20% of total data
Cache size = Total data * 0.2 = X GB
```

---

## 10. Failure Handling

### 10.1 Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|------------|
| App server crash | Partial unavailability | Auto-scaling, health checks |
| Database failure | Data unavailable | Failover to replica |
| Cache failure | Increased latency | Fallback to DB |
| Network partition | Service degradation | Circuit breaker |

### 10.2 Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold exceeded
    Open --> HalfOpen: Timeout expires
    HalfOpen --> Closed: Probe succeeds
    HalfOpen --> Open: Probe fails
```

**Configuration:**
- Failure threshold: X failures in Y seconds
- Recovery timeout: Z seconds
- Probe interval: W seconds

### 10.3 Retry Policy
- Max retries: 3
- Backoff: Exponential (1s, 2s, 4s)
- Jitter: +/- 10%
- Retryable errors: [5xx, timeout, connection refused]

### 10.4 Fallback Strategies
1. **Graceful degradation:** Return cached/stale data
2. **Default response:** Return default values
3. **Queue for later:** Store request for retry
4. **Failover:** Route to backup service

### 10.5 Monitoring & Alerting

**Key Metrics:**
- Request latency (p50, p95, p99)
- Error rate
- Throughput (QPS)
- Resource utilization (CPU, memory, disk)

**Alerts:**
- Error rate > 1%
- p99 latency > X ms
- Database connections > 80%
- Disk usage > 85%

---

## Appendix

### A. Glossary
| Term | Definition |
|------|------------|
| Term1 | Definition1 |

### B. References
- [Reference 1]
- [Reference 2]

### C. Revision History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | YYYY-MM-DD | Initial design |
