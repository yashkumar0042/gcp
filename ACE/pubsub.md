# Google Cloud Pub/Sub – Detailed Notes

**GCP Associate Cloud Engineer (ACE) | Theory + Architecture + Real-world Examples + GUI & CLI Labs**

# 1. What is Google Cloud Pub/Sub?

Google Cloud Pub/Sub (Publish/Subscribe) is a fully managed, serverless, asynchronous messaging service that allows applications to communicate with each other by exchanging messages.

It enables applications to produce and consume messages independently without establishing direct connections with each other.

Pub/Sub is commonly used for:

- Event-driven architecture
- Microservices communication
- Real-time data ingestion
- Application integration
- IoT data processing
- Centralized logging
- Real-time analytics

Google manages the underlying messaging infrastructure, availability and scalability. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/pubsub_overview?utm_source=chatgpt.com)

---

# 2. Why Do We Need Pub/Sub?

Consider an e-commerce application like Amazon.

Whenever a customer places an order, multiple operations need to happen.

- Process payment.
- Update inventory.
- Send confirmation email.
- Notify the delivery department.
- Update analytics.

## 2.1 Without Pub/Sub – Synchronous Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Order Service]
    B --> C[Payment Service]
    B --> D[Inventory Service]
    B --> E[Email Service]
    B --> F[Delivery Service]
    B --> G[Analytics Service]
```

The Order Service directly communicates with multiple downstream services.

### Problems

- Tight coupling between applications.
- Downstream failures can delay order processing.
- Increased response time.
- Difficult to scale independently.
- Adding new services requires changes to the producer.
- Retry management becomes complicated.

## 2.2 With Pub/Sub – Asynchronous Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Order Service]
    B --> C[Pub/Sub Topic]
    C --> D[Payment Subscription]
    C --> E[Inventory Subscription]
    C --> F[Email Subscription]
    C --> G[Analytics Subscription]
    D --> H[Payment Service]
    E --> I[Inventory Service]
    F --> J[Email Service]
    G --> K[Analytics Service]
```

The Order Service publishes an event to Pub/Sub.

Each downstream service receives the event independently through its own subscription.

If the Email Service goes down, other services can continue processing. The Email Service can receive pending messages when it recovers, subject to message retention.

### Benefits

| Feature | Benefit |
|---|---|
| Loose coupling | Services operate independently |
| Asynchronous communication | Publisher does not wait for downstream processing |
| Scalability | Consumers can scale independently |
| Fault tolerance | Failed messages can be redelivered |
| Fan-out | Multiple applications receive the same event |
| Serverless | No messaging servers to manage |

---

# 3. Core Components of Pub/Sub

```mermaid
flowchart LR
    A[Publisher] -->|Publish| B[Topic]
    B --> C[Subscription A]
    B --> D[Subscription B]
    C --> E[Subscriber A]
    D --> F[Subscriber B]
```

| Component | Description |
|---|---|
| Publisher | Application that sends messages |
| Topic | Named resource where messages are published |
| Message | Actual information being transmitted |
| Subscription | Resource that tracks delivery of topic messages |
| Subscriber | Application that consumes messages |
| Acknowledgment | Confirmation of successful processing |
| Dead-letter topic | Destination for repeatedly unsuccessful messages |
| Schema | Defines the expected message structure |

## 3.1 Publisher

A publisher is an application or service that sends messages to a Pub/Sub topic.

### Examples

- E-commerce application publishing orders.
- IoT device gateway publishing temperature readings.
- Banking application publishing transactions.
- Cloud Storage publishing object notifications.
- Application publishing operational events.

### CLI example

```bash
gcloud pubsub topics publish orders-topic \
  --message="New order received"
```

The publisher does not need to know which applications are consuming the message.

## 3.2 Topic

A topic is a named resource to which publishers send messages.

Multiple publishers can publish to the same topic, and multiple subscriptions can be attached to it.

### Examples

```text
orders-topic
payment-topic
inventory-topic
application-logs
customer-notifications
```

### Create a topic

```bash
gcloud pubsub topics create orders-topic
```

### List topics

```bash
gcloud pubsub topics list
```

### Describe a topic

```bash
gcloud pubsub topics describe orders-topic
```

**Important:** By default, a subscription receives messages published after its creation. To recover earlier messages, appropriate topic retention and replay configuration must exist.

## 3.3 Message

A message is the actual data transferred between applications.

### Sample order message

```json
{
  "order_id": 1001,
  "customer_name": "Rahul",
  "product": "Laptop",
  "amount": 65000,
  "city": "Bengaluru",
  "status": "PLACED"
}
```

### Message components

| Component | Description |
|---|---|
| Data | Actual message payload |
| Attributes | Optional key-value metadata |
| Message ID | Identifier assigned by Pub/Sub |
| Publish time | Timestamp assigned by Pub/Sub |
| Ordering key | Optional key for ordered delivery |

### Publish a message with attributes

```bash
gcloud pubsub topics publish orders-topic \
  --message='{"order_id":1001,"amount":65000}' \
  --attribute="country=India,category=electronics"
```

Attributes are useful for filtering messages without reading their payload.

## 3.4 Subscription

A subscription establishes a delivery relationship between a topic and its consumers.

Each subscription independently tracks which messages have been acknowledged.

### Create a subscription

```bash
gcloud pubsub subscriptions create orders-sub \
  --topic=orders-topic
```

### List subscriptions

```bash
gcloud pubsub subscriptions list
```

### Describe a subscription

```bash
gcloud pubsub subscriptions describe orders-sub
```

A subscription is attached to one topic, while a topic can have multiple subscriptions.

## 3.5 Subscriber

A subscriber is an application that receives and processes messages from a subscription.

Examples include:

- Compute Engine application
- GKE application
- Cloud Run service
- Dataflow pipeline
- Python or Java application

### Receive a message

```bash
gcloud pubsub subscriptions pull orders-sub \
  --limit=10 \
  --auto-ack
```

---

# 4. Pub/Sub Messaging Patterns

## 4.1 One-to-One Messaging

One publisher communicates with one subscriber.

```mermaid
flowchart LR
    A[Order Service] --> B[Topic]
    B --> C[Subscription]
    C --> D[Payment Service]
```

**Use case:** A background payment processing application.

## 4.2 One-to-Many Messaging – Fan-out

A single published message is made available independently to multiple subscriptions.

```mermaid
flowchart TD
    A[Order Publisher] --> B[Orders Topic]
    B --> C[Email Subscription]
    B --> D[Inventory Subscription]
    B --> E[Analytics Subscription]
    C --> F[Email Application]
    D --> G[Inventory Application]
    E --> H[BigQuery Pipeline]
```

Suppose 100 messages are published.

| Subscription | Messages available |
|---|---:|
| Email subscription | 100 |
| Inventory subscription | 100 |
| Analytics subscription | 100 |
| Total logical deliveries | 300 |

Each subscription maintains its own acknowledgment status.

## 4.3 Load Balancing – Competing Consumers

Multiple subscribers consume messages from the same subscription.

```mermaid
flowchart TD
    A[Publisher] --> B[Topic]
    B --> C[Shared Subscription]
    C --> D[Worker 1]
    C --> E[Worker 2]
    C --> F[Worker 3]
```

Suppose 300 messages are published.

An illustrative distribution might be:

| Subscriber | Messages processed |
|---|---:|
| Worker 1 | 110 |
| Worker 2 | 100 |
| Worker 3 | 90 |

Pub/Sub distributes the workload among available consumers. Equal distribution is not guaranteed, and redelivery can occur.

### Important ACE exam concept

| Requirement | Solution |
|---|---|
| Every application should receive every event | Multiple subscriptions |
| Multiple workers should share the workload | Multiple subscribers on one subscription |

---

# 5. Types of Pub/Sub Subscriptions

Pub/Sub provides pull, push and export subscriptions. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/subscription-overview?utm_source=chatgpt.com)

## 5.1 Pull Subscription

In a pull subscription, the subscriber initiates requests to receive messages from Pub/Sub.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant T as Pub/Sub
    participant S as Subscriber
    P->>T: Publish message
    S->>T: Request messages
    T-->>S: Deliver message
    S->>S: Process message
    S->>T: Acknowledge
```

### Use cases

- Compute Engine applications
- GKE workers
- Data processing applications
- High-throughput consumers
- Applications requiring flow control

### Advantages

- Subscriber controls consumption rate.
- No publicly accessible subscriber endpoint is required.
- Supports exactly-once delivery.
- Supports StreamingPull through client libraries.

### CLI example

```bash
gcloud pubsub subscriptions create pull-sub \
  --topic=orders-topic
```

```bash
gcloud pubsub subscriptions pull pull-sub \
  --limit=5 \
  --auto-ack
```

## 5.2 Push Subscription

In a push subscription, Pub/Sub sends messages to a configured HTTPS endpoint.

The application receives messages automatically.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant T as Pub/Sub
    participant C as Cloud Run
    P->>T: Publish message
    T->>C: HTTPS POST request
    C->>C: Process message
    C-->>T: HTTP 204 acknowledgment
```

### Use cases

- Cloud Run applications
- Webhooks
- HTTP-based microservices
- Event-driven serverless applications

### CLI example

```bash
gcloud pubsub subscriptions create push-sub \
  --topic=orders-topic \
  --push-endpoint="https://YOUR-SERVICE-URL/events" \
  --push-auth-service-account="PUSH_SA_EMAIL"
```

For authenticated Cloud Run delivery, the push service account must have permission to invoke the Cloud Run service.

## 5.3 BigQuery Subscription

A BigQuery subscription writes Pub/Sub messages directly into an existing BigQuery table.

```mermaid
flowchart LR
    A[Application] --> B[Pub/Sub]
    B --> C[BigQuery Subscription]
    C --> D[BigQuery Table]
```

### Use cases

- Application event analytics
- Transaction history
- Clickstream ingestion
- Raw event storage

A custom consumer application is unnecessary when the messages can be written directly using supported schema mappings.

## 5.4 Cloud Storage Subscription

A Cloud Storage subscription writes messages into files inside a Cloud Storage bucket.

```mermaid
flowchart LR
    A[IoT Devices] --> B[Pub/Sub]
    B --> C[Cloud Storage Subscription]
    C --> D[Cloud Storage Bucket]
```

### Use cases

- Log archival
- Historical event storage
- Raw data lake ingestion
- Future batch processing

## Subscription comparison

| Feature | Pull | Push | BigQuery | Cloud Storage |
|---|---|---|---|---|
| Delivery initiated by | Subscriber | Pub/Sub | Pub/Sub | Pub/Sub |
| Destination | Application | HTTPS endpoint | Table | Bucket |
| Custom application | Required | Required | No | No |
| Exactly-once option | Yes | No | No | No |
| Example | GKE worker | Cloud Run | Analytics | Archival |

---

# 6. Acknowledgment – ACK and NACK

## 6.1 ACK

ACK means acknowledgment.

After a subscriber successfully processes a message, it sends an acknowledgment to Pub/Sub.

```mermaid
flowchart TD
    A[Receive Message] --> B[Process Message]
    B --> C{Successful?}
    C -->|Yes| D[Send ACK]
    C -->|No| E[Send NACK or Let Deadline Expire]
    E --> F[Redelivery]
    F --> A
    D --> G[Processing Complete]
```

Once acknowledged, Pub/Sub normally stops delivering that message to the subscription.

## 6.2 NACK

NACK means negative acknowledgment.

It indicates that the subscriber could not successfully process the message and requests redelivery.

### Example

A payment application receives a message but cannot connect to its database.

The subscriber sends a NACK, and Pub/Sub schedules another delivery attempt according to the retry policy.

## 6.3 Acknowledgment Deadline

The acknowledgment deadline defines how long Pub/Sub initially waits for an acknowledgment before the message becomes eligible for redelivery.

| Configuration | Value |
|---|---:|
| Default | 10 seconds |
| Minimum | 10 seconds |
| Maximum | 600 seconds |

Client libraries can extend the deadline while processing continues. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/subscription-properties?utm_source=chatgpt.com)

### Configure acknowledgment deadline

```bash
gcloud pubsub subscriptions update orders-sub \
  --ack-deadline=60
```

### Example

- Message received at 10:00:00.
- ACK deadline is 60 seconds.
- Subscriber crashes before acknowledging it.
- After the deadline expires, the message becomes eligible for redelivery.

**Production best practice:** Acknowledge a message only after its required processing has been completed successfully.

---

# 7. Message Delivery Guarantees

## 7.1 At-least-once Delivery

This is the default Pub/Sub delivery model.

A message can be delivered more than once.

### Example

1. Subscriber receives an order.
2. Subscriber successfully updates the database.
3. Subscriber crashes before sending ACK.
4. Pub/Sub redelivers the message.
5. The database operation might execute again.

To prevent duplicate business operations, applications should implement idempotency.

### What is idempotency?

Idempotency means performing the same operation multiple times produces the same intended final result.

For example, a payment application can use a unique transaction ID and a database uniqueness constraint to prevent duplicate charges.

## 7.2 Exactly-once Delivery

Pub/Sub supports exactly-once delivery for pull subscriptions, including StreamingPull, within its regional guarantee.

After a successful acknowledgment, Pub/Sub prevents further delivery of that message under the supported conditions.

```bash
gcloud pubsub subscriptions create exact-orders-sub \
  --topic=orders-topic \
  --enable-exactly-once-delivery
```

| Feature | At-least-once | Exactly-once |
|---|---|---|
| Default | Yes | No |
| Duplicate deliveries | Possible | Controlled by delivery guarantee |
| Pull subscription | Supported | Supported |
| Push subscription | Supported | Unsupported |
| Processing overhead | Lower | Potentially higher |
| Use case | Logs and telemetry | Sensitive transaction processing |

Exactly-once delivery cannot eliminate duplicate events published separately or guarantee that external database operations execute only once. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery?utm_source=chatgpt.com)

---

# 8. Message Ordering

By default, Pub/Sub does not guarantee message delivery order.

Consider the following order events.

```text
Order Created
Payment Completed
Order Shipped
Order Delivered
```

Without ordering enabled, consumers might receive these events in a different sequence.

## Ordering key

An ordering key groups related messages that must be delivered in sequence.

| Message | Ordering key |
|---|---|
| Order 101 Created | order-101 |
| Order 101 Paid | order-101 |
| Order 101 Shipped | order-101 |
| Order 102 Created | order-102 |

Messages with the same ordering key can be delivered in publication order when ordering is correctly configured and messages for that key are published in the same region.

Different ordering keys can be processed independently. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/ordering?utm_source=chatgpt.com)

### Create an ordered subscription

```bash
gcloud pubsub subscriptions create ordered-sub \
  --topic=orders-topic \
  --enable-message-ordering
```

The publisher must also supply ordering keys and use the appropriate ordering configuration.

### Use cases

- Banking transactions
- Shipment tracking
- Order lifecycle management
- User activity sequences

---

# 9. Message Retention

Message retention determines how long messages remain available in Pub/Sub.

## Subscription retention

| Property | Value |
|---|---|
| Default retention | 7 days |
| Minimum retention | 10 minutes |
| Maximum retention | 31 days |
| Retain acknowledged messages | Disabled by default |
| Default inactive subscription expiration | 31 days |

Additional storage charges can apply when retaining unacknowledged messages beyond 24 hours. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/subscription-properties?utm_source=chatgpt.com)

### Configure retention

```bash
gcloud pubsub subscriptions update orders-sub \
  --message-retention-duration=14d
```

### Retain acknowledged messages

```bash
gcloud pubsub subscriptions update orders-sub \
  --retain-acked-messages
```

### Configure topic-level retention

```bash
gcloud pubsub topics update orders-topic \
  --message-retention-duration=7d
```

### Prevent subscription expiration

```bash
gcloud pubsub subscriptions update orders-sub \
  --expiration-period=never
```

### Retention vs expiration

| Retention | Expiration |
|---|---|
| Controls message lifetime | Controls inactive subscription lifetime |
| Default 7 days | Default 31 days |
| Expired messages become unavailable | Inactive subscription can be deleted |

---

# 10. Retry Policy

A retry policy controls how Pub/Sub redelivers unsuccessful messages.

## 10.1 Immediate Retry

This is the default retry policy.

Pub/Sub attempts redelivery after a NACK or acknowledgment deadline expiration.

Suitable for short-lived failures.

## 10.2 Exponential Backoff

The delay between delivery attempts increases progressively, subject to the configured limits.

Illustrative example:

| Attempt | Retry delay |
|---|---:|
| 1 | 10 seconds |
| 2 | 20 seconds |
| 3 | 40 seconds |
| 4 | 80 seconds |
| 5 | 160 seconds |

Actual retry timings can vary.

### Configure exponential backoff

```bash
gcloud pubsub subscriptions update orders-sub \
  --min-retry-delay=10s \
  --max-retry-delay=600s
```

### Use cases

- Database temporarily unavailable
- External API rate limiting
- Network connectivity problems
- Downstream service outage

---

# 11. Dead-Letter Topic (DLQ)

A dead-letter topic receives messages that repeatedly fail processing.

It helps isolate problematic messages so engineers can investigate them separately.

## Architecture

```mermaid
flowchart TD
    A[Publisher] --> B[Orders Topic]
    B --> C[Orders Subscription]
    C --> D[Subscriber]
    D --> E{Successful?}
    E -->|Yes| F[ACK]
    E -->|No| G[Retry]
    G --> H{Attempt Limit Reached?}
    H -->|No| C
    H -->|Yes| I[Dead-letter Topic]
    I --> J[Dead-letter Subscription]
    J --> K[Investigation and Reprocessing]
```

### Example

A payment service expects an amount field containing a numeric value.

It receives the following message.

```json
{
  "order_id": 1001,
  "amount": "invalid"
}
```

The application repeatedly fails to process it.

After approximately the configured number of unsuccessful delivery attempts, Pub/Sub can forward it to the dead-letter topic.

| Configuration | Value |
|---|---:|
| Minimum delivery attempts | 5 |
| Default when enabled | 5 |
| Maximum delivery attempts | 100 |

Delivery attempt limits are approximate because dead-letter forwarding operates on a best-effort basis. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/dead-letter-topics?hl=en\&utm_source=chatgpt.com)

### Create dead-letter resources

```bash
gcloud pubsub topics create orders-dlq
```

```bash
gcloud pubsub subscriptions create orders-dlq-sub \
  --topic=orders-dlq
```

### Configure dead-letter policy

```bash
gcloud pubsub subscriptions update orders-sub \
  --dead-letter-topic=orders-dlq \
  --max-delivery-attempts=5
```

### Configure required IAM permissions

```bash
PROJECT_ID=$(gcloud config get-value project)

PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" \
  --format="value(projectNumber)")

PUBSUB_SA="service-${PROJECT_NUMBER}@gcp-sa-pubsub.iam.gserviceaccount.com"
```

Grant the Pub/Sub service agent permission to publish to the dead-letter topic.

```bash
gcloud pubsub topics add-iam-policy-binding orders-dlq \
  --member="serviceAccount:${PUBSUB_SA}" \
  --role="roles/pubsub.publisher"
```

Grant permission to acknowledge forwarded messages on the source subscription.

```bash
gcloud pubsub subscriptions add-iam-policy-binding orders-sub \
  --member="serviceAccount:${PUBSUB_SA}" \
  --role="roles/pubsub.subscriber"
```

---

# 12. Subscription Filtering

Subscription filtering allows consumers to receive messages matching specific conditions.

Pub/Sub filters operate on **message attributes**, not the message body.

## Example

An e-commerce application processes orders from multiple countries.

```mermaid
flowchart TD
    A[Global Orders Topic]
    A --> B[India Subscription]
    A --> C[USA Subscription]
    A --> D[UK Subscription]
    B --> E[India Processing]
    C --> F[USA Processing]
    D --> G[UK Processing]
```

### Create an India-specific subscription

```bash
gcloud pubsub subscriptions create india-orders-sub \
  --topic=orders-topic \
  --message-filter='attributes.country = "India"'
```

### Publish an Indian order

```bash
gcloud pubsub topics publish orders-topic \
  --message='{"order_id":101}' \
  --attribute="country=India"
```

### Publish a US order

```bash
gcloud pubsub topics publish orders-topic \
  --message='{"order_id":102}' \
  --attribute="country=USA"
```

### Pull messages

```bash
gcloud pubsub subscriptions pull india-orders-sub \
  --limit=10 \
  --auto-ack
```

Expected message:

```json
{"order_id":101}
```

Pub/Sub automatically acknowledges nonmatching messages for that filtered subscription. Subscription filters cannot be modified after creation. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/subscription-message-filter?utm_source=chatgpt.com)

---

# 13. Pub/Sub Schema

A schema defines the expected structure and data types of published messages.

It prevents publishers from sending incorrectly structured messages to a schema-enforced topic.

## Supported schema formats

- Apache Avro
- Protocol Buffers

### Example Avro schema

```json
{
  "type": "record",
  "name": "Order",
  "fields": [
    {
      "name": "order_id",
      "type": "long"
    },
    {
      "name": "customer",
      "type": "string"
    },
    {
      "name": "amount",
      "type": "double"
    }
  ]
}
```

### Valid message

```json
{
  "order_id": 101,
  "customer": "Rahul",
  "amount": 5000.0
}
```

### Invalid message

```json
{
  "order_id": "ABC",
  "customer": "Rahul",
  "amount": "Five Thousand"
}
```

For a topic configured with this schema and JSON encoding, the second message fails schema validation.

### Benefits

- Improves data quality.
- Establishes a consistent message structure.
- Reduces downstream processing errors.
- Supports schema version management. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/schemas?utm_source=chatgpt.com)

---

# 14. Snapshot and Seek

## 14.1 Snapshot

A snapshot captures the acknowledgment state of a subscription at a particular point in time.

### Create a snapshot

```bash
gcloud pubsub snapshots create orders-snapshot \
  --subscription=orders-sub
```

### List snapshots

```bash
gcloud pubsub snapshots list
```

## 14.2 Seek

Seek allows a subscription to return to a previous acknowledgment state, enabling message replay.

### Restore using a snapshot

```bash
gcloud pubsub subscriptions seek orders-sub \
  --snapshot=orders-snapshot
```

### Seek using a timestamp

```bash
gcloud pubsub subscriptions seek orders-sub \
  --time="2026-12-22T10:00:00Z"
```

Timestamp-based replay requires the relevant messages to remain retained.

### Real-world scenario

A company deploys a new subscriber application containing a software bug.

The application incorrectly processes and acknowledges thousands of messages.

The company can:

1. Fix the application.
2. Restore an earlier snapshot or seek to an appropriate retained timestamp.
3. Reprocess the affected messages.
4. Validate the corrected results.

Replay operations can cause duplicate processing, so consumers should support safe retries. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/replay-overview?utm_source=chatgpt.com)

---

# 15. Pub/Sub IAM and Security

## Important IAM roles

| IAM role | Purpose |
|---|---|
| `roles/pubsub.admin` | Full Pub/Sub administration |
| `roles/pubsub.editor` | Manage Pub/Sub resources |
| `roles/pubsub.viewer` | View resource configurations |
| `roles/pubsub.publisher` | Publish messages |
| `roles/pubsub.subscriber` | Consume and acknowledge messages |
| `roles/pubsub.serviceAgent` | Google-managed service operations |

### Grant publisher permissions

```bash
gcloud pubsub topics add-iam-policy-binding orders-topic \
  --member="serviceAccount:publisher-sa@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/pubsub.publisher"
```

### Grant subscriber permissions

```bash
gcloud pubsub subscriptions add-iam-policy-binding orders-sub \
  --member="serviceAccount:subscriber-sa@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/pubsub.subscriber"
```

### Security best practices

- Use dedicated service accounts.
- Grant publisher permissions at the topic level.
- Grant consumer permissions at the subscription level.
- Follow the principle of least privilege.
- Use authenticated push subscriptions.
- Use customer-managed encryption keys when required.
- Configure message storage policies for data residency requirements.
- Monitor administrative activities using Cloud Audit Logs. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/access-control?utm_source=chatgpt.com)

---

# 16. Practical Lab 1 – Create Topic, Publish and Consume Messages

## Objective

Create a Pub/Sub topic, create multiple subscriptions, publish messages and verify fan-out delivery.

## Method 1 – Google Cloud Console

### Step 1. Enable Pub/Sub API

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Select your project.
3. Navigate to **APIs & Services → Library**.
4. Search for **Cloud Pub/Sub API**.
5. Click **Enable**.

### Step 2. Create a topic

Navigate to **Pub/Sub → Topics → Create topic**.

| Configuration | Value |
|---|---|
| Topic ID | `orders-topic` |
| Add a default subscription | Uncheck |
| Use a schema | Disabled |
| Enable message retention | Leave disabled |
| Encryption | Google-managed |

Click **Create**.

### Step 3. Create the first subscription

Navigate to **Pub/Sub → Subscriptions → Create subscription**.

| Configuration | Value |
|---|---|
| Subscription ID | `email-sub` |
| Topic | `orders-topic` |
| Delivery type | Pull |
| Message retention | 7 days |
| ACK deadline | 30 seconds |
| Retry policy | Retry immediately |

Click **Create**.

### Step 4. Create the second subscription

Repeat the previous process.

| Configuration | Value |
|---|---|
| Subscription ID | `inventory-sub` |
| Topic | `orders-topic` |
| Delivery type | Pull |
| ACK deadline | 30 seconds |

### Step 5. Publish a message

1. Navigate to **Pub/Sub → Topics**.
2. Open `orders-topic`.
3. Open the **Messages** tab.
4. Click **Publish message**.
5. Enter the following message.

```json
{
  "order_id": 1001,
  "product": "Laptop",
  "amount": 65000
}
```

Add an attribute.

| Key | Value |
|---|---|
| country | India |

Click **Publish**.

### Step 6. Consume the message

1. Navigate to **Pub/Sub → Subscriptions**.
2. Open `email-sub`.
3. Select the **Messages** tab.
4. Click **Pull**.
5. Acknowledge the message if automatic acknowledgment is disabled.

### Step 7. Verify fan-out

Repeat the previous steps for `inventory-sub`.

### Expected result

| Subscription | Received message |
|---|---|
| email-sub | Order 1001 |
| inventory-sub | Order 1001 |

Both subscriptions receive the same published event independently.

At low message volumes, a console pull can occasionally return zero messages. Retry the pull if needed. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/publish-receive-messages-console?utm_source=chatgpt.com)

---

## Method 2 – Google Cloud CLI

Run this alternative lab in Cloud Shell using a fresh set of resource names.

### Step 1. Configure project

```bash
export PROJECT_ID=$(gcloud config get-value project)

echo "$PROJECT_ID"
```

### Step 2. Enable API

```bash
gcloud services enable pubsub.googleapis.com
```

### Step 3. Create topic

```bash
gcloud pubsub topics create lab-orders-topic
```

### Step 4. Create subscriptions

```bash
gcloud pubsub subscriptions create lab-email-sub \
  --topic=lab-orders-topic \
  --ack-deadline=30
```

```bash
gcloud pubsub subscriptions create lab-inventory-sub \
  --topic=lab-orders-topic \
  --ack-deadline=30
```

### Step 5. Verify resources

```bash
gcloud pubsub topics list
```

```bash
gcloud pubsub subscriptions list
```

### Step 6. Publish multiple messages

```bash
gcloud pubsub topics publish lab-orders-topic \
  --message='{"order_id":1001,"amount":5000}'
```

```bash
gcloud pubsub topics publish lab-orders-topic \
  --message='{"order_id":1002,"amount":7000}'
```

```bash
gcloud pubsub topics publish lab-orders-topic \
  --message='{"order_id":1003,"amount":9000}'
```

### Step 7. Pull messages from the first subscription

```bash
gcloud pubsub subscriptions pull lab-email-sub \
  --limit=10 \
  --auto-ack
```

### Step 8. Pull messages from the second subscription

```bash
gcloud pubsub subscriptions pull lab-inventory-sub \
  --limit=10 \
  --auto-ack
```

### Expected result

Both subscriptions should eventually receive all three messages. Repeat the pull commands if fewer messages are returned.

| Order ID | Email subscription | Inventory subscription |
|---|---|---|
| 1001 | Received | Received |
| 1002 | Received | Received |
| 1003 | Received | Received |

This lab follows Google's standard Pub/Sub CLI workflow. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/publish-receive-messages-gcloud?utm_source=chatgpt.com)

---

# 17. Practical Lab 2 – Test Message Redelivery

## Objective

Understand what happens when a subscriber receives a message but fails to acknowledge it.

### Step 1. Create a dedicated subscription

```bash
gcloud pubsub subscriptions create lab-retry-sub \
  --topic=lab-orders-topic \
  --ack-deadline=10
```

### Step 2. Publish a message

```bash
gcloud pubsub topics publish lab-orders-topic \
  --message="Testing message redelivery"
```

### Step 3. Pull without acknowledgment

```bash
gcloud pubsub subscriptions pull lab-retry-sub \
  --limit=1
```

Notice that the command does not contain `--auto-ack`.

Record the message ID.

### Step 4. Wait for the acknowledgment deadline

```bash
sleep 20
```

### Step 5. Pull again

```bash
gcloud pubsub subscriptions pull lab-retry-sub \
  --limit=1 \
  --auto-ack
```

### Expected result

The same message becomes eligible for redelivery with the same message ID and a new acknowledgment ID.

Redelivery timing can vary, so repeat the pull if necessary.

### Step 6. Verify acknowledgment

```bash
gcloud pubsub subscriptions pull lab-retry-sub \
  --limit=1 \
  --auto-ack
```

Normally, no further messages should be available.

---

# 18. Practical Lab 3 – Attribute-Based Filtering

### Step 1. Create a filtered subscription

```bash
gcloud pubsub subscriptions create lab-india-sub \
  --topic=lab-orders-topic \
  --message-filter='attributes.country = "India"'
```

### Step 2. Publish messages

```bash
gcloud pubsub topics publish lab-orders-topic \
  --message="Order from Bengaluru" \
  --attribute="country=India"
```

```bash
gcloud pubsub topics publish lab-orders-topic \
  --message="Order from New York" \
  --attribute="country=USA"
```

```bash
gcloud pubsub topics publish lab-orders-topic \
  --message="Order from Delhi" \
  --attribute="country=India"
```

### Step 3. Pull filtered messages

```bash
gcloud pubsub subscriptions pull lab-india-sub \
  --limit=10 \
  --auto-ack
```

### Expected output

```text
Order from Bengaluru
Order from Delhi
```

The USA message is excluded from this subscription.

### Lab cleanup

Remove the resources created specifically for the CLI labs after completing the exercises.

```bash
gcloud pubsub subscriptions delete \
  lab-email-sub \
  lab-inventory-sub \
  lab-retry-sub \
  lab-india-sub
```

```bash
gcloud pubsub topics delete lab-orders-topic
```

Delete the console lab resources separately if you created them.

The commands are documentation-based and have not been executed in your GCP project.

---

# 19. Pub/Sub Integration with Dataflow and BigQuery

This is one of the most important real-world GCP data engineering architectures.

## Scenario

An e-commerce company wants to analyze millions of customer orders in real time.

```mermaid
flowchart TD
    A[Website] --> D[Pub/Sub Topic]
    B[Mobile Application] --> D
    C[Partner APIs] --> D
    D --> E[Pub/Sub Subscription]
    E --> F[Dataflow Streaming Pipeline]
    F --> G[Validation and Transformation]
    G --> H[BigQuery]
    G --> I[Rejected Records in GCS]
    H --> J[Looker Dashboard]
```

### Responsibilities

| Service | Responsibility |
|---|---|
| Pub/Sub | Receive and distribute events |
| Dataflow | Validate, transform and aggregate data |
| Cloud Storage | Store rejected or archived data |
| BigQuery | Store and analyze processed records |
| Looker | Visualize business metrics |

### When can we skip Dataflow?

If the requirement is simply to write compatible incoming messages into BigQuery, use a direct BigQuery subscription.

If the requirement includes complex transformations, enrichment, deduplication or window-based aggregations, use Dataflow.

---

# 20. Monitoring and Troubleshooting

Navigate to **Google Cloud Console → Pub/Sub → Subscriptions → Select subscription → Metrics**.

## Important monitoring metrics

| Metric | Description |
|---|---|
| Unacked messages | Messages waiting for acknowledgment |
| Oldest unacked message age | Age of the oldest pending message |
| Publish request count | Publishing activity |
| Acknowledgment count | Message acknowledgments |
| Expired ACK deadlines | Messages missing their acknowledgment deadlines |
| Push request count | Push endpoint delivery activity |
| Dead-letter message count | Messages forwarded to dead-letter topics |

Cloud Monitoring helps identify slow subscribers, growing backlogs and delivery failures. [docs.cloud.google.com](https://docs.cloud.google.com/pubsub/docs/monitoring?utm_source=chatgpt.com)

## What is a backlog?

A backlog is the collection of messages waiting to be successfully consumed and acknowledged.

### Example

| Metric | Value |
|---|---:|
| Incoming messages | 1,000/sec |
| Processing capacity | 700/sec |
| Backlog growth | 300/sec |
| Backlog after 10 minutes | 180,000 messages |

### Possible solutions

- Increase subscriber instances.
- Improve application processing performance.
- Configure appropriate flow control.
- Investigate downstream database bottlenecks.
- Review acknowledgment deadlines.
- Configure dead-letter handling.

## Common troubleshooting scenarios

| Problem | Possible cause | Solution |
|---|---|---|
| Messages received repeatedly | Missing ACK | Acknowledge successful processing |
| Subscriber receives no messages | Incorrect subscription or filter | Verify topic and filter |
| Permission denied | Missing IAM role | Grant required permissions |
| Growing backlog | Slow consumers | Scale subscribers |
| Push delivery fails | Authentication or HTTP errors | Check endpoint and IAM |
| Duplicate business operations | Non-idempotent processing | Use unique event IDs |
| Old messages unavailable | Retention expired | Configure adequate retention |
| Dead-letter forwarding fails | Missing service agent permissions | Verify publisher and subscriber roles |

---

# 21. Pub/Sub vs Other GCP Services

| Service | Primary purpose | Example |
|---|---|---|
| Pub/Sub | Asynchronous messaging | Distribute order events |
| Dataflow | Data processing | Transform incoming orders |
| Cloud Tasks | Controlled task execution | Schedule a specific HTTP request |
| Eventarc | Event routing | Trigger Cloud Run on file upload |
| Cloud Scheduler | Time-based scheduling | Execute a job every midnight |
| Cloud Run | Application execution | Process incoming events |
| BigQuery | Data analytics | Analyze historical orders |
| Managed Kafka | Kafka-compatible event streaming | Migrate existing Kafka applications |

## Pub/Sub vs Cloud Tasks

| Feature | Pub/Sub | Cloud Tasks |
|---|---|---|
| Communication model | Publish-subscribe | Task queue |
| Fan-out | Supported | One target per task |
| Individual task scheduling | No | Yes |
| Explicit target endpoint | Optional through push | Yes |
| Consumer model | Push, pull or export | Target invocation |
| Best use case | Event distribution | Controlled background execution |

## GCP Pub/Sub vs AWS equivalents

| GCP feature | Closest AWS equivalent |
|---|---|
| Pub/Sub topic fan-out | Amazon SNS |
| Pub/Sub pull subscription | Amazon SQS |
| Pub/Sub push subscription | SNS HTTP/S delivery |
| Pub/Sub dead-letter topic | SQS dead-letter queue |
| Pub/Sub message filtering | SNS subscription filtering |
| Pub/Sub ordered delivery | SNS FIFO and SQS FIFO |
| Cloud Tasks | SQS-based task processing |
| Eventarc | Amazon EventBridge |

These are functional comparisons. Their delivery guarantees and configuration models differ.

---

# 22. Pub/Sub Pricing and Cost Optimization

Pub/Sub costs can include:

- Message publishing throughput.
- Message delivery throughput.
- Message storage.
- Snapshot storage.
- Network data transfer.
- BigQuery and Cloud Storage export subscriptions.

### Cost optimization techniques

1. Batch small messages using publisher client libraries.
2. Avoid unnecessary subscriptions.
3. Configure appropriate message retention.
4. Remove unused snapshots.
5. Monitor subscriber backlogs.
6. Avoid unnecessary cross-region transfers.
7. Use direct export subscriptions when custom processing is unnecessary.
8. Prevent repeated processing of permanently invalid messages.

---

# 23. GCP ACE Practice Questions

### Q1. A company wants to decouple multiple microservices using asynchronous communication. Which service should it use?

**Answer:** Pub/Sub.

### Q2. Three independent applications must receive every published message. How many subscriptions are required?

**Answer:** Three subscriptions, one for each application.

### Q3. Ten worker instances need to share a message processing workload. What should you configure?

**Answer:** One subscription with ten subscriber instances.

### Q4. A subscriber processes a message but crashes before sending acknowledgment. What happens?

**Answer:** The message becomes eligible for redelivery.

### Q5. A message repeatedly fails because of invalid data. Which feature should you configure?

**Answer:** Dead-letter topic.

### Q6. A company wants to deliver messages automatically to a Cloud Run HTTPS endpoint.

**Answer:** Authenticated push subscription.

### Q7. A subscriber application runs on a private Compute Engine VM and should control its message consumption rate.

**Answer:** Pull subscription.

### Q8. A company wants to store incoming Pub/Sub messages directly in BigQuery without complex transformation.

**Answer:** BigQuery subscription.

### Q9. Incoming messages require data validation, enrichment and five-minute aggregation before being stored in BigQuery.

**Answer:** Pub/Sub → Dataflow → BigQuery.

### Q10. A subscriber should receive only messages containing the attribute `country=India`.

**Answer:** Subscription filtering.

### Q11. Which IAM role allows an application to publish messages?

**Answer:** `roles/pubsub.publisher`.

### Q12. Which IAM role allows an application to consume and acknowledge messages?

**Answer:** `roles/pubsub.subscriber`.

### Q13. A company wants to maintain the sequence of events for each customer.

**Answer:** Enable message ordering and use the customer ID as the ordering key.

### Q14. A company wants to recover previously acknowledged messages after deploying a faulty application.

**Answer:** Use snapshot and seek or timestamp-based replay with retained messages.

### Q15. A company wants to execute a specific HTTP task at a scheduled future time.

**Answer:** Cloud Tasks.

---

# 24. ACE Exam Quick Revision

| Concept | Remember |
|---|---|
| Pub/Sub | Asynchronous messaging |
| Topic | Publisher destination |
| Subscription | Message delivery tracking |
| Publisher | Sends messages |
| Subscriber | Receives messages |
| Default delivery | At-least-once |
| Default ACK deadline | 10 seconds |
| Maximum initial ACK deadline | 600 seconds |
| Default message retention | 7 days |
| Maximum message retention | 31 days |
| Default inactive subscription expiration | 31 days |
| Dead-letter attempts | 5–100 |
| Fan-out | Multiple subscriptions |
| Load balancing | Multiple consumers on one subscription |
| Exactly-once | Pull subscriptions |
| Ordering | Ordering key |
| Filtering | Message attributes |
| Replay | Snapshot and seek |
| Schema | Avro and Protocol Buffers |
| Real-time transformation | Pub/Sub + Dataflow |
| Direct analytics ingestion | BigQuery subscription |
| Direct archival | Cloud Storage subscription |

---

# 25. Official Google Cloud References

| Topic | Documentation |
|---|---|
| Pub/Sub overview | [Official documentation](https://cloud.google.com/pubsub/docs/pubsub_overview) |
| Console practical lab | [GUI quickstart](https://cloud.google.com/pubsub/docs/publish-receive-messages-console) |
| CLI practical lab | [CLI quickstart](https://cloud.google.com/pubsub/docs/publish-receive-messages-gcloud) |
| Subscription types | [Subscription overview](https://cloud.google.com/pubsub/docs/subscription-overview) |
| Subscription properties | [Configuration and limits](https://cloud.google.com/pubsub/docs/subscription-properties) |
| Exactly-once delivery | [Delivery guarantees](https://cloud.google.com/pubsub/docs/exactly-once-delivery) |
| Dead-letter topics | [Dead-letter configuration](https://cloud.google.com/pubsub/docs/dead-letter-topics) |
| Message ordering | [Ordering keys](https://cloud.google.com/pubsub/docs/ordering) |
| Message filtering | [Subscription filters](https://cloud.google.com/pubsub/docs/subscription-message-filter) |
| Schema | [Schema overview](https://cloud.google.com/pubsub/docs/schemas) |
| Snapshot and seek | [Message replay](https://cloud.google.com/pubsub/docs/replay-overview) |
| IAM | [Access control](https://cloud.google.com/pubsub/docs/access-control) |
| Monitoring | [Cloud Monitoring](https://cloud.google.com/pubsub/docs/monitoring) |
| Pricing | [Pub/Sub pricing](https://cloud.google.com/pubsub/pricing) |

**Recommended next practical project:** Build an end-to-end real-time order processing pipeline using Pub/Sub → Dataflow → BigQuery → Looker Studio, including invalid record handling, monitoring and IAM configuration.
