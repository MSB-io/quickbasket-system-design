# QuickBasket: System Design Project

**Student:** Manthan Bhosale
**Roll No:** 150096724125
**Course:** System Design, Semester IV
**University:** ITM Skills University, Kharghar
**Batch:** B.Tech CSE 2024-28

---

## Project Overview

QuickBasket is a system design case study for a hyperlocal grocery delivery platform similar to Blinkit and Instacart. The project proposes a distributed, scalable architecture that handles real-time inventory management, order processing, delivery partner assignment, and payment processing for millions of concurrent users.

This is a design and implementation project, not a fully deployed application. The deliverables include a detailed system architecture, a Python-based delivery partner assignment algorithm, and comprehensive documentation covering all aspects of the proposed system.

---

## Repository Contents

```
Manthan_QuickBasket_150096724125/
|
|-- QuickBasket.ipynb             # Python implementation: delivery partner assignment algorithm
|-- quickbasket_architecture.md  # System architecture diagram (Mermaid) with explanations
|-- documentation.md             # Full project documentation (export this to PDF)
|-- README.md                    # This file
```

---

## Dependencies

To run the Jupyter notebook, the following are required:

- Python 3.10 or higher
- ipykernel

No third-party Python libraries are used in the notebook. Only Python standard library modules are needed:

- `math` (built-in)
- `dataclasses` (built-in, Python 3.7+)
- `typing` (built-in)

---

## Setup Instructions

### Step 1: Verify Python is installed

```bash
python3 --version
```

The output should show Python 3.10 or higher.

### Step 2: Install ipykernel (required to run Jupyter notebooks in VS Code)

```bash
python3 -m pip install ipykernel --break-system-packages
```

### Step 3: Open the notebook

Open `QuickBasket.ipynb` in VS Code or Jupyter Lab.

If using VS Code, install the Jupyter extension from the Extensions marketplace before opening the file.

---

## Execution Steps

### Running the notebook in VS Code

1. Open `QuickBasket.ipynb` in VS Code
2. Click "Select Kernel" in the top right corner
3. Choose the Python 3 interpreter that was used during setup
4. Click "Run All" from the top toolbar, or press `Ctrl + Shift + P` and search for "Run All Cells"

### Running the notebook in Jupyter Lab

```bash
pip install jupyterlab
jupyter lab
```

Then open `QuickBasket.ipynb` from the Jupyter Lab file browser and click "Run All Cells" from the Run menu.

### Expected output

When all cells are run successfully, the output will show:

1. All data models defined
2. A distance test confirming the Haversine formula works (Andheri to Bandra in km)
3. Initial status of all 5 delivery partners with their distance to the dark store
4. Order-by-order assignment results showing which partner was assigned, their distance, and ETA
5. Final partner availability status after all orders are processed
6. A summary table of all assignments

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
