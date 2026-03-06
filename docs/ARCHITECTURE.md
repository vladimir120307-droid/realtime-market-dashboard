# Architecture Deep-Dive

## Overview

The Real-Time Market Dashboard follows a modular, event-driven architecture designed for high-throughput financial data processing. This document covers the key architectural decisions, data flow patterns, and performance optimizations.

---

## System Layers

### 1. Exchange Adapter Layer

Each supported exchange has a dedicated adapter that implements the `ExchangeAdapter` interface. Adapters handle:

- WebSocket connection management with automatic reconnection
- Message parsing and normalization to internal data format
- Rate limit tracking and request throttling
- Authentication and API key rotation

The adapter pattern ensures that adding a new exchange requires only implementing the interface without modifying core logic.

### 2. Data Aggregation Layer

Raw data from exchange adapters flows into the Data Aggregator, which:

- Merges order books from multiple exchanges into a unified view
- Normalizes symbol naming conventions across exchanges
- Deduplicates trades received from multiple sources
- Computes cross-exchange arbitrage spreads in real-time

### 3. Storage Layer

**TimescaleDB** is used for persistent time-series storage:

- Hypertable partitioning by time (7-day chunks)
- Continuous aggregates for pre-computed OHLCV at multiple timeframes
- Compression policies for historical data (10:1 ratio)
- Retention policies with automated data lifecycle management

**Redis** serves as the hot cache and message broker:

- Ticker cache with 100ms TTL for latest prices
- Order book snapshots with sorted sets
- Redis Streams for pub/sub between server instances
- Session storage for WebSocket connection state

### 4. WebSocket Server Layer

The WebSocket server is built on `uWebSockets.js` for maximum throughput:

- Binary MessagePack encoding for 60% bandwidth reduction vs JSON
- Per-topic subscription model (clients subscribe to specific symbols)
- Connection multiplexing: one upstream connection per exchange, fan-out to clients
- Backpressure handling with adaptive sampling for slow clients

### 5. Client Application Layer

The React frontend is organized as a modular panel system:

- **Zustand** for local UI state (panel layout, theme, preferences)
- **React Query** for server state (cached API responses, background refetching)
- **Web Workers** for CPU-intensive tasks (indicator calculations, data transformations)
- **IndexedDB** for offline persistence (chart data, user settings)

---

## Data Flow

```text
Exchange WS --> Adapter --> Aggregator --> Redis PubSub --> WS Server --> Client
                                |
                                v
                          TimescaleDB
                       (async write queue)
```

1. Exchange adapters receive raw WebSocket messages
2. Messages are parsed, normalized, and forwarded to the aggregator
3. The aggregator publishes updates to Redis Streams
4. The WS server subscribes to relevant Redis channels
5. Updates are serialized (MessagePack) and pushed to connected clients
6. Asynchronous write queue persists data to TimescaleDB
---

## WebSocket Protocol

### Connection Lifecycle

1. Client connects with JWT token in query string
2. Server validates token and creates session in Redis
3. Client sends subscribe messages for desired channels
4. Server adds client to topic subscription sets
5. Updates flow until client unsubscribes or disconnects
6. On disconnect, session is cleaned up after a grace period (30s)

### Message Encoding

Two encoding modes are supported:

| Mode | Header Byte | Use Case |
|------|------------|----------|
| JSON | 0x01 | Debugging, low-frequency data |
| MessagePack | 0x02 | Production, high-frequency streams |

MessagePack provides:
- ~60% smaller payload size compared to JSON
- Faster serialization/deserialization (no string parsing)
- Native binary type support for numeric data

### Backpressure Management

When a client cannot keep up with the update rate:

1. Server monitors send buffer size per connection
2. If buffer exceeds threshold (64KB), updates switch to sampled mode
3. In sampled mode, only every Nth update is sent (N adapts dynamically)
4. When buffer drains below threshold, full updates resume
5. Client receives a `sampling_active` flag to display a warning

---

## State Management

### Client-Side State Architecture

```text
WebSocket Messages
       |
       v
Market Store (Zustand)  -->  React Components
       |
       v
IndexedDB (persistence)
```

**Zustand stores** are organized by domain:

- `marketStore` — Real-time prices, order books, trade history
- `chartStore` — Chart configuration, indicators, drawing objects
- `alertStore` — Alert definitions and trigger state
- `settingsStore` — User preferences, layout configuration

**React Query** handles:

- Historical data fetching with stale-while-revalidate
- Portfolio data with background polling
- Market metadata with long cache TTL

---

## Performance Optimizations

### Rendering

- **Canvas rendering** for charts instead of SVG/DOM for 10x performance
- **OffscreenCanvas** in Web Workers for non-blocking chart updates
- **Virtual scrolling** for order book and trade history (only visible rows rendered)
- **RequestAnimationFrame batching** to limit chart redraws to 60fps

### Data Processing

- **Circular buffers** for time-series data to avoid garbage collection pressure
- **Web Workers** for indicator calculations, keeping the main thread free
- **SharedArrayBuffer** for zero-copy data sharing between threads (where supported)
- **Incremental updates** for indicators (only recompute affected range)

### Network

- **MessagePack encoding** reduces WebSocket bandwidth by 60%
- **Delta compression** for order book updates (only changed levels sent)
- **Connection pooling** for REST API calls
- **Service Worker** pre-caches static assets for instant reload

### Memory

- **Eviction policies** for market data stores (configurable max entries)
- **Weak references** for chart instances to allow garbage collection
- **Typed arrays** (Float64Array) for numeric data instead of JS objects
- **Memory profiling** targets: < 150MB for 100 concurrent streams

---

## Scalability

### Horizontal Scaling

- WS server instances are stateless (session state in Redis)
- Load balancer distributes WebSocket connections via sticky sessions
- Redis Streams enable fan-out across multiple server instances
- TimescaleDB supports read replicas for query distribution

### Capacity Planning

| Resource | Per Instance | With 4 Instances |
|----------|-------------|-----------------|
| WebSocket connections | 10,000 | 40,000 |
| Messages/second (inbound) | 50,000 | 200,000 |
| Messages/second (outbound) | 500,000 | 2,000,000 |
| Memory usage | 2GB | 8GB |
| CPU cores | 4 | 16 |

---

**Author:** Cyber_Lord  
**Contact:** Vladimir120307@gmail.com
