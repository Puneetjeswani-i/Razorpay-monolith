# Razorpay Clone — Monolith

A Razorpay-style payment gateway backend built as a single **Spring Boot** application. It covers the core flow of a real payment platform: merchant onboarding, API keys, orders, payments across multiple methods, card tokenization, webhooks and settlements.

> The microservices version of this project lives in a separate repo: [Razorpay-microservices](https://github.com/Puneetjeswani-i/Razorpay-microservices).

## Tech stack

| Area | Technology |
|---|---|
| Language / framework | Java 25, Spring Boot 4 (Web MVC, Data JPA, Validation) |
| Database | PostgreSQL |
| Cache / rate limiting / idempotency | Redis |
| Messaging | Apache Kafka |
| Security | Spring Security, JWT (jjwt), API key authentication |
| Mapping / boilerplate | MapStruct, Lombok |
| Local infrastructure | Docker Compose |

## Features

- **Merchant onboarding:** signup and login with JWT authentication
- **API key management:** create, list, revoke and rotate merchant API keys, cached in Redis
- **Orders and payments:** create orders and initiate payments by **Card, UPI or Net Banking**
- **Strategy and adapter patterns:** one payment processor and gateway adapter per payment method
- **Payment state machine:** controlled status transitions with a full transition log
- **Card vault:** card tokenization with AES encryption, so raw card data is never stored
- **Rate limiting:** fixed window, sliding window (Redis Lua script) and token bucket implementations
- **Idempotency:** a Redis-backed `Idempotency-Key` filter prevents duplicate payments
- **Transactional outbox:** payment and order events are written to an outbox table and published to Kafka reliably
- **Webhooks:** Kafka consumer, Redis retry queue with backoff, signed delivery and a dead letter queue (DLQ)
- **Settlement engine:** batches captured payments per merchant and simulates bank transfers
- **Bank simulator:** a configurable bank callback simulator with per-method delay, success rate and chaos modes

## Project structure

```
src/main/java/com/codingshuttle/razorpay/
├── common/       # shared entities, enums, exceptions, rate limiting, idempotency, config
├── merchant/     # merchants, auth, API keys, webhook config, security
├── payment/      # orders, payments, gateway adapters, processors, state machine, outbox
├── vault/        # card tokenization and encryption
└── operations/   # webhook delivery and settlement engine
```

## API overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/v1/auth/signup` | Register a merchant |
| POST | `/v1/auth/login` | Log in and receive a JWT |
| POST / GET | `/v1/merchants/api-keys` | Create / list API keys |
| POST | `/v1/merchants/api-keys/{keyId}/rotate` | Rotate an API key |
| POST / GET | `/v1/merchants/webhooks` | Create / list webhook configs |
| GET / PUT / DELETE | `/v1/merchants/webhooks/{id}` | Read / update / delete a webhook config |
| POST | `/v1/orders` | Create an order |
| POST | `/v1/payments` | Initiate a payment |
| POST | `/v1/payments/{paymentId}/capture` | Capture a payment |
| POST | `/v1/vault/tokenize` | Tokenize a card |

## Getting started

### Prerequisites

- Java 25
- Docker and Docker Compose

### 1. Start PostgreSQL, Redis and Kafka

```bash
docker compose -f services.docker-compose.yaml up -d
```

This also starts Confluent Control Center at http://localhost:9021 for viewing Kafka topics.

### 2. Run the application

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

### Configuration

Connection settings are read from environment variables, with local defaults in `src/main/resources/application.yaml`:

| Variable | Default |
|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/razorpay-db` |
| `DB_USER` / `DB_PASS` | values from `services.docker-compose.yaml` |
| `REDIS_HOST` / `REDIS_PORT` | `localhost` / `6379` |
| `KAFKA_BROKERS` | `localhost:29092` |
| `VAULT_MASTER_KEY` | none, required (`openssl rand -base64 32`) |
| `JWT_SECRET` | none, required (`openssl rand -base64 32`) |

> The JWT secret and vault master key are never stored in the repository. Set both before starting the app.

## Planned: refund flow

- `RefundStatus` enum and `Refund` entity
- `RefundStateMachine` with refund events
- `RefundRepository` and `RefundService`
- Scheduled `RefundProcessor` that picks up `PENDING` / `PROCESSING` refunds
- `RefundController`: `POST /v1/payments/{paymentId}/refund` and `GET /v1/payments/refunds/{refundId}`
