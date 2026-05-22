# Payment Service áp dụng 12-Factor App

## 1. Bối cảnh chức năng

### Chức năng

**Online Payment Authorization & Capture**

Chức năng này cho phép khách hàng thanh toán đơn hàng bằng thẻ, ví điện tử hoặc payment gateway bên thứ ba.

### Mục tiêu nghiệp vụ

Khi khách hàng hoàn tất checkout, hệ thống cần:

1. Tạo payment transaction.
2. Gửi yêu cầu thanh toán đến payment gateway.
3. Nhận kết quả authorization/capture.
4. Cập nhật trạng thái payment.
5. Thông báo kết quả cho Order Service.
6. Xử lý webhook, retry, reconciliation và audit.

### Các service liên quan

```text
[Checkout UI]
     |
     v
[Payment Service]
     |----> [Payment Gateway]
     |----> [Payment Database]
     |----> [Message Broker]
     |----> [Fraud/Risk Service]
     |----> [Secret Manager]
     |
     v
[Order Service]
```

### Trạng thái payment

```text
INITIATED
PENDING
AUTHORIZED
CAPTURED
FAILED
CANCELLED
REFUNDED
EXPIRED
```

---

## 2. User Story

### Main User Story

**As a** customer,  
**I want** to pay for my order using my selected payment method,  
**so that** my order can be confirmed after a successful payment.

### Supporting User Stories

#### Payment creation

**As a** checkout system,  
**I want** to create a payment transaction for an order,  
**so that** the payment can be tracked independently from the order.

#### Payment confirmation

**As an** order management system,  
**I want** to receive payment success or failure events,  
**so that** I can update the order status accordingly.

#### Payment support

**As a** customer support agent,  
**I want** to search payment status by order ID or payment ID,  
**so that** I can support customers when payment issues occur.

#### Payment reconciliation

**As a** finance operator,  
**I want** to reconcile internal payment records with gateway settlement data,  
**so that** financial reporting remains accurate.

---

## 3. Functional Scope

### In scope

| Area | Description |
|---|---|
| Payment creation | Create a payment transaction for a valid order |
| Payment authorization | Send authorization request to payment gateway |
| Payment capture | Capture payment immediately or later depending on configuration |
| Webhook handling | Receive asynchronous status updates from gateway |
| Idempotency | Prevent duplicate charges |
| Event publishing | Publish payment result to Order Service |
| Audit trail | Store transaction history and gateway reference |
| Reconciliation | Support scheduled/manual reconciliation with gateway |
| Observability | Logs, metrics, traces, correlation ID |

### Out of scope

| Area | Reason |
|---|---|
| Card data storage | Should be handled by PCI-compliant gateway/tokenization provider |
| Full accounting ledger | Belongs to finance/accounting domain |
| Customer refund UX | Could be separate refund feature |
| Fraud model design | Fraud service is treated as an external/backing service |

---

## 4. Main Flow

### Happy path: immediate capture

1. Customer clicks **Pay Now**.
2. Checkout UI sends payment request to Payment Service.
3. Payment Service validates request:
   - order exists
   - order amount matches
   - currency is supported
   - payment method is allowed
   - idempotency key is valid
4. Payment Service creates payment record with status `PENDING`.
5. Payment Service sends request to payment gateway.
6. Gateway authorizes and captures the payment.
7. Payment Service updates status to `CAPTURED`.
8. Payment Service publishes `PaymentCaptured` event.
9. Order Service receives event and marks order as `PAID`.
10. Customer sees payment success confirmation.

---

## 5. API Design

### Create Payment

```http
POST /payments
```

#### Request

```json
{
  "orderId": "ORD-10001",
  "customerId": "CUS-90001",
  "amount": 1250000,
  "currency": "VND",
  "paymentMethod": "CARD",
  "captureMode": "IMMEDIATE",
  "idempotencyKey": "ORD-10001-PAYMENT-ATTEMPT-1"
}
```

#### Success Response

```json
{
  "paymentId": "PAY-70001",
  "orderId": "ORD-10001",
  "status": "CAPTURED",
  "amount": 1250000,
  "currency": "VND",
  "gatewayTransactionId": "GTW-ABC-123",
  "createdAt": "2026-05-22T10:15:30Z"
}
```

#### Pending Response

```json
{
  "paymentId": "PAY-70002",
  "orderId": "ORD-10002",
  "status": "PENDING",
  "redirectUrl": "https://gateway.example.com/checkout/session/xyz",
  "expiresAt": "2026-05-22T10:30:30Z"
}
```

### Get Payment Status

```http
GET /payments/{paymentId}
```

#### Response

```json
{
  "paymentId": "PAY-70001",
  "orderId": "ORD-10001",
  "status": "CAPTURED",
  "amount": 1250000,
  "currency": "VND",
  "paymentMethod": "CARD",
  "gatewayTransactionId": "GTW-ABC-123",
  "lastUpdatedAt": "2026-05-22T10:15:45Z"
}
```

### Gateway Webhook

```http
POST /webhooks/payment-gateway
```

#### Request

```json
{
  "eventId": "EVT-90001",
  "eventType": "payment.captured",
  "paymentReference": "PAY-70001",
  "gatewayTransactionId": "GTW-ABC-123",
  "amount": 1250000,
  "currency": "VND",
  "occurredAt": "2026-05-22T10:15:40Z"
}
```

Webhook phải được verify bằng signature, timestamp và replay protection.

---

## 6. Acceptance Criteria

### AC1 - Create payment transaction

**Given** the customer has a valid unpaid order,  
**When** the customer submits a payment request,  
**Then** the system creates a payment transaction with status `PENDING`.

### AC2 - Prevent amount tampering

**Given** the frontend sends an amount,  
**When** Payment Service receives the request,  
**Then** the service validates the amount against the authoritative order amount from Order Service.

### AC3 - Successful payment

**Given** the gateway approves the payment,  
**When** Payment Service receives the success response,  
**Then** the payment status is updated to `CAPTURED`,  
**And** a `PaymentCaptured` event is published.

### AC4 - Failed payment

**Given** the gateway rejects the payment,  
**When** Payment Service receives the failure response,  
**Then** the payment status is updated to `FAILED`,  
**And** a safe failure reason is returned to the customer.

### AC5 - Idempotency

**Given** the same request is submitted multiple times with the same idempotency key,  
**When** Payment Service processes the requests,  
**Then** only one payment transaction and one gateway charge are created.

### AC6 - Webhook validation

**Given** a webhook is received from the gateway,  
**When** the webhook signature is invalid,  
**Then** the request is rejected,  
**And** no payment status is changed.

### AC7 - Duplicate webhook

**Given** the same webhook event is received more than once,  
**When** Payment Service processes it,  
**Then** the event is processed only once.

### AC8 - Observability

**Given** a payment request is processed,  
**When** support or operations teams inspect logs/traces,  
**Then** they can trace the transaction by `correlationId`, `paymentId`, `orderId`, and `gatewayTransactionId`.

---

## 7. Applying the 12 Factors

### Factor 1 - Codebase

**Principle:** One codebase, many deployments.

#### Application to Payment Service

Payment Service has one repository:

```text
payment-service/
  src/
  config/
  tests/
  migrations/
  Dockerfile
  pom.xml
  README.md
```

The same codebase is used for:

```text
development
test
staging
production
```

There is no separate production code or staging code. Differences between environments are controlled by configuration, not source code.

#### Good example

```text
PAYMENT_GATEWAY_URL differs by environment
but the source code remains the same.
```

#### Bad example

```java
if (environment.equals("production")) {
    gatewayUrl = "https://live-gateway.example.com";
} else {
    gatewayUrl = "https://sandbox-gateway.example.com";
}
```

#### PO/BA implication

Requirement variants should not force duplicated codebases. Environment-specific behavior should be captured as configuration rules.

---

### Factor 2 - Dependencies

**Principle:** Explicitly declare and isolate dependencies.

#### Application to Payment Service

All dependencies are explicitly declared in build files.

Example dependencies:

```text
Payment gateway SDK
Database driver
Kafka or message broker client
OpenTelemetry client
Validation library
JSON serialization library
Security library
Test containers
```

For a Java/Open Liberty implementation, dependencies might be declared in `pom.xml`.

```xml
<dependencies>
    <dependency>
        <groupId>com.paymentgateway</groupId>
        <artifactId>gateway-sdk</artifactId>
        <version>3.2.1</version>
    </dependency>

    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.4</version>
    </dependency>
</dependencies>
```

#### Good example

The application can be built in CI using only:

```bash
mvn clean package
```

#### Bad example

The application only works because a specific JAR was manually copied into a server folder.

#### PO/BA implication

Non-functional requirements should include dependency governance:

- approved libraries
- vulnerability scanning
- version pinning
- license compliance
- upgrade strategy

---

### Factor 3 - Config

**Principle:** Store config in the environment.

#### Application to Payment Service

Configuration should include:

```text
PAYMENT_GATEWAY_URL
PAYMENT_GATEWAY_API_KEY
PAYMENT_WEBHOOK_SECRET
PAYMENT_CAPTURE_MODE
PAYMENT_RETRY_LIMIT
PAYMENT_TIMEOUT_MS
PAYMENT_CURRENCY_WHITELIST
DB_URL
DB_USERNAME
DB_PASSWORD
BROKER_URL
FRAUD_SERVICE_URL
LOG_LEVEL
```

#### Good example

```yaml
env:
  - name: PAYMENT_GATEWAY_URL
    valueFrom:
      secretKeyRef:
        name: payment-secrets
        key: gateway-url

  - name: PAYMENT_GATEWAY_API_KEY
    valueFrom:
      secretKeyRef:
        name: payment-secrets
        key: gateway-api-key
```

#### Bad example

```java
private static final String API_KEY = "live_secret_abc123";
```

#### PO/BA implication

Configuration items should be identified during requirements refinement because they influence deployment, operations, compliance, and release governance.

---

### Factor 4 - Backing Services

**Principle:** Treat backing services as attached resources.

#### Application to Payment Service

Payment Service depends on several backing services:

| Backing Service | Example | Purpose |
|---|---|---|
| Database | PostgreSQL | Store payment records |
| Payment gateway | Stripe, Adyen, MoMo, VNPay | Authorize/capture payment |
| Broker | Kafka, RabbitMQ | Publish payment events |
| Secret manager | Vault, Kubernetes Secret | Store credentials |
| Fraud service | Risk engine | Risk scoring |
| Cache | Redis | Optional idempotency or rate limiting |
| Observability | OpenTelemetry collector | Tracing and metrics |

The service should not care whether the gateway is sandbox or production. It only receives the endpoint and credentials through config.

#### Good example

```text
Staging attaches to sandbox gateway.
Production attaches to live gateway.
Same code, different attached resources.
```

#### Bad example

The service has gateway-specific logic scattered across business rules, making replacement expensive.

#### PO/BA implication

External systems should be captured as replaceable dependencies with clear contracts, not hidden assumptions.

---

### Factor 5 - Build, Release, Run

**Principle:** Strictly separate build and run stages.

#### Application to Payment Service

The delivery pipeline should separate:

| Stage | Description |
|---|---|
| Build | Compile code, run tests, create artifact/container image |
| Release | Combine artifact with environment config |
| Run | Execute the application process |

Example:

```text
Build:
payment-service:1.8.0

Release:
payment-service:1.8.0 + production config

Run:
Kubernetes starts pods from the release
```

#### Good example

Same image deployed to staging and production:

```text
registry.example.com/payment-service:1.8.0
```

#### Bad example

Rebuilding the artifact during production deployment with production-specific values embedded.

#### PO/BA implication

Release notes should distinguish:

- functionality released
- configuration changed
- migration executed
- operational toggles enabled/disabled

---

### Factor 6 - Processes

**Principle:** Execute the app as one or more stateless processes.

#### Application to Payment Service

Payment Service must not store critical payment state in local memory.

State should be stored in:

```text
Payment database
Event log
Gateway transaction reference
Audit table
```

#### Good example

If a pod crashes after gateway authorization but before response to frontend, the payment can be recovered through:

```text
idempotency key
gateway transaction ID
payment transaction record
webhook callback
reconciliation job
```

#### Bad example

A payment session exists only in memory inside one server instance.

#### PO/BA implication

Requirements should explicitly define persistent states and recovery behavior.

---

### Factor 7 - Port Binding

**Principle:** Export services via port binding.

#### Application to Payment Service

Payment Service exposes HTTP endpoints on a port such as `8080`.

```text
/payment-service running on port 8080
```

In Kubernetes:

```yaml
ports:
  - containerPort: 8080
```

Service endpoints:

```http
POST /payments
GET /payments/{paymentId}
POST /payments/{paymentId}/capture
POST /webhooks/payment-gateway
GET /health
GET /metrics
```

#### Good example

The service is self-contained and can be run locally:

```bash
docker run -p 8080:8080 payment-service:1.8.0
```

#### Bad example

The app can only run when manually deployed into a specific shared application server.

#### PO/BA implication

API availability and endpoint ownership should be part of service-level design.

---

### Factor 8 - Concurrency

**Principle:** Scale out via the process model.

#### Application to Payment Service

When traffic increases, scale the service horizontally:

```text
3 replicas -> 10 replicas -> 30 replicas
```

Concurrency must be safe for payment processing.

Critical controls:

| Risk | Control |
|---|---|
| Duplicate payment request | Idempotency key |
| Race condition on same order | DB unique constraint |
| Duplicate webhook | Event ID deduplication |
| Concurrent capture | Optimistic locking |
| Multiple consumers | Consumer group and transaction boundary |

#### Example database constraints

```sql
CREATE UNIQUE INDEX ux_payment_idempotency
ON payments(idempotency_key);

CREATE UNIQUE INDEX ux_payment_order_attempt
ON payments(order_id, payment_attempt_no);
```

#### Good example

Multiple replicas can process different payments safely.

#### Bad example

Only one instance can run because the service uses local file locks.

#### PO/BA implication

Business rules must define duplicate submission behavior, retry behavior, and conflict resolution.

---

### Factor 9 - Disposability

**Principle:** Maximize robustness with fast startup and graceful shutdown.

#### Application to Payment Service

Payment Service should:

- start quickly
- stop gracefully
- not lose in-flight messages
- not create inconsistent payment state
- support retry after interruption

#### Graceful shutdown behavior

When the pod receives termination signal:

1. Stop accepting new requests.
2. Finish active request if possible.
3. For message consumers, stop polling new messages.
4. Commit broker offset only after successful processing.
5. Release DB connections.
6. Exit cleanly.

#### Good example

A payment event is processed at least once but safely due to idempotency.

#### Bad example

The service crashes mid-payment and loses the only copy of the transaction status.

#### PO/BA implication

Acceptance criteria should include interruption scenarios, not only happy paths.

---

### Factor 10 - Dev/Prod Parity

**Principle:** Keep development, staging, and production as similar as possible.

#### Application to Payment Service

Environments should be similar in:

| Aspect | Dev/Test/Staging/Prod expectation |
|---|---|
| Runtime | Same runtime family |
| Database | Same database type where possible |
| Broker | Same broker technology where possible |
| Gateway | Sandbox vs live, same API contract |
| Deployment | Same container mechanism |
| Migration | Same migration tool |
| Observability | Same logging/tracing pattern |

#### Good example

Staging uses the same schema migration and gateway integration pattern as production.

#### Bad example

Development uses in-memory DB, staging uses MySQL, production uses PostgreSQL, causing late defects.

#### PO/BA implication

UAT should validate flows in an environment close to production, especially for payment gateway behavior.

---

### Factor 11 - Logs

**Principle:** Treat logs as event streams.

#### Application to Payment Service

Payment Service writes structured logs to stdout/stderr. It does not manage log files itself.

Example log:

```json
{
  "timestamp": "2026-05-22T10:15:45Z",
  "level": "INFO",
  "service": "payment-service",
  "event": "PAYMENT_CAPTURED",
  "paymentId": "PAY-70001",
  "orderId": "ORD-10001",
  "gatewayTransactionId": "GTW-ABC-123",
  "correlationId": "CORR-55501",
  "amount": 1250000,
  "currency": "VND",
  "latencyMs": 842
}
```

#### Must not log

```text
Card number
CVV
Full token
Raw gateway secret
Personal sensitive data
Full authorization header
```

#### Good example

Logs are collected by a platform such as ELK, Splunk, Datadog, CloudWatch, OpenTelemetry collector, or equivalent.

#### Bad example

Application writes payment logs to local files inside the container and support teams SSH into pods to inspect them.

#### PO/BA implication

Auditability and supportability should be explicitly defined as non-functional requirements.

---

### Factor 12 - Admin Processes

**Principle:** Run admin and management tasks as one-off processes.

#### Application to Payment Service

Admin tasks should be run from the same codebase and release, not random local scripts.

Examples:

| Admin Process | Purpose |
|---|---|
| DB migration | Apply schema changes |
| Payment reconciliation | Compare internal records with gateway settlement |
| Failed event replay | Re-publish failed payment events |
| Webhook replay | Reprocess verified webhook events |
| Secret rotation validation | Validate new gateway credentials |
| Expired payment cleanup | Mark stale pending payments as `EXPIRED` |
| Refund backfill | Sync historical refund statuses |

Example:

```bash
payment-service reconcile --date=2026-05-22
payment-service replay-events --status=FAILED --from=2026-05-21
payment-service migrate-db
```

#### Good example

The reconciliation job runs as a Kubernetes Job using the same image version as the running service.

#### Bad example

A finance operator runs an unversioned SQL script from a laptop.

#### PO/BA implication

Operational workflows should be part of the product backlog, not treated as afterthoughts.

---

## 8. Non-Functional Requirements

### Reliability

| Requirement | Target |
|---|---|
| Payment API availability | 99.9% or agreed SLA |
| Gateway timeout handling | Timeout must not create duplicate charges |
| Retry strategy | Retry only for safe/transient failures |
| Webhook processing | Idempotent |
| Recovery | Reconciliation can recover unknown states |

### Performance

| Requirement | Target |
|---|---|
| Create payment response time | P95 under 1.5s excluding customer redirect flows |
| Webhook processing | P95 under 500ms |
| Status lookup | P95 under 300ms |
| Startup time | Fast enough for autoscaling and rolling deployment |

### Security

| Area | Requirement |
|---|---|
| Secrets | Stored in secret manager, not source code |
| Webhook | Signature verification required |
| API access | Authenticated and authorized |
| Sensitive data | Do not store card PAN/CVV |
| Logging | Mask sensitive fields |
| Transport | TLS required |
| Audit | Payment state changes must be auditable |

### Compliance

Depending on business context, payment features may need to consider:

- PCI DSS scope reduction
- data retention
- audit logging
- access control
- regional privacy requirements
- settlement reporting

---

## 9. Data Model

### Payment table

```sql
CREATE TABLE payments (
    payment_id VARCHAR(64) PRIMARY KEY,
    order_id VARCHAR(64) NOT NULL,
    customer_id VARCHAR(64) NOT NULL,
    amount BIGINT NOT NULL,
    currency VARCHAR(3) NOT NULL,
    status VARCHAR(32) NOT NULL,
    payment_method VARCHAR(32) NOT NULL,
    capture_mode VARCHAR(32) NOT NULL,
    idempotency_key VARCHAR(128) NOT NULL UNIQUE,
    gateway_transaction_id VARCHAR(128),
    gateway_name VARCHAR(64),
    failure_code VARCHAR(64),
    failure_reason VARCHAR(255),
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

### Payment event table

```sql
CREATE TABLE payment_events (
    event_id VARCHAR(128) PRIMARY KEY,
    payment_id VARCHAR(64) NOT NULL,
    event_type VARCHAR(64) NOT NULL,
    source VARCHAR(64) NOT NULL,
    payload_hash VARCHAR(128),
    processed_at TIMESTAMP NOT NULL
);
```

### Payment audit table

```sql
CREATE TABLE payment_audit (
    audit_id VARCHAR(64) PRIMARY KEY,
    payment_id VARCHAR(64) NOT NULL,
    previous_status VARCHAR(32),
    new_status VARCHAR(32) NOT NULL,
    reason VARCHAR(255),
    changed_by VARCHAR(64),
    changed_at TIMESTAMP NOT NULL
);
```

---

## 10. Event Design

### PaymentCaptured event

```json
{
  "eventId": "EVT-PAY-10001",
  "eventType": "PaymentCaptured",
  "occurredAt": "2026-05-22T10:15:45Z",
  "correlationId": "CORR-55501",
  "payload": {
    "paymentId": "PAY-70001",
    "orderId": "ORD-10001",
    "amount": 1250000,
    "currency": "VND",
    "gatewayTransactionId": "GTW-ABC-123"
  }
}
```

### PaymentFailed event

```json
{
  "eventId": "EVT-PAY-10002",
  "eventType": "PaymentFailed",
  "occurredAt": "2026-05-22T10:16:02Z",
  "correlationId": "CORR-55502",
  "payload": {
    "paymentId": "PAY-70002",
    "orderId": "ORD-10002",
    "failureCode": "INSUFFICIENT_FUNDS",
    "retryable": false
  }
}
```

---

## 11. Error Handling

### Error categories

| Category | Example | Handling |
|---|---|---|
| Validation error | Invalid amount/currency | Reject request |
| Business error | Order already paid | Return conflict |
| Gateway decline | Insufficient funds | Mark failed |
| Gateway timeout | No response | Mark pending/unknown, reconcile later |
| Duplicate request | Same idempotency key | Return existing result |
| Duplicate webhook | Same event ID | Ignore safely |
| Internal error | DB unavailable | Return retryable error |

### Important rule

A timeout from the gateway must **not automatically mean payment failed**.

Safer handling:

```text
Gateway timeout
 -> mark payment as PENDING or UNKNOWN
 -> wait for webhook
 -> run reconciliation if no webhook received
```

This is critical to avoid charging the customer while showing failed status.

---

## 12. Definition of Done

A payment feature should not be considered done unless these are covered:

- API implemented and documented.
- Idempotency implemented.
- Webhook signature validation implemented.
- Duplicate webhook handling implemented.
- Payment status state machine implemented.
- Events published to Order Service.
- Logs include correlation ID.
- Sensitive fields are masked.
- Config externalized.
- Health check endpoint available.
- Metrics available.
- DB migration scripted.
- Reconciliation/admin process available.
- Automated tests cover happy path, failure path, retry, duplicate request, duplicate webhook.
- Deployment pipeline separates build, release, and run.
- Service can run multiple replicas safely.
- Graceful shutdown tested.

---

## 13. Mapping Summary

| 12-Factor | Payment Service implementation |
|---|---|
| Codebase | One Git repo, many deployments |
| Dependencies | Explicit build dependencies |
| Config | Environment variables and secret manager |
| Backing services | DB, gateway, broker, fraud service as attached resources |
| Build, release, run | Immutable image + environment-specific release config |
| Processes | Stateless service, persistent state in DB/event store |
| Port binding | HTTP service exposed on configured port |
| Concurrency | Horizontal scaling with idempotency and locking |
| Disposability | Fast startup, graceful shutdown, safe retry |
| Dev/prod parity | Similar runtime, DB, broker, gateway contract |
| Logs | Structured event streams to stdout/stderr |
| Admin processes | Migration, reconciliation, replay as one-off jobs |

---

## 14. One-sentence final description

**Payment Service được thiết kế như một 12-Factor cloud-native service: một codebase duy nhất, dependency rõ ràng, config externalized, backing services có thể thay thế, build/release/run tách biệt, runtime stateless, API qua port binding, scale ngang an toàn bằng idempotency, graceful shutdown, môi trường dev/staging/prod tương đồng, structured logs, và các operational/admin tasks được chạy như one-off processes từ cùng release.**
