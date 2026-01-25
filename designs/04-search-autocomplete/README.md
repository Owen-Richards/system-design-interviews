# Search Autocomplete (Typeahead Suggestions)

A comprehensive system design for a real-time search autocomplete service that provides instant suggestions as users type, similar to Google Search, Amazon, or Spotify.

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
- **FR1:** Return top 10 suggestions as user types each character
- **FR2:** Suggestions ranked by relevance (popularity, recency, personalization)
- **FR3:** Support prefix matching (typing "app" matches "apple", "application")
- **FR4:** Handle multi-word queries
- **FR5:** Support spell correction for common typos
- **FR6:** Personalized suggestions based on user history
- **FR7:** Real-time updates for trending queries

### 1.2 Non-Functional Requirements
- **NFR1:** Ultra-low latency - p99 < 100ms
- **NFR2:** High availability - 99.99% uptime
- **NFR3:** Support 100K QPS
- **NFR4:** Fresh suggestions (trending updates within minutes)
- **NFR5:** Scalable to billions of search terms

### 1.3 Out of Scope
- Full search engine (just autocomplete)
- Image/video suggestions
- Voice search
- Query understanding/intent detection

### 1.4 Scale Estimates
| Metric | Value |
|--------|-------|
| Daily Active Users | 500M |
| Searches per user/day | 5 |
| Characters typed per search | 8 average |
| Autocomplete requests/day | 20B |
| Unique query prefixes | 5B |
| Peak QPS | 500K |

---

## 2. API Design

### 2.1 Get Suggestions

#### GET /api/v1/suggestions
Retrieve autocomplete suggestions for a prefix.

**Request:**
```
GET /api/v1/suggestions?q=new+yo&limit=10&lang=en&lat=40.7&lon=-74.0
```

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| q | string | Yes | Query prefix (URL encoded) |
| limit | int | No | Max suggestions (default: 10) |
| lang | string | No | Language code (default: en) |
| lat, lon | float | No | Location for geo suggestions |
| user_id | string | No | For personalized suggestions |

**Response:**
```json
{
  "query": "new yo",
  "suggestions": [
    {
      "text": "new york city",
      "highlighted": "<b>new yo</b>rk city",
      "score": 0.95,
      "type": "query",
      "metadata": {
        "category": "location",
        "result_count": 15000000
      }
    },
    {
      "text": "new york times",
      "highlighted": "<b>new yo</b>rk times",
      "score": 0.89,
      "type": "query"
    },
    {
      "text": "new york jets",
      "highlighted": "<b>new yo</b>rk jets",
      "score": 0.85,
      "type": "entity",
      "metadata": {
        "entity_type": "sports_team",
        "image_url": "https://..."
      }
    }
  ],
  "spell_correction": null,
  "response_time_ms": 23
}
```

**Status Codes:**
| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Invalid query parameter |
| 429 | Rate limited |
| 503 | Service temporarily unavailable |

### 2.2 Report Selected Suggestion

#### POST /api/v1/suggestions/selected
Report which suggestion user selected (for ranking improvement).

**Request:**
```json
{
  "query": "new yo",
  "selected": "new york city",
  "position": 0,
  "session_id": "sess_123",
  "user_id": "user_456"
}
```

### 2.3 Admin: Add/Update Suggestions

#### PUT /api/v1/admin/suggestions
Add or update suggestion entries (for curated content).

**Request:**
```json
{
  "suggestions": [
    {
      "text": "new york city weather",
      "boost": 1.5,
      "category": "weather",
      "active": true
    }
  ]
}
```

---

## 3. Database Schema

### 3.1 Data Structures Overview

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

### 3.2 Trie Structure (In-Memory)

```
Root
├── a
│   ├── p
│   │   ├── p
│   │   │   ├── l
│   │   │   │   └── e [apple: 1M searches]
│   │   │   └── [app: 500K searches]
│   │   └── i [api: 200K searches]
│   └── m
│       └── a
│           └── z
│               └── o
│                   └── n [amazon: 5M searches]
└── ...
```

### 3.3 Storage Layer (Persistence)

#### Table: suggestions (PostgreSQL)
| Column | Type | Constraints |
|--------|------|-------------|
| id | VARCHAR(36) | PRIMARY KEY |
| text | VARCHAR(500) | NOT NULL, UNIQUE |
| normalized_text | VARCHAR(500) | INDEX |
| base_score | FLOAT | DEFAULT 0 |
| category | VARCHAR(50) | INDEX |
| language | VARCHAR(10) | INDEX |
| metadata | JSONB | |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

**Indexes:**
- `idx_suggestions_text_gin` on `text` using GIN (pg_trgm)
- `idx_suggestions_normalized` on `normalized_text`

#### Table: search_logs (ClickHouse - for analytics)
| Column | Type |
|--------|------|
| timestamp | DateTime |
| query | String |
| user_id | String |
| session_id | String |
| selected_suggestion | String |
| position | UInt8 |
| latency_ms | UInt16 |

### 3.4 Redis Data Structures

```
# Trie nodes (sorted sets for top suggestions)
trie:prefix:{prefix} -> Sorted Set (suggestion, score)
  Example: trie:prefix:new -> [("new york", 0.95), ("new jersey", 0.8), ...]

# Suggestion metadata
suggestion:{id} -> Hash (text, category, score, metadata)

# Trending queries (time-decayed)
trending:global -> Sorted Set (query, time_decayed_score)
trending:geo:{geo_hash} -> Sorted Set (query, score)

# User personalization
user:history:{user_id} -> List (recent queries, max 100)
user:preferences:{user_id} -> Hash (category weights)

# Spell correction mapping
spell:corrections -> Hash (misspelling -> correction)
```

---

## 4. High-Level Architecture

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

### 4.1 Component Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| CDN | CloudFlare | Cache popular prefixes at edge |
| API Servers | Go | Request handling, aggregation |
| Query Processor | Go | Normalize, tokenize, route |
| Spell Checker | SymSpell | Fast spell correction |
| Personalizer | Go | User history, preferences |
| Trie Servers | Go + Custom Trie | In-memory prefix matching |
| Redis | Redis Cluster | Hot path caching |
| Kafka | Apache Kafka | Search event streaming |
| PostgreSQL | PostgreSQL | Suggestion metadata |
| ClickHouse | ClickHouse | Search analytics |

---

## 5. Component Deep Dives

### 5.1 Trie Data Structure

#### Standard Trie Node
```go
type TrieNode struct {
    children    map[rune]*TrieNode
    isEnd       bool
    suggestions []SuggestionRef  // Top K suggestions at this node
}

type SuggestionRef struct {
    ID    string
    Text  string
    Score float64
}
```

#### Optimized: Radix Tree (Patricia Trie)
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

**Radix Tree Benefits:**
- Reduced memory (compress single-child chains)
- Faster traversal (fewer nodes)
- Better cache locality

#### Implementation
```go
type RadixNode struct {
    prefix      string
    children    map[byte]*RadixNode
    isEnd       bool
    suggestions []SuggestionRef
    mu          sync.RWMutex
}

func (t *Trie) Search(prefix string) []SuggestionRef {
    node := t.root
    remaining := prefix

    for len(remaining) > 0 {
        found := false
        for key, child := range node.children {
            if remaining[0] == key {
                if strings.HasPrefix(remaining, child.prefix) {
                    remaining = remaining[len(child.prefix):]
                    node = child
                    found = true
                    break
                } else if strings.HasPrefix(child.prefix, remaining) {
                    // Partial match - return this node's suggestions
                    return child.suggestions
                }
            }
        }
        if !found {
            return nil
        }
    }

    return node.suggestions
}
```

### 5.2 Ranking Algorithm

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

**Scoring Formula:**
```
final_score = w1 * popularity_score +
              w2 * recency_score +
              w3 * personalization_score +
              w4 * geo_relevance_score +
              boost_factor

where:
  w1 = 0.40 (popularity weight)
  w2 = 0.20 (recency weight)
  w3 = 0.25 (personalization weight)
  w4 = 0.15 (geo weight)
```

**Popularity Score:**
```python
def popularity_score(search_count: int, total_searches: int) -> float:
    # Log-normalized to prevent dominance
    return math.log(1 + search_count) / math.log(1 + total_searches)
```

**Recency Score (Time Decay):**
```python
def recency_score(last_searched: datetime, half_life_days: int = 7) -> float:
    age_days = (now - last_searched).days
    return math.exp(-0.693 * age_days / half_life_days)
```

**Personalization Score:**
```python
def personalization_score(suggestion: str, user_history: list) -> float:
    # Based on user's past searches
    if suggestion in user_history:
        recency_bonus = 1.0 / (user_history.index(suggestion) + 1)
        return 0.8 + 0.2 * recency_bonus
    # Category affinity
    category = get_category(suggestion)
    return user_category_weights.get(category, 0.5)
```

### 5.3 Spell Correction

**SymSpell Algorithm:**
- Pre-compute delete variations for dictionary words
- At query time, generate deletes of input
- Find matches in pre-computed set
- O(1) average lookup time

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

**Example:**
```
Dictionary word: "apple"
Pre-computed deletes (distance 1): "aple", "appe", "appl", "pple"
Pre-computed deletes (distance 2): "ple", "ale", "ape", "app", ...

Query: "aple"
Query deletes (distance 1): "ple", "ale", "ape", "apl"
Match found: "ple" -> "apple"
```

### 5.4 Real-time Trending Updates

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

**Trending Detection Algorithm:**
```python
def detect_trending(query: str, current_count: int, window: timedelta) -> bool:
    baseline = get_baseline_count(query, window)
    # Z-score based anomaly detection
    if baseline.stddev == 0:
        return current_count > baseline.mean * 2
    z_score = (current_count - baseline.mean) / baseline.stddev
    return z_score > 3.0  # 3 standard deviations above mean
```

### 5.5 Caching Strategy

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

**Cache Key Design:**
```
# Standard suggestions
suggestions:{lang}:{prefix}:{limit}
Example: suggestions:en:new_yo:10

# Personalized (short TTL)
suggestions:{lang}:{prefix}:{user_id}:{limit}
Example: suggestions:en:new_yo:user_123:10

# Geo-specific
suggestions:{lang}:{prefix}:{geo_hash}:{limit}
Example: suggestions:en:new_yo:9q8yy:10
```

**Cache Hit Rates by Prefix Length:**
| Prefix Length | Cache Hit Rate | Reason |
|---------------|----------------|--------|
| 1 char | 99% | Very few unique prefixes |
| 2 chars | 95% | ~3,800 combinations |
| 3 chars | 85% | ~240,000 combinations |
| 4+ chars | 60% | Long tail |

---

## 6. Data Flow

### 6.1 Query Flow (Cache Hit)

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

### 6.2 Trie Update Flow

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

### 6.3 Full Trie Rebuild Flow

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

---

## 7. Scalability

### 7.1 Trie Sharding Strategies

#### Option 1: Prefix-based Sharding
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

**Pros:** Simple routing, good cache locality
**Cons:** Uneven distribution (some letters more common)

#### Option 2: Hash-based Sharding
```
shard_id = hash(prefix) % num_shards
```

**Pros:** Even distribution
**Cons:** Breaks prefix locality, harder debugging

#### Option 3: Language/Region Sharding (Chosen)
```mermaid
flowchart LR
    subgraph "By Language"
        EN[English Cluster<br/>10 servers]
        ES[Spanish Cluster<br/>4 servers]
        ZH[Chinese Cluster<br/>6 servers]
    end
```

**Pros:** Natural partitioning, independent scaling
**Cons:** Cross-language queries complex

### 7.2 Horizontal Scaling

| Component | Scaling Trigger | Strategy |
|-----------|----------------|----------|
| API Servers | RPS > 5K/server | Add instances |
| Trie Servers | Memory > 80% | Add shards or replicas |
| Redis | Memory > 70% | Add shards |
| Kafka | Lag > 100K | Add partitions + consumers |

### 7.3 Memory Optimization

**Techniques:**
1. **String interning:** Share common strings
2. **Compact encoding:** Variable-length integers
3. **Lazy loading:** Load less popular branches on demand
4. **Compression:** LZ4 for serialized trie

**Memory Estimation:**
```
5 billion unique prefixes
Average suggestion per prefix: 10
Average suggestion text: 20 bytes
Pointer overhead: 8 bytes per node

Raw storage: 5B * (8 + 10 * 28) = 1.4 TB

With optimization (radix tree + compression):
~200-300 GB per full trie
```

---

## 8. Trade-offs

### 8.1 CAP Theorem Analysis

**Chosen: AP (Availability + Partition Tolerance)**

**Rationale:**
- Stale suggestions acceptable (eventual consistency)
- Availability critical for user experience
- Partitioned tries can serve independently

### 8.2 Latency vs Freshness

| Approach | Latency | Freshness | Use Case |
|----------|---------|-----------|----------|
| Static trie (daily rebuild) | Lowest | Hours | Stable queries |
| Incremental updates | Low | Minutes | General use |
| Real-time updates | Medium | Seconds | Breaking news |

**Chosen:** Incremental updates with real-time trending overlay

### 8.3 Key Trade-offs

| Decision | Option A | Option B | Chosen | Rationale |
|----------|----------|----------|--------|-----------|
| Data structure | Trie | Inverted index | Trie | Prefix matching efficiency |
| Storage | In-memory | Disk-based | In-memory | Latency requirements |
| Personalization | Client-side | Server-side | Server-side | Better signals |
| Spell correction | Inline | Separate call | Inline | Simpler client |

### 8.4 Personalization Privacy

| Approach | Privacy | Quality | Latency |
|----------|---------|---------|---------|
| No personalization | High | Low | Lowest |
| Anonymous signals | Medium | Medium | Low |
| User history (server) | Low | High | Medium |
| On-device learning | High | High | Higher |

---

## 9. Capacity Estimation

### 9.1 Traffic Estimates

```
Daily Active Users: 500M
Searches per user/day: 5
Characters per search: 8

Daily autocomplete requests:
500M * 5 * 8 = 20B requests/day

Average QPS:
20B / 86400 = 231,481 QPS

Peak QPS (3x):
~700,000 QPS
```

### 9.2 Storage Estimates

```
Unique suggestions: 1B
Average suggestion size: 50 bytes (text + metadata)
Raw suggestion storage: 50 GB

Trie structure:
- Nodes: ~5B (average 5 chars per suggestion)
- Per node overhead: 50 bytes
- Total: 250 GB

With replication (3x): 750 GB
Search logs (daily): 20B * 100 bytes = 2 TB/day
```

### 9.3 Bandwidth Estimates

```
Request size: 100 bytes
Response size: 2 KB (10 suggestions)

Ingress: 700K QPS * 100 B = 70 MB/s
Egress: 700K QPS * 2 KB = 1.4 GB/s = 11.2 Gbps
```

### 9.4 Infrastructure Estimates

| Component | Specification | Count |
|-----------|--------------|-------|
| API Servers | 8 vCPU, 16GB RAM | 50 |
| Trie Servers | 32 vCPU, 256GB RAM | 20 |
| Redis Cluster | r6g.4xlarge (105GB) | 9 nodes |
| Kafka Brokers | m5.2xlarge | 10 |
| ClickHouse | i3.2xlarge | 6 |

---

## 10. Failure Handling

### 10.1 Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|------------|
| Trie server crash | Reduced capacity | Replicas serve traffic |
| Redis failure | Increased latency | Fallback to trie direct |
| Kafka lag | Delayed trending | Pre-computed fallback |
| Full cluster failure | No suggestions | Return empty gracefully |

### 10.2 Graceful Degradation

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

### 10.3 Circuit Breakers

```yaml
circuit_breakers:
  trie_service:
    failure_threshold: 50%
    window: 10s
    recovery_timeout: 30s
    fallback: cached_suggestions

  personalization:
    failure_threshold: 30%
    window: 5s
    recovery_timeout: 15s
    fallback: unpersonalized

  spell_check:
    failure_threshold: 50%
    window: 10s
    recovery_timeout: 20s
    fallback: skip_spell_check
```

### 10.4 Data Consistency

**Trie Rebuild Safety:**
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

**Rollback Strategy:**
- Keep last 3 trie snapshots in S3
- Automatic rollback if error rate spikes
- Manual rollback capability

### 10.5 Monitoring and Alerting

**Key Metrics:**
```yaml
metrics:
  latency:
    - autocomplete_latency_p50: target 30ms
    - autocomplete_latency_p99: target 100ms

  availability:
    - suggestion_success_rate: target 99.9%
    - empty_response_rate: alert if > 5%

  quality:
    - suggestion_click_rate: baseline comparison
    - spell_correction_rate: monitor anomalies

  infrastructure:
    - trie_memory_usage: alert if > 85%
    - cache_hit_rate: target > 80%
```

---

## Appendix

### A. Trie Implementation (Go)

```go
package trie

import (
    "sort"
    "sync"
)

type Suggestion struct {
    Text  string  `json:"text"`
    Score float64 `json:"score"`
}

type TrieNode struct {
    children    map[rune]*TrieNode
    suggestions []Suggestion
    mu          sync.RWMutex
}

type Trie struct {
    root *TrieNode
    k    int // top K suggestions per node
}

func NewTrie(k int) *Trie {
    return &Trie{
        root: &TrieNode{
            children: make(map[rune]*TrieNode),
        },
        k: k,
    }
}

func (t *Trie) Insert(text string, score float64) {
    node := t.root
    for _, ch := range text {
        node.mu.Lock()
        if node.children[ch] == nil {
            node.children[ch] = &TrieNode{
                children: make(map[rune]*TrieNode),
            }
        }
        child := node.children[ch]
        node.mu.Unlock()

        // Update top K at each node
        child.mu.Lock()
        child.suggestions = t.updateTopK(child.suggestions, Suggestion{text, score})
        child.mu.Unlock()

        node = child
    }
}

func (t *Trie) updateTopK(suggestions []Suggestion, new Suggestion) []Suggestion {
    // Check if already exists
    for i, s := range suggestions {
        if s.Text == new.Text {
            suggestions[i].Score = new.Score
            sort.Slice(suggestions, func(i, j int) bool {
                return suggestions[i].Score > suggestions[j].Score
            })
            return suggestions
        }
    }

    // Add new suggestion
    suggestions = append(suggestions, new)
    sort.Slice(suggestions, func(i, j int) bool {
        return suggestions[i].Score > suggestions[j].Score
    })

    // Keep only top K
    if len(suggestions) > t.k {
        suggestions = suggestions[:t.k]
    }

    return suggestions
}

func (t *Trie) Search(prefix string) []Suggestion {
    node := t.root
    for _, ch := range prefix {
        node.mu.RLock()
        child := node.children[ch]
        node.mu.RUnlock()

        if child == nil {
            return nil
        }
        node = child
    }

    node.mu.RLock()
    defer node.mu.RUnlock()

    result := make([]Suggestion, len(node.suggestions))
    copy(result, node.suggestions)
    return result
}
```

### B. Client-side Debouncing

```javascript
class AutocompleteClient {
    constructor(endpoint, debounceMs = 150) {
        this.endpoint = endpoint;
        this.debounceMs = debounceMs;
        this.cache = new Map();
        this.pendingRequest = null;
    }

    async getSuggestions(query) {
        // Check local cache first
        if (this.cache.has(query)) {
            return this.cache.get(query);
        }

        // Cancel pending request
        if (this.pendingRequest) {
            this.pendingRequest.abort();
        }

        // Debounce
        await this.debounce();

        // Make request
        const controller = new AbortController();
        this.pendingRequest = controller;

        try {
            const response = await fetch(
                `${this.endpoint}?q=${encodeURIComponent(query)}`,
                { signal: controller.signal }
            );
            const data = await response.json();

            // Cache result
            this.cache.set(query, data.suggestions);

            return data.suggestions;
        } catch (error) {
            if (error.name === 'AbortError') {
                return null;
            }
            throw error;
        }
    }

    debounce() {
        return new Promise(resolve =>
            setTimeout(resolve, this.debounceMs)
        );
    }
}
```

### C. Interview Discussion Points

1. **How to handle multilingual support?**
   - Separate tries per language
   - Language detection on query
   - Transliteration support

2. **How to handle offensive/inappropriate suggestions?**
   - Blocklist filtering
   - ML-based content moderation
   - Human review for trending

3. **How to reduce cold start latency?**
   - Pre-warm caches
   - Lazy trie loading
   - Progressive enhancement

4. **How to measure suggestion quality?**
   - Click-through rate (CTR)
   - Mean Reciprocal Rank (MRR)
   - Abandonment rate

### D. References

- [Google Autocomplete Paper](https://research.google/pubs/)
- [SymSpell Algorithm](https://github.com/wolfgarbe/SymSpell)
- [Trie Data Structure](https://en.wikipedia.org/wiki/Trie)
- [How Algolia Works](https://www.algolia.com/doc/)
