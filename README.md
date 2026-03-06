# ⚡ Real-Time Market Dashboard

> High-performance real-time market data visualization platform built with React, TypeScript, and WebSocket streaming.

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat&logo=socketdotio&logoColor=white)
![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=flat&logo=d3dotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

---

## Overview

Real-Time Market Dashboard is a professional-grade financial data visualization platform designed for traders, analysts, and portfolio managers. It provides instant access to market data from multiple exchanges with sub-second update latency, advanced charting capabilities, and comprehensive portfolio analytics.

Built from the ground up for performance, the platform handles thousands of concurrent data streams while maintaining a smooth 60fps rendering experience. The modular architecture allows for easy extension with custom indicators, new exchange integrations, and bespoke visualization components.

### Key Highlights

- **Multi-Exchange Support** — Unified data feed from Binance, Coinbase, Kraken, OKX, and Bybit
- **Sub-50ms Latency** — Binary WebSocket protocol with MessagePack serialization
- **50+ Technical Indicators** — Built-in library with custom indicator builder
- **Portfolio Analytics** — Real-time P&L, risk metrics, and performance attribution
- **Scalable Architecture** — Handles 10,000+ concurrent connections per server instance

---

## 🏗️ Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    Client (React + TypeScript)               │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌───────────┐  │
│  │ Dashboard │  │ Portfolio  │  │  Charts   │  │  Alerts    │  │
│  │  Panels   │  │  Tracker   │  │ (D3/TV)   │  │  Manager   │  │
│  └────┬─────┘  └─────┬─────┘  └────┬─────┘  └─────┬─────┘  │
│       └───────────────┴─────────────┴──────────────┘        │
│                  ┌────┴─────┐                                │
│                  │  State   │  (Zustand + React Query)       │
│                  │  Manager │                                │
│                  └────┬─────┘                                │
└───────────────────────┴─────────────────────────────────────┘
                        │ WebSocket + REST
┌───────────────────────┴─────────────────────────────────────┐
│              Backend (Node.js + Express)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐│
│  │ WS Server│  │REST API  │  │ Data     │  │ Alert        ││
│  │ (uWebS)  │  │          │  │ Aggregator│  │ Engine       ││
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘│
│       └──────────────┴─────────────┴───────────────┘        │
│                 ┌────┴─────┐  ┌────┴─────┐                   │
│                 │  Redis   │  │TimescaleDB│                  │
│                 │  Cache   │  │          │                    │
│                 └──────────┘  └──────────┘                   │
└─────────────────────────────────────────────────────────────┘
                        │
    ┌───────────────────┴───────────────────┐
    │                   │                   │
┌───┴────┐  ┌──────────┴──┐  ┌────────────┴──┐
│Binance │  │  Coinbase    │  │    Kraken     │
│  API   │  │  Pro API     │  │     API       │
└────────┘  └─────────────┘  └───────────────┘
```

The architecture follows a layered approach with clear separation of concerns:

- **Client Layer** — React-based SPA with modular panel system, real-time state management via Zustand, and optimistic UI updates through React Query.
- **Transport Layer** — Dual-protocol communication using WebSocket for streaming data and REST for historical queries and configuration.
- **Backend Layer** — Node.js server handling connection multiplexing, data normalization across exchanges, and alert evaluation.
- **Storage Layer** — TimescaleDB for time-series persistence with hypertable partitioning, Redis for hot cache and pub/sub between server instances.
- **Exchange Layer** — Unified adapter pattern abstracting exchange-specific APIs into a common interface.

For a detailed architecture breakdown, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## ✨ Features

### Market Data
- 📊 **Real-time price streaming** via WebSocket with < 50ms end-to-end latency
- 📈 **TradingView-style candlestick charts** with 20+ timeframes (1s, 5s, 15s, 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1D, 3D, 1W, 1M)
- 📉 **Custom D3.js visualizations**: heatmaps, depth charts, volume profiles, correlation matrices
- 🔄 **Multi-exchange aggregation** — Binance, Coinbase, Kraken, OKX, Bybit with unified order book
- 📋 **Level 2 order book** with real-time depth visualization and trade flow analysis
- 🌊 **Market microstructure tools**: bid-ask spread tracking, trade imbalance indicators, volume-weighted mid price

### Technical Analysis
- 📐 **50+ built-in indicators** including RSI, MACD, Bollinger Bands, Ichimoku Cloud, VWAP, OBV, ATR, Stochastic, Williams %R, CCI, ADX, Parabolic SAR, and more
- 🎨 **Custom indicator builder** with formula editor supporting multi-timeframe references
- 📏 **Drawing tools**: trendlines, horizontal rays, Fibonacci retracements/extensions, channels, pitchforks, Gann fans
- 🔔 **Alert system** with price, indicator, and pattern-based triggers
- 🔍 **Pattern recognition**: head & shoulders, double tops/bottoms, triangles, flags, wedges (experimental)
- 📊 **Multi-chart layouts**: 1x1, 2x1, 2x2, 3x2, custom grid with synchronized crosshairs

### Portfolio Analytics
- 💰 **Real-time P&L tracking** with historical performance charts and equity curves
- 📊 **Asset allocation treemap** with drill-down by exchange, asset class, and sector
- 📈 **Risk metrics**: Sharpe ratio, Sortino ratio, max drawdown, Value-at-Risk (VaR), beta
- 🏦 **Multi-exchange portfolio aggregation** with unified balance view
- 📋 **Trade journal** with automatic tagging, win rate analysis, and R-multiple tracking
- 💹 **Benchmark comparison** against BTC, ETH, SPY, and custom indices

### Alerts & Notifications
- 🔔 **Multi-channel alerts**: browser push, Telegram bot, email, Discord webhook
- ⚡ **Condition builder**: price crosses, indicator thresholds, percentage moves, volume spikes
- 📊 **Alert templates**: pre-built alert configurations for common trading strategies
- 📜 **Alert history** with full audit log and trigger analytics

### Performance & Reliability
- ⚡ **Virtual scrolling** for large datasets (10,000+ rows at 60fps)
- 🧵 **Web Workers** for heavy computations (indicator calculations, data transformations)
- 💾 **IndexedDB** for offline data persistence and instant page reload
- 🗜️ **Binary WebSocket protocol** using MessagePack for 60% bandwidth reduction
- 🔄 **Automatic reconnection** with exponential backoff and state recovery
- 🏎️ **Canvas-based rendering** for charts with GPU acceleration via OffscreenCanvas

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|--------|
| **Frontend** | React 18, TypeScript 5.x | Component architecture, type safety |
| **State** | Zustand + React Query v5 | Client state + server state management |
| **Charts** | TradingView Lightweight Charts, D3.js v7 | Financial charts + custom visualizations |
| **Styling** | TailwindCSS 3.x + Radix UI | Utility-first CSS + accessible primitives |
| **WebSocket** | uWebSockets.js (server), native WS (client) | High-performance bidirectional streaming |
| **Backend** | Node.js 20 LTS, Express 5 | API server, WebSocket gateway |
| **Database** | TimescaleDB 2.x | Time-series data with continuous aggregates |
| **Cache** | Redis 7.x + Redis Streams | Hot cache, pub/sub, stream processing |
| **Search** | Meilisearch | Symbol search, fuzzy matching |
| **Build** | Vite 5, pnpm workspaces | Fast builds, monorepo management |
| **Testing** | Vitest, Playwright, Testing Library | Unit, E2E, component testing |
| **Monitoring** | Prometheus + Grafana | Metrics collection and dashboards |
| **Deploy** | Docker, Nginx, GitHub Actions | Containerization, reverse proxy, CI/CD |

---

## 📸 Screenshots

> Screenshots available upon request. Contact for demo access.

### Dashboard Overview
`[Main dashboard with multi-panel layout showing real-time candlestick charts, order book depth visualization, recent trades feed, and ticker tape — dark theme with customizable color scheme]`

### Multi-Chart Layout
`[2x2 chart grid with synchronized crosshairs showing BTC/USD, ETH/USD, SOL/USD, and BTC dominance — each with independent indicator overlays and timeframe selection]`

### Portfolio Analytics
`[Portfolio performance chart with equity curve, drawdown visualization, asset allocation treemap, and key risk metrics sidebar showing Sharpe ratio, max drawdown, and daily VaR]`

### Order Book Depth
`[Real-time order book heatmap with aggregated depth visualization, bid-ask spread tracker, and volume-weighted price levels with large order highlighting]`

### Custom Indicators
`[Indicator builder interface with formula editor, parameter inputs, real-time preview chart, and indicator library sidebar with categorized built-in indicators]`

### Alert Manager
`[Alert configuration panel with condition builder, notification channel selection, active alerts list with status indicators, and alert history timeline]`

---

## 🚀 Performance Benchmarks

Measured on a standard development machine (Intel i7-12700K, 32GB RAM, Chrome 120).

| Metric | Value | Notes |
|--------|-------|-------|
| WebSocket latency (server to client) | < 50ms | Measured with MessagePack encoding |
| Chart render (1,000 candles) | < 16ms | Canvas-based rendering, single frame |
| Chart render (10,000 candles) | < 45ms | With level-of-detail optimization |
| Initial load (gzipped) | < 200KB | Code-split, lazy-loaded panels |
| Time to Interactive | < 1.5s | With service worker pre-cache |
| Memory usage (100 streams) | < 150MB | With circular buffer management |
| Concurrent WebSocket connections | 10,000+ | Per server instance, tested with k6 |
| Order book updates/second | 5,000+ | Aggregated across all exchanges |
| Indicator calculation (RSI, 1000 points) | < 2ms | In Web Worker thread |
| IndexedDB write throughput | 50,000 records/s | Batched writes with structured cloning |

---

## 📡 API Reference

### REST Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/markets` | List all available markets and trading pairs |
| `GET` | `/api/v1/markets/:exchange` | List markets for a specific exchange |
| `GET` | `/api/v1/ticker/:symbol` | Current ticker data (price, volume, 24h change) |
| `GET` | `/api/v1/tickers` | Bulk ticker data for all tracked symbols |
| `GET` | `/api/v1/ohlcv/:symbol` | Historical OHLCV candlestick data |
| `GET` | `/api/v1/orderbook/:symbol` | Current order book snapshot with depth |
| `GET` | `/api/v1/trades/:symbol` | Recent trades for a symbol |
| `GET` | `/api/v1/indicators/:symbol` | Computed indicator values |
| `POST` | `/api/v1/alerts` | Create a new price/indicator alert |
| `GET` | `/api/v1/alerts` | List active alerts for authenticated user |
| `DELETE` | `/api/v1/alerts/:id` | Delete an alert |
| `GET` | `/api/v1/portfolio` | Portfolio summary with balances |
| `GET` | `/api/v1/portfolio/history` | Historical portfolio value |

### WebSocket

| Channel | Endpoint | Description |
|---------|----------|-------------|
| Stream | `ws://host/ws/v1/stream` | Real-time data stream (ticker, trades, orderbook) |
| Alerts | `ws://host/ws/v1/alerts` | Real-time alert notifications |

For detailed API documentation with request/response examples, see [docs/API.md](docs/API.md).

---

## 📦 Project Structure

```
realtime-market-dashboard/
├── apps/
│   ├── web/                      # React frontend application
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── charts/       # Chart components (candlestick, depth, heatmap)
│   │   │   │   ├── dashboard/    # Dashboard layout and panel system
│   │   │   │   ├── orderbook/    # Order book visualization
│   │   │   │   ├── portfolio/    # Portfolio analytics views
│   │   │   │   ├── alerts/       # Alert management UI
│   │   │   │   └── ui/           # Shared UI primitives (Radix-based)
│   │   │   ├── hooks/
│   │   │   ├── stores/
│   │   │   ├── workers/
│   │   │   ├── services/
│   │   │   ├── utils/
│   │   │   └── types/
│   │   ├── vite.config.ts
│   │   └── package.json
│   └── server/                   # Node.js backend
│       ├── src/
│       │   ├── routes/
│       │   ├── services/
│       │   ├── ws/
│       │   ├── db/
│       │   └── config/
│       └── package.json
├── packages/
│   ├── shared/                   # Shared types, constants, utilities
│   ├── indicators/               # Technical indicators library
│   └── chart-engine/             # Custom chart rendering engine
├── docker/
│   ├── Dockerfile.web
│   ├── Dockerfile.server
│   ├── docker-compose.yml
│   └── nginx.conf
├── .github/workflows/ci.yml
├── config.yaml
├── package.json
├── pnpm-workspace.yaml
└── tsconfig.base.json
```

---

## ⚙️ Configuration

The dashboard supports extensive configuration via environment variables and a YAML config file.

### Exchange Configuration

```yaml
# config.yaml
exchanges:
  binance:
    enabled: true
    pairs: ["BTCUSDT", "ETHUSDT", "SOLUSDT", "BNBUSDT", "XRPUSDT"]
    ws_reconnect_interval: 5000
    rate_limit: 1200
  coinbase:
    enabled: true
    pairs: ["BTC-USD", "ETH-USD", "SOL-USD"]
    ws_reconnect_interval: 5000
  kraken:
    enabled: true
    pairs: ["XBT/USD", "ETH/USD"]
    ws_reconnect_interval: 10000
  okx:
    enabled: false
    pairs: ["BTC-USDT", "ETH-USDT"]
```

### Chart Configuration

```yaml
charts:
  default_timeframe: "1h"
  max_candles: 5000
  theme: "dark"
  grid:
    enabled: true
    color: "rgba(255, 255, 255, 0.05)"
  crosshair:
    mode: "magnet"
  indicators:
    - type: "ema"
      periods: [9, 21, 55]
      colors: ["#f59e0b", "#3b82f6", "#ef4444"]
    - type: "rsi"
      period: 14
      overbought: 70
      oversold: 30
    - type: "bollinger"
      period: 20
      stddev: 2
```

### Alert Configuration

```yaml
alerts:
  max_per_user: 100
  evaluation_interval: 500  # ms
  channels:
    browser:
      enabled: true
    telegram:
      enabled: true
      bot_token: "${TELEGRAM_BOT_TOKEN}"
    email:
      enabled: true
      smtp_host: "${SMTP_HOST}"
    discord:
      enabled: false
      webhook_url: "${DISCORD_WEBHOOK_URL}"
```

### Environment Variables

```bash
# Server
PORT=3001
NODE_ENV=production
LOG_LEVEL=info

# Database
TIMESCALE_URL=postgresql://user:pass@localhost:5432/marketdb
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET=your-secret-key
SESSION_TTL=86400

# Exchange API Keys (optional — for portfolio tracking)
BINANCE_API_KEY=
BINANCE_API_SECRET=
COINBASE_API_KEY=
COINBASE_API_SECRET=
```

---

## 🐳 Deployment

### Docker Compose

```yaml
# docker-compose.yml
version: "3.9"
services:
  web:
    build:
      context: .
      dockerfile: docker/Dockerfile.web
    ports:
      - "3000:80"
    depends_on:
      - server

  server:
    build:
      context: .
      dockerfile: docker/Dockerfile.server
    ports:
      - "3001:3001"
    environment:
      - TIMESCALE_URL=postgresql://market:market@timescaledb:5432/marketdb
      - REDIS_URL=redis://redis:6379
    depends_on:
      - timescaledb
      - redis

  timescaledb:
    image: timescale/timescaledb:latest-pg15
    environment:
      POSTGRES_DB: marketdb
      POSTGRES_USER: market
      POSTGRES_PASSWORD: market
    volumes:
      - tsdb_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  tsdb_data:
  redis_data:
```

---

## 🗺️ Roadmap

- [x] Multi-exchange WebSocket aggregation
- [x] TradingView-style candlestick charts
- [x] 50+ technical indicators
- [x] Real-time order book visualization
- [x] Portfolio tracking and analytics
- [x] Alert system with multi-channel notifications
- [ ] Options chain visualization
- [ ] Futures/perpetuals support with funding rate tracking
- [ ] Social sentiment integration (Twitter/X, Reddit)
- [ ] Mobile-responsive layout with PWA support
- [ ] Backtesting engine with strategy builder
- [ ] ML-based anomaly detection for unusual volume/price action

---

## 🔒 Source Code

This repository serves as the project showcase and documentation hub. The source code is proprietary and not publicly available.

**For demo access, licensing, or collaboration inquiries:**

- 📧 **Email:** Vladimir120307@gmail.com
- 🐙 **GitHub:** [@vladimir120307-droid](https://github.com/vladimir120307-droid)

---

## 📄 License

Copyright © 2024–2025 **Cyber_Lord**. All rights reserved.

This software is proprietary. Unauthorized copying, distribution, or modification is strictly prohibited. See [LICENSE](LICENSE) for details.

---

<p align="center">
  <strong>Built by Cyber_Lord</strong><br>
  <a href="mailto:Vladimir120307@gmail.com">Vladimir120307@gmail.com</a> · <a href="https://github.com/vladimir120307-droid">GitHub</a>
</p>
