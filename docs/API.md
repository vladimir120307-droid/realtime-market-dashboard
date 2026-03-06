# API Documentation

## Overview

The Real-Time Market Dashboard exposes a REST API for data queries and configuration, and a WebSocket API for real-time streaming data.

Base URL: `https://api.yourdomain.com`

## Authentication

All API requests require authentication via Bearer token in the Authorization header.

```
Authorization: Bearer <your-jwt-token>
```

### Obtaining a Token

Send a POST request to `/api/v1/auth/login` with JSON body containing `email` and `password` fields.

**Response:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "expires_in": 86400
}
```

## Rate Limiting

| Tier | Rate Limit | Burst |
|------|-----------|-------|
| Free | 60 req/min | 10 |
| Pro | 600 req/min | 50 |
| Enterprise | 6000 req/min | 200 |

Rate limit headers are included in every response:

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1704067200
```
---

## REST Endpoints

### GET /api/v1/markets

Returns a list of all available markets across connected exchanges.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `exchange` | string | Filter by exchange (optional) |
| `base` | string | Filter by base currency (optional) |
| `quote` | string | Filter by quote currency (optional) |
| `active` | boolean | Filter by active status (optional) |

**Response:**

```json
{
  "data": [
    {
      "symbol": "BTCUSDT",
      "exchange": "binance",
      "base": "BTC",
      "quote": "USDT",
      "active": true,
      "min_order_size": 0.00001,
      "price_precision": 2,
      "quantity_precision": 5
    }
  ],
  "total": 150
}
```

### GET /api/v1/ticker/:symbol

Returns current ticker data for a specific trading pair.

**Response:**

```json
{
  "symbol": "BTCUSDT",
  "price": 43250.50,
  "bid": 43249.80,
  "ask": 43251.20,
  "volume_24h": 28450.123,
  "change_24h": 2.45,
  "high_24h": 43800.00,
  "low_24h": 42100.00,
  "timestamp": 1704067200000
}
```

### GET /api/v1/ohlcv/:symbol

Returns historical OHLCV (candlestick) data.

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `timeframe` | string | `1h` | Candle interval |
| `limit` | integer | 500 | Number of candles (max 5000) |
| `start` | integer | - | Start timestamp in ms |
| `end` | integer | - | End timestamp in ms |

**Response:**

```json
{
  "symbol": "BTCUSDT",
  "timeframe": "1h",
  "data": [
    {
      "timestamp": 1704067200000,
      "open": 43100.00,
      "high": 43350.00,
      "low": 43050.00,
      "close": 43250.50,
      "volume": 1234.567
    }
  ]
}
```
### GET /api/v1/orderbook/:symbol

Returns current order book snapshot.

**Response:**

```json
{
  "symbol": "BTCUSDT",
  "timestamp": 1704067200000,
  "bids": [[43249.80, 1.5], [43249.50, 0.8]],
  "asks": [[43251.20, 2.1], [43251.50, 1.2]]
}
```

### POST /api/v1/alerts

Create a new alert.

**Request Body:**

```json
{
  "symbol": "BTCUSDT",
  "condition": "price_above",
  "value": 45000,
  "channels": ["browser", "telegram"],
  "message": "BTC crossed 45k\!",
  "repeat": false
}
```

**Response (201):**

```json
{
  "id": "alert_abc123",
  "status": "active",
  "created_at": "2024-01-01T00:00:00Z"
}
```

---

## WebSocket API

### Connection

```
ws://api.yourdomain.com/ws/v1/stream?token=<jwt-token>
```

### Subscribe to Channels

```json
{
  "action": "subscribe",
  "channels": [
    { "type": "ticker", "symbol": "BTCUSDT" },
    { "type": "orderbook", "symbol": "ETHUSDT", "depth": 20 },
    { "type": "trades", "symbol": "BTCUSDT" }
  ]
}
```

### Message Formats

#### Ticker Update

```json
{
  "type": "ticker",
  "symbol": "BTCUSDT",
  "price": 43250.50,
  "volume": 1.234,
  "timestamp": 1704067200000
}
```

#### Order Book Update

```json
{
  "type": "orderbook",
  "symbol": "ETHUSDT",
  "bids": [[2250.50, 10.5], [2250.00, 5.2]],
  "asks": [[2251.00, 8.3], [2251.50, 3.1]],
  "timestamp": 1704067200000
}
```

#### Trade Event

```json
{
  "type": "trade",
  "symbol": "BTCUSDT",
  "price": 43250.50,
  "quantity": 0.5,
  "side": "buy",
  "timestamp": 1704067200000
}
```

### Error Handling

All errors follow a consistent format:

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry after 60 seconds.",
    "retry_after": 60
  }
}
```

### HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 429 | Rate Limit Exceeded |
| 500 | Internal Server Error |

---

**Author:** Cyber_Lord  
**Contact:** Vladimir120307@gmail.com
