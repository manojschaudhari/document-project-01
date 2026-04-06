# API Contracts - Cash Equities Trading Suite

---

[🔙 Back to Documentation Index](README.md)

## Overview
This document defines the API contracts for the Cash Equities Trading Suite, covering all major system integrations and service communications. All APIs follow RESTful principles with OpenAPI 3.0 specification and support both JSON and Protocol Buffers formats.

## Authentication & Security
- **Authentication**: OAuth 2.0 with JWT tokens
- **Authorization**: Role-based access control (RBAC)
- **Encryption**: TLS 1.3 for all communications
- **Rate Limiting**: 1000 requests per minute per client
- **API Keys**: HMAC-SHA256 signed requests

## Core Trading APIs

### Order Management API

#### Submit Order
```http
POST /api/v1/orders
Content-Type: application/json
Authorization: Bearer {token}

{
  "orderId": "ORD-2024-001234",
  "clientId": "CL-001",
  "accountId": "ACC-12345",
  "symbol": "AAPL",
  "side": "BUY",
  "orderType": "LIMIT",
  "quantity": 100,
  "price": 150.25,
  "timeInForce": "DAY",
  "destination": "NYSE",
  "algorithm": "VWAP",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Response**:
```json
{
  "orderId": "ORD-2024-001234",
  "status": "ACCEPTED",
  "exchangeOrderId": "EXCH-789012",
  "timestamp": "2024-01-15T10:30:00.123Z",
  "acknowledged": true
}
```

#### Get Order Status
```http
GET /api/v1/orders/{orderId}
Authorization: Bearer {token}
```

**Response**:
```json
{
  "orderId": "ORD-2024-001234",
  "status": "FILLED",
  "side": "BUY",
  "symbol": "AAPL",
  "quantity": 100,
  "executedQuantity": 100,
  "averagePrice": 150.23,
  "executions": [
    {
      "executionId": "EXEC-001",
      "quantity": 50,
      "price": 150.22,
      "timestamp": "2024-01-15T10:30:15Z"
    },
    {
      "executionId": "EXEC-002",
      "quantity": 50,
      "price": 150.24,
      "timestamp": "2024-01-15T10:30:45Z"
    }
  ],
  "lastUpdated": "2024-01-15T10:30:45Z"
}
```

#### Cancel Order
```http
DELETE /api/v1/orders/{orderId}
Authorization: Bearer {token}
```

**Response**:
```json
{
  "orderId": "ORD-2024-001234",
  "status": "CANCELLED",
  "timestamp": "2024-01-15T10:31:00Z",
  "cancelledQuantity": 0
}
```

### Market Data API

#### Get Real-time Quote
```http
GET /api/v1/marketdata/quotes/{symbol}
Authorization: Bearer {token}
```

**Response**:
```json
{
  "symbol": "AAPL",
  "bid": 150.20,
  "ask": 150.25,
  "bidSize": 1000,
  "askSize": 800,
  "last": 150.23,
  "lastSize": 100,
  "volume": 1500000,
  "high": 151.50,
  "low": 149.75,
  "open": 150.00,
  "close": 149.80,
  "timestamp": "2024-01-15T10:30:00Z"
}
```

#### Subscribe to Market Data
```http
POST /api/v1/marketdata/subscribe
Content-Type: application/json
Authorization: Bearer {token}

{
  "symbols": ["AAPL", "GOOGL", "MSFT"],
  "dataTypes": ["QUOTE", "TRADE", "DEPTH"],
  "websocketUrl": "wss://api.tradingplatform.com/v1/marketdata/stream"
}
```

#### Get Historical Data
```http
GET /api/v1/marketdata/history/{symbol}?period=1D&start=2024-01-01&end=2024-01-15
Authorization: Bearer {token}
```

**Response**:
```json
{
  "symbol": "AAPL",
  "data": [
    {
      "date": "2024-01-01",
      "open": 148.50,
      "high": 150.25,
      "low": 147.80,
      "close": 149.75,
      "volume": 2500000
    }
  ]
}
```

## Risk Management APIs

### Position Management API

#### Get Current Positions
```http
GET /api/v1/positions?accountId={accountId}
Authorization: Bearer {token}
```

**Response**:
```json
{
  "accountId": "ACC-12345",
  "positions": [
    {
      "symbol": "AAPL",
      "quantity": 1000,
      "averageCost": 145.50,
      "currentPrice": 150.23,
      "marketValue": 150230.00,
      "unrealizedPnL": 4730.00,
      "dayChange": 850.00
    }
  ],
  "totalMarketValue": 150230.00,
  "totalUnrealizedPnL": 4730.00
}
```

#### Check Limits
```http
POST /api/v1/risk/limits/check
Content-Type: application/json
Authorization: Bearer {token}

{
  "accountId": "ACC-12345",
  "orderId": "ORD-2024-001234",
  "symbol": "AAPL",
  "quantity": 100,
  "side": "BUY"
}
```

**Response**:
```json
{
  "passed": true,
  "checks": [
    {
      "limitType": "POSITION_LIMIT",
      "currentValue": 1000,
      "limitValue": 5000,
      "newValue": 1100,
      "passed": true
    },
    {
      "limitType": "CONCENTRATION_LIMIT",
      "currentValue": 15.5,
      "limitValue": 25.0,
      "newValue": 16.7,
      "passed": true
    }
  ]
}
```

### Compliance API

#### Trade Surveillance Check
```http
POST /api/v1/compliance/surveillance
Content-Type: application/json
Authorization: Bearer {token}

{
  "orderId": "ORD-2024-001234",
  "clientId": "CL-001",
  "symbol": "AAPL",
  "side": "BUY",
  "quantity": 100,
  "price": 150.25,
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Response**:
```json
{
  "passed": true,
  "alerts": [],
  "riskScore": 0.15,
  "checks": [
    {
      "rule": "INSIDER_TRADING",
      "status": "PASS",
      "score": 0.05
    },
    {
      "rule": "MARKET_MANIPULATION",
      "status": "PASS",
      "score": 0.10
    }
  ]
}
```

## Settlement APIs

### Settlement Instructions API

#### Generate Settlement Instructions
```http
POST /api/v1/settlement/instructions
Content-Type: application/json
Authorization: Bearer {token}

{
  "tradeId": "TRD-2024-001234",
  "settlementDate": "2024-01-17",
  "deliveryType": "DVP",
  "clearinghouse": "DTCC"
}
```

**Response**:
```json
{
  "instructionId": "INST-2024-001234",
  "status": "GENERATED",
  "clearinghouseRef": "DTCC-789012",
  "settlementDate": "2024-01-17",
  "deliveryType": "DVP"
}
```

#### Get Settlement Status
```http
GET /api/v1/settlement/status/{instructionId}
Authorization: Bearer {token}
```

**Response**:
```json
{
  "instructionId": "INST-2024-001234",
  "status": "MATCHED",
  "clearinghouseStatus": "PENDING_SETTLEMENT",
  "expectedSettlement": "2024-01-17",
  "lastUpdated": "2024-01-15T16:00:00Z"
}
```

## Reporting APIs

### Trade Confirmation API

#### Generate Trade Confirmation
```http
POST /api/v1/reports/confirmations
Content-Type: application/json
Authorization: Bearer {token}

{
  "tradeId": "TRD-2024-001234",
  "clientId": "CL-001",
  "deliveryMethod": "EMAIL",
  "template": "STANDARD"
}
```

**Response**:
```json
{
  "confirmationId": "CONF-2024-001234",
  "status": "GENERATED",
  "deliveryStatus": "SENT",
  "sentAt": "2024-01-15T10:35:00Z"
}
```

#### Portfolio Statement API
```http
GET /api/v1/reports/portfolio/{accountId}?date=2024-01-15
Authorization: Bearer {token}
```

**Response**:
```json
{
  "accountId": "ACC-12345",
  "statementDate": "2024-01-15",
  "totalValue": 1502300.00,
  "totalPnL": 47300.00,
  "positions": [
    {
      "symbol": "AAPL",
      "quantity": 1000,
      "marketValue": 150230.00,
      "dayPnL": 850.00
    }
  ],
  "transactions": [
    {
      "tradeId": "TRD-2024-001234",
      "symbol": "AAPL",
      "side": "BUY",
      "quantity": 100,
      "price": 150.25,
      "timestamp": "2024-01-15T10:30:00Z"
    }
  ]
}
```

## Integration APIs

### Exchange Connectivity API

#### Connect to Exchange
```http
POST /api/v1/integrations/exchanges/connect
Content-Type: application/json
Authorization: Bearer {token}

{
  "exchange": "NYSE",
  "connectionType": "ORDER_ENTRY",
  "credentials": {
    "username": "trader001",
    "apiKey": "encrypted_key"
  }
}
```

**Response**:
```json
{
  "connectionId": "CONN-NYSE-001",
  "status": "CONNECTED",
  "exchange": "NYSE",
  "connectedAt": "2024-01-15T09:30:00Z"
}
```

#### Get Exchange Status
```http
GET /api/v1/integrations/exchanges/{exchange}/status
Authorization: Bearer {token}
```

**Response**:
```json
{
  "exchange": "NYSE",
  "status": "OPEN",
  "sessionStart": "2024-01-15T09:30:00Z",
  "sessionEnd": "2024-01-15T16:00:00Z",
  "connectionStatus": "CONNECTED",
  "lastMessage": "2024-01-15T10:30:45Z"
}
```

### Clearinghouse Integration API

#### Submit to Clearinghouse
```http
POST /api/v1/integrations/clearinghouses/submit
Content-Type: application/json
Authorization: Bearer {token}

{
  "clearinghouse": "DTCC",
  "trades": [
    {
      "tradeId": "TRD-2024-001234",
      "symbol": "AAPL",
      "quantity": 100,
      "price": 150.25,
      "tradeDate": "2024-01-15"
    }
  ]
}
```

**Response**:
```json
{
  "submissionId": "SUB-2024-001234",
  "status": "ACCEPTED",
  "clearinghouseRef": "DTCC-789012",
  "submittedAt": "2024-01-15T11:00:00Z"
}
```

## WebSocket APIs

### Real-time Market Data Stream
```javascript
// Connect to WebSocket
const ws = new WebSocket('wss://api.tradingplatform.com/v1/stream');

// Subscribe to data
ws.send(JSON.stringify({
  "action": "subscribe",
  "data": {
    "symbols": ["AAPL", "GOOGL"],
    "types": ["QUOTE", "TRADE"]
  }
}));

// Receive data
ws.onmessage = function(event) {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};
```

**Message Format**:
```json
{
  "type": "QUOTE",
  "symbol": "AAPL",
  "bid": 150.20,
  "ask": 150.25,
  "timestamp": "2024-01-15T10:30:00.123Z"
}
```

### Order Status Updates
```json
{
  "type": "ORDER_UPDATE",
  "orderId": "ORD-2024-001234",
  "status": "PARTIALLY_FILLED",
  "executedQuantity": 50,
  "remainingQuantity": 50,
  "timestamp": "2024-01-15T10:30:15Z"
}
```

## Error Handling

### Standard Error Response
```json
{
  "error": {
    "code": "INVALID_ORDER",
    "message": "Order quantity exceeds maximum allowed",
    "details": {
      "field": "quantity",
      "value": 1000000,
      "maximum": 500000
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "REQ-123456"
  }
}
```

### Error Codes
| Code | Description | HTTP Status |
|------|-------------|-------------|
| INVALID_ORDER | Order validation failed | 400 |
| INSUFFICIENT_FUNDS | Insufficient buying power | 400 |
| RISK_LIMIT_EXCEEDED | Risk limit breach | 400 |
| MARKET_CLOSED | Market is closed | 400 |
| UNAUTHORIZED | Invalid authentication | 401 |
| FORBIDDEN | Insufficient permissions | 403 |
| NOT_FOUND | Resource not found | 404 |
| RATE_LIMIT_EXCEEDED | Too many requests | 429 |
| INTERNAL_ERROR | System error | 500 |
| SERVICE_UNAVAILABLE | Service temporarily unavailable | 503 |

## API Versioning

### Version Strategy
- **URL Versioning**: `/api/v1/`, `/api/v2/`
- **Semantic Versioning**: Major.Minor.Patch
- **Backward Compatibility**: Maintain compatibility for at least 12 months
- **Deprecation Notice**: 6 months deprecation period

### Version Headers
```http
API-Version: 1.0
Supported-Versions: 1.0, 1.1, 2.0
Deprecated-Versions: 0.9
```

## Performance Specifications

### Response Time Targets
- **Order Submission**: < 50ms (95th percentile)
- **Market Data**: < 10ms (95th percentile)
- **Position Queries**: < 100ms (95th percentile)
- **Risk Checks**: < 25ms (95th percentile)

### Throughput Targets
- **Orders per Second**: 10,000+
- **Market Data Messages**: 100,000+ per second
- **Concurrent Users**: 5,000+
- **API Requests**: 50,000+ per minute

## Testing & Documentation

### API Testing
- **Unit Tests**: All endpoints with mock data
- **Integration Tests**: End-to-end workflow testing
- **Performance Tests**: Load testing with realistic volumes
- **Security Tests**: Penetration testing and vulnerability scanning

### Documentation
- **OpenAPI Specification**: Complete API specification
- **Interactive Documentation**: Swagger UI for testing
- **Code Examples**: Sample implementations in multiple languages
- **SDK Libraries**: Client libraries for major programming languages

## Monitoring & Observability

### API Metrics
- **Request Volume**: Total requests per endpoint
- **Response Times**: Latency percentiles
- **Error Rates**: Success/failure ratios
- **Authentication**: Token validation metrics

### Health Checks
```http
GET /api/v1/health
```

**Response**:
```json
{
  "status": "HEALTHY",
  "timestamp": "2024-01-15T10:30:00Z",
  "services": {
    "orderEngine": "HEALTHY",
    "marketData": "HEALTHY",
    "riskEngine": "HEALTHY",
    "database": "HEALTHY"
  }
}
```
