# URL Shortener Architecture Diagrams

## High-Level Architecture

```mermaid
flowchart TB
    subgraph Clients
        C1[Web Browser]
        C2[Mobile App]
        C3[API Client]
    end

    subgraph "Edge Layer"
        CDN[CDN / Edge Cache]
        LB[Load Balancer]
    end

    subgraph "Application Layer"
        WS1[Web Server 1]
        WS2[Web Server 2]
        WS3[Web Server N]
    end

    subgraph "ID Generation"
        KGS[Key Generation Service]
        KDB[(Key DB)]
    end

    subgraph "Caching Layer"
        RC1[(Redis Primary)]
        RC2[(Redis Replica)]
    end

    subgraph "Data Layer"
        DB_W[(PostgreSQL Primary)]
        DB_R1[(Read Replica 1)]
        DB_R2[(Read Replica 2)]
    end

    subgraph "Analytics Pipeline"
        MQ[Kafka]
        AP[Analytics Processor]
        TS[(TimescaleDB)]
    end

    C1 & C2 & C3 --> CDN
    CDN --> LB
    LB --> WS1 & WS2 & WS3
    WS1 & WS2 & WS3 --> RC1
    RC1 --> RC2
    WS1 & WS2 & WS3 --> DB_W
    WS1 & WS2 & WS3 --> DB_R1 & DB_R2
    WS1 & WS2 & WS3 --> KGS
    KGS --> KDB
    WS1 & WS2 & WS3 --> MQ
    MQ --> AP
    AP --> TS
```

## URL Creation Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load Balancer
    participant WS as Web Server
    participant KGS as Key Gen Service
    participant Cache as Redis
    participant DB as PostgreSQL

    C->>LB: POST /api/v1/urls
    LB->>WS: Forward request
    WS->>WS: Validate URL format

    alt Custom alias requested
        WS->>DB: Check if alias exists
        alt Alias exists
            WS-->>C: 409 Conflict
        end
    else Auto-generate
        WS->>KGS: Get next short code
        KGS-->>WS: Return code from pool
    end

    WS->>DB: INSERT url record
    DB-->>WS: Confirm insert
    WS->>Cache: SET url:{code}
    WS-->>C: 201 Created
```

## URL Redirect Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant CDN as CDN Edge
    participant LB as Load Balancer
    participant WS as Web Server
    participant Cache as Redis
    participant DB as PostgreSQL
    participant MQ as Kafka

    C->>CDN: GET /abc123

    alt CDN Cache Hit
        CDN-->>C: 302 Redirect (cached)
    else CDN Cache Miss
        CDN->>LB: Forward to origin
        LB->>WS: Route request
        WS->>Cache: GET url:abc123

        alt Cache Hit
            Cache-->>WS: Return long_url
        else Cache Miss
            WS->>DB: SELECT long_url
            DB-->>WS: Return result
            WS->>Cache: SET url:abc123
        end

        alt URL Found & Not Expired
            WS->>MQ: Publish click event (async)
            WS-->>CDN: 302 Redirect
            CDN-->>C: 302 Redirect
        else URL Not Found
            WS-->>C: 404 Not Found
        else URL Expired
            WS-->>C: 410 Gone
        end
    end
```

## Database Schema

```mermaid
erDiagram
    URLs ||--o{ CLICK_EVENTS : generates
    URLs {
        string short_code PK
        string long_url
        string user_id
        timestamp created_at
        timestamp expires_at
        bigint click_count
    }
    CLICK_EVENTS {
        bigint id PK
        string short_code FK
        string ip_address
        string user_agent
        string referrer
        string country
        timestamp clicked_at
    }
```

## Key Generation Service

```mermaid
flowchart LR
    subgraph "Key Generation Service"
        G[Generator]
        UP[(Unused Keys Pool)]
        USED[(Used Keys)]
    end

    subgraph "Web Servers"
        WS1[Server 1<br/>Local Buffer: 1000 keys]
        WS2[Server 2<br/>Local Buffer: 1000 keys]
    end

    G -->|Batch generate| UP
    UP -->|Fetch batch| WS1 & WS2
    WS1 & WS2 -->|Mark used| USED
```

## Multi-Layer Caching

```mermaid
flowchart TB
    subgraph "Layer 1: Browser"
        BC[Browser Cache<br/>301 Redirect Cache]
    end

    subgraph "Layer 2: CDN Edge"
        EC[Edge Cache<br/>TTL: 24 hours]
    end

    subgraph "Layer 3: Application"
        LC[Local Cache<br/>LRU, 100K entries]
    end

    subgraph "Layer 4: Distributed"
        RC[Redis Cluster<br/>TTL: 7 days]
    end

    subgraph "Layer 5: Database"
        DB[(PostgreSQL)]
    end

    BC --> EC --> LC --> RC --> DB
```

## Database Sharding

```mermaid
flowchart TB
    subgraph "Shard Router"
        R[Router<br/>hash(short_code) % N]
    end

    subgraph "Shards"
        S1[(Shard 1<br/>codes a-h)]
        S2[(Shard 2<br/>codes i-p)]
        S3[(Shard 3<br/>codes q-z)]
        S4[(Shard 4<br/>codes 0-9, A-H)]
    end

    R --> S1 & S2 & S3 & S4
```

## Circuit Breaker States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: 5 failures in 10s
    Open --> HalfOpen: 30s timeout
    HalfOpen --> Closed: 3 successes
    HalfOpen --> Open: 1 failure
```
