# Implementation Data Dictionary - Cash Equities Trading Suite

---

[🔙 Back to Documentation Index](README.md)

## Overview

This data dictionary provides comprehensive definitions for all data structures, entities, attributes, and relationships used throughout the Cash Equities Trading Suite implementation. It serves as the authoritative reference for data modeling, database design, and API specifications.

---

## Core Trading Entities

### Order Entity

**Table Name**: `orders`
**Description**: Represents a trading order submitted by a client

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| order_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique identifier for the order | "ORD-2024-001234" |
| client_id | VARCHAR(50) | NOT NULL, FK | Client who placed the order | "CL-001" |
| account_id | VARCHAR(50) | NOT NULL, FK | Account for the order | "ACC-12345" |
| symbol | VARCHAR(20) | NOT NULL, INDEX | Trading symbol | "AAPL" |
| side | VARCHAR(10) | NOT NULL, CHECK('BUY','SELL') | Order side | "BUY" |
| order_type | VARCHAR(20) | NOT NULL, CHECK('MARKET','LIMIT','STOP') | Order type | "LIMIT" |
| quantity | DECIMAL(20,8) | NOT NULL, CHECK(>0) | Order quantity | 100.00000000 |
| price | DECIMAL(20,8) | NULL | Order price (NULL for market orders) | 150.25000000 |
| time_in_force | VARCHAR(20) | NOT NULL, CHECK('DAY','GTC','IOC','FOK') | Time in force instruction | "DAY" |
| destination | VARCHAR(50) | NULL | Target exchange/venue | "NYSE" |
| status | VARCHAR(20) | NOT NULL, INDEX | Current order status | "FILLED" |
| created_time | TIMESTAMP | NOT NULL, INDEX | Order creation timestamp | "2024-01-15 10:30:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update timestamp | "2024-01-15 10:30:45" |
| expires_time | TIMESTAMP | NULL | Order expiration time | "2024-01-15 16:00:00" |
| algorithm | VARCHAR(50) | NULL | Trading algorithm used | "VWAP" |
| parent_order_id | VARCHAR(50) | NULL, FK | Parent order for child orders | "ORD-2024-001200" |

**Indexes**:
- PRIMARY KEY (order_id)
- INDEX idx_client_id (client_id)
- INDEX idx_account_id (account_id)
- INDEX idx_symbol (symbol)
- INDEX idx_status (status)
- INDEX idx_created_time (created_time)
- INDEX idx_symbol_status (symbol, status)

**Relationships**:
- Many-to-one with `clients` (client_id)
- Many-to-one with `accounts` (account_id)
- One-to-many with `executions` (order_id)
- One-to-many with `order_modifications` (order_id)

---

### Execution Entity

**Table Name**: `executions`
**Description**: Represents partial or complete executions of an order

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| execution_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique execution identifier | "EXEC-2024-001234" |
| order_id | VARCHAR(50) | NOT NULL, FK | Associated order | "ORD-2024-001234" |
| exchange_execution_id | VARCHAR(50) | NULL | Exchange-provided execution ID | "EXCH-789012" |
| symbol | VARCHAR(20) | NOT NULL, INDEX | Trading symbol | "AAPL" |
| side | VARCHAR(10) | NOT NULL | Execution side | "BUY" |
| quantity | DECIMAL(20,8) | NOT NULL, CHECK(>0) | Executed quantity | 50.00000000 |
| price | DECIMAL(20,8) | NOT NULL, CHECK(>0) | Execution price | 150.22000000 |
| execution_time | TIMESTAMP | NOT NULL, INDEX | Execution timestamp | "2024-01-15 10:30:15" |
| venue | VARCHAR(50) | NOT NULL | Execution venue | "NYSE" |
| liquidity | VARCHAR(20) | NULL | Liquidity indicator | "MAKER" |
| commission | DECIMAL(20,8) | NULL | Commission amount | 0.75000000 |
| fees | DECIMAL(20,8) | NULL | Additional fees | 0.25000000 |

**Indexes**:
- PRIMARY KEY (execution_id)
- INDEX idx_order_id (order_id)
- INDEX idx_symbol (symbol)
- INDEX idx_execution_time (execution_time)
- INDEX idx_venue (venue)

**Relationships**:
- Many-to-one with `orders` (order_id)

---

### Position Entity

**Table Name**: `positions`
**Description**: Current positions held by accounts

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| position_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique position identifier | "POS-2024-001234" |
| account_id | VARCHAR(50) | NOT NULL, FK, INDEX | Account holding position | "ACC-12345" |
| symbol | VARCHAR(20) | NOT NULL, INDEX | Security symbol | "AAPL" |
| quantity | DECIMAL(20,8) | NOT NULL | Position quantity (can be negative) | 1000.00000000 |
| average_cost | DECIMAL(20,8) | NOT NULL | Average cost basis | 145.50000000 |
| market_price | DECIMAL(20,8) | NULL | Current market price | 150.23000000 |
| market_value | DECIMAL(20,8) | NULL | Current market value | 150230.00000000 |
| unrealized_pnl | DECIMAL(20,8) | NULL | Unrealized profit/loss | 4730.00000000 |
| day_pnl | DECIMAL(20,8) | NULL | Day's profit/loss | 850.00000000 |
| as_of_date | DATE | NOT NULL, INDEX | Position as of date | "2024-01-15" |
| last_updated | TIMESTAMP | NOT NULL | Last update timestamp | "2024-01-15 16:00:00" |

**Indexes**:
- PRIMARY KEY (position_id)
- INDEX idx_account_id (account_id)
- INDEX idx_symbol (symbol)
- INDEX idx_as_of_date (as_of_date)
- UNIQUE KEY uk_account_symbol_date (account_id, symbol, as_of_date)

**Relationships**:
- Many-to-one with `accounts` (account_id)
- One-to-many with `position_history` (position_id)

---

## Client Management Entities

### Client Entity

**Table Name**: `clients`
**Description**: Client information and profile

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| client_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique client identifier | "CL-001" |
| client_name | VARCHAR(200) | NOT NULL | Legal client name | "Acme Corporation" |
| client_type | VARCHAR(20) | NOT NULL, CHECK('INDIVIDUAL','INSTITUTIONAL') | Client type | "INSTITUTIONAL" |
| status | VARCHAR(20) | NOT NULL, INDEX | Client status | "ACTIVE" |
| created_date | DATE | NOT NULL | Client creation date | "2020-01-15" |
| compliance_rating | VARCHAR(10) | NULL | Compliance risk rating | "LOW" |
| credit_limit | DECIMAL(20,2) | NULL | Credit limit | 10000000.00 |
| margin_requirement | DECIMAL(5,4) | NULL | Margin requirement percentage | 0.2500 |
| settlement_cycle | VARCHAR(20) | NULL | Settlement cycle | "T+2" |
| contact_email | VARCHAR(200) | NULL, UNIQUE | Primary contact email | "trading@acme.com" |
| contact_phone | VARCHAR(20) | NULL | Primary contact phone | "+1-555-0101" |
| address_line1 | VARCHAR(200) | NULL | Address line 1 | "123 Main Street" |
| address_line2 | VARCHAR(200) | NULL | Address line 2 | "Suite 100" |
| city | VARCHAR(100) | NULL | City | "New York" |
| state | VARCHAR(50) | NULL | State/Province | "NY" |
| country | VARCHAR(50) | NULL | Country | "USA" |
| postal_code | VARCHAR(20) | NULL | Postal code | "10001" |
| tax_id | VARCHAR(50) | NULL | Tax identification | "12-3456789" |
| created_time | TIMESTAMP | NOT NULL | Record creation time | "2020-01-15 09:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |

**Indexes**:
- PRIMARY KEY (client_id)
- INDEX idx_status (status)
- INDEX idx_created_date (created_date)
- UNIQUE KEY uk_email (contact_email)

**Relationships**:
- One-to-many with `accounts` (client_id)
- One-to-many with `client_users` (client_id)

---

### Account Entity

**Table Name**: `accounts`
**Description**: Trading accounts belonging to clients

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| account_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique account identifier | "ACC-12345" |
| client_id | VARCHAR(50) | NOT NULL, FK, INDEX | Owning client | "CL-001" |
| account_name | VARCHAR(200) | NOT NULL | Account display name | "Acme Trading Account" |
| account_type | VARCHAR(20) | NOT NULL, CHECK('MARGIN','CASH','RETIREMENT') | Account type | "MARGIN" |
| status | VARCHAR(20) | NOT NULL, INDEX | Account status | "ACTIVE" |
| base_currency | VARCHAR(10) | NOT NULL, DEFAULT 'USD' | Base currency | "USD" |
| buying_power | DECIMAL(20,2) | NULL | Available buying power | 5000000.00 |
| cash_balance | DECIMAL(20,2) | NULL | Cash balance | 1000000.00 |
| margin_used | DECIMAL(20,2) | NULL | Used margin | 500000.00 |
| portfolio_value | DECIMAL(20,2) | NULL | Total portfolio value | 1502300.00 |
| created_time | TIMESTAMP | NOT NULL | Account creation time | "2020-01-15 09:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |
| closed_time | TIMESTAMP | NULL | Account closure time | NULL |

**Indexes**:
- PRIMARY KEY (account_id)
- INDEX idx_client_id (client_id)
- INDEX idx_status (status)
- UNIQUE KEY uk_client_account_name (client_id, account_name)

**Relationships**:
- Many-to-one with `clients` (client_id)
- One-to-many with `orders` (account_id)
- One-to-many with `positions` (account_id)

---

## Market Data Entities

### Security Master Entity

**Table Name**: `securities`
**Description**: Master reference data for tradable securities

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| symbol | VARCHAR(20) | PRIMARY KEY, NOT NULL | Trading symbol | "AAPL" |
| security_name | VARCHAR(200) | NOT NULL | Full security name | "Apple Inc." |
| security_type | VARCHAR(20) | NOT NULL, CHECK('EQUITY','ETF','OPTION','FUTURE') | Security type | "EQUITY" |
| exchange | VARCHAR(20) | NOT NULL, INDEX | Primary exchange | "NASDAQ" |
| sector | VARCHAR(50) | NULL | Industry sector | "Technology" |
| industry | VARCHAR(100) | NULL | Industry classification | "Consumer Electronics" |
| market_cap | DECIMAL(20,2) | NULL | Market capitalization | 3000000000000.00 |
| shares_outstanding | DECIMAL(20,0) | NULL | Shares outstanding | 15550000000 |
| dividend_yield | DECIMAL(8,6) | NULL | Dividend yield | 0.005000 |
| pe_ratio | DECIMAL(10,2) | NULL | Price-to-earnings ratio | 28.50 |
| beta | DECIMAL(8,4) | NULL | Beta coefficient | 1.2500 |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Is security tradable | TRUE |
| listing_date | DATE | NULL | Initial listing date | "1980-12-12" |
| delisting_date | DATE | NULL | Delisting date | NULL |
| created_time | TIMESTAMP | NOT NULL | Record creation time | "2020-01-01 00:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 16:00:00" |

**Indexes**:
- PRIMARY KEY (symbol)
- INDEX idx_exchange (exchange)
- INDEX idx_sector (sector)
- INDEX idx_is_active (is_active)

**Relationships**:
- One-to-many with `orders` (symbol)
- One-to-many with `positions` (symbol)
- One-to-many with `market_data_quotes` (symbol)

---

### Market Data Quotes Entity

**Table Name**: `market_data_quotes`
**Description**: Real-time and historical market data quotes

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| quote_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique quote identifier | "QUOTE-2024-001234" |
| symbol | VARCHAR(20) | NOT NULL, FK, INDEX | Security symbol | "AAPL" |
| timestamp | TIMESTAMP | NOT NULL, INDEX | Quote timestamp | "2024-01-15 10:30:00.123" |
| bid | DECIMAL(20,8) | NULL | Best bid price | 150.20000000 |
| ask | DECIMAL(20,8) | NULL | Best ask price | 150.25000000 |
| bid_size | BIGINT | NULL | Bid size | 1000 |
| ask_size | BIGINT | NULL | Ask size | 800 |
| last | DECIMAL(20,8) | NULL | Last trade price | 150.23000000 |
| last_size | BIGINT | NULL | Last trade size | 100 |
| volume | BIGINT | NULL | Daily volume | 1500000 |
| high | DECIMAL(20,8) | NULL | Daily high | 151.50000000 |
| low | DECIMAL(20,8) | NULL | Daily low | 149.75000000 |
| open | DECIMAL(20,8) | NULL | Daily open | 150.00000000 |
| close | DECIMAL(20,8) | NULL | Previous close | 149.80000000 |
| change | DECIMAL(20,8) | NULL | Daily change | 0.43000000 |
| change_percent | DECIMAL(8,4) | NULL | Daily change percent | 0.2870 |
| data_source | VARCHAR(50) | NOT NULL | Data source identifier | "BLOOMBERG" |
| feed_type | VARCHAR(20) | NOT NULL | Feed type | "REAL_TIME" |

**Indexes**:
- PRIMARY KEY (quote_id)
- INDEX idx_symbol (symbol)
- INDEX idx_timestamp (timestamp)
- UNIQUE KEY uk_symbol_timestamp_source (symbol, timestamp, data_source)

**Relationships**:
- Many-to-one with `securities` (symbol)

---

## Risk Management Entities

### Risk Limits Entity

**Table Name**: `risk_limits`
**Description**: Risk limits and thresholds for accounts

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| limit_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique limit identifier | "LIMIT-2024-001" |
| account_id | VARCHAR(50) | NOT NULL, FK, INDEX | Account limit applies to | "ACC-12345" |
| limit_type | VARCHAR(50) | NOT NULL, INDEX | Type of risk limit | "POSITION_SIZE" |
| limit_value | DECIMAL(20,8) | NOT NULL | Limit threshold value | 5000000.00000000 |
| current_utilization | DECIMAL(20,8) | NOT NULL | Current utilization | 2500000.00000000 |
| utilization_percent | DECIMAL(5,2) | NOT NULL | Utilization percentage | 50.00 |
| severity | VARCHAR(20) | NOT NULL | Alert severity level | "HIGH" |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Is limit active | TRUE |
| created_time | TIMESTAMP | NOT NULL | Limit creation time | "2024-01-01 00:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |
| expires_time | TIMESTAMP | NULL | Limit expiration time | "2024-12-31 23:59:59" |

**Indexes**:
- PRIMARY KEY (limit_id)
- INDEX idx_account_id (account_id)
- INDEX idx_limit_type (limit_type)
- INDEX idx_is_active (is_active)

**Relationships**:
- Many-to-one with `accounts` (account_id)

---

### Risk Alerts Entity

**Table Name**: `risk_alerts`
**Description**: Risk alerts and notifications

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| alert_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique alert identifier | "ALERT-2024-001234" |
| account_id | VARCHAR(50) | NOT NULL, FK, INDEX | Related account | "ACC-12345" |
| limit_id | VARCHAR(50) | NULL, FK | Related limit | "LIMIT-2024-001" |
| alert_type | VARCHAR(50) | NOT NULL, INDEX | Type of alert | "LIMIT_BREACH" |
| severity | VARCHAR(20) | NOT NULL, INDEX | Alert severity | "HIGH" |
| message | TEXT | NOT NULL | Alert message | "Position limit breach for AAPL" |
| details | JSON | NULL | Additional alert details | {"symbol":"AAPL","current":5500000,"limit":5000000} |
| status | VARCHAR(20) | NOT NULL, INDEX | Alert status | "ACTIVE" |
| acknowledged_by | VARCHAR(50) | NULL | User who acknowledged | "USER-001" |
| acknowledged_time | TIMESTAMP | NULL | Acknowledgment timestamp | "2024-01-15 11:00:00" |
| resolved_time | TIMESTAMP | NULL | Resolution timestamp | NULL |
| created_time | TIMESTAMP | NOT NULL, INDEX | Alert creation time | "2024-01-15 10:30:00" |

**Indexes**:
- PRIMARY KEY (alert_id)
- INDEX idx_account_id (account_id)
- INDEX idx_alert_type (alert_type)
- INDEX idx_severity (severity)
- INDEX idx_status (status)
- INDEX idx_created_time (created_time)

**Relationships**:
- Many-to-one with `accounts` (account_id)
- Many-to-one with `risk_limits` (limit_id)

---

## Settlement Entities

### Settlement Instructions Entity

**Table Name**: `settlement_instructions`
**Description**: Instructions for trade settlement

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| instruction_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique instruction identifier | "INST-2024-001234" |
| trade_id | VARCHAR(50) | NOT NULL, FK, INDEX | Related trade | "TRD-2024-001234" |
| symbol | VARCHAR(20) | NOT NULL | Security symbol | "AAPL" |
| quantity | DECIMAL(20,8) | NOT NULL | Settlement quantity | 100.00000000 |
| settlement_date | DATE | NOT NULL, INDEX | Settlement date | "2024-01-17" |
| delivery_type | VARCHAR(20) | NOT NULL | Delivery type | "DVP" |
| clearinghouse | VARCHAR(50) | NOT NULL | Clearinghouse | "DTCC" |
| clearinghouse_ref | VARCHAR(50) | NULL | Clearinghouse reference | "DTCC-789012" |
| status | VARCHAR(20) | NOT NULL, INDEX | Instruction status | "MATCHED" |
| buyer_account | VARCHAR(50) | NOT NULL | Buyer account | "ACC-12345" |
| seller_account | VARCHAR(50) | NOT NULL | Seller account | "ACC-67890" |
| buyer_broker | VARCHAR(50) | NOT NULL | Buyer broker code | "BRKR-001" |
| seller_broker | VARCHAR(50) | NOT NULL | Seller broker code | "BRKR-002" |
| created_time | TIMESTAMP | NOT NULL | Creation time | "2024-01-15 16:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-16 09:30:00" |

**Indexes**:
- PRIMARY KEY (instruction_id)
- INDEX idx_trade_id (trade_id)
- INDEX idx_settlement_date (settlement_date)
- INDEX idx_status (status)
- INDEX idx_clearinghouse (clearinghouse)

**Relationships**:
- Many-to-one with `trades` (trade_id)

---

### Corporate Actions Entity

**Table Name**: `corporate_actions`
**Description**: Corporate action events and processing

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| action_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique action identifier | "CA-2024-001234" |
| symbol | VARCHAR(20) | NOT NULL, FK, INDEX | Security symbol | "AAPL" |
| action_type | VARCHAR(50) | NOT NULL, INDEX | Type of corporate action | "DIVIDEND" |
| description | TEXT | NULL | Action description | "Quarterly cash dividend" |
| ex_date | DATE | NOT NULL, INDEX | Ex-dividend date | "2024-02-15" |
| record_date | DATE | NOT NULL | Record date | "2024-02-20" |
| payable_date | DATE | NULL | Payable date | "2024-03-01" |
| amount | DECIMAL(20,8) | NULL | Cash amount per share | 0.24000000 |
| percentage | DECIMAL(8,6) | NULL | Percentage change | NULL |
| ratio | VARCHAR(20) | NULL | Split ratio | NULL |
| status | VARCHAR(20) | NOT NULL, INDEX | Processing status | "PENDING" |
| source | VARCHAR(50) | NOT NULL | Information source | "DTCC" |
| created_time | TIMESTAMP | NOT NULL | Record creation time | "2024-01-15 09:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 09:00:00" |

**Indexes**:
- PRIMARY KEY (action_id)
- INDEX idx_symbol (symbol)
- INDEX idx_action_type (action_type)
- INDEX idx_ex_date (ex_date)
- INDEX idx_status (status)

**Relationships**:
- Many-to-one with `securities` (symbol)

---

## Compliance Entities

### Compliance Rules Entity

**Table Name**: `compliance_rules`
**Description**: Compliance rule definitions

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| rule_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique rule identifier | "RULE-001" |
| rule_name | VARCHAR(200) | NOT NULL | Rule display name | "Market Abuse Detection" |
| rule_type | VARCHAR(50) | NOT NULL, INDEX | Type of compliance rule | "MARKET_ABUSE" |
| description | TEXT | NULL | Rule description | "Detects unusual trading patterns" |
| configuration | JSON | NULL | Rule configuration | {"threshold":1000000,"lookback_days":30} |
| severity | VARCHAR(20) | NOT NULL | Default severity level | "HIGH" |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Is rule active | TRUE |
| version | INTEGER | NOT NULL, DEFAULT 1 | Rule version | 1 |
| created_time | TIMESTAMP | NOT NULL | Rule creation time | "2024-01-01 00:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |
| effective_date | DATE | NULL | Rule effective date | "2024-01-01" |
| expiry_date | DATE | NULL | Rule expiry date | NULL |

**Indexes**:
- PRIMARY KEY (rule_id)
- INDEX idx_rule_type (rule_type)
- INDEX idx_is_active (is_active)
- INDEX idx_effective_date (effective_date)

---

### Compliance Violations Entity

**Table Name**: `compliance_violations`
**Description**: Recorded compliance violations

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| violation_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique violation identifier | "VIOL-2024-001234" |
| rule_id | VARCHAR(50) | NOT NULL, FK | Violated rule | "RULE-001" |
| trade_id | VARCHAR(50) | NULL, FK | Related trade | "TRD-2024-001234" |
| order_id | VARCHAR(50) | NULL, FK | Related order | "ORD-2024-001234" |
| account_id | VARCHAR(50) | NOT NULL, FK, INDEX | Related account | "ACC-12345" |
| severity | VARCHAR(20) | NOT NULL, INDEX | Violation severity | "HIGH" |
| description | TEXT | NOT NULL | Violation description | "Unusual large order detected" |
| details | JSON | NULL | Violation details | {"order_size":2000000,"avg_size":50000} |
| status | VARCHAR(20) | NOT NULL, INDEX | Violation status | "UNDER_REVIEW" |
| assigned_to | VARCHAR(50) | NULL | Assigned investigator | "USER-001" |
| created_time | TIMESTAMP | NOT NULL, INDEX | Violation creation time | "2024-01-15 10:30:00" |
| resolved_time | TIMESTAMP | NULL | Resolution timestamp | NULL |
| resolution_notes | TEXT | NULL | Resolution notes | NULL |

**Indexes**:
- PRIMARY KEY (violation_id)
- INDEX idx_rule_id (rule_id)
- INDEX idx_account_id (account_id)
- INDEX idx_severity (severity)
- INDEX idx_status (status)
- INDEX idx_created_time (created_time)

**Relationships**:
- Many-to-one with `compliance_rules` (rule_id)
- Many-to-one with `trades` (trade_id)
- Many-to-one with `orders` (order_id)
- Many-to-one with `accounts` (account_id)

---

## Reporting Entities

### Report Definitions Entity

**Table Name**: `report_definitions`
**Description**: Report templates and configurations

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| report_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique report identifier | "RPT-001" |
| report_name | VARCHAR(200) | NOT NULL | Report display name | "Daily Portfolio Statement" |
| report_type | VARCHAR(50) | NOT NULL, INDEX | Type of report | "PORTFOLIO_STATEMENT" |
| template_id | VARCHAR(50) | NULL, FK | Report template | "TPL-001" |
| schedule_expression | VARCHAR(100) | NULL | Cron schedule expression | "0 6 * * 1-5" |
| parameters | JSON | NULL | Report parameters | {"include_positions":true,"include_transactions":true} |
| output_format | VARCHAR(20) | NOT NULL | Default output format | "PDF" |
| delivery_method | VARCHAR(50) | NULL | Delivery method | "EMAIL" |
| recipients | JSON | NULL | Report recipients | ["trading@acme.com"] |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Is report active | TRUE |
| created_time | TIMESTAMP | NOT NULL | Report creation time | "2024-01-01 00:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |

**Indexes**:
- PRIMARY KEY (report_id)
- INDEX idx_report_type (report_type)
- INDEX idx_is_active (is_active)

---

### Report Instances Entity

**Table Name**: `report_instances`
**Description**: Generated report instances

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| instance_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique instance identifier | "INST-2024-001234" |
| report_id | VARCHAR(50) | NOT NULL, FK, INDEX | Report definition | "RPT-001" |
| account_id | VARCHAR(50) | NULL, FK, INDEX | Account for report | "ACC-12345" |
| generated_time | TIMESTAMP | NOT NULL, INDEX | Generation timestamp | "2024-01-15 06:00:00" |
| parameters | JSON | NULL | Generation parameters | {"as_of_date":"2024-01-14"} |
| file_path | VARCHAR(500) | NULL | Generated file path | "/reports/2024/01/15/portfolio_ACC-12345_20240115.pdf" |
| file_size | BIGINT | NULL | File size in bytes | 1024576 |
| status | VARCHAR(20) | NOT NULL, INDEX | Generation status | "COMPLETED" |
| error_message | TEXT | NULL | Error message if failed | NULL |
| delivery_status | VARCHAR(20) | NULL | Delivery status | "DELIVERED" |
| delivered_time | TIMESTAMP | NULL | Delivery timestamp | "2024-01-15 06:05:00" |

**Indexes**:
- PRIMARY KEY (instance_id)
- INDEX idx_report_id (report_id)
- INDEX idx_account_id (account_id)
- INDEX idx_generated_time (generated_time)
- INDEX idx_status (status)

**Relationships**:
- Many-to-one with `report_definitions` (report_id)
- Many-to-one with `accounts` (account_id)

---

## Notification Entities

### Notification Templates Entity

**Table Name**: `notification_templates`
**Description**: Template definitions for notifications

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| template_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique template identifier | "TPL-001" |
| template_name | VARCHAR(200) | NOT NULL | Template display name | "Trade Confirmation Email" |
| notification_type | VARCHAR(50) | NOT NULL, INDEX | Notification type | "TRADE_CONFIRMATION" |
| channel_type | VARCHAR(20) | NOT NULL, INDEX | Delivery channel | "EMAIL" |
| subject_template | TEXT | NULL | Subject line template | "Trade Confirmation: ${symbol} ${side} ${quantity}" |
| body_template | TEXT | NOT NULL | Body content template | "Your order for ${quantity} shares of ${symbol}..." |
| is_html | BOOLEAN | NOT NULL, DEFAULT FALSE | Is HTML template | TRUE |
| locale | VARCHAR(10) | NOT NULL, DEFAULT 'en_US' | Template locale | "en_US" |
| variables | JSON | NULL | Template variables | ["symbol","side","quantity","price"] |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Is template active | TRUE |
| created_time | TIMESTAMP | NOT NULL | Template creation time | "2024-01-01 00:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |

**Indexes**:
- PRIMARY KEY (template_id)
- INDEX idx_notification_type (notification_type)
- INDEX idx_channel_type (channel_type)
- INDEX idx_locale (locale)

---

### Notification Queue Entity

**Table Name**: `notification_queue`
**Description**: Queue for pending notifications

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| queue_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique queue identifier | "Q-2024-001234" |
| notification_type | VARCHAR(50) | NOT NULL, INDEX | Notification type | "TRADE_CONFIRMATION" |
| recipient_id | VARCHAR(50) | NOT NULL, INDEX | Recipient identifier | "USER-001" |
| channel_type | VARCHAR(20) | NOT NULL, INDEX | Delivery channel | "EMAIL" |
| content | JSON | NOT NULL | Notification content | {"subject":"Trade Confirmation","body":"..."} |
| priority | INTEGER | NOT NULL, DEFAULT 5 | Message priority (1-10) | 5 |
| status | VARCHAR(20) | NOT NULL, INDEX | Queue status | "PENDING" |
| scheduled_time | TIMESTAMP | NULL, INDEX | Scheduled send time | "2024-01-15 10:30:00" |
| attempts | INTEGER | NOT NULL, DEFAULT 0 | Delivery attempts | 0 |
| max_attempts | INTEGER | NOT NULL, DEFAULT 3 | Maximum attempts | 3 |
| created_time | TIMESTAMP | NOT NULL, INDEX | Queue creation time | "2024-01-15 10:30:00" |
| sent_time | TIMESTAMP | NULL | Actual send time | NULL |
| error_message | TEXT | NULL | Last error message | NULL |

**Indexes**:
- PRIMARY KEY (queue_id)
- INDEX idx_notification_type (notification_type)
- INDEX idx_recipient_id (recipient_id)
- INDEX idx_channel_type (channel_type)
- INDEX idx_status (status)
- INDEX idx_scheduled_time (scheduled_time)
- INDEX idx_priority (priority)

---

## Audit and Logging Entities

### Audit Trail Entity

**Table Name**: `audit_trail`
**Description**: Comprehensive audit logging

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| audit_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique audit identifier | "AUDIT-2024-001234" |
| event_type | VARCHAR(50) | NOT NULL, INDEX | Type of event | "ORDER_CREATED" |
| entity_type | VARCHAR(50) | NOT NULL, INDEX | Type of entity | "ORDER" |
| entity_id | VARCHAR(50) | NOT NULL, INDEX | Entity identifier | "ORD-2024-001234" |
| user_id | VARCHAR(50) | NULL, INDEX | User who performed action | "USER-001" |
| session_id | VARCHAR(50) | NULL | User session identifier | "SES-001" |
| action | VARCHAR(100) | NOT NULL | Action performed | "CREATE" |
| old_values | JSON | NULL | Previous entity values | NULL |
| new_values | JSON | NULL | New entity values | {"status":"NEW","quantity":100} |
| ip_address | VARCHAR(45) | NULL | Client IP address | "192.168.1.100" |
| user_agent | VARCHAR(500) | NULL | Client user agent | "Mozilla/5.0..." |
| timestamp | TIMESTAMP | NOT NULL, INDEX | Event timestamp | "2024-01-15 10:30:00.123" |
| correlation_id | VARCHAR(50) | NULL | Correlation identifier | "CORR-001" |

**Indexes**:
- PRIMARY KEY (audit_id)
- INDEX idx_event_type (event_type)
- INDEX idx_entity (entity_type, entity_id)
- INDEX idx_user_id (user_id)
- INDEX idx_timestamp (timestamp)
- INDEX idx_correlation_id (correlation_id)

---

### System Logs Entity

**Table Name**: `system_logs`
**Description**: System application logs

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| log_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique log identifier | "LOG-2024-001234" |
| timestamp | TIMESTAMP | NOT NULL, INDEX | Log timestamp | "2024-01-15 10:30:00.123" |
| level | VARCHAR(10) | NOT NULL, INDEX | Log level | "INFO" |
| logger | VARCHAR(200) | NOT NULL | Logger name | "com.trading.platform.OrderService" |
| message | TEXT | NOT NULL | Log message | "Order created successfully" |
| exception | TEXT | NULL | Exception stack trace | NULL |
| thread | VARCHAR(50) | NULL | Thread name | "pool-1-thread-1" |
| class_name | VARCHAR(200) | NULL | Class name | "OrderService" |
| method_name | VARCHAR(100) | NULL | Method name | "createOrder" |
| line_number | INTEGER | NULL | Line number | 123 |
| correlation_id | VARCHAR(50) | NULL, INDEX | Correlation ID | "CORR-001" |

**Indexes**:
- PRIMARY KEY (log_id)
- INDEX idx_timestamp (timestamp)
- INDEX idx_level (level)
- INDEX idx_correlation_id (correlation_id)

---

## Configuration and Reference Data

### System Configuration Entity

**Table Name**: `system_configuration`
**Description**: System configuration parameters

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| config_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique config identifier | "CONFIG-001" |
| config_key | VARCHAR(200) | NOT NULL, UNIQUE, INDEX | Configuration key | "order.max_quantity" |
| config_value | TEXT | NOT NULL | Configuration value | "1000000" |
| data_type | VARCHAR(20) | NOT NULL | Value data type | "INTEGER" |
| description | TEXT | NULL | Configuration description | "Maximum order quantity allowed" |
| category | VARCHAR(50) | NOT NULL, INDEX | Configuration category | "ORDER_LIMITS" |
| is_encrypted | BOOLEAN | NOT NULL, DEFAULT FALSE | Is value encrypted | FALSE |
| is_readonly | BOOLEAN | NOT NULL, DEFAULT FALSE | Is read-only | FALSE |
| validation_rule | VARCHAR(500) | NULL | Validation rule | "value > 0" |
| created_time | TIMESTAMP | NOT NULL | Creation time | "2024-01-01 00:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |
| updated_by | VARCHAR(50) | NULL | Last updated by | "ADMIN-001" |

**Indexes**:
- PRIMARY KEY (config_id)
- UNIQUE KEY uk_config_key (config_key)
- INDEX idx_category (category)

---

### Exchange Configuration Entity

**Table Name**: `exchange_configuration`
**Description**: Exchange and venue configurations

| Attribute | Data Type | Constraints | Description | Example |
|-----------|-----------|-------------|-------------|---------|
| exchange_id | VARCHAR(50) | PRIMARY KEY, NOT NULL | Unique exchange identifier | "EXCH-001" |
| exchange_name | VARCHAR(100) | NOT NULL | Exchange display name | "New York Stock Exchange" |
| exchange_code | VARCHAR(10) | NOT NULL, UNIQUE, INDEX | Exchange code | "NYSE" |
| protocol | VARCHAR(20) | NOT NULL | Connection protocol | "FIX" |
| host | VARCHAR(200) | NOT NULL | Connection host | "fix.nyse.com" |
| port | INTEGER | NOT NULL | Connection port | 443 |
| username | VARCHAR(100) | NULL | Connection username | "trading001" |
| password | VARCHAR(200) | NULL | Encrypted password | "encrypted_password" |
| api_key | VARCHAR(200) | NULL | API key | "api_key_123" |
| secret_key | VARCHAR(200) | NULL | Secret key | "secret_key_456" |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Is exchange active | TRUE |
| trading_hours | JSON | NULL | Trading hours | {"open":"09:30","close":"16:00","timezone":"EST"} |
| supported_securities | JSON | NULL | Supported security types | ["EQUITY","ETF"] |
| created_time | TIMESTAMP | NOT NULL | Creation time | "2024-01-01 00:00:00" |
| updated_time | TIMESTAMP | NOT NULL | Last update time | "2024-01-15 10:30:00" |

**Indexes**:
- PRIMARY KEY (exchange_id)
- UNIQUE KEY uk_exchange_code (exchange_code)
- INDEX idx_is_active (is_active)

---

## Data Relationships and Constraints

### Foreign Key Relationships

```sql
-- Orders to Accounts
ALTER TABLE orders ADD CONSTRAINT fk_orders_account 
    FOREIGN KEY (account_id) REFERENCES accounts(account_id);

-- Orders to Clients (via Accounts)
ALTER TABLE accounts ADD CONSTRAINT fk_accounts_client 
    FOREIGN KEY (client_id) REFERENCES clients(client_id);

-- Positions to Accounts
ALTER TABLE positions ADD CONSTRAINT fk_positions_account 
    FOREIGN KEY (account_id) REFERENCES accounts(account_id);

-- Executions to Orders
ALTER TABLE executions ADD CONSTRAINT fk_executions_order 
    FOREIGN KEY (order_id) REFERENCES orders(order_id);

-- Risk Limits to Accounts
ALTER TABLE risk_limits ADD CONSTRAINT fk_risk_limits_account 
    FOREIGN KEY (account_id) REFERENCES accounts(account_id);

-- Settlement Instructions to Trades
ALTER TABLE settlement_instructions ADD CONSTRAINT fk_settlement_trade 
    FOREIGN KEY (trade_id) REFERENCES trades(trade_id);

-- Compliance Violations to Accounts
ALTER TABLE compliance_violations ADD CONSTRAINT fk_violations_account 
    FOREIGN KEY (account_id) REFERENCES accounts(account_id);
```

### Check Constraints

```sql
-- Order side validation
ALTER TABLE orders ADD CONSTRAINT chk_order_side 
    CHECK (side IN ('BUY', 'SELL'));

-- Order type validation
ALTER TABLE orders ADD CONSTRAINT chk_order_type 
    CHECK (order_type IN ('MARKET', 'LIMIT', 'STOP', 'STOP_LIMIT'));

-- Time in force validation
ALTER TABLE orders ADD CONSTRAINT chk_time_in_force 
    CHECK (time_in_force IN ('DAY', 'GTC', 'IOC', 'FOK'));

-- Position quantity can be negative for short positions
ALTER TABLE positions ADD CONSTRAINT chk_position_quantity 
    CHECK (quantity <> 0);

-- Risk limits utilization percentage
ALTER TABLE risk_limits ADD CONSTRAINT chk_utilization_percent 
    CHECK (utilization_percent >= 0 AND utilization_percent <= 100);
```

### Triggers for Data Integrity

```sql
-- Update position when order is executed
CREATE OR REPLACE FUNCTION update_position_on_execution()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE positions 
    SET quantity = quantity + CASE 
        WHEN NEW.side = 'BUY' THEN NEW.quantity 
        ELSE -NEW.quantity 
    END,
    last_updated = CURRENT_TIMESTAMP
    WHERE account_id = (SELECT account_id FROM orders WHERE order_id = NEW.order_id)
      AND symbol = NEW.symbol
      AND as_of_date = CURRENT_DATE;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_update_position_on_execution
    AFTER INSERT ON executions
    FOR EACH ROW
    EXECUTE FUNCTION update_position_on_execution();
```

---

## Data Validation Rules

### Business Logic Validation

#### Order Validation Rules
```yaml
order_validation:
  rules:
    - name: "minimum_order_size"
      condition: "quantity >= 1"
      error: "Order quantity must be at least 1"
    
    - name: "maximum_order_size"
      condition: "quantity <= 1000000"
      error: "Order quantity exceeds maximum allowed"
    
    - name: "positive_price_for_limit_orders"
      condition: "order_type != 'LIMIT' OR price > 0"
      error: "Limit orders must have positive price"
    
    - name: "valid_symbol"
      condition: "symbol IN (SELECT symbol FROM securities WHERE is_active = true)"
      error: "Invalid or inactive trading symbol"
    
    - name: "trading_hours"
      condition: "created_time BETWEEN exchange_open_time AND exchange_close_time"
      error: "Order submitted outside trading hours"
```

#### Position Validation Rules
```yaml
position_validation:
  rules:
    - name: "position_limit"
      condition: "ABS(quantity * market_price) <= account_position_limit"
      error: "Position exceeds account limit"
    
    - name: "concentration_limit"
      condition: "(market_value / total_portfolio_value) <= 0.25"
      error: "Position concentration exceeds 25%"
    
    - name: "margin_requirement"
      condition: "margin_used <= buying_power * margin_requirement"
      error: "Insufficient margin for position"
```

#### Risk Limit Validation Rules
```yaml
risk_validation:
  rules:
    - name: "daily_loss_limit"
      condition: "daily_pnl >= -daily_loss_limit"
      error: "Daily loss limit exceeded"
    
    - name: "var_limit"
      condition: "portfolio_var <= var_limit"
      error: "Value at Risk exceeds limit"
    
    - name: "leverage_limit"
      condition: "total_exposure / equity <= max_leverage"
      error: "Leverage exceeds maximum allowed"
```

---

## Data Migration and Versioning

### Schema Versioning
```sql
CREATE TABLE schema_version (
    version_number VARCHAR(20) PRIMARY KEY,
    description TEXT NOT NULL,
    applied_time TIMESTAMP NOT NULL,
    applied_by VARCHAR(50) NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    INDEX idx_applied_time (applied_time)
);

-- Current version tracking
INSERT INTO schema_version VALUES 
    ('1.0.0', 'Initial schema creation', CURRENT_TIMESTAMP, 'system', 'sha256_hash');
```

### Data Migration Scripts
```sql
-- Migration example: Add new column to orders table
-- Version: 1.1.0
ALTER TABLE orders ADD COLUMN algorithm VARCHAR(50);
ALTER TABLE orders ADD COLUMN parent_order_id VARCHAR(50);

-- Update version
INSERT INTO schema_version VALUES 
    ('1.1.0', 'Add algorithm and parent order support', CURRENT_TIMESTAMP, 'system', 'sha256_hash');
```

---

## Performance Optimization

### Partitioning Strategy
```sql
-- Partition market data by date
CREATE TABLE market_data_quotes_partitioned (
    LIKE market_data_quotes INCLUDING ALL
) PARTITION BY RANGE (timestamp);

-- Create monthly partitions
CREATE TABLE market_data_quotes_2024_01 PARTITION OF market_data_quotes_partitioned
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE market_data_quotes_2024_02 PARTITION OF market_data_quotes_partitioned
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
```

### Index Optimization
```sql
-- Composite indexes for common query patterns
CREATE INDEX idx_orders_account_symbol_status 
    ON orders(account_id, symbol, status);

CREATE INDEX idx_executions_order_time 
    ON executions(order_id, execution_time);

CREATE INDEX idx_positions_account_date 
    ON positions(account_id, as_of_date);

-- Partial indexes for filtered queries
CREATE INDEX idx_active_orders 
    ON orders(created_time) 
    WHERE status IN ('NEW', 'PARTIALLY_FILLED');

CREATE INDEX idx_risk_alerts_active 
    ON risk_alerts(account_id, severity) 
    WHERE status = 'ACTIVE';
```

---

## Data Security and Privacy

### Sensitive Data Encryption
```sql
-- Encrypt sensitive columns
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Encrypt passwords
ALTER TABLE client_users ALTER COLUMN password_hash 
    SET DATA TYPE TEXT;

-- Encrypt API keys
ALTER TABLE exchange_configuration ALTER COLUMN secret_key 
    SET DATA TYPE TEXT;

-- Create encryption functions
CREATE OR REPLACE FUNCTION encrypt_data(data TEXT, key TEXT)
RETURNS TEXT AS $$
BEGIN
    RETURN encode(encrypt(data::bytea, key::bytea, 'aes'), 'base64');
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE OR REPLACE FUNCTION decrypt_data(encrypted_data TEXT, key TEXT)
RETURNS TEXT AS $$
BEGIN
    RETURN convert_from(decrypt(decode(encrypted_data, 'base64'), key::bytea, 'aes'), 'UTF8');
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### Data Retention Policies
```sql
-- Archive old audit records
CREATE TABLE audit_trail_archive (
    LIKE audit_trail INCLUDING ALL
);

-- Move records older than 7 years to archive
INSERT INTO audit_trail_archive 
SELECT * FROM audit_trail 
WHERE timestamp < CURRENT_DATE - INTERVAL '7 years';

DELETE FROM audit_trail 
WHERE timestamp < CURRENT_DATE - INTERVAL '7 years';

-- Purge old system logs
DELETE FROM system_logs 
WHERE timestamp < CURRENT_DATE - INTERVAL '90 days';
```

---

## Summary

This comprehensive data dictionary provides:

### ✅ **Complete Entity Definitions**:
- **Core Trading**: Orders, Executions, Positions
- **Client Management**: Clients, Accounts, Users
- **Market Data**: Securities, Quotes, Historical Data
- **Risk Management**: Limits, Alerts, Analytics
- **Settlement**: Instructions, Corporate Actions
- **Compliance**: Rules, Violations, Monitoring
- **Reporting**: Definitions, Instances, Templates
- **Notifications**: Templates, Queue, Delivery
- **Audit**: Trail, Logs, System Events
- **Configuration**: System, Exchange, Reference Data

### 🏗️ **Technical Specifications**:
- **Data Types**: Precise data type definitions
- **Constraints**: Primary keys, foreign keys, check constraints
- **Indexes**: Performance optimization strategies
- **Relationships**: Complete entity relationship mapping
- **Validation Rules**: Business logic validation
- **Security**: Encryption and privacy controls

### 📊 **Data Governance**:
- **Versioning**: Schema versioning and migration
- **Retention**: Data retention and archival policies
- **Quality**: Validation and integrity rules
- **Security**: Access control and encryption

This data dictionary serves as the authoritative reference for all data structures used throughout the Cash Equities Trading Suite implementation.
