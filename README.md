# QuickBasket: System Design Project

**Student:** Manthan Bhosale
**Roll No:** 150096724125
**Course:** System Design, Semester IV
**University:** ITM Skills University, Kharghar
**Batch:** B.Tech CSE 2024-28

---

## Project Overview

QuickBasket is a system design case study for a hyperlocal grocery delivery platform similar to Blinkit and Instacart. The project proposes a distributed, scalable architecture that handles real-time inventory management, order processing, delivery partner assignment, and payment processing for millions of concurrent users.

This is a design and implementation project, not a fully deployed application. The deliverables include a detailed system architecture, a full Python simulation of six microservices, and comprehensive documentation covering all aspects of the proposed system.

---

## Repository Contents

```
Manthan_QuickBasket_150096724125/
|
|-- QuickBasket.ipynb             # Python simulation: 6 microservices, EventBus, 3 order scenarios
|-- quickbasket_architecture.md  # System architecture diagram (Mermaid) with explanations
|-- documentation.md             # Full project documentation (export this to PDF)
|-- README.md                    # This file
```

---

## Dependencies

### Required

| Dependency | Exact Version Used |
|------------|-------------------|
| Python | 3.13.13 |
| ipykernel | 7.3.0 |

To install ipykernel with the exact version:

```bash
/opt/homebrew/opt/python@3.13/bin/python3.13 -m pip install ipykernel==7.3.0 --break-system-packages
```

### No third-party libraries needed

The notebook uses only Python standard library modules:

- `math` (built-in)
- `dataclasses` (built-in, Python 3.7+)
- `typing` (built-in)

---

## Setup Instructions

### Step 1: Verify Python 3.13 is installed

```bash
/opt/homebrew/opt/python@3.13/bin/python3.13 --version
```

Expected output: `Python 3.13.13`

### Step 2: Install ipykernel 7.3.0 (required to run Jupyter notebooks in VS Code)

```bash
/opt/homebrew/opt/python@3.13/bin/python3.13 -m pip install ipykernel==7.3.0 --break-system-packages
```

### Step 3: Open the notebook

Open `QuickBasket.ipynb` in VS Code or Jupyter Lab.

If using VS Code, install the Jupyter extension from the Extensions marketplace before opening the file.

---

## Execution Steps

### Running the notebook in VS Code

1. Open `QuickBasket.ipynb` in VS Code
2. Click "Select Kernel" in the top right corner
3. Select Python 3.13.13
4. Click "Run All" from the top toolbar, or press `Cmd + Shift + P` and search for "Run All Cells"

### Running the notebook in Jupyter Lab

```bash
pip install jupyterlab
jupyter lab
```

Then open `QuickBasket.ipynb` from the Jupyter Lab file browser and click "Run All Cells" from the Run menu.

### Expected output

When all cells are run successfully, the output will show:

**Setup**
- All 8 data models defined
- Haversine test: Andheri to Bandra = 6.91 km
- All 6 microservices initialised and connected to EventBus

**Simulation 1: Successful order**
- Nearest store found (Andheri West, 5.5 km from customer)
- Stock checked and reserved for all 3 items
- UPI payment confirmed with gateway reference RZP_5001
- Sneha assigned as nearest partner (1.91 km, ETA 5 min)
- Order progresses: CONFIRMED → PARTNER_ASSIGNED → PICKED_UP → OUT_FOR_DELIVERY → DELIVERED

**Simulation 2: Payment failure**
- Order created, stock reserved
- Card payment forced to fail
- Order cancelled, all reserved stock returned to inventory
- Eggs stock: 8 → 7 (reserved) → 8 (restored)

**Simulation 3: Out of stock**
- Customer requests 10 units of Basmati Rice, only 4 available
- Order rejected before any stock is reserved or payment attempted

**Summary**
- Full Kafka event log: 11 events published across all simulations
- All 5 delivery partners shown as Available at the end

---

## Viewing the Architecture Diagram

The file `quickbasket_architecture.md` contains the system architecture as a Mermaid diagram.

To view the rendered diagram:
- Open the file in VS Code with the "Markdown Preview" panel (press `Ctrl + Shift + V`)
- The Mermaid extension for VS Code renders diagrams automatically
- Alternatively, paste the Mermaid code block into [https://mermaid.live](https://mermaid.live) for a rendered view

---

## Project Documentation

The file `documentation.md` is the complete project report. It covers:

- Problem Statement
- Proposed Solution
- Requirements Analysis (Q1)
- System Architecture (Q2)
- Order Processing and Delivery Workflow (Q3)
- Database Design with SQL and NoSQL schemas (Q4)
- Algorithm and Implementation Details (Q5)
- Scalability and Fault Tolerance (Q6)
- Technology Stack
- Future Scope

To export to PDF, open `documentation.md` in VS Code and use the "Markdown PDF" extension, or open it in a browser-based Markdown editor and use the browser's print-to-PDF function.

---

## GitHub Repository

[https://github.com/manthan-bhosale/quickbasket-system-design](https://github.com/manthan-bhosale/quickbasket-system-design)

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Microservices over monolith | Independent scaling, isolated failures, independent deployments |
| Kafka for async communication | Decouples services, absorbs traffic spikes, guarantees message delivery |
| Redis for inventory cache | Sub-millisecond reads, reduces database load by over 90% during peak traffic |
| PostgreSQL for orders and payments | ACID compliance ensures no partial writes or double-charges |
| MongoDB for product catalog | Flexible schema accommodates variable product attributes without migration overhead |
| Cassandra for delivery tracking | Optimised for high-frequency append-only writes (GPS updates every 10 seconds) |
| Haversine for distance calculation | Accounts for Earth's curvature, more accurate than Euclidean distance for GPS coordinates |

---

*QuickBasket, Hyperlocal Grocery Delivery Platform | ITM Skills University | B.Tech CSE 2024-28*
