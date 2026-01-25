# Search Autocomplete Architecture Diagrams

## High-Level Architecture

```mermaid
flowchart TB
    subgraph "Client Layer"
        WEB[Web Client]
        MOB[Mobile App]
    end

    subgraph "Edge Layer"
        CDN[CDN / Edge Cache]
        LB[Load Balancer]
    end

    subgraph "API Layer"
        API1[API Server 1]
        API2[API Server 2]
        APIN[API Server N]
    end

    subgraph "Suggestion Service"
        subgraph "Query Processing"
            QP[Query Processor]
            SC[Spell Checker]
            PR[Personalizer]
        end

        subgraph "Trie Cluster"
            T1[Trie Server 1<br/>Shard A-M]
            T2[Trie Server 2<br/>Shard N-Z]
        end
    end

    subgraph "Caching"
        RC[(Redis Cluster)]
    end

    subgraph "Data Pipeline"
        K[Kafka]
        SP[Stream Processor]
        AG[Aggregator]
    end

    subgraph "Storage"
        PG[(PostgreSQL)]
        CH[(ClickHouse)]
    end

    WEB & MOB --> CDN
    CDN --> LB
    LB --> API1 & API2 & APIN
    API1 & API2 & APIN --> QP
    QP --> SC & PR
    QP --> T1 & T2
    QP --> RC
    API1 & API2 & APIN --> K
    K --> SP --> AG
    AG --> PG & CH
    AG --> RC
```

## Trie Data Structure

```mermaid
graph TD
    subgraph "Standard Trie"
        A1[root] --> B1[a]
        B1 --> C1[p]
        C1 --> D1[p]
        D1 --> E1[l]
        E1 --> F1[e]
    end

    subgraph "Radix Tree"
        A2[root] --> B2[apple]
    end
```

## Ranking Algorithm

```mermaid
flowchart LR
    subgraph "Scoring Components"
        PS[Popularity Score<br/>40%]
        RS[Recency Score<br/>20%]
        PRS[Personalization<br/>25%]
        GS[Geo Score<br/>15%]
    end

    subgraph "Final Score"
        AGG[Weighted<br/>Aggregation]
    end

    PS & RS & PRS & GS --> AGG
```

## SymSpell Algorithm

```mermaid
flowchart LR
    subgraph "Pre-computation"
        D[Dictionary] --> DEL[Generate Deletes<br/>edit distance 2]
        DEL --> IDX[(Delete Index)]
    end

    subgraph "Query Time"
        Q[Query] --> QDEL[Generate Deletes]
        QDEL --> LOOK[Lookup in Index]
        LOOK --> IDX
        LOOK --> MATCH[Matched Words]
    end
```

## Real-time Trending Updates

```mermaid
flowchart TB
    subgraph "Event Ingestion"
        SE[Search Events] --> K[Kafka]
    end

    subgraph "Stream Processing"
        K --> F[Flink]
        F --> |Window: 5 min| AGG[Aggregator]
    end

    subgraph "Trending Detection"
        AGG --> TD[Trend Detector]
        TD --> |Anomaly detection| BL[Baseline Comparison]
    end

    subgraph "Update Distribution"
        BL --> RC[(Redis)]
        RC --> TS[Trie Servers]
    end
```

## Cache Layers

```mermaid
flowchart TB
    subgraph "Cache Layers"
        L1[Browser Cache<br/>TTL: 1 min]
        L2[CDN Edge Cache<br/>TTL: 5 min]
        L3[API Local Cache<br/>LRU, 100K entries]
        L4[Redis<br/>TTL: 15 min]
        L5[Trie Server<br/>In-memory]
    end

    L1 --> L2 --> L3 --> L4 --> L5
```

## Query Flow (Cache Hit)

```mermaid
sequenceDiagram
    participant C as Client
    participant CDN
    participant API
    participant Cache as Redis
    participant Trie

    C->>CDN: GET /suggestions?q=new+yo
    CDN->>CDN: Check edge cache

    alt CDN Cache Hit
        CDN-->>C: Cached suggestions (5ms)
    else CDN Cache Miss
        CDN->>API: Forward request
        API->>Cache: GET suggestions:en:new_yo:10

        alt Redis Cache Hit
            Cache-->>API: Return suggestions
        else Redis Cache Miss
            API->>Trie: Query trie for "new yo"
            Trie-->>API: Raw suggestions
            API->>API: Apply personalization
            API->>Cache: SET with TTL
        end

        API-->>CDN: Response
        CDN->>CDN: Cache response
        CDN-->>C: Suggestions (50ms)
    end
```

## Trie Update Flow

```mermaid
sequenceDiagram
    participant K as Kafka
    participant SP as Stream Processor
    participant PG as PostgreSQL
    participant RC as Redis
    participant TS as Trie Servers

    K->>SP: Search events (batch)
    SP->>SP: Aggregate counts (5-min window)
    SP->>PG: Update suggestion scores
    SP->>RC: Update trending sets
    SP->>TS: Incremental trie updates

    Note over TS: Updates applied<br/>without restart
```

## Full Trie Rebuild Flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant Builder as Trie Builder
    participant PG as PostgreSQL
    participant S3
    participant TS as Trie Servers

    Scheduler->>Builder: Trigger daily rebuild
    Builder->>PG: Load all suggestions
    Builder->>Builder: Build new trie
    Builder->>Builder: Serialize to binary
    Builder->>S3: Upload trie snapshot

    loop Each Trie Server
        TS->>S3: Download new trie
        TS->>TS: Load into memory
        TS->>TS: Atomic swap
    end
```

## Trie Sharding Strategies

### Prefix-based Sharding
```mermaid
flowchart LR
    subgraph "Router"
        R[Request Router]
    end

    subgraph "Shards"
        S1[Shard 1<br/>a-f]
        S2[Shard 2<br/>g-m]
        S3[Shard 3<br/>n-s]
        S4[Shard 4<br/>t-z]
    end

    R -->|"apple"| S1
    R -->|"google"| S2
    R -->|"netflix"| S3
    R -->|"twitter"| S4
```

### Language/Region Sharding
```mermaid
flowchart LR
    subgraph "By Language"
        EN[English Cluster<br/>10 servers]
        ES[Spanish Cluster<br/>4 servers]
        ZH[Chinese Cluster<br/>6 servers]
    end
```

## Graceful Degradation

```mermaid
flowchart TB
    subgraph "Degradation Levels"
        L1[Level 1: Full Service<br/>Personalized + Trending]
        L2[Level 2: Reduced<br/>Cached + Static]
        L3[Level 3: Minimal<br/>Top 1000 only]
        L4[Level 4: Off<br/>Empty response]
    end

    L1 -->|Personalization fails| L2
    L2 -->|Cache fails| L3
    L3 -->|Trie fails| L4
```

## Blue-Green Trie Deployment

```mermaid
flowchart LR
    subgraph "Blue-Green Deployment"
        OLD[Old Trie<br/>Serving Traffic]
        NEW[New Trie<br/>Loading]
    end

    subgraph "Switch"
        HC[Health Check]
        SW[Atomic Switch]
    end

    NEW --> HC
    HC -->|Pass| SW
    SW --> OLD
```

## Data Model

```mermaid
erDiagram
    TRIE_NODES ||--o{ TRIE_NODES : has_children
    TRIE_NODES ||--o{ SUGGESTIONS : terminates_at
    SUGGESTIONS ||--o{ SUGGESTION_STATS : has

    TRIE_NODES {
        string prefix PK
        map children
        boolean is_word
        list suggestion_ids
    }

    SUGGESTIONS {
        string id PK
        string text
        float base_score
        string category
        jsonb metadata
        timestamp updated_at
    }

    SUGGESTION_STATS {
        string suggestion_id FK
        date stat_date
        bigint impressions
        bigint selections
        float ctr
    }
```
