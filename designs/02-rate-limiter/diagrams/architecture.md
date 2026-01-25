# Distributed Rate Limiter Architecture Diagrams

## High-Level Architecture

```mermaid
flowchart TB
    subgraph "Clients"
        C1[API Gateway]
        C2[Service Mesh Sidecar]
        C3[Direct Integration]
    end

    subgraph "Rate Limiter Cluster"
        subgraph "Node 1"
            RL1[Rate Limiter]
            LC1[Local Cache]
        end
        subgraph "Node 2"
            RL2[Rate Limiter]
            LC2[Local Cache]
        end
        subgraph "Node N"
            RLN[Rate Limiter]
            LCN[Local Cache]
        end
    end

    subgraph "Coordination Layer"
        RC[(Redis Cluster)]
    end

    subgraph "Configuration"
        CS[Config Service]
        PG[(PostgreSQL)]
    end

    subgraph "Observability"
        K[Kafka]
        A[Analytics Service]
        G[Grafana]
    end

    C1 & C2 & C3 --> RL1 & RL2 & RLN
    RL1 & RL2 & RLN --> RC
    RL1 & RL2 & RLN --> LC1 & LC2 & LCN
    CS --> PG
    CS -.->|Config Push| RL1 & RL2 & RLN
    RL1 & RL2 & RLN -->|Events| K
    K --> A
    A --> G
```

## Token Bucket Algorithm

```mermaid
flowchart LR
    subgraph "Token Bucket"
        B[Bucket<br/>Capacity: 10<br/>Current: 7]
    end

    R[Refill<br/>2 tokens/sec] -->|Add tokens| B
    B -->|Consume 1| REQ[Request]
```

## Sliding Window Log

```mermaid
flowchart LR
    subgraph "Time Window (60s)"
        T1[t-55s] --> T2[t-42s] --> T3[t-30s] --> T4[t-15s] --> T5[t-5s] --> T6[t=now]
    end

    subgraph "Log"
        L[Sorted Set<br/>6 entries]
    end
```

## Sliding Window Counter

```mermaid
flowchart TB
    subgraph "Windows"
        W1[Window N-1<br/>Count: 45]
        W2[Window N<br/>Count: 30]
    end

    subgraph "Weighted Calculation"
        C[Current time at 70% of window N<br/>Weighted = 45 * 0.3 + 30 * 1.0 = 43.5]
    end

    W1 & W2 --> C
```

## Local Caching Strategy

```mermaid
flowchart TB
    subgraph "Request Flow"
        R[Request] --> LC{Local Cache}
        LC -->|Hit + Remaining > 0| A1[Allow]
        LC -->|Hit + Remaining = 0| D1[Deny]
        LC -->|Miss| RC[Redis Check]
        RC --> LC2[Update Local]
        LC2 --> A2[Allow/Deny]
    end
```

## Rate Limit Check Flow

```mermaid
sequenceDiagram
    participant GW as API Gateway
    participant RL as Rate Limiter
    participant LC as Local Cache
    participant RC as Redis
    participant BE as Backend Service

    GW->>RL: Check rate limit
    RL->>LC: Get cached state

    alt Local cache hit with remaining > 0
        LC-->>RL: {remaining: 5}
        RL->>LC: Decrement optimistically
        RL-->>GW: Allowed
        GW->>BE: Forward request
    else Local cache miss or needs sync
        RL->>RC: Execute Lua script
        RC-->>RL: {allowed: true, remaining: 847}
        RL->>LC: Update cache
        RL-->>GW: Allowed + headers
        GW->>BE: Forward request
    else Rate limited
        RL->>RC: Execute Lua script
        RC-->>RL: {allowed: false, remaining: 0}
        RL-->>GW: 429 + Retry-After
    end
```

## Configuration Update Flow

```mermaid
sequenceDiagram
    participant Admin
    participant CS as Config Service
    participant PG as PostgreSQL
    participant RC as Redis
    participant RL as Rate Limiter Nodes

    Admin->>CS: PUT /rules/rule_001
    CS->>PG: Update rule
    PG-->>CS: Confirmed
    CS->>RC: Publish config change
    RC-->>RL: Notify all nodes
    RL->>RL: Reload rules
    CS-->>Admin: 200 OK
```

## Horizontal Scaling

```mermaid
flowchart TB
    subgraph "Load Balancer"
        LB[HAProxy / Envoy]
    end

    subgraph "Rate Limiter Tier"
        RL1[RL Node 1]
        RL2[RL Node 2]
        RL3[RL Node 3]
        RLN[RL Node N]
    end

    subgraph "Redis Cluster"
        RS1[Shard 1]
        RS2[Shard 2]
        RS3[Shard 3]
    end

    LB --> RL1 & RL2 & RL3 & RLN
    RL1 & RL2 & RL3 & RLN --> RS1 & RS2 & RS3
```

## Geographic Distribution

```mermaid
flowchart TB
    subgraph "US Region"
        US_LB[LB] --> US_RL[RL Cluster]
        US_RL --> US_RC[(Redis)]
    end

    subgraph "EU Region"
        EU_LB[LB] --> EU_RL[RL Cluster]
        EU_RL --> EU_RC[(Redis)]
    end

    subgraph "Global Sync"
        US_RC <-->|Async Sync| EU_RC
    end
```

## Circuit Breaker for Redis

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: 10 failures in 1s
    Open --> HalfOpen: 5s timeout
    HalfOpen --> Closed: 3 successes
    HalfOpen --> Open: 1 failure

    note right of Open: Fail OPEN<br/>(allow requests)
```

## Graceful Degradation Levels

```mermaid
flowchart TB
    L1[Level 1: Normal<br/>Redis + Local Cache]
    L2[Level 2: Degraded<br/>Local Cache Only]
    L3[Level 3: Emergency<br/>Allow All + Log]

    L1 -->|Redis unavailable| L2
    L2 -->|Local cache full| L3
    L3 -->|System recovery| L1
```

## Data Model

```mermaid
erDiagram
    RULES ||--o{ RULE_LIMITS : has
    RULES {
        string id PK
        string name
        jsonb match_criteria
        string algorithm
        boolean enabled
        timestamp created_at
        timestamp updated_at
    }
    RULE_LIMITS {
        string id PK
        string rule_id FK
        string tier
        int requests
        string window
    }
    RATE_LIMIT_EVENTS {
        bigint id PK
        string client_id
        string rule_id
        boolean allowed
        timestamp event_time
    }
```
