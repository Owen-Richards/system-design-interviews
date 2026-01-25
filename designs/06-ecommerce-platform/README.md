# Event-Driven E-commerce Platform

A comprehensive system design for a scalable, event-driven e-commerce order processing system that handles the complete order lifecycle with high availability, eventual consistency, and robust failure handling using patterns like Event Sourcing, CQRS, and Saga.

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
- **FR1:** Users can browse products and view inventory
- **FR2:** Users can add items to cart and checkout
- **FR3:** Process payments securely
- **FR4:** Reserve and update inventory atomically
- **FR5:** Track order status through fulfillment
- **FR6:** Send notifications at each order stage
- **FR7:** Handle refunds and cancellations
- **FR8:** Support multiple payment methods

### 1.2 Non-Functional Requirements
- **NFR1:** 99.99% availability for order placement
- **NFR2:** Handle 10K orders per second during flash sales
- **NFR3:** Payment processing < 3 seconds
- **NFR4:** Strong consistency for inventory and payments
- **NFR5:** Eventual consistency acceptable for order views (< 2s)
- **NFR6:** Complete audit trail for all transactions

### 1.3 Out of Scope
- Product catalog management
- Recommendation engine
- Search functionality
- Shipping carrier integration details
- Tax calculation

### 1.4 Scale Estimates
| Metric | Value |
|--------|-------|
| Daily orders | 5M |
| Peak orders/second | 10K |
| Products | 10M |
| Active users | 50M |
| Average items/order | 3 |

---

## 2. API Design

### 2.1 Create Order

#### POST /api/v1/orders
Place a new order.

**Request:**
```json
{
  "idempotency_key": "order_uuid",
  "customer_id": "cust_123",
  "items": [
    {
      "product_id": "prod_456",
      "quantity": 2,
      "price": 29.99
    },
    {
      "product_id": "prod_789",
      "quantity": 1,
      "price": 49.99
    }
  ],
  "shipping_address": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zip": "10001",
    "country": "US"
  },
  "payment": {
    "method": "card",
    "token": "tok_xxx"
  },
  "promo_code": "SAVE10"
}
```

**Response:**
```json
{
  "order_id": "ord_abc123",
  "status": "pending",
  "items": [...],
  "subtotal": 109.97,
  "discount": 10.00,
  "shipping": 5.99,
  "tax": 9.55,
  "total": 115.51,
  "created_at": "2024-01-15T10:30:00Z",
  "estimated_delivery": "2024-01-20"
}
```

**Status Codes:**
| Code | Description |
|------|-------------|
| 201 | Order created successfully |
| 400 | Invalid request |
| 402 | Payment failed |
| 409 | Insufficient inventory |
| 422 | Price mismatch (stale cart) |

### 2.2 Get Order

#### GET /api/v1/orders/{order_id}

**Response:**
```json
{
  "order_id": "ord_abc123",
  "status": "shipped",
  "items": [...],
  "total": 115.51,
  "payment_status": "captured",
  "fulfillment": {
    "status": "shipped",
    "carrier": "UPS",
    "tracking_number": "1Z999AA10123456784",
    "shipped_at": "2024-01-16T14:00:00Z"
  },
  "timeline": [
    { "status": "pending", "at": "2024-01-15T10:30:00Z" },
    { "status": "payment_authorized", "at": "2024-01-15T10:30:05Z" },
    { "status": "confirmed", "at": "2024-01-15T10:30:10Z" },
    { "status": "processing", "at": "2024-01-15T12:00:00Z" },
    { "status": "shipped", "at": "2024-01-16T14:00:00Z" }
  ]
}
```

### 2.3 Cancel Order

#### POST /api/v1/orders/{order_id}/cancel

**Request:**
```json
{
  "reason": "changed_mind",
  "refund_method": "original_payment"
}
```

**Response:**
```json
{
  "order_id": "ord_abc123",
  "status": "cancelled",
  "refund": {
    "refund_id": "ref_xyz",
    "amount": 115.51,
    "status": "processing"
  }
}
```

### 2.4 Check Inventory

#### GET /api/v1/inventory/{product_id}

**Response:**
```json
{
  "product_id": "prod_456",
  "available": 150,
  "reserved": 23,
  "warehouses": [
    { "id": "wh_east", "available": 80 },
    { "id": "wh_west", "available": 70 }
  ],
  "updated_at": "2024-01-15T10:29:55Z"
}
```

### 2.5 Webhooks

#### Order Status Webhook
```json
{
  "event": "order.status_changed",
  "order_id": "ord_abc123",
  "previous_status": "processing",
  "new_status": "shipped",
  "timestamp": "2024-01-16T14:00:00Z",
  "metadata": {
    "tracking_number": "1Z999AA10123456784"
  }
}
```

---

## 3. Database Schema

### 3.1 Domain Model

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

### 3.2 Table Definitions

#### Table: orders
| Column | Type | Constraints |
|--------|------|-------------|
| order_id | VARCHAR(36) | PRIMARY KEY |
| customer_id | VARCHAR(36) | INDEX, NOT NULL |
| status | VARCHAR(20) | INDEX, NOT NULL |
| subtotal | DECIMAL(10,2) | NOT NULL |
| discount | DECIMAL(10,2) | DEFAULT 0 |
| shipping | DECIMAL(10,2) | NOT NULL |
| tax | DECIMAL(10,2) | NOT NULL |
| total | DECIMAL(10,2) | NOT NULL |
| shipping_address | JSONB | NOT NULL |
| idempotency_key | VARCHAR(36) | UNIQUE |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

**Indexes:**
```sql
CREATE INDEX idx_orders_customer ON orders (customer_id, created_at DESC);
CREATE INDEX idx_orders_status ON orders (status, updated_at);
CREATE INDEX idx_orders_created ON orders (created_at);
```

#### Table: order_events (Event Store)
| Column | Type | Constraints |
|--------|------|-------------|
| event_id | BIGSERIAL | PRIMARY KEY |
| order_id | VARCHAR(36) | INDEX, NOT NULL |
| event_type | VARCHAR(50) | NOT NULL |
| event_data | JSONB | NOT NULL |
| event_version | INT | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |

**Constraints:**
```sql
-- Ensure event ordering per order
CREATE UNIQUE INDEX idx_order_events_version
ON order_events (order_id, event_version);
```

#### Table: inventory
| Column | Type | Constraints |
|--------|------|-------------|
| product_id | VARCHAR(36) | PRIMARY KEY (composite) |
| warehouse_id | VARCHAR(36) | PRIMARY KEY (composite) |
| available | INT | NOT NULL, CHECK >= 0 |
| reserved | INT | NOT NULL, CHECK >= 0 |
| version | INT | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

### 3.3 Event Types

```typescript
type OrderEvent =
  | { type: 'OrderCreated', data: { items, customer, total } }
  | { type: 'PaymentAuthorized', data: { payment_id, amount } }
  | { type: 'PaymentCaptured', data: { payment_id } }
  | { type: 'PaymentFailed', data: { reason } }
  | { type: 'InventoryReserved', data: { reservations } }
  | { type: 'InventoryReleaseFailed', data: { reason } }
  | { type: 'OrderConfirmed', data: {} }
  | { type: 'OrderShipped', data: { tracking } }
  | { type: 'OrderDelivered', data: { delivered_at } }
  | { type: 'OrderCancelled', data: { reason } }
  | { type: 'RefundInitiated', data: { refund_id, amount } }
  | { type: 'RefundCompleted', data: { refund_id } };
```

### 3.4 CQRS Read Models

#### Read Model: order_summary (Materialized)
```sql
CREATE MATERIALIZED VIEW order_summary AS
SELECT
    o.order_id,
    o.customer_id,
    o.status,
    o.total,
    o.created_at,
    p.status as payment_status,
    f.tracking_number,
    f.carrier
FROM orders o
LEFT JOIN payments p ON o.order_id = p.order_id
LEFT JOIN fulfillments f ON o.order_id = f.order_id;

-- Refresh strategy: triggered by event consumers
```

---

## 4. High-Level Architecture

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

### 4.1 Component Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| API Gateway | Kong | Rate limiting, auth, routing |
| Order Service | Go | Order lifecycle management |
| Payment Service | Go | Payment processing |
| Inventory Service | Go | Stock management |
| Saga Coordinator | Go + Temporal | Distributed transaction orchestration |
| Event Bus | Kafka | Event streaming |
| Orders DB | PostgreSQL | Order state |
| Event Store | PostgreSQL | Event sourcing |
| Cache | Redis | Read model caching |
| Search | Elasticsearch | Product/order search |

---

## 5. Component Deep Dives

### 5.1 Order Saga Pattern

The Order Saga coordinates the distributed transaction across services.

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

**Saga Implementation (Orchestration):**

```go
type OrderSaga struct {
    orderService     OrderService
    inventoryService InventoryService
    paymentService   PaymentService
    eventStore       EventStore
}

func (s *OrderSaga) Execute(ctx context.Context, cmd CreateOrderCommand) (*Order, error) {
    // Step 1: Create order (pending)
    order, err := s.orderService.CreateOrder(ctx, cmd)
    if err != nil {
        return nil, err
    }

    // Step 2: Reserve inventory
    reservations, err := s.inventoryService.Reserve(ctx, order.Items)
    if err != nil {
        s.compensateOrder(ctx, order.ID, "inventory_failed")
        return nil, err
    }

    // Step 3: Authorize payment
    payment, err := s.paymentService.Authorize(ctx, order.ID, order.Total, cmd.Payment)
    if err != nil {
        // Compensate: release inventory
        s.inventoryService.Release(ctx, reservations)
        s.compensateOrder(ctx, order.ID, "payment_failed")
        return nil, err
    }

    // Step 4: Capture payment
    err = s.paymentService.Capture(ctx, payment.ID)
    if err != nil {
        // Compensate: void authorization, release inventory
        s.paymentService.Void(ctx, payment.ID)
        s.inventoryService.Release(ctx, reservations)
        s.compensateOrder(ctx, order.ID, "capture_failed")
        return nil, err
    }

    // Step 5: Confirm order
    order, err = s.orderService.ConfirmOrder(ctx, order.ID)
    if err != nil {
        // At this point, payment is captured - need manual intervention
        s.alertOps(ctx, order.ID, "confirmation_failed_after_capture")
        return nil, err
    }

    return order, nil
}

func (s *OrderSaga) compensateOrder(ctx context.Context, orderID, reason string) {
    s.orderService.FailOrder(ctx, orderID, reason)
}
```

### 5.2 Event Sourcing

**Order Aggregate:**

```go
type OrderAggregate struct {
    ID        string
    Status    OrderStatus
    Items     []OrderItem
    Total     decimal.Decimal
    Events    []OrderEvent
    Version   int
}

func (a *OrderAggregate) Apply(event OrderEvent) {
    switch e := event.(type) {
    case *OrderCreatedEvent:
        a.ID = e.OrderID
        a.Status = OrderStatusPending
        a.Items = e.Items
        a.Total = e.Total

    case *PaymentAuthorizedEvent:
        a.Status = OrderStatusPaymentAuthorized

    case *OrderConfirmedEvent:
        a.Status = OrderStatusConfirmed

    case *OrderShippedEvent:
        a.Status = OrderStatusShipped

    case *OrderCancelledEvent:
        a.Status = OrderStatusCancelled
    }

    a.Version++
    a.Events = append(a.Events, event)
}

func (a *OrderAggregate) CreateOrder(cmd CreateOrderCommand) error {
    if a.ID != "" {
        return ErrOrderAlreadyExists
    }

    a.Apply(&OrderCreatedEvent{
        OrderID:    cmd.OrderID,
        CustomerID: cmd.CustomerID,
        Items:      cmd.Items,
        Total:      calculateTotal(cmd.Items),
        CreatedAt:  time.Now(),
    })

    return nil
}
```

**Event Store Operations:**

```go
type EventStore interface {
    // Append events with optimistic concurrency
    Append(ctx context.Context, streamID string, expectedVersion int, events []Event) error

    // Load all events for an aggregate
    Load(ctx context.Context, streamID string) ([]Event, error)

    // Load events from a specific version
    LoadFrom(ctx context.Context, streamID string, fromVersion int) ([]Event, error)

    // Subscribe to events (for projections)
    Subscribe(ctx context.Context, fromPosition int64) (<-chan Event, error)
}
```

### 5.3 CQRS Implementation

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

**Order Projector:**

```go
type OrderProjector struct {
    readDB    *sql.DB
    cache     *redis.Client
}

func (p *OrderProjector) Handle(event Event) error {
    switch e := event.(type) {
    case *OrderCreatedEvent:
        return p.handleOrderCreated(e)
    case *OrderConfirmedEvent:
        return p.handleOrderConfirmed(e)
    case *OrderShippedEvent:
        return p.handleOrderShipped(e)
    }
    return nil
}

func (p *OrderProjector) handleOrderCreated(e *OrderCreatedEvent) error {
    // Update read model
    _, err := p.readDB.Exec(`
        INSERT INTO order_read_model (order_id, customer_id, status, total, created_at)
        VALUES ($1, $2, $3, $4, $5)
    `, e.OrderID, e.CustomerID, "pending", e.Total, e.CreatedAt)

    if err != nil {
        return err
    }

    // Update cache
    return p.cache.HSet(context.Background(),
        "order:"+e.OrderID,
        map[string]interface{}{
            "status":     "pending",
            "total":      e.Total.String(),
            "created_at": e.CreatedAt.Unix(),
        }).Err()
}
```

### 5.4 Inventory Reservation

**Optimistic Locking with Version:**

```go
func (s *InventoryService) Reserve(ctx context.Context, items []OrderItem) ([]Reservation, error) {
    tx, err := s.db.BeginTx(ctx, nil)
    if err != nil {
        return nil, err
    }
    defer tx.Rollback()

    reservations := make([]Reservation, 0, len(items))

    for _, item := range items {
        // Lock row and check availability
        var available, reserved, version int
        err := tx.QueryRowContext(ctx, `
            SELECT available, reserved, version
            FROM inventory
            WHERE product_id = $1 AND warehouse_id = $2
            FOR UPDATE
        `, item.ProductID, item.WarehouseID).Scan(&available, &reserved, &version)

        if err != nil {
            return nil, err
        }

        if available-reserved < item.Quantity {
            return nil, ErrInsufficientInventory
        }

        // Update with version check
        result, err := tx.ExecContext(ctx, `
            UPDATE inventory
            SET reserved = reserved + $1, version = version + 1
            WHERE product_id = $2 AND warehouse_id = $3 AND version = $4
        `, item.Quantity, item.ProductID, item.WarehouseID, version)

        if err != nil {
            return nil, err
        }

        rows, _ := result.RowsAffected()
        if rows == 0 {
            return nil, ErrConcurrentModification
        }

        reservations = append(reservations, Reservation{
            ProductID:   item.ProductID,
            WarehouseID: item.WarehouseID,
            Quantity:    item.Quantity,
        })
    }

    if err := tx.Commit(); err != nil {
        return nil, err
    }

    return reservations, nil
}
```

### 5.5 Idempotency

**Idempotency Key Pattern:**

```go
func (s *OrderService) CreateOrder(ctx context.Context, cmd CreateOrderCommand) (*Order, error) {
    // Check idempotency key
    existing, err := s.idempotencyStore.Get(ctx, cmd.IdempotencyKey)
    if err == nil && existing != nil {
        return existing.(*Order), nil
    }

    // Process order creation
    order, err := s.processCreateOrder(ctx, cmd)
    if err != nil {
        return nil, err
    }

    // Store result for idempotency (with TTL)
    s.idempotencyStore.Set(ctx, cmd.IdempotencyKey, order, 24*time.Hour)

    return order, nil
}
```

---

## 6. Data Flow

### 6.1 Order Placement Flow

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

### 6.2 Order Cancellation Flow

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

### 6.3 Event Propagation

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

---

## 7. Scalability

### 7.1 Service Scaling Strategy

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

### 7.2 Database Sharding

**Order Database - Shard by Customer ID:**
```
Shard key: customer_id
Number of shards: 16
Shard function: hash(customer_id) % 16
```

**Benefits:**
- Customer's orders on same shard
- Even distribution
- Independent scaling

**Inventory Database - Single Primary with Read Replicas:**
- Inventory updates need strong consistency
- Read replicas for availability checks
- Consider per-warehouse sharding at extreme scale

### 7.3 Kafka Partitioning

```yaml
topics:
  orders:
    partitions: 32
    partition_key: order_id  # For ordering within order
    replication_factor: 3

  inventory:
    partitions: 16
    partition_key: product_id
    replication_factor: 3

  payments:
    partitions: 16
    partition_key: order_id
    replication_factor: 3
```

### 7.4 Caching Strategy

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

**Cache Patterns:**
| Data | Pattern | TTL | Invalidation |
|------|---------|-----|--------------|
| Product catalog | Read-through | 5 min | Event-driven |
| Inventory count | Write-through | 30 sec | On update |
| Order status | Cache-aside | 1 min | On event |
| User cart | Write-behind | Session | Explicit |

---

## 8. Trade-offs

### 8.1 CAP Theorem by Component

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Order Service | CP | Order integrity critical |
| Inventory | CP | Prevent overselling |
| Order Query | AP | Stale reads acceptable |
| Product Catalog | AP | Availability over freshness |

### 8.2 Event Sourcing Trade-offs

| Aspect | Benefit | Cost |
|--------|---------|------|
| Audit trail | Complete history | Storage growth |
| Replay | Debug/recover | Complexity |
| Temporal queries | "State at time X" | Query performance |
| Decoupling | Service independence | Eventual consistency |

### 8.3 Key Trade-offs

| Decision | Option A | Option B | Chosen | Rationale |
|----------|----------|----------|--------|-----------|
| Saga pattern | Orchestration | Choreography | Orchestration | Visibility, easier compensation |
| Consistency | 2PC | Saga | Saga | Availability, partition tolerance |
| Inventory | Reserve then pay | Pay then reserve | Reserve first | Avoid refund complexity |
| Read model | Sync | Async | Async | Performance, availability |

### 8.4 Consistency Boundaries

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

---

## 9. Capacity Estimation

### 9.1 Traffic Estimates

```
Daily orders: 5M
Average items per order: 3
Peak orders/second: 10K (flash sale)

Order service:
- Average: 5M / 86400 = 58 orders/sec
- Peak: 10K orders/sec

Inventory checks:
- Per order: 3 items * 2 (cart + checkout) = 6 checks
- Peak: 10K * 6 = 60K inventory checks/sec

Payment transactions:
- Per order: 1 auth + 1 capture = 2 calls
- Peak: 10K * 2 = 20K payment calls/sec
```

### 9.2 Storage Estimates

```
Order record: 2 KB
Order items: 500 bytes * 3 = 1.5 KB
Order events (avg 5): 500 bytes * 5 = 2.5 KB
Total per order: 6 KB

Daily storage: 5M * 6 KB = 30 GB
Monthly: 900 GB
Yearly: 10.8 TB

With replication (3x) and indexes: ~50 TB/year

Event store:
- Events per order: 5
- Event size: 500 bytes
- Daily: 5M * 5 * 500 = 12.5 GB
- Monthly: 375 GB (before compaction)
```

### 9.3 Infrastructure Estimates

| Component | Specification | Count |
|-----------|--------------|-------|
| Order Service | 8 vCPU, 16GB RAM | 20 (normal), 100 (peak) |
| Inventory Service | 8 vCPU, 16GB RAM | 15 |
| Payment Service | 4 vCPU, 8GB RAM | 10 |
| Query Service | 4 vCPU, 8GB RAM | 30 |
| Kafka Brokers | 16 vCPU, 64GB RAM | 9 |
| Orders DB | db.r6g.4xlarge | 16 shards |
| Inventory DB | db.r6g.2xlarge | 1 + 3 replicas |
| Redis Cluster | r6g.2xlarge | 9 nodes |

---

## 10. Failure Handling

### 10.1 Failure Scenarios

| Scenario | Impact | Detection | Recovery |
|----------|--------|-----------|----------|
| Payment timeout | Order stuck | Timeout monitoring | Retry with idempotency key |
| Inventory service down | Can't place orders | Health checks | Circuit breaker, queue |
| Kafka unavailable | Events lost | Producer errors | Local buffer, retry |
| Database failover | Brief unavailability | Connection errors | Auto-reconnect |
| Partial saga failure | Inconsistent state | Saga state tracking | Compensation |

### 10.2 Saga Compensation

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

**Compensation Actions:**
| Step | Compensation |
|------|--------------|
| Order Created | Cancel order, no-op |
| Inventory Reserved | Release reservation |
| Payment Authorized | Void authorization |
| Payment Captured | Full refund |
| Order Confirmed | Cancel + refund |

### 10.3 Circuit Breakers

```yaml
circuit_breakers:
  payment_gateway:
    failure_threshold: 5
    failure_window: 10s
    recovery_timeout: 30s
    fallback: queue_for_retry

  inventory_service:
    failure_threshold: 10
    failure_window: 10s
    recovery_timeout: 15s
    fallback: reject_with_retry_message
```

### 10.4 Dead Letter Handling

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

### 10.5 Monitoring

**Key Metrics:**
```yaml
business_metrics:
  - orders_per_second
  - order_value_total
  - conversion_rate
  - cart_abandonment_rate

technical_metrics:
  - order_creation_latency_p99
  - payment_success_rate
  - inventory_reservation_latency
  - saga_completion_rate
  - event_processing_lag

alerts:
  - name: PaymentFailureSpike
    condition: payment_failure_rate > 5%
    severity: critical

  - name: HighOrderLatency
    condition: order_latency_p99 > 5s
    severity: warning

  - name: InventoryServiceDegraded
    condition: inventory_error_rate > 1%
    severity: warning

  - name: SagaStuck
    condition: saga_pending > 100 for 5m
    severity: critical
```

---

## Appendix

### A. Outbox Pattern Implementation

```sql
-- Outbox table
CREATE TABLE outbox (
    id BIGSERIAL PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id VARCHAR(36) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    published_at TIMESTAMP
);

CREATE INDEX idx_outbox_unpublished ON outbox (created_at)
WHERE published_at IS NULL;
```

```go
// Transactional outbox write
func (s *OrderService) CreateOrder(ctx context.Context, cmd CreateOrderCommand) error {
    tx, err := s.db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback()

    // Insert order
    _, err = tx.ExecContext(ctx, `
        INSERT INTO orders (order_id, customer_id, status, total)
        VALUES ($1, $2, $3, $4)
    `, cmd.OrderID, cmd.CustomerID, "pending", cmd.Total)
    if err != nil {
        return err
    }

    // Insert outbox event (same transaction)
    _, err = tx.ExecContext(ctx, `
        INSERT INTO outbox (aggregate_type, aggregate_id, event_type, payload)
        VALUES ($1, $2, $3, $4)
    `, "Order", cmd.OrderID, "OrderCreated", eventPayload)
    if err != nil {
        return err
    }

    return tx.Commit()
}

// Outbox publisher (separate process)
func (p *OutboxPublisher) Poll(ctx context.Context) {
    rows, _ := p.db.QueryContext(ctx, `
        SELECT id, aggregate_type, aggregate_id, event_type, payload
        FROM outbox
        WHERE published_at IS NULL
        ORDER BY created_at
        LIMIT 100
        FOR UPDATE SKIP LOCKED
    `)

    for rows.Next() {
        var event OutboxEvent
        rows.Scan(&event.ID, &event.AggregateType, ...)

        // Publish to Kafka
        p.kafka.Produce(event.Topic(), event.Payload)

        // Mark as published
        p.db.ExecContext(ctx, `
            UPDATE outbox SET published_at = NOW() WHERE id = $1
        `, event.ID)
    }
}
```

### B. Flash Sale Handling

```go
type FlashSaleController struct {
    queue         *redis.Client
    inventoryLock sync.Mutex
}

func (c *FlashSaleController) HandleFlashSale(productID string, quantity int) {
    // Pre-decrement inventory in Redis for speed
    remaining, err := c.queue.DecrBy(ctx, "flash:"+productID, 1).Result()
    if err != nil || remaining < 0 {
        // Sold out - fast rejection
        return ErrSoldOut
    }

    // Queue for async processing
    c.queue.LPush(ctx, "flash:queue:"+productID, orderRequest)

    // Background worker processes queue and updates real inventory
}
```

### C. Interview Discussion Points

1. **How to handle inventory overselling during flash sales?**
   - Pre-reserve inventory in Redis
   - Queue-based processing
   - Accept slight overselling, handle with backorders

2. **How to ensure payment idempotency?**
   - Idempotency key per order
   - Store authorization ID
   - Check before re-attempting

3. **How to handle long-running sagas?**
   - Saga timeout
   - Periodic status checks
   - Manual intervention dashboard

4. **How to migrate from monolith to event-driven?**
   - Strangler pattern
   - Dual writes during transition
   - Event bridging

### D. References

- [Saga Pattern](https://microservices.io/patterns/data/saga.html)
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [CQRS](https://martinfowler.com/bliki/CQRS.html)
- [Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
