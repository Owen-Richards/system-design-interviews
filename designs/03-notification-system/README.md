# Real-time Notification System

A comprehensive system design for a push notification platform capable of delivering billions of notifications across multiple channels (push, email, SMS, in-app) with real-time delivery guarantees.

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
- **FR1:** Send notifications via multiple channels (push, email, SMS, in-app, webhook)
- **FR2:** Support for targeted notifications (single user, segment, broadcast)
- **FR3:** Template management with variable substitution
- **FR4:** User preference management (channel preferences, quiet hours, opt-out)
- **FR5:** Notification scheduling (immediate, delayed, recurring)
- **FR6:** Real-time in-app notifications via WebSocket
- **FR7:** Delivery tracking and analytics
- **FR8:** Rate limiting per user to prevent notification fatigue

### 1.2 Non-Functional Requirements
- **NFR1:** Delivery latency < 1 second for real-time notifications
- **NFR2:** At-least-once delivery guarantee
- **NFR3:** Handle 10M+ notifications per minute during peak
- **NFR4:** 99.99% availability
- **NFR5:** Support 500M registered devices
- **NFR6:** Horizontal scalability

### 1.3 Out of Scope
- Content personalization/ML recommendations
- A/B testing framework
- Rich media processing
- Two-way messaging (replies)

### 1.4 Scale Estimates
| Metric | Value |
|--------|-------|
| Daily Active Users | 100M |
| Notifications/day | 1B |
| Peak notifications/minute | 10M |
| Registered devices | 500M |
| Average notification size | 1 KB |

---

## 2. API Design

### 2.1 Send Notification

#### POST /api/v1/notifications
Send a notification to one or more recipients.

**Request:**
```json
{
  "notification_id": "notif_uuid",  // idempotency key
  "recipients": {
    "user_ids": ["user_123", "user_456"],
    "segments": ["premium_users"],
    "topics": ["order_updates"]
  },
  "channels": ["push", "email", "in_app"],
  "content": {
    "title": "Your order has shipped!",
    "body": "Order #{{order_id}} is on its way.",
    "data": {
      "order_id": "ORD-12345",
      "tracking_url": "https://..."
    },
    "image_url": "https://...",
    "action_url": "myapp://orders/ORD-12345"
  },
  "template_id": "order_shipped",  // optional, overrides content
  "template_vars": {
    "order_id": "ORD-12345"
  },
  "options": {
    "priority": "high",
    "ttl": 86400,
    "collapse_key": "order_ORD-12345",
    "scheduled_at": "2024-01-15T10:00:00Z",
    "respect_preferences": true
  }
}
```

**Response:**
```json
{
  "notification_id": "notif_uuid",
  "status": "queued",
  "recipient_count": 150000,
  "estimated_delivery": "2024-01-15T10:00:05Z"
}
```

### 2.2 Get Notification Status

#### GET /api/v1/notifications/{notification_id}
Get delivery status of a notification.

**Response:**
```json
{
  "notification_id": "notif_uuid",
  "status": "completed",
  "created_at": "2024-01-15T10:00:00Z",
  "completed_at": "2024-01-15T10:00:45Z",
  "stats": {
    "total_recipients": 150000,
    "delivered": 148500,
    "failed": 500,
    "pending": 1000,
    "by_channel": {
      "push": { "sent": 140000, "delivered": 138000, "opened": 45000 },
      "email": { "sent": 145000, "delivered": 142000, "opened": 35000 },
      "in_app": { "sent": 150000, "delivered": 148500, "read": 50000 }
    }
  }
}
```

### 2.3 User Preferences

#### GET /api/v1/users/{user_id}/preferences
```json
{
  "user_id": "user_123",
  "channels": {
    "push": { "enabled": true, "quiet_hours": { "start": "22:00", "end": "08:00" } },
    "email": { "enabled": true, "frequency": "daily_digest" },
    "sms": { "enabled": false }
  },
  "topics": {
    "marketing": false,
    "order_updates": true,
    "security_alerts": true
  }
}
```

#### PUT /api/v1/users/{user_id}/preferences
Update user notification preferences.

### 2.4 WebSocket API (Real-time)

#### Connect
```
wss://notifications.example.com/ws?token={auth_token}
```

#### Server Messages
```json
{
  "type": "notification",
  "payload": {
    "id": "notif_uuid",
    "title": "New message",
    "body": "You have a new message from John",
    "data": { "conversation_id": "conv_123" },
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

#### Client Messages
```json
{
  "type": "ack",
  "notification_id": "notif_uuid"
}
```

---

## 3. Database Schema

### 3.1 Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ USER_DEVICES : has
    USERS ||--o{ USER_PREFERENCES : has
    USERS ||--o{ NOTIFICATION_HISTORY : receives
    NOTIFICATIONS ||--o{ NOTIFICATION_HISTORY : generates
    TEMPLATES ||--o{ NOTIFICATIONS : uses

    USERS {
        string user_id PK
        string email
        string phone
        timestamp created_at
    }

    USER_DEVICES {
        string device_id PK
        string user_id FK
        string platform
        string push_token
        boolean active
        timestamp last_seen
    }

    USER_PREFERENCES {
        string user_id PK
        jsonb channel_settings
        jsonb topic_settings
        string timezone
    }

    NOTIFICATIONS {
        string notification_id PK
        string template_id FK
        jsonb content
        jsonb recipients
        string status
        timestamp scheduled_at
        timestamp created_at
    }

    NOTIFICATION_HISTORY {
        bigint id PK
        string notification_id FK
        string user_id FK
        string channel
        string status
        timestamp sent_at
        timestamp delivered_at
        timestamp read_at
    }

    TEMPLATES {
        string template_id PK
        string name
        jsonb content
        boolean active
    }
```

### 3.2 Table Definitions

#### Table: user_devices (Primary storage for device tokens)
| Column | Type | Constraints |
|--------|------|-------------|
| device_id | VARCHAR(64) | PRIMARY KEY |
| user_id | VARCHAR(36) | INDEX |
| platform | VARCHAR(20) | NOT NULL (ios, android, web) |
| push_token | VARCHAR(512) | UNIQUE |
| app_version | VARCHAR(20) | |
| os_version | VARCHAR(20) | |
| active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | |
| last_seen | TIMESTAMP | INDEX |

#### Table: notification_history (Time-series, partitioned)
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY |
| notification_id | VARCHAR(36) | INDEX |
| user_id | VARCHAR(36) | INDEX |
| channel | VARCHAR(20) | |
| status | VARCHAR(20) | |
| error_code | VARCHAR(50) | |
| sent_at | TIMESTAMP | |
| delivered_at | TIMESTAMP | |
| read_at | TIMESTAMP | |

**Partitioning:** Range by `sent_at` (daily partitions)
**Retention:** 90 days hot, archive to cold storage

### 3.3 Redis Data Structures

```
# User device tokens (for fast lookup)
user_devices:{user_id} -> Set of device_ids

# Device token mapping
device_token:{token} -> {device_id, user_id, platform}

# Online users (WebSocket connections)
online_users -> Sorted Set (user_id, last_heartbeat)

# User presence per server
presence:{server_id} -> Set of user_ids

# Notification deduplication
notif_dedup:{notification_id}:{user_id} -> TTL 24h

# Rate limiting per user
notif_ratelimit:{user_id} -> Counter with TTL
```

---

## 4. High-Level Architecture

```mermaid
flowchart TB
    subgraph "API Layer"
        API[API Gateway]
        WS[WebSocket Servers]
    end

    subgraph "Processing Layer"
        NE[Notification Engine]
        FO[Fan-out Service]
        SC[Scheduler Service]
    end

    subgraph "Queue Layer"
        MQ[Kafka Cluster]
        PQ[(Priority Queue<br/>Redis)]
    end

    subgraph "Delivery Layer"
        subgraph "Channel Workers"
            PW[Push Workers]
            EW[Email Workers]
            SW[SMS Workers]
            IW[In-App Workers]
        end
    end

    subgraph "External Services"
        APNS[Apple APNS]
        FCM[Firebase FCM]
        SES[AWS SES]
        TW[Twilio]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL<br/>Metadata)]
        CS[(Cassandra<br/>History)]
        RD[(Redis<br/>Real-time)]
    end

    subgraph "Monitoring"
        DD[Datadog]
    end

    API --> NE
    NE --> FO
    NE --> SC
    SC --> MQ
    FO --> MQ
    MQ --> PW & EW & SW & IW
    PW --> APNS & FCM
    EW --> SES
    SW --> TW
    IW --> WS
    WS <--> RD
    NE & FO --> PG & RD
    PW & EW & SW & IW --> CS
    PW & EW & SW & IW --> DD
```

### 4.1 Component Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| API Gateway | Kong/Envoy | Authentication, rate limiting |
| WebSocket Servers | Go + gorilla/websocket | Real-time connections |
| Notification Engine | Go | Request validation, routing |
| Fan-out Service | Go | Expand recipients, batch |
| Scheduler | Go + Redis | Delayed/recurring notifications |
| Kafka | Apache Kafka | Message queue, durability |
| Push Workers | Go | APNS/FCM delivery |
| Email Workers | Python | Email rendering, delivery |
| SMS Workers | Go | SMS delivery |
| PostgreSQL | PostgreSQL 15 | Metadata, preferences |
| Cassandra | ScyllaDB | Notification history |
| Redis | Redis Cluster | Real-time state, caching |

---

## 5. Component Deep Dives

### 5.1 Fan-out Strategies

#### 5.1.1 Fan-out on Write (Push Model)
```mermaid
flowchart LR
    subgraph "On Send"
        N[Notification] --> FO[Fan-out Service]
        FO --> Q1[User 1 Queue]
        FO --> Q2[User 2 Queue]
        FO --> QN[User N Queue]
    end
```

**Pros:**
- Fast delivery (pre-computed)
- Simple read path

**Cons:**
- Expensive for large audiences (celebrity problem)
- Wasted work if user doesn't check

#### 5.1.2 Fan-out on Read (Pull Model)
```mermaid
flowchart LR
    subgraph "On Send"
        N[Notification] --> S[(Store)]
    end

    subgraph "On Read"
        U[User] --> A[Aggregator]
        A --> S
    end
```

**Pros:**
- Efficient for large audiences
- No wasted fan-out

**Cons:**
- Slower read path
- Complex aggregation

#### 5.1.3 Hybrid Approach (Chosen)
```mermaid
flowchart TB
    subgraph "Decision"
        N[Notification] --> D{Recipients<br/>> 10K?}
        D -->|Yes| STOR[Store + Pull]
        D -->|No| PUSH[Fan-out + Push]
    end
```

**Strategy:**
- Small audiences (< 10K): Fan-out on write
- Large audiences (> 10K): Store + lazy fan-out
- Real-time in-app: Always push via WebSocket

### 5.2 WebSocket Infrastructure

```mermaid
flowchart TB
    subgraph "Client Connections"
        C1[Client 1] --> WS1
        C2[Client 2] --> WS1
        C3[Client 3] --> WS2
        CN[Client N] --> WSN
    end

    subgraph "WebSocket Tier"
        WS1[WS Server 1<br/>100K connections]
        WS2[WS Server 2<br/>100K connections]
        WSN[WS Server N<br/>100K connections]
    end

    subgraph "Coordination"
        RD[(Redis Pub/Sub)]
    end

    subgraph "Routing"
        RT[Message Router]
    end

    WS1 & WS2 & WSN <--> RD
    RT --> RD
```

**Connection Management:**
```yaml
websocket:
  max_connections_per_server: 100000
  heartbeat_interval: 30s
  connection_timeout: 60s
  message_buffer_size: 256

  reconnection:
    backoff: exponential
    max_delay: 30s
    max_attempts: 10
```

**Message Routing:**
1. In-App Worker receives notification
2. Lookup user's connected server(s) from Redis
3. Publish to Redis Pub/Sub channel
4. Target WS server delivers to client

### 5.3 Push Notification Delivery

```mermaid
flowchart TB
    subgraph "Push Worker"
        PW[Worker]
        BC[Batch Collector]
        RL[Rate Limiter]
    end

    subgraph "Provider SDKs"
        APNS_SDK[APNS HTTP/2 Client]
        FCM_SDK[FCM HTTP Client]
    end

    subgraph "Feedback Processing"
        FP[Feedback Processor]
        TU[Token Updater]
    end

    PW --> BC
    BC --> RL
    RL --> APNS_SDK & FCM_SDK
    APNS_SDK & FCM_SDK --> FP
    FP --> TU
    TU --> DB[(Device DB)]
```

**APNS Best Practices:**
- HTTP/2 persistent connections
- Batch requests (up to 5000/connection)
- Handle feedback for invalid tokens
- Priority: 10 (immediate) vs 5 (power consideration)

**FCM Best Practices:**
- Use batch API (up to 500/request)
- Handle canonical registration IDs
- Use topic messaging for broadcasts
- Collapse key for updates

### 5.4 Scheduler Service

```mermaid
flowchart TB
    subgraph "Scheduler"
        SC[Scheduler Service]
        TW[Time Wheel]
        DB[(Schedule DB)]
    end

    subgraph "Execution"
        MQ[Kafka]
        NE[Notification Engine]
    end

    SC --> TW
    TW -->|Due notifications| MQ
    DB -->|Load schedules| TW
    MQ --> NE
```

**Time Wheel Implementation:**
- 60 slots (1 per second for minute granularity)
- Hash scheduled time to slot
- Background thread advances wheel
- Supports millions of scheduled notifications

**Recurring Notifications:**
- Store cron expression in schedule
- After execution, calculate next occurrence
- Re-insert into time wheel

### 5.5 Rate Limiting & Throttling

**User-level Rate Limiting:**
```yaml
rate_limits:
  per_user:
    push: 100/hour
    email: 10/day
    sms: 5/day
    in_app: 500/hour

  quiet_hours:
    enabled: true
    respect_timezone: true
    allow_urgent: true
```

**Provider Rate Limiting:**
```yaml
provider_limits:
  apns:
    connections_per_app: 20
    requests_per_second: 50000
  fcm:
    requests_per_second: 10000
    batch_size: 500
  ses:
    emails_per_second: 200
```

---

## 6. Data Flow

### 6.1 Single User Notification Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant NE as Notification Engine
    participant Kafka
    participant PW as Push Worker
    participant FCM
    participant Device

    Client->>API: POST /notifications
    API->>NE: Validate & route
    NE->>NE: Load user preferences
    NE->>NE: Check rate limits
    NE->>Kafka: Publish to push_notifications topic
    Kafka-->>NE: ACK
    NE-->>API: 202 Accepted
    API-->>Client: notification_id

    Kafka->>PW: Consume notification
    PW->>PW: Load device tokens
    PW->>FCM: Send push (batch)
    FCM-->>PW: Response
    PW->>PW: Update delivery status
    FCM->>Device: Deliver notification
```

### 6.2 Broadcast Notification Flow (1M+ recipients)

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant NE as Notification Engine
    participant FO as Fan-out Service
    participant Kafka
    participant Workers
    participant Cassandra

    Client->>API: POST /notifications (segment: all_users)
    API->>NE: Validate & route
    NE->>NE: Estimate recipients: 1M+
    NE->>Kafka: Publish fan-out request
    NE-->>API: 202 Accepted (job_id)
    API-->>Client: notification_id

    Kafka->>FO: Consume fan-out request
    FO->>FO: Stream users from segment

    loop Batch of 1000 users
        FO->>Kafka: Publish batch to push_notifications
    end

    Kafka->>Workers: Consume batches (parallel)
    Workers->>Workers: Deliver notifications
    Workers->>Cassandra: Record delivery status
```

### 6.3 Real-time In-App Notification Flow

```mermaid
sequenceDiagram
    participant Sender
    participant API
    participant InAppWorker
    participant Redis
    participant WSServer
    participant Recipient

    Sender->>API: POST /notifications
    API->>InAppWorker: Route in-app channel
    InAppWorker->>Redis: Lookup user's WS server
    Redis-->>InAppWorker: server_id: ws-server-5
    InAppWorker->>Redis: PUBLISH channel:ws-server-5
    Redis->>WSServer: Notification message
    WSServer->>Recipient: WebSocket push
    Recipient-->>WSServer: ACK
    WSServer->>InAppWorker: Delivery confirmed
```

---

## 7. Scalability

### 7.1 Horizontal Scaling Strategy

```mermaid
flowchart TB
    subgraph "Scaling Dimensions"
        direction TB
        A[API Layer<br/>Scale by RPS]
        B[Fan-out Layer<br/>Scale by recipient volume]
        C[Worker Layer<br/>Scale by channel throughput]
        D[WebSocket Layer<br/>Scale by connections]
    end
```

| Component | Scaling Metric | Target per Instance |
|-----------|---------------|---------------------|
| API Servers | RPS | 10K requests/sec |
| Fan-out Service | Recipients/sec | 100K/sec |
| Push Workers | Notifications/sec | 5K/sec |
| Email Workers | Emails/sec | 100/sec |
| WebSocket Servers | Connections | 100K |

### 7.2 Kafka Partitioning Strategy

```mermaid
flowchart LR
    subgraph "Topics"
        PN[push_notifications<br/>100 partitions]
        EN[email_notifications<br/>50 partitions]
        SN[sms_notifications<br/>20 partitions]
        IN[inapp_notifications<br/>100 partitions]
    end

    subgraph "Partition Key"
        UK[user_id hash]
    end

    UK --> PN & EN & SN & IN
```

**Partitioning by user_id ensures:**
- Same user's notifications go to same partition
- Ordering within user maintained
- Even distribution across partitions

### 7.3 Database Scaling

**PostgreSQL (Metadata):**
- Read replicas for device lookups
- Connection pooling (PgBouncer)
- Partitioning user_devices by user_id hash

**Cassandra (History):**
```
Partition key: (user_id, date)
Clustering key: (notification_id)
```
- Enables efficient user notification history queries
- Time-bounded partitions prevent hot spots
- Replication factor: 3

### 7.4 Geographic Distribution

```mermaid
flowchart TB
    subgraph "US East"
        US_API[API] --> US_K[Kafka]
        US_K --> US_W[Workers]
        US_W --> US_APNS[APNS/FCM]
    end

    subgraph "EU West"
        EU_API[API] --> EU_K[Kafka]
        EU_K --> EU_W[Workers]
        EU_W --> EU_APNS[APNS/FCM]
    end

    subgraph "Global"
        US_K <-->|Mirror| EU_K
        APNS[Apple APNS<br/>Global]
        FCM[Google FCM<br/>Global]
    end

    US_APNS & EU_APNS --> APNS & FCM
```

---

## 8. Trade-offs

### 8.1 CAP Theorem Analysis

**Chosen: AP (Availability + Partition Tolerance)**

**Rationale:**
- Notification delivery should not be blocked
- Duplicate delivery acceptable (at-least-once)
- Eventual consistency for delivery status

### 8.2 Delivery Guarantees

| Guarantee | Implementation | Trade-off |
|-----------|---------------|-----------|
| At-least-once | Kafka consumer commits after delivery | May have duplicates |
| Exactly-once | Idempotency keys + deduplication | Higher latency, complexity |
| At-most-once | Fire and forget | May lose notifications |

**Chosen: At-least-once with client-side deduplication**

### 8.3 Key Trade-offs

| Decision | Option A | Option B | Chosen | Rationale |
|----------|----------|----------|--------|-----------|
| Message Queue | Kafka | RabbitMQ | Kafka | Durability, throughput, replay |
| History DB | PostgreSQL | Cassandra | Cassandra | Write throughput, time-series |
| WebSocket | Socket.io | Raw WS | Raw WS + custom | Performance, control |
| Fan-out | Always push | Hybrid | Hybrid | Balance speed vs efficiency |

### 8.4 Push vs Pull for Different Scenarios

| Scenario | Strategy | Reason |
|----------|----------|--------|
| Direct message | Push | Immediate delivery needed |
| Marketing broadcast | Pull | Large audience, less urgent |
| System alert | Push | Critical, all users |
| Activity feed | Hybrid | Push to active, pull for others |

---

## 9. Capacity Estimation

### 9.1 Traffic Estimates

```
Daily notifications: 1B
Peak notifications/minute: 10M

Average QPS:
- 1B / 86400 = 11,574 notifications/sec

Peak QPS:
- 10M / 60 = 166,667 notifications/sec

Channel breakdown (1B daily):
- Push: 600M (60%)
- In-app: 300M (30%)
- Email: 80M (8%)
- SMS: 20M (2%)
```

### 9.2 Storage Estimates

```
Notification history:
- Record size: 500 bytes
- Daily records: 1B
- Daily storage: 500 GB
- Monthly storage: 15 TB
- 3-month retention: 45 TB
- With 3x replication: 135 TB

Device tokens:
- Tokens: 500M
- Per token: 200 bytes
- Total: 100 GB
```

### 9.3 Bandwidth Estimates

```
Notification payload: 1 KB average

Ingress (API):
- 11,574 req/sec * 1 KB = 11.5 MB/s

Egress (to providers):
- Push: 6,944 req/sec * 1 KB = 6.9 MB/s
- Email: 926 req/sec * 10 KB = 9.3 MB/s

WebSocket:
- 10M active connections
- Heartbeat: 100 bytes/30s = 3.3 MB/s
- Notifications: 3,472/sec * 1 KB = 3.5 MB/s
```

### 9.4 Infrastructure Estimates

| Component | Specification | Count |
|-----------|--------------|-------|
| API Servers | 8 vCPU, 16GB RAM | 20 |
| Fan-out Service | 16 vCPU, 32GB RAM | 10 |
| Push Workers | 8 vCPU, 16GB RAM | 50 |
| Email Workers | 4 vCPU, 8GB RAM | 20 |
| WebSocket Servers | 8 vCPU, 32GB RAM | 100 |
| Kafka Brokers | 16 vCPU, 64GB RAM, 2TB SSD | 15 |
| Redis Cluster | r6g.2xlarge | 9 nodes |
| Cassandra | i3.2xlarge | 12 nodes |

---

## 10. Failure Handling

### 10.1 Failure Scenarios

| Scenario | Impact | Detection | Mitigation |
|----------|--------|-----------|------------|
| Push worker crash | Delayed delivery | Consumer lag | Kafka rebalancing, retry |
| APNS outage | iOS notifications delayed | Health check | Circuit breaker, queue |
| FCM outage | Android notifications delayed | Health check | Circuit breaker, queue |
| WebSocket server crash | Connections dropped | Health check | Auto-reconnect, session transfer |
| Kafka broker failure | Temporary queue unavailable | Replication | Multi-broker, ISR |
| Redis failure | Real-time features degraded | Sentinel | Failover, fallback to DB |

### 10.2 Retry Policies

```yaml
retry_policies:
  push:
    provider_error:
      max_attempts: 3
      backoff: exponential
      initial_delay: 1s
      max_delay: 60s

    invalid_token:
      action: deactivate_device
      retry: false

    rate_limited:
      backoff: respect_retry_after
      max_wait: 300s

  email:
    soft_bounce:
      max_attempts: 3
      delay: 1h

    hard_bounce:
      action: mark_invalid
      retry: false

  sms:
    carrier_error:
      max_attempts: 2
      delay: 5m
```

### 10.3 Circuit Breakers

```mermaid
flowchart TB
    subgraph "Circuit Breaker per Provider"
        CB_APNS[APNS Circuit<br/>Threshold: 50% errors]
        CB_FCM[FCM Circuit<br/>Threshold: 50% errors]
        CB_SES[SES Circuit<br/>Threshold: 30% errors]
    end

    subgraph "Fallback"
        Q[(Retry Queue)]
    end

    CB_APNS & CB_FCM & CB_SES -->|Open| Q
```

**Configuration:**
```yaml
circuit_breakers:
  apns:
    failure_threshold: 50%
    sample_window: 10s
    recovery_timeout: 30s
    fallback: queue_for_retry

  fcm:
    failure_threshold: 50%
    sample_window: 10s
    recovery_timeout: 30s
    fallback: queue_for_retry
```

### 10.4 Dead Letter Queue

```mermaid
flowchart LR
    subgraph "Main Flow"
        K[Kafka] --> W[Worker]
    end

    subgraph "Error Handling"
        W -->|Max retries exceeded| DLQ[Dead Letter Queue]
        DLQ --> A[Alert]
        DLQ --> M[Manual Review]
        M --> K
    end
```

**DLQ Processing:**
- Automatic alerting on DLQ growth
- Dashboard for manual inspection
- Bulk replay capability
- Root cause analysis

### 10.5 Monitoring and Alerting

**Key Metrics:**
```yaml
metrics:
  delivery:
    - notification_delivery_latency_p99
    - notification_delivery_success_rate
    - notifications_per_second

  channels:
    - push_delivery_rate_by_provider
    - email_bounce_rate
    - sms_delivery_rate

  infrastructure:
    - kafka_consumer_lag
    - websocket_connections_total
    - worker_queue_depth

alerts:
  - name: HighDeliveryLatency
    condition: delivery_latency_p99 > 5s
    severity: warning

  - name: ProviderOutage
    condition: provider_success_rate < 50%
    severity: critical

  - name: KafkaLag
    condition: consumer_lag > 100000
    severity: warning
```

---

## Appendix

### A. WebSocket Reconnection Protocol

```javascript
class NotificationClient {
  constructor(url) {
    this.url = url;
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = 10;
    this.baseDelay = 1000;
  }

  connect() {
    this.ws = new WebSocket(this.url);

    this.ws.onopen = () => {
      this.reconnectAttempts = 0;
      this.sendAuth();
    };

    this.ws.onclose = () => {
      this.scheduleReconnect();
    };

    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      if (message.type === 'notification') {
        this.handleNotification(message.payload);
        this.sendAck(message.payload.id);
      }
    };
  }

  scheduleReconnect() {
    if (this.reconnectAttempts >= this.maxReconnectAttempts) {
      console.error('Max reconnection attempts reached');
      return;
    }

    const delay = Math.min(
      this.baseDelay * Math.pow(2, this.reconnectAttempts),
      30000
    );

    setTimeout(() => {
      this.reconnectAttempts++;
      this.connect();
    }, delay + Math.random() * 1000);
  }
}
```

### B. Notification Deduplication

```python
class NotificationDeduplicator:
    def __init__(self, redis_client):
        self.redis = redis_client
        self.ttl = 86400  # 24 hours

    def is_duplicate(self, notification_id: str, user_id: str) -> bool:
        key = f"notif_dedup:{notification_id}:{user_id}"
        # SETNX returns True if key was set (not duplicate)
        is_new = self.redis.setnx(key, "1")
        if is_new:
            self.redis.expire(key, self.ttl)
        return not is_new
```

### C. Interview Discussion Points

1. **How to handle the celebrity problem?**
   - Hybrid fan-out (push for small, pull for large audiences)
   - Pre-compute and cache celebrity notifications
   - Async background fan-out

2. **How to ensure notifications aren't lost?**
   - Kafka durability (replication)
   - At-least-once delivery with idempotency
   - Dead letter queue for failed deliveries

3. **How to handle timezone-aware scheduling?**
   - Store user timezone in preferences
   - Scheduler groups by timezone
   - Convert scheduled time to UTC for processing

4. **How to prevent notification fatigue?**
   - Per-user rate limiting
   - Notification bucketing/digests
   - Smart quiet hours
   - Priority-based throttling

### D. References

- [Firebase Cloud Messaging Architecture](https://firebase.google.com/docs/cloud-messaging/concept-options)
- [Apple Push Notification Service](https://developer.apple.com/documentation/usernotifications)
- [Designing Notifications for Billions of Users](https://engineering.fb.com/)
- [WebSocket at Scale](https://slack.engineering/scaling-slacks-job-queue/)
