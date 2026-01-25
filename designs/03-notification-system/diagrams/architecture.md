# Real-time Notification System Architecture Diagrams

## High-Level Architecture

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

## Fan-out Strategies

### Fan-out on Write
```mermaid
flowchart LR
    subgraph "On Send"
        N[Notification] --> FO[Fan-out Service]
        FO --> Q1[User 1 Queue]
        FO --> Q2[User 2 Queue]
        FO --> QN[User N Queue]
    end
```

### Fan-out on Read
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

### Hybrid Approach
```mermaid
flowchart TB
    subgraph "Decision"
        N[Notification] --> D{Recipients<br/>> 10K?}
        D -->|Yes| STOR[Store + Pull]
        D -->|No| PUSH[Fan-out + Push]
    end
```

## WebSocket Infrastructure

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

## Push Notification Delivery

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

## Scheduler Service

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

## Single User Notification Flow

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

## Broadcast Notification Flow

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

## Real-time In-App Notification Flow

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

## Kafka Partitioning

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

## Geographic Distribution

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

## Circuit Breakers per Provider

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

## Dead Letter Queue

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

## Data Model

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
