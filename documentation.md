# QuickBasket: System Design Documentation

**Student:** Manthan Bhosale
**Roll No:** 150096724125
**Course:** System Design, Semester IV
**University:** ITM Skills University
**Batch:** B.Tech CSE 2024-28

---

## Table of Contents

1. Problem Statement
2. Proposed Solution
3. Requirements Analysis
4. System Architecture
5. Order Processing and Delivery Workflow
6. Module Description
7. Database Design
8. Technology Stack
9. Implementation Details
10. Scalability and Fault Tolerance
11. Future Scope

---

## 1. Problem Statement

QuickBasket is a hyperlocal grocery delivery platform similar to Blinkit and Instacart. It enables customers to order groceries, household products, and daily essentials through mobile and web applications with rapid delivery expectations of 10 to 20 minutes.

The platform must connect customers, nearby dark stores (small local warehouses), inventory systems, delivery partners, and payment services in real time. Millions of users place orders simultaneously during peak hours, creating the following core challenges:

- Handling fluctuating demand without service degradation
- Maintaining accurate inventory synchronisation across multiple dark stores
- Assigning delivery partners efficiently based on proximity
- Supporting location-based services and geospatial queries
- Ensuring low-latency order updates and real-time tracking
- Providing fault-tolerant, highly available infrastructure
- Securing payment transactions and user data

---

## 2. Proposed Solution

QuickBasket is designed as a distributed microservices-based platform where each core business function runs as an independent service. These services communicate asynchronously through an event streaming layer (Apache Kafka), ensuring that no single component becomes a bottleneck.

Key design decisions:

- **Microservices architecture** isolates each concern so that a failure in one service (for example, the notification service) does not affect order placement
- **Redis caching** keeps inventory data in memory for sub-millisecond reads, preventing the database from being overwhelmed during peak demand
- **Kafka event streaming** decouples services so that order placement, payment processing, delivery assignment, and notifications all happen independently and asynchronously
- **Multiple databases** are chosen based on access patterns: PostgreSQL for transactional data that requires ACID guarantees, MongoDB for flexible product catalogs, and Cassandra for high-throughput delivery event logging
- **Geolocation service** dynamically finds the nearest dark store to the customer and calculates delivery ETAs using the Google Maps API

---

## 3. Requirements Analysis

### 3.1 Functional Requirements

Functional requirements describe what the system must do.

| ID | Requirement |
|----|------------|
| FR-01 | Users must be able to register, log in via OTP, and manage their profile and saved addresses |
| FR-02 | Users must be able to search for products by name, category, or keyword |
| FR-03 | The system must display real-time stock availability for each product at the nearest dark store |
| FR-04 | Users must be able to add items to a cart and place an order |
| FR-05 | The system must reserve inventory immediately when an order is placed to prevent overselling |
| FR-06 | The system must support multiple payment methods: UPI, credit/debit card, wallet, and cash on delivery |
| FR-07 | The system must assign the nearest available delivery partner to each order automatically |
| FR-08 | Users must be able to track their delivery partner in real time on a map |
| FR-09 | The system must send push notifications and SMS updates at each order status change |
| FR-10 | Users must be able to view their order history and request refunds for cancelled orders |
| FR-11 | Admin users must be able to manage dark store inventory, add products, and update stock levels |
| FR-12 | The system must support product recommendations based on order history |

### 3.2 Non-Functional Requirements

Non-functional requirements describe how well the system must perform.

| ID | Requirement | Target |
|----|------------|--------|
| NFR-01 | **Scalability** - The system must handle millions of concurrent users | Horizontal scaling of all microservices |
| NFR-02 | **Availability** - The platform must remain operational at all times | 99.99% uptime (less than 1 hour downtime per year) |
| NFR-03 | **Low Latency** - Order placement must complete quickly | API response under 500ms, inventory check under 5ms from cache |
| NFR-04 | **Consistency** - Inventory must never be oversold | ACID transactions on stock deduction in PostgreSQL |
| NFR-05 | **Fault Tolerance** - Individual service failures must not crash the platform | Circuit breakers, Dead Letter Queue, service isolation |
| NFR-06 | **Security** - All user data and payment information must be protected | JWT authentication, HTTPS/TLS, PCI-DSS compliant payment gateway |
| NFR-07 | **Observability** - Engineering teams must be able to monitor system health | Prometheus metrics, Grafana dashboards, structured logging |

### 3.3 Why Scalability, Real-Time Inventory, and Low-Latency Delivery Matter

**Scalability** is critical because grocery demand spikes unpredictably, especially during evening hours, weekends, and festivals. If the system is not designed to scale horizontally, a traffic spike will cause timeouts and lost orders. Horizontal scaling means adding more server instances behind a load balancer rather than upgrading a single server.

**Real-time inventory management** is non-negotiable for a grocery platform. Unlike e-commerce where a product can show as available but be back-ordered, grocery delivery promises immediate fulfilment. If inventory is not synchronised in real time, two customers can simultaneously order the last unit of an item, causing one order to fail after payment. QuickBasket prevents this by reserving stock in an ACID-compliant database at the moment of order placement.

**Low-latency delivery coordination** directly affects customer satisfaction. Every extra second in assigning a delivery partner adds to the total delivery time. With thousands of orders per minute, the assignment algorithm must run in milliseconds. This is achieved through the Haversine-based nearest-neighbour algorithm operating on in-memory partner location data.

---

## 4. System Architecture

QuickBasket is built on a layered microservices architecture with nine distinct layers. Each layer has a specific responsibility and communicates with adjacent layers through defined interfaces.

### 4.1 Architecture Diagram

See the attached `quickbasket_architecture.md` file for the complete Mermaid diagram.

### 4.2 Layer Overview

**Layer 1 - Client and Edge Layer**
The customer interacts with the platform through a mobile app (iOS/Android) or web app (React/Next.js). All traffic first hits a CDN (Content Delivery Network) which serves static assets like images and CSS from servers geographically close to the user. A Web Application Firewall (WAF) filters malicious requests and blocks known attack patterns before they reach the backend. The API Gateway is a single entry point that routes each request to the correct microservice and handles HTTPS termination. The Rate Limiter enforces a cap on requests per user per minute to prevent abuse.

**Layer 2 - Authentication and Session Layer**
Every request passes through the Auth Service which validates the user's JWT (JSON Web Token). JWTs are short-lived tokens issued at login that prove the user is authenticated without requiring a database lookup on every request. Revoked tokens (for example, after logout) are stored in a Redis-based blacklist.

**Layer 3 - Core Microservices Layer**
Seven independent services each handle one business domain: User management, Order management, Inventory, Delivery partner assignment, Payment, Geolocation, and Search/Recommendations. Each service can be deployed, scaled, and updated independently.

**Layer 4 - High-Speed Cache Layer**
Redis is used as an in-memory cache sitting in front of the databases. Inventory stock counts are read from Redis rather than PostgreSQL or MongoDB, achieving sub-millisecond read times. A primary Redis instance handles all writes. Two read replicas distribute read traffic. Redis Pub/Sub broadcasts cache invalidation signals when data changes so all replicas stay consistent.

**Layer 5 - Async Event Streaming Layer**
Apache Kafka is a distributed message queue. When an event happens (an order is placed, a payment is processed, a delivery partner's location changes), a message is published to a Kafka topic. Other services subscribe to relevant topics and react independently. This means services do not wait for each other, eliminating tight coupling.

**Layer 6 - Background Worker Pool**
Workers are background processes that consume Kafka messages and perform work asynchronously. The Order Processing Worker orchestrates the full order lifecycle. The Inventory Sync Worker reconciles Redis cache with the database. The Delivery Assignment Worker matches partners to orders. The Notification Dispatch Worker sends push notifications and SMS.

**Layer 7 - Persistence and Storage Layer**
Four databases handle different data types based on their access patterns. PostgreSQL handles all transactional data with ACID guarantees. MongoDB stores the product catalog with its flexible, schema-less structure. Cassandra handles the massive volume of delivery tracking events written every few seconds. A PostgreSQL Read Replica offloads analytics queries from the primary database.

**Layer 8 - External Third-Party Integrations**
Razorpay processes payments, Google Maps API calculates routes and ETAs, Firebase delivers push notifications, and Twilio sends SMS messages.

**Layer 9 - Analytics and Monitoring**
An Analytics Database stores historical data for business reporting. Prometheus collects performance metrics from all services every 15 seconds. Grafana displays these metrics as dashboards so engineers can detect and respond to issues in real time.

---

## 5. Order Processing and Delivery Workflow

This section describes the complete end-to-end journey of a customer order from placement to delivery.

### 5.1 Step-by-Step Order Flow

**Step 1 - Customer opens the app**
The mobile app loads, the CDN serves cached assets, and the Geolocation Service identifies the customer's nearest dark store based on their GPS coordinates. Product listings and stock availability are fetched and displayed.

**Step 2 - Customer searches and adds items to cart**
The Search and Recommendation Service queries MongoDB for matching products. Stock availability is read from the Redis cache (under 5ms). Items the customer selects are held in a session-based cart stored in Redis.

**Step 3 - Customer places the order**
The customer taps "Place Order." The Order Management Service receives the request. It first calls the Inventory Service to verify that all items are still in stock. The Inventory Service reads from the Redis cache and, if the stock is sufficient, immediately deducts the reserved quantity in PostgreSQL using an ACID transaction. This prevents two simultaneous orders from reserving the same stock.

**Step 4 - Payment processing**
The Payment Service initiates a payment session with Razorpay. The customer completes payment via UPI, card, or wallet on their device. Razorpay sends a webhook (an automatic HTTP callback) to the Payment Service confirming success or failure. The Payment Service records the transaction in PostgreSQL and publishes a `payment.processed` event to Kafka.

**Step 5 - Order confirmation and event publishing**
The Order Management Service saves the complete order record to PostgreSQL, updates the order status to CONFIRMED, and publishes an `order.placed` event to Kafka. The customer immediately sees an order confirmation screen. At this point the user-facing flow is complete and all further processing happens asynchronously.

**Step 6 - Delivery partner assignment**
The Order Processing Worker consumes the `order.placed` Kafka event and triggers the Delivery Partner Service. The service runs the nearest-neighbour assignment algorithm: it filters all available partners, calculates each partner's distance to the dark store using the Haversine formula, and assigns the partner with the shortest distance. The partner is notified via the mobile app. The assignment is saved to Cassandra and a `order.assigned` event is published to Kafka.

**Step 7 - Real-time tracking**
As the delivery partner rides to the dark store and then to the customer, their GPS location is sent to the Delivery Partner Service every 10 seconds. Each location update is written as a new row to Cassandra (designed for exactly this kind of high-frequency write workload) and a `delivery.status.updated` event is published to Kafka. The Delivery Worker processes these events and the customer's app shows the partner's live location on a map.

**Step 8 - Delivery completion**
When the partner marks the order as delivered, the order status in PostgreSQL is updated to DELIVERED. A final notification is sent to the customer via Firebase. The delivery partner's status is reset to Available so they can be assigned the next order.

**Step 9 - Notification fan-out**
Throughout the entire process, every Kafka event (order confirmed, partner assigned, delivery picked up, delivered) triggers a `notification.trigger` event. The Notification Dispatch Worker consumes these and sends the appropriate message to the customer via Firebase (push) or Twilio (SMS), depending on the customer's preference.

### 5.2 Order State Machine

```
PENDING -> PAYMENT_PROCESSING -> CONFIRMED -> PARTNER_ASSIGNED ->
PICKED_UP -> OUT_FOR_DELIVERY -> DELIVERED
                                                    |
                          (on failure at any step) -> CANCELLED
```

---

## 6. Module Description

| Module | Responsibility | Key Operations |
|--------|---------------|----------------|
| User Service | Manages customer profiles and saved addresses | Register, login, update profile, add/remove address |
| Order Management Service | Creates and tracks orders throughout their lifecycle | Create order, get order status, cancel order, order history |
| Inventory Service | Manages stock levels at each dark store | Check availability, reserve stock, deduct stock, restock |
| Delivery Partner Service | Assigns partners and tracks their location | Assign partner, update location, mark delivered, calculate ETA |
| Payment Service | Processes payments and refunds | Initiate payment, handle webhook, record transaction, issue refund |
| Geolocation Service | Location-based store finding and routing | Find nearest dark store, calculate delivery radius, ETA estimation |
| Search and Recommendation Service | Product discovery and personalisation | Search by keyword, filter by category, personalised recommendations |
| Auth Service | Authentication and session management | OTP login, JWT generation, token validation, logout/blacklist |
| Notification Service | Multi-channel notification dispatch | Push via Firebase, SMS via Twilio, routing logic |

---

## 7. Database Design

QuickBasket uses a polyglot persistence strategy: different databases are chosen based on what type of data they store and how it is accessed.

### 7.1 PostgreSQL - Transactional Data

PostgreSQL is used for all data that requires ACID compliance. This includes users, orders, and payments where partial writes or inconsistencies would cause serious problems.

**Table: users**
```sql
CREATE TABLE users (
    user_id       SERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(150) UNIQUE,
    phone         VARCHAR(15) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Table: addresses**
```sql
CREATE TABLE addresses (
    address_id  SERIAL PRIMARY KEY,
    user_id     INT REFERENCES users(user_id) ON DELETE CASCADE,
    label       VARCHAR(50),           -- e.g. "Home", "Office"
    street      TEXT NOT NULL,
    city        VARCHAR(100),
    pincode     VARCHAR(10),
    latitude    DECIMAL(9,6),
    longitude   DECIMAL(9,6),
    is_default  BOOLEAN DEFAULT FALSE
);
```

**Table: orders**
```sql
CREATE TABLE orders (
    order_id        SERIAL PRIMARY KEY,
    user_id         INT REFERENCES users(user_id),
    store_id        INT NOT NULL,
    address_id      INT REFERENCES addresses(address_id),
    status          VARCHAR(30) DEFAULT 'PENDING',
    -- Possible values: PENDING, PAYMENT_PROCESSING, CONFIRMED,
    --                  PARTNER_ASSIGNED, PICKED_UP, OUT_FOR_DELIVERY,
    --                  DELIVERED, CANCELLED
    total_amount    DECIMAL(10,2) NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    delivered_at    TIMESTAMP
);
```

**Table: order_items**
```sql
CREATE TABLE order_items (
    order_item_id  SERIAL PRIMARY KEY,
    order_id       INT REFERENCES orders(order_id) ON DELETE CASCADE,
    product_id     VARCHAR(50) NOT NULL,  -- References MongoDB product _id
    quantity       INT NOT NULL CHECK (quantity > 0),
    unit_price     DECIMAL(10,2) NOT NULL
);
```

**Table: payments**
```sql
CREATE TABLE payments (
    payment_id      SERIAL PRIMARY KEY,
    order_id        INT REFERENCES orders(order_id),
    amount          DECIMAL(10,2) NOT NULL,
    status          VARCHAR(20) DEFAULT 'PENDING',
    -- Possible values: PENDING, SUCCESS, FAILED, REFUNDED
    payment_method  VARCHAR(30),  -- e.g. "UPI", "CARD", "WALLET", "COD"
    gateway_ref     VARCHAR(100), -- Transaction ID from Razorpay
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 7.2 MongoDB - Product Catalog

MongoDB is used for the product catalog because products have highly variable attributes. A bag of rice has weight and brand. A shirt has size and colour. A rigid SQL schema cannot accommodate this variation efficiently. MongoDB stores each product as a flexible JSON document.

**Collection: products**
```json
{
  "_id": "prod_001",
  "name": "Amul Butter",
  "category": "Dairy",
  "subcategory": "Butter",
  "brand": "Amul",
  "description": "Pasteurised butter made from fresh cream",
  "price": 56.00,
  "unit": "500g",
  "images": ["https://cdn.quickbasket.in/amul-butter.jpg"],
  "tags": ["dairy", "breakfast", "butter"],
  "is_active": true
}
```

**Collection: stores**
```json
{
  "_id": "store_andheri_01",
  "name": "QuickBasket Dark Store - Andheri West",
  "location": {
    "type": "Point",
    "coordinates": [72.8464, 19.1197]
  },
  "operating_hours": { "open": "06:00", "close": "02:00" },
  "is_active": true
}
```

**Collection: inventory**
```json
{
  "_id": "inv_andheri_01_prod_001",
  "store_id": "store_andheri_01",
  "product_id": "prod_001",
  "stock_count": 42,
  "last_updated": "2026-06-12T16:00:00Z"
}
```

### 7.3 Cassandra - Delivery Tracking

Cassandra is optimised for extremely high write throughput. With thousands of active deliveries each sending a GPS update every 10 seconds, the system writes millions of rows per hour. Cassandra is designed precisely for this workload.

**Table: delivery_tracking**
```sql
CREATE TABLE delivery_tracking (
    order_id       UUID,
    recorded_at    TIMESTAMP,
    partner_id     INT,
    latitude       DECIMAL,
    longitude      DECIMAL,
    status         TEXT,
    -- Possible values: EN_ROUTE_TO_STORE, AT_STORE, EN_ROUTE_TO_CUSTOMER, DELIVERED
    PRIMARY KEY (order_id, recorded_at)
) WITH CLUSTERING ORDER BY (recorded_at DESC);
-- Partitioned by order_id: all tracking events for one order are stored together
-- Ordered by time descending: the latest location is always the first row
```

### 7.4 Why This Combination

| Data | Database | Reason |
|------|----------|--------|
| Users, Orders, Payments | PostgreSQL | ACID compliance, no partial writes allowed |
| Product Catalog | MongoDB | Variable product attributes, flexible schema |
| Delivery Tracking Events | Cassandra | Extremely high write frequency, append-only pattern |
| Stock Counts, Sessions | Redis | Sub-millisecond reads, high-speed cache |

---

## 8. Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Mobile App | React Native | Cross-platform iOS and Android app from a single codebase |
| Web App | React / Next.js | Browser-based interface with server-side rendering for fast load |
| API Gateway | AWS API Gateway / Nginx | Request routing, load balancing, SSL termination |
| Auth | JWT + Redis | Stateless authentication with token blacklist support |
| Microservices | Python (FastAPI) | Lightweight, high-performance REST API services |
| Message Broker | Apache Kafka | Asynchronous event streaming between services |
| Cache | Redis | In-memory data store for inventory, sessions, and Pub/Sub |
| Transactional DB | PostgreSQL | ACID-compliant relational database for orders, users, payments |
| Product Catalog | MongoDB | NoSQL document store for flexible product schemas |
| Delivery Tracking | Apache Cassandra | Wide-column store for high-throughput GPS event logging |
| Geolocation | Google Maps API | Distance calculation, route optimisation, ETA |
| Payment Gateway | Razorpay | UPI, card, wallet payment processing and webhook notifications |
| Push Notifications | Firebase Cloud Messaging | Delivery of push notifications to iOS and Android devices |
| SMS | Twilio | SMS and WhatsApp delivery alerts |
| Monitoring | Prometheus + Grafana | Metrics collection and real-time operational dashboards |
| Analytics | Analytics DB (PostgreSQL/Snowflake) | Business intelligence and historical reporting |

---

## 9. Implementation Details

### 9.1 Python Environment

The implementation was developed and tested with the following exact versions:

| Tool | Version |
|------|---------|
| Python | 3.13.13 |
| ipykernel | 7.3.0 |

No third-party libraries are required. All code uses Python's built-in modules: `math`, `dataclasses`, and `typing`.

### 9.2 Microservices Simulated in Python

The file `QuickBasket.ipynb` implements each core microservice as a Python class. All services communicate through a shared `EventBus` class that simulates Apache Kafka's publish-subscribe messaging.

| Class | Simulates | Key Methods |
|-------|----------|-------------|
| `EventBus` | Apache Kafka | `publish(topic, event)`, `subscribe(topic, handler)` |
| `GeolocationService` | Geolocation microservice | `find_nearest_store(customer_location)` |
| `InventoryService` | Inventory microservice | `check_stock()`, `reserve_stock()`, `release_stock()` |
| `OrderService` | Order management microservice | `create_order()`, `update_status()` |
| `PaymentService` | Payment microservice | `process_payment(order, method, force_fail)` |
| `DeliveryService` | Delivery partner microservice | `assign_partner()`, `complete_delivery()` |
| `NotificationService` | Notification microservice | Auto-subscribes to all topics on init |

### 9.3 Delivery Partner Assignment Algorithm

The DeliveryService uses the Greedy Nearest Neighbour algorithm. For each new order:
1. Filters all delivery partners who are currently available
2. Calculates each partner's distance to the dark store using the Haversine formula
3. Selects the partner with the minimum distance
4. Marks that partner as busy to prevent double-assignment
5. Returns the partner, distance, and estimated arrival time

**Distance Calculation: Haversine Formula**
Standard Euclidean distance is not accurate for GPS coordinates because the Earth is curved. The Haversine formula calculates the true shortest path between two points on the Earth's surface and returns the result in kilometres.

```python
def haversine_distance(loc1: Location, loc2: Location) -> float:
    R = 6371  # Earth's radius in kilometres
    lat1 = math.radians(loc1.lat)
    lat2 = math.radians(loc2.lat)
    dlat = math.radians(loc2.lat - loc1.lat)
    dlon = math.radians(loc2.lon - loc1.lon)
    a = (math.sin(dlat / 2) ** 2 +
         math.cos(lat1) * math.cos(lat2) * math.sin(dlon / 2) ** 2)
    c = 2 * math.asin(math.sqrt(a))
    return round(R * c, 2)
```

**ETA Calculation:**
```
ETA (minutes) = ceil( (distance_km / 25 km/h) * 60 )
```
Where 25 km/h is the assumed average speed in city traffic. `math.ceil` rounds up to the nearest minute to avoid under-promising delivery time.

**Time Complexity:** O(n) per order where n is the number of delivery partners.

### 9.4 Three Simulation Scenarios

The notebook simulates three distinct scenarios to demonstrate system behaviour under different conditions:

**Scenario 1: Successful Order**
Customer places an order, inventory is checked and reserved, payment succeeds, the nearest available partner is assigned, and the order is tracked through to delivery. The full order lifecycle is demonstrated: PENDING, CONFIRMED, PARTNER_ASSIGNED, PICKED_UP, OUT_FOR_DELIVERY, DELIVERED.

**Scenario 2: Payment Failure with Stock Release**
Customer places an order, inventory is reserved. Payment fails. The order is cancelled and all reserved stock is returned to inventory. This demonstrates the fault tolerance mechanism that prevents inventory being permanently locked by failed orders.

**Scenario 3: Out of Stock**
Customer requests a quantity exceeding available stock. The OrderService rejects the order at the validation step before any stock is reserved or payment is attempted. No side effects occur.

### 9.5 Inventory Reservation Pattern

To prevent overselling, the InventoryService uses the following pattern:

1. When an order is placed, the system reads available stock
2. If stock is sufficient, it immediately deducts the reserved quantity atomically
3. If the payment subsequently fails, the reserved stock is released back

This is known as a write-through cache pattern combined with optimistic locking. In production, the deduction runs as an ACID transaction in PostgreSQL.

### 9.6 Event-Driven Notification Flow

Notifications are fully decoupled from business logic. No microservice directly sends a notification. Instead, every significant event publishes to the EventBus. The NotificationService subscribes to all relevant topics at startup and reacts automatically:

- Push notification (Firebase) for order placement, payment confirmation, and delivery completion
- SMS (Twilio) when a delivery partner is assigned
- Admin alert when stock at a store falls below 5 units

This means the notification system can fail, be restarted, or be replaced without affecting order processing.

### 9.7 Cache Invalidation

When an admin updates product pricing or a restock occurs at a dark store:
1. The change is written to the primary database (PostgreSQL or MongoDB)
2. A cache invalidation signal is broadcast via Redis Pub/Sub
3. All Redis replicas receive the signal and delete the stale cached value
4. The next read request fetches fresh data from the database and repopulates the cache

### 9.4 Event-Driven Notification Flow

Notifications are fully decoupled from business logic. No microservice directly sends a notification. Instead, every significant event publishes a Kafka message to the `notification.trigger` topic. The Notification Dispatch Worker consumes this topic and routes to the appropriate channel:

- Push notification via Firebase for in-app alerts
- SMS via Twilio for order confirmation and delivery updates

This means the notification system can fail, be restarted, or be replaced without affecting order processing.

---

## 10. Scalability and Fault Tolerance

### 10.1 How QuickBasket Scales to Millions of Orders

**Horizontal scaling of microservices**
Each microservice is stateless. This means any instance of the Order Service is identical to any other. When traffic increases, more instances can be added behind the API Gateway's load balancer with no changes to the code. Kubernetes (a container orchestration platform) can automatically spin up new instances when CPU usage crosses a threshold and shut them down when traffic drops.

**Redis caching reduces database load**
Without caching, every product page load and every stock check would query the database. At millions of requests per minute, this would overwhelm any database. Redis serves stock count reads in under 1ms, so the database only receives writes and cache-miss queries. This typically reduces database read load by over 90%.

**Kafka absorbs traffic spikes**
During a peak surge (for example, a flash sale), thousands of orders may be placed per second. Rather than all of these instantly hitting the database, they are queued in Kafka. Workers process them at a steady rate. The queue absorbs the spike so no single downstream system gets overloaded.

**Read replicas distribute query load**
PostgreSQL's primary database handles only writes. All read queries (order history, reporting, analytics) are routed to one or more read replicas. This doubles or triples read capacity without any changes to application code.

**Cassandra scales by adding nodes**
Cassandra is designed to distribute data across many nodes. Adding a new node to the cluster automatically redistributes data and increases both write and read capacity linearly.

### 10.2 Fault Tolerance: Handling Failures

**Inventory mismatch**
If a delivery partner arrives at the dark store and an item is out of stock despite being marked available:
- The partner notifies the system via the app
- The Order Service marks the item as unavailable and triggers a partial fulfilment or cancellation flow
- The Inventory Service immediately sets stock to zero in both Redis and PostgreSQL
- A Redis Pub/Sub invalidation signal ensures all replicas reflect this immediately
- The customer is notified and offered a refund for the unavailable item

**Payment failure**
If the Razorpay webhook signals a payment failure:
- The Payment Service publishes a `payment.failed` event to Kafka
- The Order Worker consumes this and sets the order status to CANCELLED
- All reserved inventory is released back to the available stock
- The customer receives a notification explaining the failure and is prompted to retry

**Delivery service outage**
If the Delivery Partner Service goes down:
- The `order.placed` event remains in the Kafka topic (Kafka retains messages for a configurable period, typically 7 days)
- When the service recovers, it resumes consuming from where it left off
- No orders are lost because Kafka acts as a durable buffer

**Worker failure and Dead Letter Queue**
If a background worker fails to process a Kafka message after multiple retries, the message is sent to the Dead Letter Queue (DLQ). The DLQ is a separate Kafka topic dedicated to failed messages. Engineers are alerted and can inspect the message, fix the underlying issue, and replay it without data loss.

**Database primary failure**
If the PostgreSQL primary goes down, the read replica is automatically promoted to primary by a failover mechanism. This typically takes under 30 seconds and is transparent to the microservices.

### 10.3 Summary of Fault Tolerance Mechanisms

| Failure Scenario | Mitigation |
|-----------------|-----------|
| Inventory mismatch | Immediate cache invalidation, partial fulfilment flow, customer notification |
| Payment failure | Order cancelled, inventory released, event-driven notification |
| Delivery service crash | Kafka retains messages, service resumes on restart with no data loss |
| Worker crash | Dead Letter Queue retains failed messages for manual replay |
| Database primary failure | Read replica promoted automatically within 30 seconds |
| Cache node failure | Requests fall back to the database, cache is rebuilt on next read |
| External API outage (Maps, Razorpay) | Retries with exponential backoff, fallback messaging to customer |

---

## 11. Future Scope

| Enhancement | Description |
|-------------|-------------|
| Machine learning-based ETA | Use historical delivery data to predict accurate delivery times instead of a fixed speed assumption |
| Dynamic delivery partner batching | Assign multiple nearby orders to one partner in an optimised route to improve efficiency |
| Demand forecasting | Predict which products will sell heavily in the next few hours so dark stores can pre-stock accordingly |
| Customer loyalty and rewards | Integrate a points system and personalised discount engine |
| Voice ordering | Allow customers to place orders via voice commands through a mobile assistant |
| Drone delivery integration | Design the Delivery Partner Service to support autonomous drone delivery for specific zones |
| Multi-vendor dark stores | Allow third-party vendors to list products on the QuickBasket platform through a seller portal |
| Real-time route re-optimisation | If traffic conditions change during a delivery, dynamically reroute the partner for a faster path |

---

*QuickBasket, Hyperlocal Grocery Delivery Platform | ITM Skills University | B.Tech CSE 2024-28*
