# RabbitMQ OTP Email Service

A Spring Boot application demonstrating asynchronous **One-Time Password (OTP)** generation and email delivery decoupled through **RabbitMQ** message queues.

## Description

Instead of sending SMTP emails synchronously inside an HTTP request thread, this service exposes a REST endpoint (`POST /otp/send`) that generates a 6-digit OTP, publishes a message payload (`MailBody`) to a RabbitMQ queue via `OtpProducer`, and processes email delivery asynchronously in `OtpConsumer` using Spring's `JavaMailSender`.

### Key Features

- **REST Endpoint (`OtpController`)**: Generates a 6-digit numeric OTP and queues it for delivery.
- **AMQP Messaging (`RabbitConfig`, `OtpProducer`, `OtpConsumer`)**: Decouples HTTP request handling from SMTP latency and transient email errors.
- **SMTP Integration (`EmailService`)**: Sends OTP emails via Gmail SMTP (`smtp.gmail.com:587` with STARTTLS).
- **Environment-Driven Credentials**: Configurable mail credentials and toggle via `EMAIL_USERNAME`, `EMAIL_PASSWORD`, and `MAIL_ENABLED`.

## Architecture Flow

```mermaid
sequenceDiagram
    participant Client
    participant OtpController
    participant OtpProducer
    participant RabbitMQ
    participant OtpConsumer
    participant EmailService

    Client->>OtpController: POST /otp/send?email=user@example.com
    OtpController->>OtpProducer: sendOtp(email, 6-digit OTP)
    OtpProducer->>RabbitMQ: Publish MailBody message
    OtpController-->>Client: 200 OK ("OTP enviado para fila: ...")
    RabbitMQ-->>OtpConsumer: Deliver queued message
    OtpConsumer->>EmailService: Dispatch email via SMTP
```

## Prerequisites

- **Java 21+**
- **Maven 3.9+** (or included `./mvnw` wrapper)
- **RabbitMQ** broker running on `localhost:5672` (configured with virtual host `demo`, user `demo`, password `demo` in `src/main/resources/application.yaml`)
- SMTP account credentials (e.g., Gmail App Password)

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Disaster-Loki/rabbitmq.git
   cd rabbitmq
   ```

2. **Start RabbitMQ** (example via Docker):
   ```bash
   docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 \
     -e RABBITMQ_DEFAULT_USER=demo \
     -e RABBITMQ_DEFAULT_PASS=demo \
     -e RABBITMQ_DEFAULT_VHOST=demo \
     rabbitmq:3-management
   ```

3. **Set environment variables:**
   ```bash
   export EMAIL_USERNAME="your-email@gmail.com"
   export EMAIL_PASSWORD="your-app-password"
   export MAIL_ENABLED=true
   ```

4. **Run the application:**
   ```bash
   ./mvnw spring-boot:run
   ```

5. **Trigger an OTP email:**
   ```bash
   curl -X POST "http://localhost:8080/otp/send?email=recipient@example.com"
   ```

## Project Structure

- `src/main/java/com/rabbitmq/rabbitmq/config/RabbitConfig.java` — Queue, exchange, binding, and JSON message converter setup.
- `src/main/java/com/rabbitmq/rabbitmq/controller/OtpController.java` — `POST /otp/send` endpoint.
- `src/main/java/com/rabbitmq/rabbitmq/producer/OtpProducer.java` — Publishes OTP messages to RabbitMQ.
- `src/main/java/com/rabbitmq/rabbitmq/consumer/OtpConsumer.java` — Consumes queued OTP payloads.
- `src/main/java/com/rabbitmq/rabbitmq/service/EmailService.java` — SMTP mail sender service.
- `src/main/resources/application.yaml` — Server, RabbitMQ, and SMTP configuration.
