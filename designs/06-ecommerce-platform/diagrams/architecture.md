# Event-Driven E-commerce Platform Architecture Diagrams

## High-Level Architecture

```mermaid
flowchart TB
    subgraph "Client Layer"
        WEB[Web App]
        MOB[Mobile App]
    end

    subgraph "API Gateway"
        GW[Kong / Envoy]
    end

    subgraph "Command Services (Write)"
        OS[Order Service]
        PS[Payment Service]
        IS[Inventory Service]
    end

    subgraph "Event Bus"
        K[Kafka Cluster]
    end

    subgraph "Saga Orchestrator"
        SO[Order Saga<br/>Coordinator]
    end

    subgraph "Query Services (Read)"
        QS[Query Service]
        SC[Search Service]
    end

    subgraph "Event Processors"
        NP[Notification Processor]
        AP[Analytics Processor]
        IP[Inventory Projector]
    end

    subgraph "Data Stores"
        subgraph "Write Stores"
            PG_O[(Orders DB)]
            PG_P[(Payments DB)]
            PG_I[(Inventory DB)]
        end
        subgraph "Read Stores"
            RD[(Redis Cache)]
            ES[(Elasticsearch)]
        end
        subgraph "Event Store"
            PG_E[(Event Store)]
        end
    end

    subgraph "External"
        PAY[Payment Gateway]
        SHIP[Shipping API]
        EMAIL[Email Service]
    end

    WEB & MOB --> GW
    GW --> OS & QS & SC
    OS --> SO
    SO --> PS & IS
    OS & PS & IS --> K
    OS --> PG_O & PG_E
    PS --> PG_P
    IS --> PG_I
    K --> NP & AP & IP
    NP --> EMAIL
    IP --> RD
    QS --> RD & PG_O
    SC --> ES
    PS --> PAY
```

## Order Saga State Machine

```mermaid
stateDiagram-v2
    [*] --> OrderCreated
    OrderCreated --> ReservingInventory
    ReservingInventory --> InventoryReserved: Success
    ReservingInventory --> OrderFailed: Insufficient Stock

    InventoryReserved --> AuthorizingPayment
    AuthorizingPayment --> PaymentAuthorized: Success
    AuthorizingPayment --> ReleasingInventory: Payment Failed

    ReleasingInventory --> OrderFailed: Compensation complete

    PaymentAuthorized --> ConfirmingOrder
    ConfirmingOrder --> OrderConfirmed

    OrderConfirmed --> [*]
    OrderFailed --> [*]
```

## CQRS Implementation

```mermaid
flowchart TB
    subgraph "Command Side"
        CMD[Command] --> CH[Command Handler]
        CH --> AGG[Aggregate]
        AGG --> ES[(Event Store)]
        ES --> K[Kafka]
    end

    subgraph "Query Side"
        K --> P1[Order Projector]
        K --> P2[Inventory Projector]
        K --> P3[Analytics Projector]
        P1 --> RM1[(Order Read Model)]
        P2 --> RM2[(Inventory Cache)]
        P3 --> RM3[(Analytics DB)]
    end

    subgraph "Read Path"
        Q[Query] --> QH[Query Handler]
        QH --> RM1 & RM2
    end
```

## Order Placement Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant OS as Order Service
    participant IS as Inventory Service
    participant PS as Payment Service
    participant K as Kafka
    participant NP as Notification

    C->>GW: POST /orders
    GW->>OS: Create order

    OS->>OS: Validate order
    OS->>IS: Reserve inventory
    IS->>IS: Check & reserve
    IS-->>OS: Reservation confirmed

    OS->>PS: Authorize payment
    PS->>PS: Call payment gateway
    PS-->>OS: Authorization confirmed

    OS->>PS: Capture payment
    PS-->>OS: Capture confirmed

    OS->>OS: Confirm order
    OS->>K: Publish OrderConfirmed

    OS-->>GW: Order created
    GW-->>C: 201 Created

    K->>NP: OrderConfirmed event
    NP->>C: Send confirmation email
```

## Order Cancellation Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant OS as Order Service
    participant PS as Payment Service
    participant IS as Inventory Service
    participant K as Kafka

    C->>OS: POST /orders/{id}/cancel

    OS->>OS: Check order status
    alt Order is cancellable
        OS->>PS: Initiate refund
        PS->>PS: Process refund
        PS-->>OS: Refund initiated

        OS->>IS: Release inventory
        IS-->>OS: Inventory released

        OS->>OS: Update status = cancelled
        OS->>K: Publish OrderCancelled

        OS-->>C: 200 OK (cancellation confirmed)
    else Order not cancellable
        OS-->>C: 400 Bad Request
    end
```

## Event Propagation

```mermaid
flowchart LR
    subgraph "Event Producers"
        OS[Order Service]
        PS[Payment Service]
        IS[Inventory Service]
    end

    subgraph "Kafka Topics"
        T1[orders]
        T2[payments]
        T3[inventory]
    end

    subgraph "Consumers"
        C1[Order Projector]
        C2[Notification Service]
        C3[Analytics]
        C4[Search Indexer]
    end

    OS --> T1
    PS --> T2
    IS --> T3

    T1 --> C1 & C2 & C3 & C4
    T2 --> C1 & C3
    T3 --> C1 & C3
```

## Service Scaling Strategy

```mermaid
flowchart TB
    subgraph "Stateless Services (Horizontal)"
        OS1[Order Service 1]
        OS2[Order Service 2]
        OSN[Order Service N]
    end

    subgraph "Database Scaling"
        subgraph "Orders (Sharded)"
            OS_S1[(Shard 1<br/>customer_id 0-999)]
            OS_S2[(Shard 2<br/>customer_id 1000-1999)]
        end
        subgraph "Inventory (Replicated)"
            INV_P[(Primary)]
            INV_R1[(Replica)]
            INV_R2[(Replica)]
        end
    end

    subgraph "Cache Tier"
        RC1[(Redis Cluster)]
    end
```

## Cache Layers

```mermaid
flowchart TB
    subgraph "Cache Layers"
        L1[CDN<br/>Static content]
        L2[API Gateway Cache<br/>Product catalog]
        L3[Redis<br/>Inventory, Order status]
        L4[Local Cache<br/>Hot products]
    end

    L1 --> L2 --> L3 --> L4
```

## Consistency Boundaries

```mermaid
flowchart TB
    subgraph "Strong Consistency"
        INV[Inventory<br/>Reserve/Deduct]
        PAY[Payment<br/>Auth/Capture]
    end

    subgraph "Eventual Consistency"
        ORD_VIEW[Order View]
        SEARCH[Search Index]
        ANALYTICS[Analytics]
    end

    subgraph "Saga Boundary"
        INV --- PAY
    end
```

## Saga Compensation

```mermaid
flowchart TB
    subgraph "Forward Flow"
        A[Create Order] --> B[Reserve Inventory]
        B --> C[Authorize Payment]
        C --> D[Capture Payment]
        D --> E[Confirm Order]
    end

    subgraph "Compensation Flow"
        C -->|Fail| C1[Void Auth]
        C1 --> B1[Release Inventory]
        B1 --> A1[Cancel Order]

        D -->|Fail| D1[Refund]
        D1 --> B1
    end
```

## Dead Letter Handling

```mermaid
flowchart LR
    subgraph "Event Processing"
        K[Kafka] --> P[Processor]
        P -->|Retry exhausted| DLQ[Dead Letter Topic]
    end

    subgraph "DLQ Processing"
        DLQ --> ALERT[Alert]
        DLQ --> DASHBOARD[Manual Review]
        DASHBOARD --> REPLAY[Replay to Main Topic]
    end
```

## Domain Model

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--|| PAYMENTS : has
    ORDERS ||--o{ ORDER_EVENTS : generates
    PRODUCTS ||--o{ ORDER_ITEMS : includes
    PRODUCTS ||--o{ INVENTORY : tracks
    WAREHOUSES ||--o{ INVENTORY : holds

    CUSTOMERS {
        string customer_id PK
        string email
        jsonb addresses
        timestamp created_at
    }

    ORDERS {
        string order_id PK
        string customer_id FK
        string status
        decimal subtotal
        decimal discount
        decimal shipping
        decimal tax
        decimal total
        jsonb shipping_address
        timestamp created_at
        timestamp updated_at
    }

    ORDER_ITEMS {
        string item_id PK
        string order_id FK
        string product_id FK
        int quantity
        decimal unit_price
        decimal total_price
    }

    PAYMENTS {
        string payment_id PK
        string order_id FK
        string status
        decimal amount
        string method
        string provider_ref
        timestamp created_at
    }

    ORDER_EVENTS {
        bigint event_id PK
        string order_id FK
        string event_type
        jsonb event_data
        timestamp created_at
    }

    PRODUCTS {
        string product_id PK
        string name
        decimal price
        string category
    }

    INVENTORY {
        string product_id PK
        string warehouse_id PK
        int available
        int reserved
        int version
    }

    WAREHOUSES {
        string warehouse_id PK
        string name
        string region
    }
```

## Outbox Pattern

```mermaid
flowchart TB
    subgraph "Transactional Boundary"
        TX[Transaction]
        ORD[Order Table]
        OUT[Outbox Table]
    end

    subgraph "Outbox Relay"
        REL[Relay Process]
    end

    subgraph "Event Bus"
        K[Kafka]
    end

    TX --> ORD
    TX --> OUT
    REL -->|Poll| OUT
    REL -->|Publish| K
    REL -->|Mark published| OUT
```

## Event Types

```mermaid
flowchart LR
    subgraph "Order Events"
        OC[OrderCreated]
        PA[PaymentAuthorized]
        PC[PaymentCaptured]
        PF[PaymentFailed]
        IR[InventoryReserved]
        IRF[InventoryReleaseFailed]
        OCONF[OrderConfirmed]
        OS[OrderShipped]
        OD[OrderDelivered]
        OCAN[OrderCancelled]
        RI[RefundInitiated]
        RC[RefundCompleted]
    end
```
