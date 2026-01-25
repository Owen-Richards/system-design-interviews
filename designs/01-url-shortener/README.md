# URL Shortener (TinyURL Clone)

A comprehensive system design for a URL shortening service similar to TinyURL, Bitly, or short.io.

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
- **FR1:** Given a long URL, generate a short unique alias
- **FR2:** When users access a short link, redirect to the original URL
- **FR3:** Users can optionally specify a custom alias
- **FR4:** Links should expire after a configurable time (default: never)
- **FR5:** Users can view analytics (click count, referrers, geography)

### 1.2 Non-Functional Requirements
- **NFR1:** High Availability - 99.99% uptime (read path critical)
- **NFR2:** Low Latency - Redirect should happen in < 100ms (p99)
- **NFR3:** Scalability - Handle 100M daily URL creations, 10B daily redirects
- **NFR4:** Short URLs should be as short as possible
- **NFR5:** Non-predictable URLs for security

### 1.3 Out of Scope
- User authentication system (assume API key based)
- Detailed analytics dashboard
- URL validation/safety checking
- QR code generation

### 1.4 Scale Estimates
| Metric | Value | Calculation |
|--------|-------|-------------|
| URL Creations/day | 100M | Given |
| Redirects/day | 10B | 100:1 read/write ratio |
| Write QPS | 1,160 | 100M / 86,400 |
| Read QPS | 116,000 | 10B / 86,400 |
| Peak Read QPS | 350,000 | 3x average |
| URLs stored (5 years) | 182.5B | 100M * 365 * 5 |

---

## 2. API Design

### 2.1 Create Short URL

#### POST /api/v1/urls
Create a new shortened URL.

**Request:**
```json
{
  "long_url": "https://example.com/very/long/path/to/resource?param=value",
  "custom_alias": "my-brand",  // optional
  "expires_at": "2025-12-31T23:59:59Z"  // optional
}
```

**Response:**
```json
{
  "short_url": "https://tiny.url/abc123",
  "short_code": "abc123",
  "long_url": "https://example.com/very/long/path/to/resource?param=value",
  "created_at": "2024-01-15T10:30:00Z",
  "expires_at": "2025-12-31T23:59:59Z"
}
```

**Status Codes:**
| Code | Description |
|------|-------------|
| 201 | URL created successfully |
| 400 | Invalid URL format |
| 409 | Custom alias already exists |
| 429 | Rate limit exceeded |

### 2.2 Redirect

#### GET /{short_code}
Redirect to the original URL.

**Response:**
- `301 Moved Permanently` - Redirect with caching (for permanent links)
- `302 Found` - Redirect without caching (for analytics)
- `404 Not Found` - Short code doesn't exist
- `410 Gone` - Link has expired

### 2.3 Get URL Info

#### GET /api/v1/urls/{short_code}
Get details about a shortened URL.

**Response:**
```json
{
  "short_code": "abc123",
  "long_url": "https://example.com/very/long/path",
  "created_at": "2024-01-15T10:30:00Z",
  "expires_at": "2025-12-31T23:59:59Z",
  "click_count": 15234,
  "last_accessed": "2024-01-20T14:22:00Z"
}
```

### 2.4 Delete URL

#### DELETE /api/v1/urls/{short_code}
Delete a shortened URL.

**Response:**
- `204 No Content` - Successfully deleted
- `404 Not Found` - URL doesn't exist
- `403 Forbidden` - Not authorized to delete

### 2.5 Error Response Format
```json
{
  "error": {
    "code": "ALIAS_ALREADY_EXISTS",
    "message": "The custom alias 'my-brand' is already taken",
    "suggestion": "my-brand-2024"
  }
}
```

---

## 3. Database Schema

### 3.1 Entity Relationship Diagram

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

### 3.2 Table Definitions

#### Table: urls
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| short_code | VARCHAR(10) | PRIMARY KEY | Base62 encoded ID |
| long_url | VARCHAR(2048) | NOT NULL | Original URL |
| user_id | VARCHAR(36) | INDEX | Owner (nullable for anonymous) |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | Creation time |
| expires_at | TIMESTAMP | INDEX | Expiration time (nullable) |
| click_count | BIGINT | DEFAULT 0 | Denormalized click count |
| is_active | BOOLEAN | DEFAULT TRUE | Soft delete flag |

**Indexes:**
- `idx_urls_user_id` on `user_id` - For user's URLs lookup
- `idx_urls_expires_at` on `expires_at WHERE expires_at IS NOT NULL` - For cleanup job
- `idx_urls_long_url_hash` on `MD5(long_url)` - For deduplication (optional)

#### Table: click_events (Time-series)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | BIGINT | PRIMARY KEY (auto) | Event ID |
| short_code | VARCHAR(10) | NOT NULL | URL reference |
| ip_address | VARCHAR(45) | | IPv4 or IPv6 |
| user_agent | VARCHAR(512) | | Browser info |
| referrer | VARCHAR(2048) | | Referring URL |
| country | CHAR(2) | | Country code |
| clicked_at | TIMESTAMP | NOT NULL | Event time |

**Partitioning:** Range partition by `clicked_at` (monthly)

### 3.3 Short Code Generation

**Base62 Encoding:**
Characters: `0-9`, `a-z`, `A-Z` (62 characters)

| Code Length | Unique Codes | Duration at 100M/day |
|-------------|--------------|----------------------|
| 6 | 56.8 billion | 1.5 years |
| 7 | 3.5 trillion | 95 years |
| 8 | 218 trillion | 5,900 years |

**Chosen: 7 characters** - Provides sufficient runway for growth.

---

## 4. High-Level Architecture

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

### 4.1 Component Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| CDN | CloudFlare | Cache redirects at edge |
| Load Balancer | AWS ALB | Traffic distribution |
| Web Servers | Go/Rust | High-performance request handling |
| Key Generation | Custom Service | Pre-generate unique short codes |
| Cache | Redis Cluster | Hot URL lookups |
| Primary DB | PostgreSQL | Source of truth |
| Analytics | Kafka + TimescaleDB | Click event processing |

---

## 5. Component Deep Dives

### 5.1 Key Generation Service (KGS)

The KGS pre-generates unique short codes to avoid runtime collisions.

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

**Algorithm:**
1. Generator creates random 7-character Base62 strings
2. Checks against `used_keys` table (bloom filter for speed)
3. Inserts into `unused_keys` pool
4. Web servers fetch batches of 1000-10000 keys
5. On assignment, key moves to `used_keys`

**Why not sequential IDs?**
- Predictable URLs enable enumeration attacks
- Base62 encoding of sequential IDs still reveals ordering

**Alternative: Snowflake IDs**
- 64-bit ID: timestamp + datacenter + machine + sequence
- Convert to Base62 for short code
- Globally unique without coordination

### 5.2 Caching Strategy

**Multi-Layer Caching:**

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

**Cache Key Design:**
```
url:{short_code} -> {long_url}|{expires_at}|{click_count}
```

**Cache Warming:**
- Pre-load top 10% of URLs (by click count) on startup
- Background job refreshes hot URLs every hour

**Cache Invalidation:**
- TTL-based expiration (7 days for rarely accessed)
- Explicit invalidation on URL update/delete
- Pub/sub for multi-instance cache sync

### 5.3 301 vs 302 Redirect Trade-off

| Aspect | 301 (Permanent) | 302 (Temporary) |
|--------|-----------------|-----------------|
| Browser caching | Yes | No |
| Analytics accuracy | Lower | Higher |
| Server load | Lower | Higher |
| SEO | Passes link juice | Doesn't pass |

**Recommendation:** Use 302 for analytics-enabled URLs, 301 for permanent redirects.

### 5.4 Analytics Pipeline

```mermaid
flowchart LR
    subgraph "Collection"
        WS[Web Servers]
    end

    subgraph "Streaming"
        K[Kafka<br/>Topic: click_events]
    end

    subgraph "Processing"
        F[Flink/Spark<br/>Stream Processor]
    end

    subgraph "Storage"
        TS[(TimescaleDB<br/>Time-series)]
        ES[(Elasticsearch<br/>Search)]
    end

    subgraph "Serving"
        API[Analytics API]
    end

    WS -->|Async| K
    K --> F
    F -->|Aggregate| TS
    F -->|Index| ES
    TS & ES --> API
```

**Click Event Schema:**
```json
{
  "event_id": "uuid",
  "short_code": "abc123",
  "timestamp": "2024-01-15T10:30:00Z",
  "ip_hash": "sha256_of_ip",
  "country": "US",
  "city": "San Francisco",
  "device_type": "mobile",
  "browser": "Chrome",
  "os": "iOS",
  "referrer_domain": "twitter.com"
}
```

---

## 6. Data Flow

### 6.1 URL Creation Flow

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

### 6.2 URL Redirect Flow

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

### 6.3 Analytics Aggregation Flow

```mermaid
sequenceDiagram
    participant K as Kafka
    participant SP as Stream Processor
    participant TS as TimescaleDB
    participant API as Analytics API
    participant U as User

    loop Every event
        K->>SP: Click event
        SP->>SP: Enrich (geo, device)
        SP->>SP: Aggregate (1-min window)
    end

    SP->>TS: Batch insert aggregates

    U->>API: GET /analytics/abc123
    API->>TS: Query aggregated data
    TS-->>API: Return time-series
    API-->>U: Formatted analytics
```

---

## 7. Scalability

### 7.1 Horizontal Scaling

| Component | Scaling Strategy | Trigger |
|-----------|-----------------|---------|
| Web Servers | Auto-scaling (K8s HPA) | CPU > 60%, RPS > 10K/instance |
| Redis | Cluster mode (sharding) | Memory > 70% |
| PostgreSQL | Read replicas | Read QPS > 50K |
| Kafka | Add partitions | Consumer lag > 1M |

### 7.2 Database Scaling Strategy

**Phase 1: Vertical + Read Replicas**
```mermaid
flowchart TB
    subgraph "Write Path"
        WS[Web Servers] --> PG_W[(Primary)]
    end

    subgraph "Read Path"
        WS --> PG_R1[(Replica 1)]
        WS --> PG_R2[(Replica 2)]
        WS --> PG_R3[(Replica 3)]
    end

    PG_W --> PG_R1 & PG_R2 & PG_R3
```

**Phase 2: Sharding by Short Code**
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

**Sharding Key:** First character of short_code (or hash-based)

**Why short_code?**
- Most queries are by short_code
- Even distribution with random generation
- No cross-shard queries needed for redirects

### 7.3 CDN and Geographic Distribution

```mermaid
flowchart TB
    subgraph "US Users"
        US[US Users] --> CDN_US[CDN US Edge]
    end

    subgraph "EU Users"
        EU[EU Users] --> CDN_EU[CDN EU Edge]
    end

    subgraph "Asia Users"
        AS[Asia Users] --> CDN_AS[CDN Asia Edge]
    end

    subgraph "Origin - US East"
        CDN_US & CDN_EU & CDN_AS --> LB[Load Balancer]
        LB --> APP[Application Cluster]
    end
```

**Multi-Region Expansion (if needed):**
- Deploy read-only regional clusters
- Async replication from primary region
- Write requests routed to primary

---

## 8. Trade-offs

### 8.1 CAP Theorem Analysis

**Chosen: AP (Availability + Partition Tolerance)**

**Rationale:**
- URL shortener is read-heavy (100:1)
- Brief inconsistency acceptable (new URL propagation delay)
- Availability critical for redirects
- Writes can be serialized through single primary

### 8.2 Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| URL Creation | Strong | User expects immediate access |
| URL Redirect | Eventual | Cache refresh delay acceptable |
| Analytics | Eventual | Real-time not required |
| URL Deletion | Strong | Security consideration |

### 8.3 Key Design Decisions

| Decision | Options | Chosen | Rationale |
|----------|---------|--------|-----------|
| Short code generation | Sequential, Random, Snowflake | Random (KGS) | Security + simplicity |
| Database | SQL (PostgreSQL), NoSQL (DynamoDB) | PostgreSQL | ACID for writes, familiar, shardable |
| Cache | Redis, Memcached | Redis | Data structures, persistence |
| Redirect type | 301, 302 | 302 (configurable) | Analytics accuracy |
| ID length | 6, 7, 8 characters | 7 | Balance: short enough, lasts 95+ years |

### 8.4 Security Considerations

| Threat | Mitigation |
|--------|------------|
| Enumeration attacks | Random short codes, rate limiting |
| Phishing/malware links | URL reputation check (future), reporting |
| DDoS | CDN, rate limiting, auto-scaling |
| Data exfiltration | IP hashing for analytics, encryption at rest |

---

## 9. Capacity Estimation

### 9.1 Traffic Estimates

```
Given:
- 100M URL creations per day
- 100:1 read:write ratio

Write QPS:
- Average: 100M / 86,400 = 1,157 QPS
- Peak (3x): 3,471 QPS

Read QPS:
- Average: 100M * 100 / 86,400 = 115,740 QPS
- Peak (3x): 347,222 QPS
```

### 9.2 Storage Estimates

```
Per URL record:
- short_code: 7 bytes
- long_url: 200 bytes (average)
- user_id: 36 bytes
- timestamps: 16 bytes
- metadata: 41 bytes
- Total: ~300 bytes

Daily storage:
- 100M URLs * 300 bytes = 30 GB/day

Annual storage:
- 30 GB * 365 = 10.95 TB/year

5-year storage:
- 10.95 TB * 5 = 54.75 TB
- With 3x replication: 164.25 TB
- With indexes (~30% overhead): ~214 TB
```

### 9.3 Bandwidth Estimates

```
Write requests:
- Request size: ~500 bytes
- Ingress: 1,157 QPS * 500 bytes = 578 KB/s = 4.6 Mbps

Read requests (redirects):
- Request size: ~200 bytes
- Response size: ~300 bytes (headers)
- Egress: 115,740 QPS * 300 bytes = 34.7 MB/s = 278 Mbps
- Peak egress: ~835 Mbps
```

### 9.4 Cache Sizing

```
Assumption: 20% of URLs get 80% of traffic (Pareto principle)

Hot URLs to cache:
- Total URLs (5 years): 182.5B
- But only last year active: 36.5B
- Hot URLs (20%): 7.3B
- This is too large for Redis

Practical approach:
- Cache based on access recency (LRU)
- 100M most recently accessed URLs
- Cache size: 100M * 300 bytes = 30 GB
- With overhead: ~50 GB Redis cluster

Expected cache hit ratio: 95%+ (follows power law)
```

### 9.5 Infrastructure Summary

| Component | Specification | Count |
|-----------|--------------|-------|
| Web Servers | 8 vCPU, 16GB RAM | 20-50 (auto-scale) |
| Redis | r6g.2xlarge (52GB) | 6-node cluster |
| PostgreSQL Primary | db.r6g.4xlarge | 1 |
| PostgreSQL Replicas | db.r6g.2xlarge | 3-5 |
| Kafka | kafka.m5.2xlarge | 5-node cluster |

---

## 10. Failure Handling

### 10.1 Failure Scenarios

| Scenario | Impact | Detection | Mitigation |
|----------|--------|-----------|------------|
| Web server crash | Reduced capacity | Health check failure | Auto-scaling replaces instance |
| Redis failure | Increased DB load | Connection errors | Fallback to DB, auto-failover |
| DB primary failure | Write unavailable | Replication lag spike | Promote replica, alert |
| DB replica failure | Reduced read capacity | Health check | Remove from pool, replace |
| KGS failure | Can't create URLs | Key pool empty | Large local buffer, fallback to UUID |
| Network partition | Regional outage | Cross-region probe | Failover to DR region |

### 10.2 Circuit Breaker Implementation

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: 5 failures in 10s
    Open --> HalfOpen: 30s timeout
    HalfOpen --> Closed: 3 successes
    HalfOpen --> Open: 1 failure
```

**Configuration:**
```yaml
circuit_breaker:
  database:
    failure_threshold: 5
    failure_window: 10s
    recovery_timeout: 30s
    success_threshold: 3

  cache:
    failure_threshold: 10
    failure_window: 5s
    recovery_timeout: 10s
    success_threshold: 5
```

### 10.3 Retry Policy

```yaml
retry_policy:
  database_write:
    max_attempts: 3
    backoff: exponential
    initial_delay: 100ms
    max_delay: 2s
    retryable_errors: [connection_timeout, deadlock]

  cache_read:
    max_attempts: 2
    backoff: fixed
    delay: 50ms
    retryable_errors: [timeout, connection_refused]
```

### 10.4 Fallback Strategies

```mermaid
flowchart TB
    subgraph "Read Path Fallbacks"
        R1[Try Redis Cache]
        R2[Try Local Cache]
        R3[Try Read Replica]
        R4[Try Primary DB]
        R5[Return 503]
    end

    R1 -->|Miss/Fail| R2
    R2 -->|Miss/Fail| R3
    R3 -->|Fail| R4
    R4 -->|Fail| R5
```

### 10.5 Data Recovery

**Backup Strategy:**
- Full backup: Daily at 3 AM UTC
- Incremental: Every 6 hours
- WAL archiving: Continuous
- Retention: 30 days
- Cross-region replication: Async to DR region

**Recovery Objectives:**
- RPO (Recovery Point Objective): 1 hour
- RTO (Recovery Time Objective): 4 hours

### 10.6 Monitoring and Alerting

**Key Metrics:**
```yaml
metrics:
  - name: redirect_latency_p99
    threshold: 100ms
    alert: PagerDuty

  - name: error_rate
    threshold: 0.1%
    alert: Slack + PagerDuty

  - name: cache_hit_ratio
    threshold: < 90%
    alert: Slack

  - name: key_pool_size
    threshold: < 100000
    alert: PagerDuty

  - name: db_connection_pool_usage
    threshold: > 80%
    alert: Slack
```

**Dashboard Panels:**
1. Request rate (reads/writes)
2. Latency percentiles (p50, p95, p99)
3. Error rate by type
4. Cache hit ratio
5. Database connections
6. Key pool remaining
7. Regional traffic distribution

---

## Appendix

### A. Base62 Encoding Implementation

```python
ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

def encode_base62(num: int) -> str:
    if num == 0:
        return ALPHABET[0]

    result = []
    while num:
        num, remainder = divmod(num, 62)
        result.append(ALPHABET[remainder])
    return ''.join(reversed(result))

def decode_base62(s: str) -> int:
    num = 0
    for char in s:
        num = num * 62 + ALPHABET.index(char)
    return num
```

### B. Key Generation Service Pseudocode

```python
class KeyGenerationService:
    def __init__(self, batch_size=10000):
        self.batch_size = batch_size
        self.local_keys = []
        self.bloom_filter = BloomFilter(expected_items=1e11, fp_rate=0.01)

    def get_key(self) -> str:
        if len(self.local_keys) < 100:
            self._refill_keys()
        return self.local_keys.pop()

    def _refill_keys(self):
        keys = self._fetch_from_pool(self.batch_size)
        self.local_keys.extend(keys)

    def _generate_keys(self, count: int) -> List[str]:
        keys = []
        while len(keys) < count:
            key = self._random_base62(7)
            if not self.bloom_filter.contains(key):
                if not self._exists_in_db(key):
                    keys.append(key)
                    self.bloom_filter.add(key)
        return keys
```

### C. Interview Discussion Points

1. **Why not use hash of URL?**
   - Collision handling complexity
   - Fixed length hash may be longer than needed
   - Can't support custom aliases easily

2. **How to handle hot URLs?**
   - CDN caching
   - Read replicas
   - Local in-memory cache

3. **How to prevent abuse?**
   - Rate limiting per API key
   - URL reputation checking
   - Captcha for anonymous users

4. **How to handle URL expiration?**
   - Background cleanup job
   - Lazy deletion on access
   - Separate expired URLs table

### D. References

- [System Design Primer - URL Shortener](https://github.com/donnemartin/system-design-primer)
- [Building a URL Shortener at Scale](https://blog.cloudflare.com/)
- [Base62 Encoding](https://en.wikipedia.org/wiki/Base62)
