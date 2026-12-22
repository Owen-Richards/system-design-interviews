# System Design Notes

Six written system designs, prepared as interview study material. They are paper designs, and the scale figures in them are assumptions for the exercise. Each design follows a structured approach covering requirements, architecture, data modeling, scalability, and trade-offs.

## Overview

This repository contains detailed system designs for 6 commonly asked interview problems, ranging from simple to complex distributed systems.

| # | System | Complexity | Key Concepts |
|---|--------|------------|--------------|
| 1 | [URL Shortener](./designs/01-url-shortener/README.md) | Simple | Hashing, Base62 encoding, Read-heavy workloads |
| 2 | [Distributed Rate Limiter](./designs/02-rate-limiter/README.md) | Medium | Token bucket, Sliding window, Distributed coordination |
| 3 | [Real-time Notification System](./designs/03-notification-system/README.md) | Complex | WebSockets, Fan-out, Push vs Pull |
| 4 | [Search Autocomplete](./designs/04-search-autocomplete/README.md) | Complex | Trie, Prefix matching, Ranking algorithms |
| 5 | [Distributed Task Scheduler](./designs/05-task-scheduler/README.md) | Complex | Job queues, DAG execution, Exactly-once semantics |
| 6 | [Event-Driven E-commerce](./designs/06-ecommerce-platform/README.md) | Complex | Event sourcing, Saga pattern, CQRS |

## Design Methodology

Each design follows this systematic approach:

```mermaid
flowchart LR
    A[Requirements] --> B[API Design]
    B --> C[Data Model]
    C --> D[High-Level Architecture]
    D --> E[Deep Dives]
    E --> F[Scalability]
    F --> G[Trade-offs]
```

### 1. Requirements Gathering
- Functional requirements (what the system does)
- Non-functional requirements (scalability, latency, availability)
- Scale estimation (users, QPS, storage)

### 2. API Design
- RESTful endpoints with clear contracts
- Request/response schemas
- Error handling patterns

### 3. Data Modeling
- Database schema design
- Index strategy
- Partitioning/sharding approach

### 4. High-Level Architecture
- Component identification
- Communication patterns
- Data flow diagrams

### 5. Component Deep Dives
- Caching strategies
- Load balancing
- Message queues
- Service interactions

### 6. Scalability Considerations
- Horizontal vs vertical scaling
- Database scaling (read replicas, sharding)
- Caching layers

### 7. Trade-off Analysis
- CAP theorem implications
- Consistency vs availability
- Cost vs performance

## Quick Reference: Common Patterns

### Scaling Patterns
| Pattern | Use Case | Example |
|---------|----------|---------|
| **Horizontal Scaling** | Stateless services | Web servers behind LB |
| **Database Sharding** | Large datasets | User data by user_id |
| **Read Replicas** | Read-heavy workloads | Analytics queries |
| **Caching** | Reduce latency | Redis for session data |
| **CDN** | Static content | Images, CSS, JS |

### Communication Patterns
| Pattern | Use Case | Example |
|---------|----------|---------|
| **Request-Response** | Synchronous operations | REST APIs |
| **Pub/Sub** | Event broadcasting | Notifications |
| **Message Queue** | Async processing | Order processing |
| **WebSocket** | Real-time bidirectional | Chat, live updates |
| **SSE** | Server-to-client streaming | Live feeds |

### Data Patterns
| Pattern | Use Case | Example |
|---------|----------|---------|
| **Event Sourcing** | Audit trail needed | Financial transactions |
| **CQRS** | Different read/write patterns | E-commerce catalog |
| **Saga** | Distributed transactions | Order fulfillment |
| **Outbox** | Reliable event publishing | Payment processing |

## Capacity Estimation Cheat Sheet

### Traffic Estimates
```
Daily Active Users (DAU) = Monthly Active Users (MAU) / 4
Requests per second = (DAU * requests_per_user) / 86400
Peak QPS = Average QPS * 3 (typical peak factor)
```

### Storage Estimates
```
Storage per year = Daily data * 365
With replication = Storage * replication_factor
Total with overhead = Storage * 1.3 (indexes, logs, etc.)
```

### Bandwidth Estimates
```
Bandwidth = QPS * average_request_size
Egress = Read QPS * average_response_size
Ingress = Write QPS * average_request_size
```

### Common Numbers to Remember
| Metric | Value |
|--------|-------|
| Seconds in a day | 86,400 (~100K) |
| Seconds in a month | 2.6M |
| 1 Million requests/day | ~12 QPS |
| 1 Billion requests/day | ~12K QPS |
| 1 KB * 1M = 1 GB | |
| 1 KB * 1B = 1 TB | |

## Interview Tips

### Structure Your Answer
1. **Clarify requirements** (2-3 minutes)
2. **High-level design** (5-10 minutes)
3. **Deep dive** (15-20 minutes)
4. **Wrap up with trade-offs** (3-5 minutes)

### Questions to Ask
- What's the expected scale? (users, data, QPS)
- What are the latency requirements?
- Is eventual consistency acceptable?
- What's the read/write ratio?
- Do we need to handle failures gracefully?

### Common Mistakes to Avoid
- Jumping into solution without understanding requirements
- Over-engineering for scale you don't need
- Ignoring failure scenarios
- Not discussing trade-offs
- Forgetting about security and data privacy

## Resources

### Books
- "Designing Data-Intensive Applications" by Martin Kleppmann
- "System Design Interview" by Alex Xu
- "Building Microservices" by Sam Newman

### Online Resources
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [High Scalability Blog](http://highscalability.com/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)

## Template

Use the [design template](./templates/design-template.md) as a starting point for your own system designs.

## Contributing

Feel free to submit PRs with improvements or additional system designs!

---

**Note**: These designs are meant for interview preparation and learning. Real-world implementations would require additional considerations around security, compliance, monitoring, and operational excellence.
