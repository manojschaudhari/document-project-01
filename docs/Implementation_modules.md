# Implementation Modules - Cash Equities Trading Suite

---

[🔙 Back to Documentation Index](README.md)

## Overview

This document provides detailed High-Level Design (HLD) and Low-Level Design (LLD) specifications for all modules in the Cash Equities Trading Suite. Each module includes architectural components, data flows, interfaces, and implementation details.

---

## Module 1: Order Management System (OMS)

### High-Level Design (HLD)

#### Purpose
The Order Management System handles the complete lifecycle of trade orders from creation through execution, modification, and cancellation.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Front Office  │    │   Order Engine  │    │  Risk Engine    │
│                 │    │                 │    │                 │
│ • Trading UI    │───▶│ • Order Router  │───▶│ • Pre-Trade     │
│ • Order Entry   │    │ • Order Validator│    │   Checks        │
│ • Portfolio Mgmt│    │ • Execution Mgr │    │ • Limits        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Market Data   │    │   Database      │    │   Exchange      │
│                 │    │                 │    │                 │
│ • Price Feeds   │    │ • Orders        │    │ • Execution     │
│ • Quotes        │    │ • Trades        │    │ • Confirmations │
│ • Depth         │    │ • Positions     │    │ • Status        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Order Entry Service**
   - REST API for order submission
   - WebSocket for real-time updates
   - Order validation and enrichment

2. **Order Routing Engine**
   - Smart order routing algorithms
   - Exchange connectivity management
   - Execution venue selection

3. **Order Management**
   - Order lifecycle management
   - Order modification and cancellation
   - Order book management

4. **Execution Service**
   - Trade execution coordination
   - Fill management
   - Execution reporting

#### Data Flow
1. Order received from client
2. Pre-trade risk validation
3. Order routing to exchange
4. Execution confirmation
5. Position update
6. Client notification

#### External Interfaces
- **Client Applications**: REST API, WebSocket
- **Risk Engine**: Internal API calls
- **Exchange Connectors**: FIX protocol
- **Market Data**: WebSocket feeds
- **Database**: PostgreSQL, Redis

### Low-Level Design (LLD)

#### Class Diagram
```java
// Order Management Core Classes
public class Order {
    private String orderId;
    private String clientId;
    private String symbol;
    private Side side;
    private OrderType orderType;
    private BigDecimal quantity;
    private BigDecimal price;
    private TimeInForce timeInForce;
    private OrderStatus status;
    private LocalDateTime createdTime;
    private LocalDateTime updatedTime;
}

public class OrderValidator {
    public ValidationResult validate(Order order) {
        // Validation logic
    }
    
    private boolean validateQuantity(Order order) {
        return order.getQuantity().compareTo(BigDecimal.ZERO) > 0;
    }
    
    private boolean validatePrice(Order order) {
        return order.getPrice() != null || order.getOrderType() == OrderType.MARKET;
    }
}

public class OrderRouter {
    private List<ExchangeConnector> exchanges;
    
    public ExecutionRoute selectRoute(Order order) {
        // Smart routing logic
        return bestExchange;
    }
}

public class OrderManager {
    private OrderRepository orderRepository;
    private RiskEngine riskEngine;
    private OrderRouter orderRouter;
    
    public OrderResponse submitOrder(Order order) {
        // Order submission flow
    }
}
```

#### API Specification
```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    
    @PostMapping
    public ResponseEntity<OrderResponse> submitOrder(@RequestBody OrderRequest request) {
        // Implementation
    }
    
    @GetMapping("/{orderId}")
    public ResponseEntity<Order> getOrder(@PathVariable String orderId) {
        // Implementation
    }
    
    @DeleteMapping("/{orderId}")
    public ResponseEntity<Void> cancelOrder(@PathVariable String orderId) {
        // Implementation
    }
    
    @PutMapping("/{orderId}")
    public ResponseEntity<Order> modifyOrder(@PathVariable String orderId, 
                                           @RequestBody OrderModificationRequest request) {
        // Implementation
    }
}
```

#### Database Schema
```sql
CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    client_id VARCHAR(50) NOT NULL,
    account_id VARCHAR(50) NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    side VARCHAR(10) NOT NULL,
    order_type VARCHAR(20) NOT NULL,
    quantity DECIMAL(20,8) NOT NULL,
    price DECIMAL(20,8),
    time_in_force VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL,
    INDEX idx_client_id (client_id),
    INDEX idx_symbol (symbol),
    INDEX idx_status (status),
    INDEX idx_created_time (created_time)
);

CREATE TABLE executions (
    execution_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    exchange_execution_id VARCHAR(50),
    quantity DECIMAL(20,8) NOT NULL,
    price DECIMAL(20,8) NOT NULL,
    execution_time TIMESTAMP NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    INDEX idx_order_id (order_id),
    INDEX idx_execution_time (execution_time)
);
```

#### Configuration
```yaml
order_management:
  validation:
    max_order_size: 1000000
    min_order_size: 1
    supported_symbols: ["AAPL", "GOOGL", "MSFT"]
  
  routing:
    default_exchange: "NYSE"
    smart_routing_enabled: true
    latency_threshold_ms: 50
  
  execution:
    timeout_seconds: 30
    retry_attempts: 3
    fill_timeout_seconds: 5
```

---

## Module 2: Risk Management Engine

### High-Level Design (HLD)

#### Purpose
The Risk Management Engine provides real-time risk assessment, position monitoring, and limit enforcement for all trading activities.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Risk Data     │    │   Risk Engine   │    │   Risk Alerts   │
│                 │    │                 │    │                 │
│ • Positions     │───▶│ • Real-time     │───▶│ • Notifications │
│ • Limits        │    │   Calculations  │    │ • Escalations   │
│ • Market Data   │    │ • Limit Checks  │    │ • Reports       │
│ • Client Data   │    │ • Stress Tests  │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   External      │    │   Risk Cache    │    │   Risk Storage  │
│   Systems       │    │                 │    │                 │
│ • Market Data   │    │ • Position Cache│    │ • Risk History  │
│ • Reference     │    │ • Limit Cache   │    │ • Audit Trail   │
│ • Regulatory    │    │ • Alert Cache   │    │ • Reports       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Position Calculation Engine**
   - Real-time position aggregation
   - Multi-asset position calculation
   - Mark-to-market valuation

2. **Limit Management**
   - Real-time limit checking
   - Dynamic limit adjustment
   - Limit breach detection

3. **Risk Analytics**
   - VaR calculations
   - Stress testing
   - Scenario analysis

4. **Alert Management**
   - Real-time alert generation
   - Alert escalation
   - Alert resolution tracking

#### Data Flow
1. Trade execution received
2. Position calculation
3. Limit checking
4. Risk assessment
5. Alert generation (if needed)
6. Risk reporting

#### External Interfaces
- **Order Management**: Risk check requests
- **Market Data**: Price feeds for valuation
- **Compliance**: Risk reports
- **Database**: Risk data storage
- **Alert System**: Alert notifications

### Low-Level Design (LLD)

#### Class Diagram
```java
public class RiskEngine {
    private PositionCalculator positionCalculator;
    private LimitManager limitManager;
    private RiskAnalytics riskAnalytics;
    private AlertManager alertManager;
    
    public RiskCheckResult checkRisk(Order order) {
        // Risk checking logic
    }
}

public class PositionCalculator {
    public Position calculatePosition(String accountId, String symbol) {
        // Position calculation logic
    }
    
    public BigDecimal calculateMarketValue(Position position, BigDecimal marketPrice) {
        return position.getQuantity().multiply(marketPrice);
    }
}

public class LimitManager {
    private Map<String, List<RiskLimit>> limits;
    
    public LimitCheckResult checkLimits(Order order, Position currentPosition) {
        // Limit checking logic
    }
}

public class RiskAnalytics {
    public BigDecimal calculateVaR(Portfolio portfolio, ConfidenceLevel confidence) {
        // VaR calculation logic
    }
    
    public StressTestResult runStressTest(Portfolio portfolio, StressScenario scenario) {
        // Stress testing logic
    }
}
```

#### Risk Check Algorithm
```java
public class RiskCheckAlgorithm {
    
    public RiskCheckResult performRiskCheck(Order order, RiskContext context) {
        RiskCheckResult result = new RiskCheckResult();
        
        // 1. Position Check
        Position currentPosition = positionCalculator.getPosition(
            order.getAccountId(), order.getSymbol());
        Position newPosition = currentPosition.add(order);
        
        // 2. Limit Check
        List<LimitBreach> limitBreaches = limitManager.checkAllLimits(newPosition);
        if (!limitBreaches.isEmpty()) {
            result.setPassed(false);
            result.setLimitBreaches(limitBreaches);
            return result;
        }
        
        // 3. Concentration Check
        BigDecimal concentration = calculateConcentration(newPosition, context);
        if (concentration.compareTo(BigDecimal.valueOf(0.25)) > 0) {
            result.setPassed(false);
            result.addWarning("High concentration: " + concentration + "%");
        }
        
        // 4. Liquidity Check
        LiquidityCheck liquidityCheck = checkLiquidity(order);
        if (!liquidityCheck.isSufficient()) {
            result.setPassed(false);
            result.addWarning("Insufficient liquidity");
        }
        
        result.setPassed(true);
        return result;
    }
}
```

#### Database Schema
```sql
CREATE TABLE risk_limits (
    limit_id VARCHAR(50) PRIMARY KEY,
    account_id VARCHAR(50) NOT NULL,
    limit_type VARCHAR(50) NOT NULL,
    limit_value DECIMAL(20,8) NOT NULL,
    current_utilization DECIMAL(20,8) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL,
    INDEX idx_account_id (account_id),
    INDEX idx_limit_type (limit_type)
);

CREATE TABLE positions (
    position_id VARCHAR(50) PRIMARY KEY,
    account_id VARCHAR(50) NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    quantity DECIMAL(20,8) NOT NULL,
    average_cost DECIMAL(20,8) NOT NULL,
    market_price DECIMAL(20,8),
    market_value DECIMAL(20,8),
    unrealized_pnl DECIMAL(20,8),
    as_of_date DATE NOT NULL,
    INDEX idx_account_id (account_id),
    INDEX idx_symbol (symbol),
    INDEX idx_as_of_date (as_of_date)
);

CREATE TABLE risk_alerts (
    alert_id VARCHAR(50) PRIMARY KEY,
    account_id VARCHAR(50) NOT NULL,
    alert_type VARCHAR(50) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    message TEXT NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_time TIMESTAMP NOT NULL,
    resolved_time TIMESTAMP,
    INDEX idx_account_id (account_id),
    INDEX idx_status (status),
    INDEX idx_created_time (created_time)
);
```

---

## Module 3: Settlement Engine

### High-Level Design (HLD)

#### Purpose
The Settlement Engine manages the post-trade settlement process, including instruction generation, clearinghouse integration, and settlement status tracking.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Trade Capture  │    │   Settlement    │    │   Clearinghouse │
│                 │    │   Engine        │    │   Integration   │
│ • Trade Data    │───▶│                 │───▶│                 │
│ • Execution     │    │ • Instruction   │    │ • DTCC          │
│ • Confirmations │    │   Generation    │    │ • Euroclear     │
│ • Positions     │    │ • Matching       │    │ • National      │
└─────────────────┘    │ • Status Track   │    │   Clearing      │
         │             └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Corporate     │    │   Settlement    │    │   Reconciliation│
│   Actions       │    │   Database      │    │   Engine        │
│                 │    │                 │    │                 │
│ • Events        │    │ • Instructions  │    │ • Trade Matching │
│ • Elections     │    │ • Status        │    │ • Position Rec  │
│ • Processing    │    │ • History       │    │ • Cash Rec      │
│ • Notifications │    │ • Audit Trail   │    │ • Break Mgmt    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Instruction Generator**
   - Settlement instruction creation
   - Instruction validation
   - Instruction formatting

2. **Clearinghouse Interface**
   - Multiple clearinghouse connectivity
   - Protocol adapters
   - Message transformation

3. **Settlement Tracking**
   - Real-time status monitoring
   - Exception handling
   - Status reporting

4. **Corporate Actions Processor**
   - Event capture
   - Client election management
   - Automated processing

#### Data Flow
1. Trade execution received
2. Settlement instruction generated
3. Instruction sent to clearinghouse
4. Settlement status tracked
5. Reconciliation performed
6. Client notified

#### External Interfaces
- **Trade Capture**: Trade data feeds
- **Clearinghouses**: Settlement protocols
- **Corporate Actions**: Event feeds
- **Reconciliation**: Matching services
- **Database**: Settlement data storage

### Low-Level Design (LLD)

#### Class Diagram
```java
public class SettlementEngine {
    private InstructionGenerator instructionGenerator;
    private ClearinghouseManager clearinghouseManager;
    private SettlementTracker settlementTracker;
    private CorporateActionsProcessor corporateActionsProcessor;
    
    public SettlementResult processSettlement(Trade trade) {
        // Settlement processing logic
    }
}

public class InstructionGenerator {
    public SettlementInstruction generateInstruction(Trade trade) {
        SettlementInstruction instruction = new SettlementInstruction();
        instruction.setTradeId(trade.getTradeId());
        instruction.setSymbol(trade.getSymbol());
        instruction.setQuantity(trade.getQuantity());
        instruction.setSettlementDate(calculateSettlementDate(trade));
        instruction.setDeliveryType(DeliveryType.DVP);
        return instruction;
    }
}

public class ClearinghouseManager {
    private Map<String, ClearinghouseConnector> connectors;
    
    public SubmissionResult submitInstruction(SettlementInstruction instruction, 
                                           String clearinghouse) {
        ClearinghouseConnector connector = connectors.get(clearinghouse);
        return connector.submit(instruction);
    }
}

public class SettlementTracker {
    public SettlementStatus trackStatus(String instructionId) {
        // Status tracking logic
    }
}
```

#### Settlement Algorithm
```java
public class SettlementAlgorithm {
    
    public SettlementProcessResult processTradeSettlement(Trade trade) {
        SettlementProcessResult result = new SettlementProcessResult();
        
        try {
            // 1. Generate Settlement Instruction
            SettlementInstruction instruction = instructionGenerator.generateInstruction(trade);
            
            // 2. Validate Instruction
            ValidationResult validation = validateInstruction(instruction);
            if (!validation.isValid()) {
                result.setSuccess(false);
                result.setErrors(validation.getErrors());
                return result;
            }
            
            // 3. Select Clearinghouse
            String clearinghouse = selectClearinghouse(trade);
            
            // 4. Submit to Clearinghouse
            SubmissionResult submission = clearinghouseManager.submitInstruction(
                instruction, clearinghouse);
            
            if (!submission.isSuccess()) {
                result.setSuccess(false);
                result.setErrors(submission.getErrors());
                return result;
            }
            
            // 5. Track Settlement
            SettlementStatus status = settlementTracker.trackStatus(instruction.getId());
            
            // 6. Update Database
            settlementRepository.saveInstruction(instruction);
            settlementRepository.saveStatus(status);
            
            result.setSuccess(true);
            result.setInstructionId(instruction.getId());
            result.setSettlementId(submission.getSettlementId());
            
        } catch (Exception e) {
            result.setSuccess(false);
            result.addError("Settlement processing failed: " + e.getMessage());
        }
        
        return result;
    }
}
```

#### Database Schema
```sql
CREATE TABLE settlement_instructions (
    instruction_id VARCHAR(50) PRIMARY KEY,
    trade_id VARCHAR(50) NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    quantity DECIMAL(20,8) NOT NULL,
    settlement_date DATE NOT NULL,
    delivery_type VARCHAR(20) NOT NULL,
    clearinghouse VARCHAR(50) NOT NULL,
    clearinghouse_ref VARCHAR(50),
    status VARCHAR(20) NOT NULL,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL,
    FOREIGN KEY (trade_id) REFERENCES trades(trade_id),
    INDEX idx_trade_id (trade_id),
    INDEX idx_settlement_date (settlement_date),
    INDEX idx_status (status)
);

CREATE TABLE settlement_status (
    status_id VARCHAR(50) PRIMARY KEY,
    instruction_id VARCHAR(50) NOT NULL,
    clearinghouse_status VARCHAR(50) NOT NULL,
    internal_status VARCHAR(50) NOT NULL,
    status_time TIMESTAMP NOT NULL,
    notes TEXT,
    FOREIGN KEY (instruction_id) REFERENCES settlement_instructions(instruction_id),
    INDEX idx_instruction_id (instruction_id),
    INDEX idx_status_time (status_time)
);

CREATE TABLE corporate_actions (
    action_id VARCHAR(50) PRIMARY KEY,
    symbol VARCHAR(20) NOT NULL,
    action_type VARCHAR(50) NOT NULL,
    ex_date DATE NOT NULL,
    record_date DATE NOT NULL,
    payable_date DATE,
    description TEXT,
    status VARCHAR(20) NOT NULL,
    created_time TIMESTAMP NOT NULL,
    INDEX idx_symbol (symbol),
    INDEX idx_ex_date (ex_date),
    INDEX idx_status (status)
);
```

---

## Module 4: Market Data Engine

### High-Level Design (HLD)

#### Purpose
The Market Data Engine provides real-time and historical market data feeds to all trading systems with high performance and reliability.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Data Sources  │    │   Market Data   │    │   Data Consumers│
│                 │    │   Engine        │    │                 │
│ • Exchanges     │───▶│                 │───▶│ • Trading UI    │
│ • Vendors       │    │ • Ingestion     │    │ • Risk Engine   │
│ • Feeds         │    │ • Normalization │    │ • Analytics     │
│ • APIs          │    │ • Distribution  │    │ • Historical    │
└─────────────────┘    │ • Storage       │    │ • Reports       │
         │             └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Data Quality  │    │   Data Cache    │    │   Monitoring    │
│                 │    │                 │    │                 │
│ • Validation    │    │ • Redis Cache   │    │ • Latency       │
│ • Cleansing     │    │ • Memory Store  │    │ • Throughput    │
│ • Enrichment    │    │ • Hot Data      │    │ • Gaps          │
│ • Alerts        │    │ • Session Data  │    │ • Health        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Data Ingestion**
   - Multi-protocol data ingestion
   - Real-time feed processing
   - Data validation and cleansing

2. **Normalization Engine**
   - Data format standardization
   - Symbol mapping
   - Price and quote normalization

3. **Distribution Layer**
   - WebSocket streaming
   - REST API access
   - Message queue publishing

4. **Storage Layer**
   - Real-time cache (Redis)
   - Historical database (InfluxDB)
   - Reference data (PostgreSQL)

#### Data Flow
1. Market data received from sources
2. Data validation and cleansing
3. Normalization and enrichment
4. Real-time distribution
5. Historical storage
6. Quality monitoring

#### External Interfaces
- **Data Sources**: FIX, WebSocket, HTTP APIs
- **Consumers**: WebSocket, REST API, Message Queues
- **Storage**: Redis, InfluxDB, PostgreSQL
- **Monitoring**: Metrics collection, alerting

### Low-Level Design (LLD)

#### Class Diagram
```java
public class MarketDataEngine {
    private List<DataIngestor> ingestors;
    private NormalizationEngine normalizer;
    private DistributionManager distributor;
    private StorageManager storageManager;
    
    public void start() {
        // Start all components
    }
}

public class DataIngestor {
    private DataSource dataSource;
    private DataValidator validator;
    
    public void startIngestion() {
        // Data ingestion logic
    }
    
    public void processRawData(RawMarketData data) {
        if (validator.validate(data)) {
            normalizedData = normalizer.normalize(data);
            distributor.publish(normalizedData);
            storageManager.store(normalizedData);
        }
    }
}

public class NormalizationEngine {
    private SymbolMapper symbolMapper;
    
    public NormalizedMarketData normalize(RawMarketData rawData) {
        NormalizedMarketData normalized = new NormalizedMarketData();
        normalized.setSymbol(symbolMapper.mapSymbol(rawData.getSymbol()));
        normalized.setBid(rawData.getBid());
        normalized.setAsk(rawData.getAsk());
        normalized.setTimestamp(rawData.getTimestamp());
        return normalized;
    }
}

public class DistributionManager {
    private WebSocketManager webSocketManager;
    private MessageQueuePublisher queuePublisher;
    
    public void publish(NormalizedMarketData data) {
        webSocketManager.broadcast(data);
        queuePublisher.publish(data);
    }
}
```

#### WebSocket Handler
```java
@Component
public class MarketDataWebSocketHandler {
    
    private final MarketDataEngine marketDataEngine;
    private final Map<String, WebSocketSession> sessions = new ConcurrentHashMap<>();
    
    @EventListener
    public void handleMarketDataUpdate(MarketDataUpdateEvent event) {
        NormalizedMarketData data = event.getData();
        String message = JsonUtils.toJson(data);
        
        sessions.values().forEach(session -> {
            if (isSubscribed(session, data.getSymbol())) {
                try {
                    session.sendMessage(new TextMessage(message));
                } catch (IOException e) {
                    log.error("Failed to send market data to session: " + session.getId(), e);
                }
            }
        });
    }
    
    public void subscribe(WebSocketSession session, List<String> symbols) {
        session.getAttributes().put("subscriptions", symbols);
    }
    
    private boolean isSubscribed(WebSocketSession session, String symbol) {
        List<String> subscriptions = (List<String>) session.getAttributes().get("subscriptions");
        return subscriptions != null && subscriptions.contains(symbol);
    }
}
```

#### Database Schema
```sql
-- Reference Data
CREATE TABLE securities (
    symbol VARCHAR(20) PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    exchange VARCHAR(20) NOT NULL,
    sector VARCHAR(50),
    industry VARCHAR(50),
    market_cap DECIMAL(20,2),
    is_active BOOLEAN DEFAULT TRUE,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL
);

-- Historical Market Data (Time Series)
CREATE TABLE market_data_quotes (
    timestamp TIMESTAMP NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    bid DECIMAL(20,8),
    ask DECIMAL(20,8),
    bid_size BIGINT,
    ask_size BIGINT,
    last DECIMAL(20,8),
    last_size BIGINT,
    volume BIGINT,
    PRIMARY KEY (timestamp, symbol)
);

-- Market Data Status
CREATE TABLE market_data_status (
    feed_id VARCHAR(50) PRIMARY KEY,
    feed_name VARCHAR(100) NOT NULL,
    status VARCHAR(20) NOT NULL,
    last_message_time TIMESTAMP,
    message_count BIGINT DEFAULT 0,
    error_count BIGINT DEFAULT 0,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL
);
```

#### Configuration
```yaml
market_data:
  ingestion:
    feeds:
      - name: "NYSE"
        protocol: "FIX"
        host: "fix.nyse.com"
        port: 443
        username: "${NYSE_USER}"
        password: "${NYSE_PASS}"
      - name: "BLOOMBERG"
        protocol: "WEBSOCKET"
        url: "wss://api.bloomberg.com/marketdata"
        api_key: "${BLOOMBERG_API_KEY}"
  
  normalization:
    symbol_mapping:
      "AAPL.N": "AAPL"
      "GOOGL.N": "GOOGL"
      "MSFT.N": "MSFT"
  
  distribution:
    websocket:
      max_connections: 10000
      message_rate_limit: 1000
    redis:
      host: "redis-cluster"
      port: 6379
      ttl_seconds: 3600
```

---

## Module 5: Compliance Engine

### High-Level Design (HLD)

#### Purpose
The Compliance Engine ensures regulatory compliance through automated rule checking, trade surveillance, and audit trail management.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Trade Data    │    │   Compliance    │    │   Regulatory    │
│                 │    │   Engine        │    │   Reporting     │
│ • Orders        │───▶│                 │───▶│                 │
│ • Trades        │    │ • Rule Engine   │    │ • SEC Reports   │
│ • Positions     │    │ • Surveillance  │    │ • ESMA Reports  │
│ • Market Data   │    │ • Alert Mgmt     │    │ • Audit Trails  │
└─────────────────┘    │ • Audit Trail   │    │ • Compliance    │
         │             └─────────────────┘    │   Status        │
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Compliance    │    │   Rule Storage  │    │   Alert System  │
│   Rules         │    │                 │    │                 │
│                 │    │ • Rule Config   │    │ • Notifications │
│ • Market Abuse  │    │ • Thresholds    │    │ • Escalations   │
│ • Insider       │    │ • Patterns      │    │ • Workflows     │
│ • Manipulation  │    │ • Exceptions    │    │ • Resolutions   │
│ • Reporting     │    │ • Updates       │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Rule Engine**
   - Real-time rule evaluation
   - Configurable rule sets
   - Exception handling

2. **Trade Surveillance**
   - Pattern detection
   - Anomaly identification
   - Market abuse detection

3. **Audit Trail Manager**
   - Comprehensive logging
   - Immutable records
   - Query and reporting

4. **Regulatory Reporting**
   - Automated report generation
   - Multiple format support
   - Scheduled submissions

#### Data Flow
1. Trade data received
2. Rule engine evaluation
3. Surveillance analysis
4. Alert generation (if needed)
5. Audit trail update
6. Regulatory reporting

#### External Interfaces
- **Trading Systems**: Trade data feeds
- **Rule Repository**: Rule configurations
- **Regulatory Systems**: Report submissions
- **Alert System**: Alert notifications
- **Database**: Compliance data storage

### Low-Level Design (LLD)

#### Class Diagram
```java
public class ComplianceEngine {
    private RuleEngine ruleEngine;
    private TradeSurveillance surveillance;
    private AuditTrailManager auditManager;
    private RegulatoryReporter reporter;
    
    public ComplianceResult checkCompliance(Trade trade) {
        // Compliance checking logic
    }
}

public class RuleEngine {
    private List<ComplianceRule> rules;
    
    public RuleEvaluationResult evaluateRules(Trade trade) {
        List<RuleViolation> violations = new ArrayList<>();
        
        for (ComplianceRule rule : rules) {
            if (rule.isApplicable(trade)) {
                RuleResult result = rule.evaluate(trade);
                if (!result.isCompliant()) {
                    violations.add(new RuleViolation(rule.getId(), result.getMessage()));
                }
            }
        }
        
        return new RuleEvaluationResult(violations.isEmpty(), violations);
    }
}

public class TradeSurveillance {
    private List<SurveillanceRule> surveillanceRules;
    
    public SurveillanceResult analyzeTrade(Trade trade, MarketContext context) {
        // Surveillance analysis logic
    }
    
    public List<SuspiciousPattern> detectPatterns(List<Trade> trades) {
        // Pattern detection logic
    }
}

public class AuditTrailManager {
    public void logActivity(ComplianceEvent event) {
        // Audit logging logic
    }
    
    public List<AuditRecord> getAuditTrail(String tradeId) {
        // Audit retrieval logic
    }
}
```

#### Rule Engine Implementation
```java
public class MarketAbuseRule implements ComplianceRule {
    
    @Override
    public boolean isApplicable(Trade trade) {
        return trade.getQuantity().compareTo(BigDecimal.valueOf(10000)) > 0;
    }
    
    @Override
    public RuleResult evaluate(Trade trade) {
        RuleResult result = new RuleResult();
        
        // Check for unusual trading patterns
        if (isUnusualPattern(trade)) {
            result.setCompliant(false);
            result.setMessage("Unusual trading pattern detected");
            result.setSeverity(Severity.HIGH);
        } else {
            result.setCompliant(true);
        }
        
        return result;
    }
    
    private boolean isUnusualPattern(Trade trade) {
        // Pattern detection logic
        return false;
    }
}

public class InsiderTradingRule implements ComplianceRule {
    
    @Override
    public RuleResult evaluate(Trade trade) {
        RuleResult result = new RuleResult();
        
        // Check for insider trading indicators
        if (hasInsiderIndicators(trade)) {
            result.setCompliant(false);
            result.setMessage("Potential insider trading detected");
            result.setSeverity(Severity.CRITICAL);
        } else {
            result.setCompliant(true);
        }
        
        return result;
    }
    
    private boolean hasInsiderIndicators(Trade trade) {
        // Insider trading detection logic
        return false;
    }
}
```

#### Database Schema
```sql
CREATE TABLE compliance_rules (
    rule_id VARCHAR(50) PRIMARY KEY,
    rule_name VARCHAR(200) NOT NULL,
    rule_type VARCHAR(50) NOT NULL,
    description TEXT,
    configuration JSON,
    is_active BOOLEAN DEFAULT TRUE,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL
);

CREATE TABLE compliance_violations (
    violation_id VARCHAR(50) PRIMARY KEY,
    rule_id VARCHAR(50) NOT NULL,
    trade_id VARCHAR(50),
    account_id VARCHAR(50) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    description TEXT NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_time TIMESTAMP NOT NULL,
    resolved_time TIMESTAMP,
    FOREIGN KEY (rule_id) REFERENCES compliance_rules(rule_id),
    INDEX idx_trade_id (trade_id),
    INDEX idx_account_id (account_id),
    INDEX idx_severity (severity),
    INDEX idx_status (status)
);

CREATE TABLE audit_trail (
    audit_id VARCHAR(50) PRIMARY KEY,
    event_type VARCHAR(50) NOT NULL,
    entity_type VARCHAR(50) NOT NULL,
    entity_id VARCHAR(50) NOT NULL,
    user_id VARCHAR(50),
    action VARCHAR(100) NOT NULL,
    old_values JSON,
    new_values JSON,
    timestamp TIMESTAMP NOT NULL,
    INDEX idx_entity (entity_type, entity_id),
    INDEX idx_timestamp (timestamp),
    INDEX idx_user_id (user_id)
);
```

---

## Module 6: Reporting Engine

### High-Level Design (HLD)

#### Purpose
The Reporting Engine generates comprehensive reports for clients, management, and regulatory authorities with real-time and historical data analysis.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Data Sources  │    │   Reporting     │    │   Report Output │
│                 │    │   Engine        │    │                 │
│ • Trading Data  │───▶│                 │───▶│ • PDF Reports   │
│ • Position Data│    │ • Data Aggregator│    │ • Excel Reports │
│ • Market Data   │    │ • Calculator    │    │ • HTML Reports  │
│ • Client Data   │    │ • Formatter     │    │ • JSON Data     │
└─────────────────┘    │ • Scheduler     │    │ • Email         │
         │             └─────────────────┘    │ • API           │
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Report        │    │   Template      │    │   Distribution  │
│   Definitions   │    │   Engine        │    │                 │
│                 │    │                 │    │ • Email Service │
│ • Report Types  │    │ • Templates     │    │ • File Storage  │
│ • Calculations  │    │ • Layouts       │    │ • Client Portal │
│ • Formats       │    │ • Styles        │    │ • API Endpoints │
│ • Schedules     │    │ • Localization  │    │ • Notifications │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Data Aggregator**
   - Multi-source data collection
   - Real-time data processing
   - Historical data analysis

2. **Calculation Engine**
   - Performance calculations
   - Risk metrics
   - Portfolio analytics

3. **Template Engine**
   - Report template management
   - Dynamic content generation
   - Multi-format support

4. **Distribution Manager**
   - Multi-channel delivery
   - Scheduling
   - Client preferences

#### Data Flow
1. Report request received
2. Data collection from sources
3. Calculations and aggregations
4. Template application
5. Format generation
6. Distribution to recipients

#### External Interfaces
- **Data Sources**: Database APIs, Web Services
- **Template Engine**: Template repository
- **Distribution**: Email, File systems, APIs
- **Clients**: Client portal, Email, API

### Low-Level Design (LLD)

#### Class Diagram
```java
public class ReportingEngine {
    private DataAggregator dataAggregator;
    private CalculationEngine calculationEngine;
    private TemplateEngine templateEngine;
    private DistributionManager distributionManager;
    
    public ReportResult generateReport(ReportRequest request) {
        // Report generation logic
    }
}

public class DataAggregator {
    public ReportData collectData(ReportRequest request) {
        ReportData data = new ReportData();
        
        // Collect trading data
        if (request.includesTradingData()) {
            data.setTradingData(tradingDataService.getData(request.getTimeRange()));
        }
        
        // Collect position data
        if (request.includesPositionData()) {
            data.setPositionData(positionService.getData(request.getAccountIds()));
        }
        
        // Collect market data
        if (request.includesMarketData()) {
            data.setMarketData(marketDataService.getData(request.getSymbols()));
        }
        
        return data;
    }
}

public class CalculationEngine {
    public PerformanceMetrics calculatePerformance(ReportData data) {
        PerformanceMetrics metrics = new PerformanceMetrics();
        
        // Calculate returns
        metrics.setTotalReturn(calculateTotalReturn(data));
        metrics.setAnnualizedReturn(calculateAnnualizedReturn(data));
        
        // Calculate risk metrics
        metrics.setVolatility(calculateVolatility(data));
        metrics.setSharpeRatio(calculateSharpeRatio(data));
        
        return metrics;
    }
}

public class TemplateEngine {
    public GeneratedReport generateReport(ReportData data, ReportTemplate template) {
        // Template processing logic
        return GeneratedReport.builder()
            .content(processTemplate(template, data))
            .format(template.getFormat())
            .metadata(template.getMetadata())
            .build();
    }
}
```

#### Report Generation Algorithm
```java
public class ReportGenerationAlgorithm {
    
    public ReportResult generateReport(ReportRequest request) {
        ReportResult result = new ReportResult();
        
        try {
            // 1. Validate Request
            ValidationResult validation = validateRequest(request);
            if (!validation.isValid()) {
                result.setSuccess(false);
                result.setErrors(validation.getErrors());
                return result;
            }
            
            // 2. Collect Data
            ReportData data = dataAggregator.collectData(request);
            
            // 3. Perform Calculations
            CalculatedMetrics metrics = calculationEngine.calculateMetrics(data, request.getMetrics());
            
            // 4. Get Template
            ReportTemplate template = templateService.getTemplate(request.getTemplateId());
            
            // 5. Generate Report
            GeneratedReport report = templateEngine.generateReport(data, template, metrics);
            
            // 6. Format Output
            FormattedReport formattedReport = formatReport(report, request.getFormat());
            
            // 7. Distribute
            if (request.isDistribute()) {
                distributionManager.distribute(formattedReport, request.getRecipients());
            }
            
            result.setSuccess(true);
            result.setReport(formattedReport);
            
        } catch (Exception e) {
            result.setSuccess(false);
            result.addError("Report generation failed: " + e.getMessage());
        }
        
        return result;
    }
}
```

#### Database Schema
```sql
CREATE TABLE report_definitions (
    report_id VARCHAR(50) PRIMARY KEY,
    report_name VARCHAR(200) NOT NULL,
    report_type VARCHAR(50) NOT NULL,
    template_id VARCHAR(50),
    schedule_expression VARCHAR(100),
    parameters JSON,
    is_active BOOLEAN DEFAULT TRUE,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL
);

CREATE TABLE report_templates (
    template_id VARCHAR(50) PRIMARY KEY,
    template_name VARCHAR(200) NOT NULL,
    template_type VARCHAR(50) NOT NULL,
    content TEXT NOT NULL,
    format VARCHAR(20) NOT NULL,
    style_config JSON,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL
);

CREATE TABLE report_instances (
    instance_id VARCHAR(50) PRIMARY KEY,
    report_id VARCHAR(50) NOT NULL,
    generated_time TIMESTAMP NOT NULL,
    parameters JSON,
    file_path VARCHAR(500),
    file_size BIGINT,
    status VARCHAR(20) NOT NULL,
    error_message TEXT,
    FOREIGN KEY (report_id) REFERENCES report_definitions(report_id),
    INDEX idx_report_id (report_id),
    INDEX idx_generated_time (generated_time),
    INDEX idx_status (status)
);
```

---

## Module 7: Notification Service

### High-Level Design (HLD)

#### Purpose
The Notification Service manages multi-channel communications including trade confirmations, alerts, and client communications.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Event Sources  │    │   Notification  │    │   Delivery      │
│                 │    │   Service       │    │   Channels      │
│ • Trading System│───▶│                 │───▶│                 │
│ • Risk Engine   │    │ • Event Processor│    │ • Email         │
│ • Compliance    │    │ • Template Engine│    │ • SMS           │
│ • Settlement    │    │ • Queue Manager  │    │ • Push          │
│ • Reports       │    │ • Rate Limiter   │    │ • Webhook       │
└─────────────────┘    │ • Tracker       │    │ • Client Portal │
         │             └─────────────────┘    │ • In-App        │
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Notification  │    │   Template      │    │   Delivery      │
│   Templates     │    │   Storage       │    │   Analytics     │
│                 │    │                 │    │                 │
│ • Email Templates│    │ • Templates     │    │ • Delivery Rates │
│ • SMS Templates │    │ • Versions      │    │ • Open Rates    │
│ • Push Templates│    │ • Localization  │    │ • Click Rates   │
│ • Content       │    │ • Assets        │    │ • Bounces      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Event Processor**
   - Event ingestion
   - Event routing
   - Priority handling

2. **Template Engine**
   - Multi-format templates
   - Dynamic content
   - Localization

3. **Queue Manager**
   - Message queuing
   - Priority queues
   - Retry logic

4. **Delivery Manager**
   - Multi-channel delivery
   - Rate limiting
   - Delivery tracking

#### Data Flow
1. Event received from source
2. Event processed and routed
3. Template applied
4. Queued for delivery
5. Delivered through channels
6. Delivery tracked

#### External Interfaces
- **Event Sources**: Trading systems, Risk engine
- **Delivery Channels**: Email, SMS, Push APIs
- **Template Storage**: Template repository
- **Analytics**: Delivery metrics

### Low-Level Design (LLD)

#### Class Diagram
```java
public class NotificationService {
    private EventProcessor eventProcessor;
    private TemplateEngine templateEngine;
    private QueueManager queueManager;
    private DeliveryManager deliveryManager;
    
    public void processEvent(NotificationEvent event) {
        // Event processing logic
    }
}

public class EventProcessor {
    public void processEvent(NotificationEvent event) {
        // Determine notification type and priority
        NotificationType type = determineNotificationType(event);
        Priority priority = determinePriority(event);
        
        // Get recipients
        List<Recipient> recipients = getRecipients(event);
        
        // Apply template
        NotificationContent content = templateEngine.applyTemplate(type, event);
        
        // Queue for delivery
        NotificationMessage message = new NotificationMessage(type, content, recipients, priority);
        queueManager.enqueue(message);
    }
}

public class DeliveryManager {
    private Map<ChannelType, ChannelConnector> connectors;
    
    public DeliveryResult deliver(NotificationMessage message) {
        List<DeliveryResult> results = new ArrayList<>();
        
        for (Recipient recipient : message.getRecipients()) {
            for (ChannelType channel : recipient.getPreferredChannels()) {
                ChannelConnector connector = connectors.get(channel);
                DeliveryResult result = connector.deliver(message.getContent(), recipient);
                results.add(result);
            }
        }
        
        return aggregateResults(results);
    }
}

public class EmailConnector implements ChannelConnector {
    private EmailService emailService;
    
    @Override
    public DeliveryResult deliver(NotificationContent content, Recipient recipient) {
        try {
            EmailMessage email = EmailMessage.builder()
                .to(recipient.getEmail())
                .subject(content.getSubject())
                .body(content.getBody())
                .html(content.isHtml())
                .build();
            
            emailService.send(email);
            
            return DeliveryResult.success();
        } catch (Exception e) {
            return DeliveryResult.failure(e.getMessage());
        }
    }
}
```

#### Template Engine Implementation
```java
public class TemplateEngine {
    
    public NotificationContent applyTemplate(NotificationType type, NotificationEvent event) {
        Template template = getTemplate(type);
        
        Map<String, Object> context = buildContext(event);
        
        String subject = processTemplate(template.getSubjectTemplate(), context);
        String body = processTemplate(template.getBodyTemplate(), context);
        
        return NotificationContent.builder()
            .subject(subject)
            .body(body)
            .html(template.isHtml())
            .build();
    }
    
    private String processTemplate(String template, Map<String, Object> context) {
        // Template processing logic (e.g., using Thymeleaf, FreeMarker)
        return templateEngine.process(template, context);
    }
    
    private Map<String, Object> buildContext(NotificationEvent event) {
        Map<String, Object> context = new HashMap<>();
        
        if (event instanceof TradeExecutionEvent) {
            TradeExecutionEvent tradeEvent = (TradeExecutionEvent) event;
            context.put("trade", tradeEvent.getTrade());
            context.put("account", tradeEvent.getAccount());
            context.put("timestamp", tradeEvent.getTimestamp());
        }
        
        return context;
    }
}
```

#### Database Schema
```sql
CREATE TABLE notification_templates (
    template_id VARCHAR(50) PRIMARY KEY,
    template_name VARCHAR(200) NOT NULL,
    notification_type VARCHAR(50) NOT NULL,
    channel_type VARCHAR(20) NOT NULL,
    subject_template TEXT,
    body_template TEXT NOT NULL,
    is_html BOOLEAN DEFAULT FALSE,
    locale VARCHAR(10) DEFAULT 'en_US',
    is_active BOOLEAN DEFAULT TRUE,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL
);

CREATE TABLE notification_queue (
    queue_id VARCHAR(50) PRIMARY KEY,
    notification_type VARCHAR(50) NOT NULL,
    recipient_id VARCHAR(50) NOT NULL,
    channel_type VARCHAR(20) NOT NULL,
    content JSON NOT NULL,
    priority INTEGER NOT NULL,
    status VARCHAR(20) NOT NULL,
    scheduled_time TIMESTAMP,
    attempts INTEGER DEFAULT 0,
    max_attempts INTEGER DEFAULT 3,
    created_time TIMESTAMP NOT NULL,
    sent_time TIMESTAMP,
    error_message TEXT,
    INDEX idx_status (status),
    INDEX idx_scheduled_time (scheduled_time),
    INDEX idx_priority (priority)
);

CREATE TABLE notification_delivery (
    delivery_id VARCHAR(50) PRIMARY KEY,
    queue_id VARCHAR(50) NOT NULL,
    channel_type VARCHAR(20) NOT NULL,
    recipient_address VARCHAR(200) NOT NULL,
    status VARCHAR(20) NOT NULL,
    sent_time TIMESTAMP,
    delivered_time TIMESTAMP,
    opened_time TIMESTAMP,
    clicked_time TIMESTAMP,
    error_message TEXT,
    FOREIGN KEY (queue_id) REFERENCES notification_queue(queue_id),
    INDEX idx_status (status),
    INDEX idx_sent_time (sent_time)
);
```

---

## Module 8: Client Portal

### High-Level Design (HLD)

#### Purpose
The Client Portal provides secure web-based access for clients to view portfolios, manage accounts, and access reports.

#### Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Frontend  │    │   Backend API   │    │   Data Services │
│                 │    │                 │    │                 │
│ • React SPA     │───▶│ • REST API      │───▶│ • Portfolio     │
│ • Dashboard     │    │ • GraphQL       │    │   Service       │
│ • Portfolio     │    │ • Auth Service  │    │ • Account       │
│ • Reports       │    │ • Session Mgmt  │    │   Service       │
│ • Settings      │    │ • Rate Limiting │    │ • Report        │
└─────────────────┘    └─────────────────┘    │   Service       │
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Security      │    │   Cache Layer   │    │   Database      │
│                 │    │                 │    │                 │
│ • OAuth 2.0     │    │ • Redis Cache   │    │ • Client Data   │
│ • MFA           │    │ • Session Cache │    │ • Portfolio     │
│ • Encryption    │    │ • API Cache     │    │ • Permissions   │
│ • Audit Trail   │    │ • CDN           │    │ • Activity Log  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Core Components
1. **Frontend Application**
   - React-based SPA
   - Responsive design
   - Real-time updates
   - Progressive Web App

2. **Backend API**
   - RESTful services
   - GraphQL endpoint
   - Authentication service
   - Session management

3. **Security Layer**
   - OAuth 2.0 integration
   - Multi-factor authentication
   - Role-based access control
   - Audit logging

4. **Data Services**
   - Portfolio data aggregation
   - Real-time updates
   - Report generation
   - Account management

#### Data Flow
1. Client authentication
2. Dashboard load with portfolio data
3. Real-time updates via WebSocket
4. Report requests and generation
5. Account management operations
6. Activity logging

#### External Interfaces
- **Clients**: Web browsers, mobile browsers
- **Backend Services**: REST API, GraphQL
- **Authentication**: OAuth providers
- **Data Sources**: Trading systems, databases

### Low-Level Design (LLD)

#### Component Architecture
```javascript
// React Component Structure
const ClientPortal = () => {
  return (
    <Router>
      <Layout>
        <Route path="/dashboard" component={Dashboard} />
        <Route path="/portfolio" component={Portfolio} />
        <Route path="/reports" component={Reports} />
        <Route path="/settings" component={Settings} />
      </Layout>
    </Router>
  );
};

const Dashboard = () => {
  const [portfolioData, setPortfolioData] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Fetch portfolio data
    portfolioService.getPortfolio()
      .then(data => {
        setPortfolioData(data);
        setLoading(false);
      });
    
    // Setup WebSocket for real-time updates
    const ws = new WebSocket(WS_URL);
    ws.onmessage = (event) => {
      const update = JSON.parse(event.data);
      setPortfolioData(prev => updatePortfolio(prev, update));
    };
    
    return () => ws.close();
  }, []);
  
  if (loading) return <LoadingSpinner />;
  
  return (
    <div>
      <PortfolioSummary data={portfolioData} />
      <RecentActivity />
      <PerformanceChart />
    </div>
  );
};
```

#### Backend API Implementation
```java
@RestController
@RequestMapping("/api/v1/client")
@PreAuthorize("hasRole('CLIENT')")
public class ClientController {
    
    private final PortfolioService portfolioService;
    private final ReportService reportService;
    private final AccountService accountService;
    
    @GetMapping("/portfolio")
    public ResponseEntity<PortfolioData> getPortfolio(
            @AuthenticationPrincipal User user) {
        PortfolioData portfolio = portfolioService.getClientPortfolio(user.getAccountId());
        return ResponseEntity.ok(portfolio);
    }
    
    @GetMapping("/reports")
    public ResponseEntity<List<ReportSummary>> getReports(
            @AuthenticationPrincipal User user,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        Page<ReportSummary> reports = reportService.getClientReports(
            user.getAccountId(), PageRequest.of(page, size));
        return ResponseEntity.ok(reports.getContent());
    }
    
    @PostMapping("/reports/{reportId}/request")
    public ResponseEntity<Void> requestReport(
            @PathVariable String reportId,
            @AuthenticationPrincipal User user) {
        reportService.requestReport(reportId, user.getAccountId());
        return ResponseEntity.accepted().build();
    }
}

@Service
public class PortfolioService {
    
    public PortfolioData getClientPortfolio(String accountId) {
        PortfolioData data = new PortfolioData();
        
        // Get positions
        List<Position> positions = positionRepository.findByAccountId(accountId);
        data.setPositions(positions);
        
        // Calculate portfolio metrics
        BigDecimal totalValue = positions.stream()
            .map(Position::getMarketValue)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        data.setTotalValue(totalValue);
        
        // Get performance data
        PerformanceMetrics performance = performanceCalculator.calculate(accountId);
        data.setPerformance(performance);
        
        return data;
    }
}
```

#### Security Configuration
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/api/v1/client/**").hasRole("CLIENT")
                .anyRequest().authenticated()
            )
            .oauth2Login(oauth2 -> oauth2
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
            )
            .csrf(csrf -> csrf.disable());
        
        return http.build();
    }
    
    @Bean
    public WebSocketConfigurer webSocketConfigurer() {
        return registry -> {
            registry.addHandler(new PortfolioWebSocketHandler(), "/ws/portfolio")
                .setAllowedOrigins("*")
                .withSockJS();
        };
    }
}
```

#### Database Schema
```sql
CREATE TABLE client_accounts (
    account_id VARCHAR(50) PRIMARY KEY,
    client_id VARCHAR(50) NOT NULL,
    account_name VARCHAR(200) NOT NULL,
    account_type VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL,
    INDEX idx_client_id (client_id),
    INDEX idx_status (status)
);

CREATE TABLE client_users (
    user_id VARCHAR(50) PRIMARY KEY,
    client_id VARCHAR(50) NOT NULL,
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(200) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    mfa_enabled BOOLEAN DEFAULT FALSE,
    mfa_secret VARCHAR(100),
    last_login_time TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    created_time TIMESTAMP NOT NULL,
    updated_time TIMESTAMP NOT NULL,
    FOREIGN KEY (client_id) REFERENCES client_accounts(client_id)
);

CREATE TABLE user_permissions (
    permission_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    account_id VARCHAR(50) NOT NULL,
    permission_type VARCHAR(50) NOT NULL,
    granted_time TIMESTAMP NOT NULL,
    FOREIGN KEY (user_id) REFERENCES client_users(user_id),
    FOREIGN KEY (account_id) REFERENCES client_accounts(account_id),
    UNIQUE KEY unique_user_account_permission (user_id, account_id, permission_type)
);
```

---

## Integration Architecture

### Service Communication Patterns

#### 1. Synchronous Communication
```java
// REST API calls for immediate responses
@FeignClient(name = "risk-service")
public interface RiskServiceClient {
    @PostMapping("/api/v1/risk/check")
    RiskCheckResult checkRisk(@RequestBody Order order);
}

// Direct service calls within the same microservice
@Service
public class OrderService {
    private final RiskServiceClient riskServiceClient;
    
    public OrderResponse submitOrder(Order order) {
        RiskCheckResult riskResult = riskServiceClient.checkRisk(order);
        if (!riskResult.isPassed()) {
            throw new RiskViolationException(riskResult.getViolations());
        }
        // Continue with order processing
    }
}
```

#### 2. Asynchronous Communication
```java
// Event-driven communication
@Component
public class OrderEventHandler {
    
    @EventListener
    public void handleOrderExecuted(OrderExecutedEvent event) {
        // Send notifications
        notificationService.sendTradeConfirmation(event);
        
        // Update positions
        positionService.updatePositions(event);
        
        // Trigger settlement
        settlementService.initiateSettlement(event);
    }
}

// Message queue for high-throughput processing
@RabbitListener(queues = "market.data.queue")
public void processMarketData(MarketDataMessage message) {
    marketDataProcessor.process(message);
}
```

#### 3. Data Consistency Patterns
```java
// Saga pattern for distributed transactions
@Component
public class OrderProcessingSaga {
    
    @SagaOrchestrationStart
    public void processOrder(OrderProcessingCommand command) {
        // Start saga
        sagaManager.start(new OrderProcessingSagaData(command));
    }
    
    @SagaOrchestrationStep
    public void checkRisk(OrderProcessingSagaData data) {
        RiskCheckResult result = riskService.checkRisk(data.getOrder());
        if (!result.isPassed()) {
            throw new RiskViolationException(result.getViolations());
        }
        data.setRiskPassed(true);
    }
    
    @SagaOrchestrationStep
    public void executeOrder(OrderProcessingSagaData data) {
        ExecutionResult result = executionService.execute(data.getOrder());
        data.setExecution(result);
    }
    
    @SagaOrchestrationStep
    public void updatePositions(OrderProcessingSagaData data) {
        positionService.updatePositions(data.getExecution());
    }
    
    @SagaOrchestrationStep
    public void initiateSettlement(OrderProcessingSagaData data) {
        settlementService.initiateSettlement(data.getExecution());
    }
}
```

---

## Deployment Architecture

### Container Configuration
```dockerfile
# Order Management Service
FROM openjdk:17-jre-slim

COPY target/order-management.jar /app/
COPY config/application.yml /app/config/

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/order-management.jar", 
           "--spring.config.location=/app/config/application.yml"]
```

### Kubernetes Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-management
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-management
  template:
    metadata:
      labels:
        app: order-management
    spec:
      containers:
      - name: order-management
        image: trading-platform/order-management:latest
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "production"
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: host
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: order-management-service
spec:
  selector:
    app: order-management
  ports:
  - port: 8080
    targetPort: 8080
  type: ClusterIP
```

### Service Mesh Configuration
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: order-management
spec:
  hosts:
  - order-management
  http:
  - match:
    - uri:
        prefix: "/api/v1/orders"
    route:
    - destination:
        host: order-management
        port:
          number: 8080
    timeout: 5s
    retries:
      attempts: 3
      perTryTimeout: 2s
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: order-management-authz
spec:
  selector:
    matchLabels:
      app: order-management
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/frontend"]
  - to:
    - operation:
        methods: ["GET", "POST", "PUT", "DELETE"]
```

---

## Monitoring and Observability

### Metrics Configuration
```java
@Component
public class OrderMetrics {
    private final MeterRegistry meterRegistry;
    private final Counter orderSubmittedCounter;
    private final Timer orderProcessingTimer;
    private final Gauge activeOrdersGauge;
    
    public OrderMetrics(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.orderSubmittedCounter = Counter.builder("orders.submitted")
            .description("Total number of orders submitted")
            .register(meterRegistry);
        this.orderProcessingTimer = Timer.builder("orders.processing.time")
            .description("Order processing time")
            .register(meterRegistry);
        this.activeOrdersGauge = Gauge.builder("orders.active")
            .description("Number of active orders")
            .register(meterRegistry, this, OrderMetrics::getActiveOrderCount);
    }
    
    public void recordOrderSubmitted() {
        orderSubmittedCounter.increment();
    }
    
    public Timer.Sample startOrderProcessing() {
        return Timer.start(meterRegistry);
    }
    
    private double getActiveOrderCount() {
        return orderRepository.countByStatus(OrderStatus.ACTIVE);
    }
}
```

### Logging Configuration
```yaml
logging:
  level:
    com.trading.platform: INFO
    org.springframework.security: DEBUG
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level [%X{traceId},%X{spanId}] %logger{36} - %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level [%X{traceId},%X{spanId}] %logger{36} - %msg%n"
  file:
    name: logs/order-management.log
  logback:
    rollingpolicy:
      max-file-size: 100MB
      max-history: 30
      total-size-cap: 1GB
```

### Health Checks
```java
@Component
public class OrderManagementHealthIndicator implements HealthIndicator {
    
    private final OrderService orderService;
    private final RiskServiceClient riskServiceClient;
    
    @Override
    public Health health() {
        try {
            // Check database connectivity
            long orderCount = orderService.getOrderCount();
            
            // Check external service connectivity
            Health riskServiceHealth = riskServiceClient.health();
            
            if (riskServiceHealth.getStatus() == Status.UP) {
                return Health.up()
                    .withDetail("database", "connected")
                    .withDetail("orderCount", orderCount)
                    .withDetail("riskService", "connected")
                    .build();
            } else {
                return Health.down()
                    .withDetail("riskService", "disconnected")
                    .build();
            }
        } catch (Exception e) {
            return Health.down()
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}
```

---

## Summary

This Implementation Modules document provides comprehensive HLD and LLD specifications for all major modules in the Cash Equities Trading Suite:

### ✅ **Modules Covered**:
1. **Order Management System** - Core trading functionality
2. **Risk Management Engine** - Real-time risk assessment
3. **Settlement Engine** - Post-trade processing
4. **Market Data Engine** - Real-time data feeds
5. **Compliance Engine** - Regulatory compliance
6. **Reporting Engine** - Report generation
7. **Notification Service** - Multi-channel communications
8. **Client Portal** - Web-based client access

### 🏗️ **Design Elements**:
- **High-Level Design**: Architecture diagrams, components, data flows
- **Low-Level Design**: Class diagrams, algorithms, database schemas
- **Integration Patterns**: Service communication, data consistency
- **Deployment Architecture**: Containers, Kubernetes, service mesh
- **Monitoring**: Metrics, logging, health checks

### 🔧 **Implementation Details**:
- Detailed code examples in Java and JavaScript
- Database schemas with proper indexing
- API specifications with error handling
- Configuration files and deployment manifests
- Security implementations and best practices

This comprehensive documentation provides the technical foundation for implementing a robust, scalable, and compliant cash equities trading platform.
