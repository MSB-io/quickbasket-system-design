# QuickBasket — System Architecture

## Architecture Diagram

```mermaid
graph TD
    %% 1. Client & Edge Layer
    subgraph CEL["① Client and Edge Layer"]
        MobileApp["📱 Mobile App - iOS / Android"]
        WebApp["🌐 Web App - React / Next.js"]
        CDN["CDN - Static Assets & Image Caching"]
        WAF["WAF - DDoS Protection & IP Filtering"]
        APIGW["API Gateway - Routing / SSL Termination / Auth Headers"]
        RL["Rate Limiter - 100 req/min per User"]
    end

    %% 2. Auth Layer
    subgraph AL["② Authentication & Session Layer"]
        AuthSvc["Auth Service - JWT / OAuth 2.0 / OTP Login"]
        SessionStore[("Redis - Session Store & Token Blacklist")]
    end

    %% 3. Core Microservices
    subgraph MS["③ Core Microservices Layer"]
        UserSvc["User Service - Profile / Address Book / Preferences"]
        OrderSvc["Order Management Service - Create / Cancel / Modify"]
        InvSvc["Inventory Service - Stock Check / Reserve / Deduct"]
        DeliverySvc["Delivery Partner Service - Assignment / ETA / Tracking"]
        PaymentSvc["Payment Service - Checkout / Refund / Wallet"]
        GeoSvc["Geolocation Service - Dark Store Finder / Radius Check"]
        SearchSvc["Search & Recommendation Service - Personalised Feeds"]
    end

    %% 4. Cache Layer
    subgraph CL["④ High-Speed Cache Layer"]
        RedisPrimary[("Redis Primary - Write-Through Cache")]
        RedisReplica[("Redis Replica x2 - Read Cache")]
        PubSubBus[["Redis Pub/Sub - Cache Invalidation Bus"]]
    end

    %% 5. Event Streaming
    subgraph ESL["⑤ Async Event Streaming - Apache Kafka"]
        KOrderPlaced[["Kafka Topic: order.placed"]]
        KOrderAssigned[["Kafka Topic: order.assigned"]]
        KInventoryUpdate[["Kafka Topic: inventory.updated"]]
        KPaymentEvent[["Kafka Topic: payment.processed"]]
        KDeliveryUpdate[["Kafka Topic: delivery.status.updated"]]
        KNotifEvent[["Kafka Topic: notification.trigger"]]
        DLQ[["☠ Dead Letter Queue - Failed / Unprocessable Events"]]
    end

    %% 6. Worker Layer
    subgraph WL["⑥ Background Worker Pool"]
        OrderWorker["Order Processing Worker - Orchestrates Order Lifecycle"]
        InventoryWorker["Inventory Sync Worker - Reconcile Stock Counts"]
        DeliveryWorker["Delivery Assignment Worker - Partner Matching Algorithm"]
        NotifWorker["Notification Dispatch Worker - Push / SMS / Email"]
    end

    %% 7. Database Layer
    subgraph DBL["⑦ Persistence & Storage Layer"]
        PGPrimary[("PostgreSQL Primary - Users / Orders / Payments - ACID")]
        PGReplica[("PostgreSQL Read Replica - Reporting & Analytics Reads")]
        MongoDB[("MongoDB - Product Catalog / SKUs / Pricing")]
        Cassandra[("Cassandra - Delivery Tracking Events - High Write Throughput")]
    end

    %% 8. External Services
    subgraph EXT["⑧ External Third-Party Integrations"]
        Razorpay["💳 Razorpay / Stripe - Payment Gateway & Webhooks"]
        GoogleMaps["🗺 Google Maps API - Route Optimization & ETA"]
        Firebase["🔔 Firebase Cloud Messaging - Push Notifications"]
        Twilio["📲 Twilio - SMS & WhatsApp Alerts"]
    end

    %% 9. Analytics & Monitoring
    subgraph ANL["⑨ Analytics & Monitoring"]
        DataWarehouse[("Analytics DB - Business Intelligence & Reporting")]
        Grafana["📊 Grafana - Real-time Operational Dashboards"]
        Prometheus["Prometheus - Metrics Scraping & Alerting"]
    end

    %% --- Edge / Ingress Flow ---
    MobileApp --> CDN
    WebApp --> CDN
    CDN --> WAF
    WAF --> APIGW
    APIGW --> RL

    %% --- Auth Intercept (all routes) ---
    RL -->|"Validate JWT on every request"| AuthSvc
    AuthSvc <-->|"Session lookup / token blacklist"| SessionStore

    %% --- Service Routing by Endpoint ---
    RL -->|"GET /search, /recommendations"| SearchSvc
    RL -->|"POST /order/create"| OrderSvc
    RL -->|"GET /inventory/check"| InvSvc
    RL -->|"POST /payment/checkout"| PaymentSvc
    RL -->|"GET /delivery/track"| DeliverySvc
    RL -->|"GET /user/profile"| UserSvc

    %% --- Search & Catalog Flow ---
    SearchSvc -->|"Catalog & search lookup"| MongoDB

    %% --- Inventory Cache Read/Write Flow ---
    InvSvc -->|"1. Read stock from cache < 5ms"| RedisReplica
    RedisReplica -.->|"2. Cache MISS - fallback read"| MongoDB
    InvSvc -->|"3. Reserve & deduct stock - ACID"| PGPrimary
    InvSvc -->|"4. Write-through cache update"| RedisPrimary
    RedisPrimary ===|"Async Replication"| RedisReplica
    InvSvc -->|"5. Fire inventory event"| KInventoryUpdate
    KInventoryUpdate ==>|"Consume"| InventoryWorker
    InventoryWorker -->|"Batch reconcile stock to DB"| PGPrimary
    InventoryWorker -.-x|"Unprocessable - send to DLQ"| DLQ

    %% --- Order Placement Flow ---
    OrderSvc -->|"1. Verify item availability"| InvSvc
    OrderSvc -->|"2. Find nearest dark store"| GeoSvc
    GeoSvc -->|"Radius & ETA query"| GoogleMaps
    OrderSvc -->|"3. Persist order record - ACID"| PGPrimary
    OrderSvc -->|"4. Publish order event"| KOrderPlaced
    KOrderPlaced ==>|"Consume"| OrderWorker

    %% --- Delivery Assignment Flow ---
    OrderWorker -->|"5. Trigger partner assignment"| DeliverySvc
    DeliverySvc -->|"Shortest route calculation"| GoogleMaps
    DeliverySvc -->|"Persist assignment & ETA"| Cassandra
    DeliverySvc -->|"6. Publish assignment event"| KOrderAssigned
    KOrderAssigned ==>|"Consume"| DeliveryWorker
    DeliveryWorker -->|"Append tracking log entry"| Cassandra
    DeliveryWorker -->|"Emit status update"| KDeliveryUpdate
    DeliveryWorker -.-x|"Retry exhausted"| DLQ

    %% --- Payment Flow ---
    PaymentSvc -->|"1. Initiate payment session"| Razorpay
    Razorpay -->|"2. Webhook - success / failure"| PaymentSvc
    PaymentSvc -->|"3. Record transaction - ACID"| PGPrimary
    PaymentSvc -->|"4. Publish payment event"| KPaymentEvent
    KPaymentEvent ==>|"Consume"| OrderWorker
    OrderWorker -->|"5. Flip order status - CONFIRMED"| PGPrimary
    OrderWorker -.-x|"Retry exhausted"| DLQ

    %% --- Notification Fan-out ---
    KOrderAssigned -->|"Order confirmed trigger"| KNotifEvent
    KDeliveryUpdate -->|"Delivery update trigger"| KNotifEvent
    KPaymentEvent -->|"Payment receipt trigger"| KNotifEvent
    KNotifEvent ==>|"Consume"| NotifWorker
    NotifWorker -->|"Push notification"| Firebase
    NotifWorker -->|"SMS / WhatsApp"| Twilio
    NotifWorker -.-x|"Retry exhausted"| DLQ

    %% --- Cache Invalidation ---
    PubSubBus -.->|"Broadcast invalidation signal"| RedisPrimary

    %% --- DB Replication ---
    PGPrimary ===|"Streaming Replication"| PGReplica

    %% --- Analytics ETL Pipeline ---
    PGReplica -.->|"Nightly ETL - order & payment data"| DataWarehouse
    Cassandra -.->|"Nightly ETL - delivery event data"| DataWarehouse

    %% --- Monitoring & Observability ---
    Prometheus -->|"Metric feed"| Grafana
```

---

## Layer-by-Layer Explanation

---

### ① Client and Edge Layer
> *Everything the user directly touches, plus the protective shield in front of our servers.*

| Component | What it actually is | Layman explanation |
|-----------|--------------------|--------------------|
| **Mobile App** (iOS/Android) | The Blinkit-like app on your phone | The thing the customer opens to order groceries |
| **Web App** (React/Next.js) | The website version of the same app | Same app but accessible from a browser on a laptop |
| **CDN** (Content Delivery Network) | A network of servers spread across the world that store copies of images, CSS, JS files | When you open the app, images load from a server close to you (e.g. Mumbai) instead of all the way from the main server. Makes things fast. |
| **WAF** (Web Application Firewall) | A security filter that sits in front of your servers | Acts like a bouncer — blocks known hackers, bots, and malicious requests before they even reach your system |
| **API Gateway** | A single front door for all backend services | Instead of the app talking to 7 different services, it talks to one gateway which routes the request to the right place. Also handles HTTPS/SSL. |
| **Rate Limiter** | A rule that says "max X requests per minute per user" | Stops one person (or bot) from hammering your server with thousands of requests. Prevents abuse and crash-by-overload. |

---

### ② Authentication & Session Layer
> *How we verify "who you are" on every single request.*

| Component | What it actually is | Layman explanation |
|-----------|--------------------|--------------------|
| **Auth Service** (JWT/OAuth/OTP) | The service that handles login and verifies identity | When you log in with your phone number and OTP, this service checks it and gives you a digital pass (JWT token). Every future request carries this pass. |
| **JWT** (JSON Web Token) | A small encrypted string that proves you are logged in | Like a wristband at a concert — you show it at the door every time instead of re-entering your name. |
| **OAuth 2.0** | A standard way to allow "Login with Google/Facebook" | When you tap "Continue with Google", OAuth is what makes that work securely. |
| **Redis Session Store** | An in-memory store that remembers active login sessions | Keeps track of who is currently logged in. Also maintains a "blacklist" of logged-out tokens so they can't be reused. |

---

### ③ Core Microservices Layer
> *The actual brain of the application — each service is a small, focused program that does one job.*

> **What is a microservice?** Instead of one giant program doing everything, we split the app into small independent programs. If one crashes, the others keep working. Think of it like separate departments in a company.

| Service | Job it does | Layman explanation |
|---------|------------|-------------------|
| **User Service** | Manages user profiles, saved addresses, preferences | Stores your name, phone number, saved home/office addresses, favourite items |
| **Order Management Service** | Creates, tracks, modifies, cancels orders | When you tap "Place Order", this service is what runs. It coordinates with inventory, payment, and delivery. |
| **Inventory Service** | Checks if items are in stock, reserves them, deducts after order | Before confirming your order, this checks "do we actually have 2 packets of Amul butter in stock?" and immediately reserves them so nobody else can buy them |
| **Delivery Partner Service** | Assigns the nearest available delivery partner and tracks their movement | Finds the closest Blinkit delivery person, gives them the order, and keeps tracking their GPS location |
| **Payment Service** | Handles payment processing, refunds, wallet balance | Talks to Razorpay when you pay, records the transaction, issues refunds if order is cancelled |
| **Geolocation Service** | Finds the nearest dark store to the customer's location | When you open the app, this checks which mini-warehouse is closest to you and what's available there |
| **Search & Recommendation Service** | Handles search queries and shows personalised product suggestions | Powers the search bar and the "You might also like" suggestions on the home screen |

---

### ④ High-Speed Cache Layer
> *A super-fast memory layer that saves us from hitting the database for every single request.*

> **What is a Cache?** A cache is like keeping the most-used items on your desk instead of going to the storage room every time. It's much faster but has limited space.

| Component | What it actually is | Layman explanation |
|-----------|--------------------|--------------------|
| **Redis** | An in-memory key-value database (data lives in RAM, not disk) | Extremely fast — can answer a query in under 1ms. Used to store stock counts, user sessions, product prices so we don't query PostgreSQL every time. |
| **Redis Primary** (Write-Through Cache) | The main Redis instance that accepts all writes | When stock changes, we update Redis first, then the actual database. This way reads are always fast. |
| **Redis Replica x2** (Read Cache) | Two copies of Redis that serve read requests | Two extra copies that handle all the "read" traffic. Multiple replicas = more requests handled simultaneously. |
| **Redis Pub/Sub** (Cache Invalidation Bus) | A broadcast system inside Redis | When an admin updates a product price, Pub/Sub shouts "hey, everyone — this cached value is old, throw it away and fetch fresh data." Keeps all replicas in sync. |

---

### ⑤ Async Event Streaming — Apache Kafka
> *A high-speed message pipeline that lets different parts of the system talk to each other without waiting.*

> **What is Kafka?** Imagine a notice board in a company. When something happens (like an order placed), a note is pinned to the board. Any department that cares about it reads the note at their own pace. The person who pinned it doesn't have to wait. That's Kafka — a distributed message queue.

> **What is a Topic?** A category on the notice board. `order.placed` is one topic, `payment.processed` is another. Services subscribe to only the topics they care about.

| Kafka Topic | What event it carries | Who reads it |
|-------------|----------------------|-------------|
| **order.placed** | "A new order was just created" | Order Processing Worker |
| **order.assigned** | "A delivery partner has been assigned" | Delivery Worker, Notification Worker |
| **inventory.updated** | "Stock count changed for a product" | Inventory Sync Worker |
| **payment.processed** | "Payment was successful/failed" | Order Worker, Notification Worker |
| **delivery.status.updated** | "Delivery partner's location/status changed" | Delivery Worker, Notification Worker |
| **notification.trigger** | "Send a notification to the user" | Notification Dispatch Worker |
| **Dead Letter Queue (DLQ)** | Events that failed processing even after retries | Manually reviewed by engineers |

> **What is a Dead Letter Queue?** If a message fails to be processed 3 times in a row, instead of losing it forever, we send it to a special "DLQ" — a holding area for failed messages. Engineers can inspect and fix them later.

---

### ⑥ Background Worker Pool
> *Programs that run quietly in the background, triggered by Kafka events, doing the heavy lifting without slowing down the user's experience.*

> **Why workers?** When you place an order, you don't want to stare at a loading screen while the system assigns a delivery partner, sends a notification, and updates the database. Workers do all that asynchronously — you get an instant response, workers do the rest in the background.

| Worker | What it does |
|--------|-------------|
| **Order Processing Worker** | Listens for `order.placed` and `payment.processed` events. Coordinates the full lifecycle: confirm order, trigger delivery assignment, update status to CONFIRMED. |
| **Inventory Sync Worker** | Listens for `inventory.updated`. Reconciles (double-checks and syncs) stock numbers between Redis cache and the actual PostgreSQL database in batches. |
| **Delivery Assignment Worker** | Listens for `order.assigned`. Finds the best delivery partner using a matching algorithm, calculates route, logs every GPS update to Cassandra. |
| **Notification Dispatch Worker** | Listens for `notification.trigger`. Decides whether to send a push notification (Firebase) or an SMS (Twilio) and dispatches it. |

---

### ⑦ Persistence & Storage Layer
> *The permanent storage — all data lives here, even after the server restarts.*

| Database | Type | What it stores | Why this database |
|----------|------|---------------|------------------|
| **PostgreSQL Primary** | Relational (SQL) | Users, Orders, Payments — anything that needs ACID guarantees | ACID = Atomicity, Consistency, Isolation, Durability. In simple terms: your payment will never be deducted without your order being confirmed. No data gets half-written. |
| **PostgreSQL Read Replica** | Relational (SQL) — read-only copy | Same data as Primary, but used only for reports and analytics reads | Offloads read traffic from the primary so it can focus on writes. If the primary goes down, the replica can be promoted. |
| **MongoDB** | NoSQL (Document store) | Product catalog, SKUs, pricing, images | Products have wildly different attributes (a shirt has size/colour, milk has fat percentage). MongoDB stores flexible, unstructured data without a rigid schema. |
| **Cassandra** | NoSQL (Wide-column store) | Delivery tracking events — GPS coordinates logged every few seconds | Designed for extremely high-speed writes. With millions of deliveries, each logging GPS every 10 seconds, only Cassandra can keep up without slowing down. Think of it as a fast append-only logbook. |

---

### ⑧ External Third-Party Integrations
> *Services we don't build ourselves — we pay other companies and plug into their APIs.*

| Service | What it does | Why we use it instead of building it |
|---------|-------------|--------------------------------------|
| **Razorpay / Stripe** | Processes actual money transfers, handles UPI/card/wallet | Building a payment system from scratch requires RBI licenses and years of development. Razorpay already has all of that. |
| **Google Maps API** | Calculates the shortest delivery route and estimated arrival time | Google Maps has 15+ years of road data, live traffic, and routing algorithms we can't replicate. |
| **Firebase Cloud Messaging** | Delivers push notifications to Android and iOS apps | Firebase is Google's free, reliable push notification infrastructure. Handles delivery, retries, and device targeting. |
| **Twilio** | Sends SMS and WhatsApp messages | Twilio has carrier agreements with telecom providers worldwide. Reliable delivery with delivery receipts. |

---

### ⑨ Analytics & Monitoring
> *The dashboard layer — so the business and engineering teams know what's happening in real time.*

| Component | What it does | Layman explanation |
|-----------|-------------|-------------------|
| **Analytics DB** | A separate database used only for business intelligence queries | Heavy analytical queries (e.g. "how many orders failed last month in Pune?") would slow down the main PostgreSQL. So we copy data here nightly and run reports on this instead. |
| **Prometheus** | Scrapes and stores numeric metrics from all services (response time, error rate, CPU usage) | Every 15 seconds, Prometheus pings each service and asks "how are you doing?" and records the answer. |
| **Grafana** | Visualises Prometheus metrics as real-time graphs and dashboards | Turns Prometheus numbers into pretty charts. Engineers watch this to spot if something is going wrong (e.g. error rate spiking). |

---

## Key Data Flows Explained Simply

### 🛒 What happens when you place an order?

1. You tap "Place Order" → hits **API Gateway → Rate Limiter → Auth** (checks you're logged in)
2. Request reaches **Order Service** → asks **Inventory Service** "are these items available?"
3. **Inventory Service** checks **Redis cache** first (fast) → if not there, checks **MongoDB**
4. **Geolocation Service** finds your nearest dark store via **Google Maps**
5. Order is saved to **PostgreSQL** (permanent record)
6. A message is dropped on **Kafka `order.placed`** topic
7. **Order Worker** picks it up → contacts **Delivery Service** → assigns a partner
8. **Payment Service** talks to **Razorpay** → money is deducted
9. **Notification Worker** sends you a push notification via **Firebase**: "Order Confirmed!"
10. Every 10 seconds, delivery partner's GPS is logged to **Cassandra**. You see live tracking.

### ⚡ Why is the app fast even under heavy load?

- **Redis cache** answers stock queries in under 1ms (vs 50ms from database)
- **Kafka** means services don't wait for each other — they fire events and move on
- **Read Replicas** (PostgreSQL + Redis) distribute read traffic across multiple servers
- **CDN** serves images from a server near you, not from the main data centre
- **Rate Limiter** prevents any one user or bot from hogging server resources

### 💥 What happens when something fails?

- If a **worker fails** to process a message → it retries 3 times → then sends to **Dead Letter Queue** for manual review
- If the **PostgreSQL Primary** goes down → the **Read Replica** gets promoted to primary automatically
- If **Razorpay** is down → the payment event stays in Kafka, and the worker retries when Razorpay is back
- If a **cache value goes stale** → **Redis Pub/Sub** broadcasts an invalidation signal so all replicas throw away the old value and fetch fresh data
