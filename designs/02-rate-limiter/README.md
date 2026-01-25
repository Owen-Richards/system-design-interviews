# Distributed Rate Limiter

A comprehensive system design for a distributed API rate limiting service that protects backend services from traffic spikes and abuse.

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
- **FR1:** Limit requests based on configurable rules (per user, API key, IP, endpoint)
- **FR2:** Support multiple rate limiting algorithms (token bucket, sliding window, fixed window)
- **FR3:** Return appropriate headers indicating limit status (`X-RateLimit-*`)
- **FR4:** Support different limits for different tiers (free, pro, enterprise)
- **FR5:** Real-time configuration updates without service restart
- **FR6:** Provide dashboard for monitoring rate limit events

### 1.2 Non-Functional Requirements
- **NFR1:** Ultra-low latency - < 5ms overhead per request (p99)
- **NFR2:** High availability - 99.99% uptime
- **NFR3:** Distributed consistency - Accurate limiting across multiple nodes
- **NFR4:** Scalability - Handle 1M+ rate limit checks per second
- **NFR5:** Graceful degradation - Fail open under extreme load

### 1.3 Out of Scope
- DDoS protection at network layer
- Web Application Firewall (WAF)
- Bot detection and CAPTCHA
- Cost-based throttling

### 1.4 Scale Estimates
| Metric | Value |
|--------|-------|
| Rate limit checks/second | 1,000,000 |
| Unique clients tracked | 100M |
| Rules configurations | 10,000 |
| Nodes in cluster | 50-100 |

---

## 2. API Design

### 2.1 Rate Limit Check (Internal)

#### POST /v1/check
Check if a request should be allowed.

**Request:**
```json
{
  "client_id": "user_12345",
  "resource": "/api/v1/orders",
  "method": "POST",
  "metadata": {
    "ip": "192.168.1.1",
    "api_key": "sk_live_xxx",
    "tier": "pro"
  }
}
```

**Response (Allowed):**
```json
{
  "allowed": true,
  "limit": 1000,
  "remaining": 847,
  "reset_at": "2024-01-15T10:35:00Z",
  "retry_after": null
}
```

**Response (Denied):**
```json
{
  "allowed": false,
  "limit": 1000,
  "remaining": 0,
  "reset_at": "2024-01-15T10:35:00Z",
  "retry_after": 42
}
```

### 2.2 Rate Limit Headers

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1705315800
Retry-After: 42
```

### 2.3 Configuration Management

#### GET /v1/rules
List all rate limiting rules.

**Response:**
```json
{
  "rules": [
    {
      "id": "rule_001",
      "name": "API Default",
      "match": {
        "path_pattern": "/api/*",
        "methods": ["GET", "POST", "PUT", "DELETE"]
      },
      "limits": {
        "free": { "requests": 100, "window": "1m" },
        "pro": { "requests": 1000, "window": "1m" },
        "enterprise": { "requests": 10000, "window": "1m" }
      },
      "algorithm": "sliding_window",
      "enabled": true
    }
  ]
}
```

#### PUT /v1/rules/{rule_id}
Update a rate limiting rule.

**Request:**
```json
{
  "limits": {
    "free": { "requests": 200, "window": "1m" }
  }
}
```

### 2.4 Analytics

#### GET /v1/analytics/summary
Get rate limiting statistics.

**Response:**
```json
{
  "period": "last_hour",
  "total_requests": 45000000,
  "allowed": 44950000,
  "denied": 50000,
  "denial_rate": 0.11,
  "top_denied_clients": [
    { "client_id": "user_999", "denied_count": 15000 }
  ]
}
```

---

## 3. Database Schema

### 3.1 Data Model Overview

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

### 3.2 Redis Data Structures

**Token Bucket (per client):**
```
Key: rl:bucket:{client_id}:{rule_id}
Type: Hash
Fields:
  - tokens: current token count (float)
  - last_update: timestamp of last update
TTL: 2 * window_duration
```

**Sliding Window Log:**
```
Key: rl:swlog:{client_id}:{rule_id}
Type: Sorted Set
Members: request_timestamp (score = timestamp)
TTL: window_duration + buffer
```

**Sliding Window Counter:**
```
Key: rl:swcnt:{client_id}:{rule_id}:{window_id}
Type: String (integer)
TTL: 2 * window_duration
```

**Fixed Window Counter:**
```
Key: rl:fwcnt:{client_id}:{rule_id}:{window_start}
Type: String (integer)
TTL: window_duration + 1 minute
```

### 3.3 Configuration Store (PostgreSQL)

#### Table: rate_limit_rules
| Column | Type | Constraints |
|--------|------|-------------|
| id | VARCHAR(36) | PRIMARY KEY |
| name | VARCHAR(255) | NOT NULL |
| path_pattern | VARCHAR(500) | |
| methods | VARCHAR(50)[] | |
| algorithm | VARCHAR(50) | NOT NULL |
| enabled | BOOLEAN | DEFAULT TRUE |
| priority | INT | DEFAULT 0 |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

#### Table: rate_limit_tiers
| Column | Type | Constraints |
|--------|------|-------------|
| id | VARCHAR(36) | PRIMARY KEY |
| rule_id | VARCHAR(36) | FOREIGN KEY |
| tier_name | VARCHAR(50) | NOT NULL |
| max_requests | INT | NOT NULL |
| window_seconds | INT | NOT NULL |

---

## 4. High-Level Architecture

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

### 4.1 Component Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| Rate Limiter | Go | Core limiting logic, ultra-low latency |
| Local Cache | In-memory LRU | Reduce Redis calls for hot keys |
| Redis Cluster | Redis 7.0+ | Distributed counter storage |
| Config Service | gRPC | Rule management and distribution |
| PostgreSQL | PostgreSQL 15 | Persistent rule storage |
| Kafka | Apache Kafka | Event streaming for analytics |

---

## 5. Component Deep Dives

### 5.1 Rate Limiting Algorithms

#### 5.1.1 Token Bucket

```mermaid
flowchart LR
    subgraph "Token Bucket"
        B[Bucket<br/>Capacity: 10<br/>Current: 7]
    end

    R[Refill<br/>2 tokens/sec] -->|Add tokens| B
    B -->|Consume 1| REQ[Request]
```

**Pros:**
- Allows bursts up to bucket capacity
- Smooth rate limiting
- Memory efficient

**Cons:**
- Slightly more complex
- Potential for thundering herd after refill

**Redis Implementation (Lua Script):**
```lua
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local requested = tonumber(ARGV[4])

local bucket = redis.call('HMGET', key, 'tokens', 'last_update')
local tokens = tonumber(bucket[1]) or capacity
local last_update = tonumber(bucket[2]) or now

-- Refill tokens
local elapsed = now - last_update
local new_tokens = math.min(capacity, tokens + (elapsed * refill_rate))

-- Try to consume
if new_tokens >= requested then
    new_tokens = new_tokens - requested
    redis.call('HMSET', key, 'tokens', new_tokens, 'last_update', now)
    redis.call('EXPIRE', key, math.ceil(capacity / refill_rate) * 2)
    return {1, new_tokens, capacity}  -- allowed
else
    redis.call('HMSET', key, 'tokens', new_tokens, 'last_update', now)
    return {0, new_tokens, capacity}  -- denied
end
```

#### 5.1.2 Sliding Window Log

```mermaid
flowchart LR
    subgraph "Time Window (60s)"
        T1[t-55s] --> T2[t-42s] --> T3[t-30s] --> T4[t-15s] --> T5[t-5s] --> T6[t=now]
    end

    subgraph "Log"
        L[Sorted Set<br/>6 entries]
    end
```

**Pros:**
- Most accurate
- No boundary issues

**Cons:**
- Memory intensive (stores each request)
- O(n) cleanup

**Redis Implementation:**
```lua
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local request_id = ARGV[4]

-- Remove old entries
local window_start = now - window
redis.call('ZREMRANGEBYSCORE', key, '-inf', window_start)

-- Count current requests
local count = redis.call('ZCARD', key)

if count < limit then
    redis.call('ZADD', key, now, request_id)
    redis.call('EXPIRE', key, window + 60)
    return {1, limit - count - 1, limit}
else
    return {0, 0, limit}
end
```

#### 5.1.3 Sliding Window Counter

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

**Pros:**
- Memory efficient
- Good accuracy (approximation)
- O(1) operations

**Cons:**
- Slightly less accurate than log

**Implementation:**
```lua
local curr_key = KEYS[1]
local prev_key = KEYS[2]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

local curr_window = math.floor(now / window)
local prev_window = curr_window - 1
local window_progress = (now % window) / window

local prev_count = tonumber(redis.call('GET', prev_key)) or 0
local curr_count = tonumber(redis.call('GET', curr_key)) or 0

-- Weighted count
local weighted = prev_count * (1 - window_progress) + curr_count

if weighted < limit then
    redis.call('INCR', curr_key)
    redis.call('EXPIRE', curr_key, window * 2)
    return {1, math.floor(limit - weighted - 1), limit}
else
    return {0, 0, limit}
end
```

### 5.2 Algorithm Comparison

| Algorithm | Accuracy | Memory | Burst Handling | Use Case |
|-----------|----------|--------|----------------|----------|
| Token Bucket | High | Low | Excellent | API rate limiting with bursts |
| Fixed Window | Low | Very Low | Poor (boundary issue) | Simple counters |
| Sliding Log | Perfect | High | Good | When accuracy critical |
| Sliding Counter | High | Low | Good | Best general purpose |

### 5.3 Local Caching Strategy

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

**Local Cache Design:**
- LRU cache with 100K entries per node
- TTL: 1 second (short to maintain accuracy)
- Stores: `{remaining: int, reset_at: timestamp}`
- On allow: Decrement local counter optimistically

**Synchronization:**
- Periodic sync with Redis (every 100ms)
- Eventual consistency acceptable for non-critical limits
- Strong consistency for critical limits (skip local cache)

### 5.4 Distributed Coordination

**Challenge:** Multiple nodes must share rate limit state.

**Solution 1: Redis Centralized**
```mermaid
flowchart LR
    N1[Node 1] --> RC[(Redis)]
    N2[Node 2] --> RC
    N3[Node 3] --> RC
```
- All state in Redis
- Lua scripts for atomicity
- Single source of truth

**Solution 2: Gossip Protocol**
```mermaid
flowchart TB
    N1[Node 1] <-->|Gossip| N2[Node 2]
    N2 <-->|Gossip| N3[Node 3]
    N3 <-->|Gossip| N1
```
- Nodes share partial counts
- Eventually consistent
- Lower latency, higher tolerance

**Chosen: Redis Centralized** for accuracy, with local caching for performance.

---

## 6. Data Flow

### 6.1 Rate Limit Check Flow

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

### 6.2 Configuration Update Flow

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

### 6.3 Analytics Pipeline

```mermaid
flowchart LR
    subgraph "Collection"
        RL1[Rate Limiter 1]
        RL2[Rate Limiter 2]
    end

    subgraph "Streaming"
        K[Kafka<br/>rate_limit_events]
    end

    subgraph "Processing"
        F[Flink<br/>Aggregation]
    end

    subgraph "Storage"
        CH[(ClickHouse)]
    end

    subgraph "Visualization"
        G[Grafana]
    end

    RL1 & RL2 -->|Batch| K
    K --> F
    F --> CH
    CH --> G
```

---

## 7. Scalability

### 7.1 Horizontal Scaling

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

**Scaling Triggers:**
| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU utilization | > 60% | Add RL nodes |
| Redis memory | > 70% | Add Redis shards |
| p99 latency | > 3ms | Investigate / scale |
| Requests/node | > 50K/s | Add nodes |

### 7.2 Redis Cluster Scaling

**Sharding Strategy:**
- Hash slot based on `client_id`
- 16384 hash slots across shards
- Each shard: 1 primary + 2 replicas

**Estimated Capacity:**
```
Per Redis node (r6g.xlarge, 26GB):
- Keys: ~50M rate limit buckets
- Operations: ~100K ops/second

For 100M clients:
- Minimum shards: 100M / 50M = 2
- With headroom: 6 shards (3 primary + 3 replica sets)
```

### 7.3 Geographic Distribution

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

**Cross-Region Considerations:**
- **Independent limits per region:** Simple, accurate
- **Global limits:** Requires sync, eventual consistency
- **Hybrid:** Regional limits + global aggregation

---

## 8. Trade-offs

### 8.1 CAP Theorem Analysis

**Chosen: AP (Availability + Partition Tolerance)**

**Rationale:**
- Rate limiting should not block legitimate traffic
- Brief over-limiting acceptable, under-limiting not
- Local caching provides availability during partitions

### 8.2 Accuracy vs Performance

| Approach | Accuracy | Latency | Complexity |
|----------|----------|---------|------------|
| Always Redis | 100% | ~2ms | Low |
| Local + Redis sync | ~95-99% | ~0.1ms | Medium |
| Pure local (gossip) | ~90% | ~0.05ms | High |

**Chosen:** Local cache + Redis with 100ms sync

### 8.3 Key Trade-offs

| Decision | Option A | Option B | Chosen | Rationale |
|----------|----------|----------|--------|-----------|
| Storage | Redis | In-memory | Redis | Distributed state |
| Algorithm | Token bucket | Sliding window | Sliding window counter | Balance of accuracy and efficiency |
| Consistency | Strong | Eventual | Eventual with strong option | Performance priority |
| Fail mode | Open | Closed | Open | Availability over protection |

### 8.4 Fail Open vs Fail Closed

**Fail Open (Chosen):**
- Allow requests when rate limiter unavailable
- Prevents rate limiter from becoming availability bottleneck
- Risk: Temporary over-quota access

**Fail Closed:**
- Deny requests when rate limiter unavailable
- Maximum protection
- Risk: Rate limiter outage = service outage

**Hybrid Approach:**
- Fail open for general limits
- Fail closed for critical/paid limits

---

## 9. Capacity Estimation

### 9.1 Traffic Estimates

```
Rate limit checks: 1,000,000 / second
Assumption: 80% cache hit ratio

Redis operations:
- Cache misses: 1M * 0.2 = 200K ops/second
- With local sync: 200K ops/second

Rate limiter nodes needed:
- Capacity per node: 50K checks/second
- Nodes needed: 1M / 50K = 20 nodes
- With 2x headroom: 40 nodes
```

### 9.2 Storage Estimates

```
Unique clients: 100M
Storage per client (token bucket):
- Key overhead: 50 bytes
- Hash fields: 30 bytes
- Total: 80 bytes

Total storage:
- 100M * 80 bytes = 8 GB
- With overhead: ~12 GB

Redis cluster sizing:
- 3 shards * 2 replicas = 6 nodes
- Each node: r6g.large (13GB)
```

### 9.3 Bandwidth Estimates

```
Internal network:
- Check request: ~200 bytes
- Check response: ~100 bytes
- Total per check: 300 bytes

Bandwidth:
- 1M checks/sec * 300 bytes = 300 MB/s = 2.4 Gbps
- Per node (40 nodes): 60 Mbps
```

### 9.4 Latency Budget

```
Total budget: 5ms (p99)

Breakdown:
- Network hop to RL: 0.5ms
- Local cache check: 0.05ms
- Redis round trip: 1-2ms
- Processing: 0.2ms
- Network hop back: 0.5ms
- Buffer: 1-2ms

Actual p99: ~3ms (with cache hits ~0.5ms)
```

---

## 10. Failure Handling

### 10.1 Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|------------|
| Rate limiter node failure | Reduced capacity | Auto-scaling, health checks |
| Redis primary failure | Brief inconsistency | Sentinel auto-failover |
| Redis cluster partition | Split-brain risk | Cluster mode with majority |
| Network partition | Stale local cache | Fail open, extended TTL |
| Config service failure | Can't update rules | Cached rules continue working |

### 10.2 Circuit Breaker for Redis

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: 10 failures in 1s
    Open --> HalfOpen: 5s timeout
    HalfOpen --> Closed: 3 successes
    HalfOpen --> Open: 1 failure

    note right of Open: Fail OPEN<br/>(allow requests)
```

**When Circuit Open:**
1. Skip rate limiting (allow request)
2. Log event for alerting
3. Increment local counter for approximate limiting

### 10.3 Graceful Degradation Levels

```mermaid
flowchart TB
    L1[Level 1: Normal<br/>Redis + Local Cache]
    L2[Level 2: Degraded<br/>Local Cache Only]
    L3[Level 3: Emergency<br/>Allow All + Log]

    L1 -->|Redis unavailable| L2
    L2 -->|Local cache full| L3
    L3 -->|System recovery| L1
```

### 10.4 Rate Limiter Health Check

```yaml
health_check:
  endpoint: /health
  interval: 5s
  timeout: 2s

  checks:
    - name: redis_connectivity
      type: tcp
      target: redis-cluster:6379

    - name: redis_latency
      type: redis_ping
      threshold_ms: 50

    - name: local_cache_health
      type: memory
      max_usage_percent: 90

    - name: cpu_usage
      type: cpu
      max_percent: 80
```

### 10.5 Monitoring and Alerting

**Key Metrics:**
```yaml
metrics:
  # Latency
  - rate_limit_check_duration_ms:
      p50: 0.5ms
      p99: 3ms
      alert_threshold_p99: 5ms

  # Throughput
  - rate_limit_checks_per_second:
      target: 1000000
      alert_below: 500000

  # Accuracy
  - rate_limit_decisions:
      labels: [allowed, denied]

  # Cache
  - local_cache_hit_ratio:
      target: 80%
      alert_below: 60%

  # Errors
  - redis_errors_per_second:
      alert_above: 100
```

**Alerting Rules:**
```yaml
alerts:
  - name: HighLatency
    condition: p99_latency > 5ms for 2m
    severity: warning

  - name: RedisUnavailable
    condition: redis_errors > 1000/s for 30s
    severity: critical

  - name: RateLimiterOverloaded
    condition: cpu_usage > 80% for 5m
    severity: warning

  - name: HighDenialRate
    condition: denial_rate > 10% for 10m
    severity: info
```

---

## Appendix

### A. Lua Script: Sliding Window Counter (Production)

```lua
-- sliding_window_counter.lua
-- KEYS[1] = current window key
-- KEYS[2] = previous window key
-- ARGV[1] = limit
-- ARGV[2] = window size in seconds
-- ARGV[3] = current timestamp

local function sliding_window_check()
    local curr_key = KEYS[1]
    local prev_key = KEYS[2]
    local limit = tonumber(ARGV[1])
    local window = tonumber(ARGV[2])
    local now = tonumber(ARGV[3])

    -- Get counts
    local prev_count = tonumber(redis.call('GET', prev_key)) or 0
    local curr_count = tonumber(redis.call('GET', curr_key)) or 0

    -- Calculate weight
    local window_progress = (now % window) / window
    local weighted_count = prev_count * (1 - window_progress) + curr_count

    -- Check limit
    if weighted_count >= limit then
        local reset_at = (math.floor(now / window) + 1) * window
        return {0, 0, limit, reset_at}  -- denied
    end

    -- Increment and allow
    local new_count = redis.call('INCR', curr_key)
    if new_count == 1 then
        redis.call('EXPIRE', curr_key, window * 2)
    end

    local remaining = math.max(0, math.floor(limit - weighted_count - 1))
    local reset_at = (math.floor(now / window) + 1) * window

    return {1, remaining, limit, reset_at}  -- allowed
end

return sliding_window_check()
```

### B. Rate Limiter Client SDK

```python
import time
import redis
from typing import Tuple, Optional

class RateLimiter:
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self._load_scripts()

    def _load_scripts(self):
        self.sliding_window_script = self.redis.register_script("""
            -- Lua script here
        """)

    def check(
        self,
        client_id: str,
        rule_id: str,
        limit: int,
        window_seconds: int
    ) -> Tuple[bool, int, int, int]:
        """
        Returns: (allowed, remaining, limit, reset_timestamp)
        """
        now = time.time()
        curr_window = int(now // window_seconds)

        curr_key = f"rl:{client_id}:{rule_id}:{curr_window}"
        prev_key = f"rl:{client_id}:{rule_id}:{curr_window - 1}"

        result = self.sliding_window_script(
            keys=[curr_key, prev_key],
            args=[limit, window_seconds, now]
        )

        return (
            bool(result[0]),  # allowed
            int(result[1]),   # remaining
            int(result[2]),   # limit
            int(result[3])    # reset_at
        )
```

### C. Interview Discussion Points

1. **Why not use API Gateway rate limiting?**
   - Limited customization
   - No cross-service coordination
   - Vendor lock-in

2. **How to handle clock skew?**
   - Use Redis server time
   - NTP synchronization
   - Window tolerance buffer

3. **How to rate limit by multiple dimensions?**
   - Composite keys: `{user_id}:{endpoint}`
   - Hierarchical limits (user > org > global)
   - Multiple concurrent checks

4. **How to implement quota management (monthly limits)?**
   - Separate from rate limiting
   - Use counters with monthly reset
   - Database-backed for durability

### D. References

- [Token Bucket Algorithm](https://en.wikipedia.org/wiki/Token_bucket)
- [Redis Rate Limiting Patterns](https://redis.io/docs/manual/patterns/rate-limiting/)
- [Stripe Rate Limiters](https://stripe.com/blog/rate-limiters)
- [Cloudflare Rate Limiting](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
