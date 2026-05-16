# pharmacy-erp-oracle-python

# Database-Driven Pharmacy Enterprise Resource Planning (ERP) System
 <img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_02_50" src="https://github.com/user-attachments/assets/e3d56885-7274-4da3-81cf-ac178df0adad" />

A robust, secure, and fully decoupled desktop enterprise software developed for automating pharmaceutical retail workflows, inventory analytics, and point-of-sale (POS) transactional monitoring. 

---

## 📢 Individual Contribution Notice
* **Core Technical Development:** 100% designed, engineered, and implemented individually by Khawaja Haris Hassan. 
* **Scope of Work:** All database schemas, data modeling diagrams, virtualized networking setups, relational normalization logic, and front-end/back-end Python integration scripts were built entirely from scratch by me as the sole Relational Architect and Software Engineer of this project.

---

## 🚀 System Architecture & Virtual Machine Pipeline

This project implements a secure, cross-platform architecture bridging two isolated operating environments via virtualized host-only network adaptors:

* **Front-End Desktop Workspace:** Run on an Ubuntu Linux VirtualBox Environment.
* **Back-End Enterprise Database Engine:** Power-driven by Oracle 21c Express Edition running natively on the Windows Host Machine.
* **Network Interconnect Interface:** Bound securely to static socket address 192.168.100.29:1521/XE.
* **Security Configuration:** Network boundaries and port communication blocks were bypassed by provisioning custom inbound firewall rules on Port 1521.
<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_12_00_08" src="https://github.com/user-attachments/assets/d6a15c00-b7ce-4fda-9868-502224814e06" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_12_01_18" src="https://github.com/user-attachments/assets/867c86c0-fc9c-4a83-ac98-5c874a575676" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_12_01_47" src="https://github.com/user-attachments/assets/cc77aea5-73c2-4f68-b697-42816c798530" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_12_13_51" src="https://github.com/user-attachments/assets/d602edaf-db8c-4032-b0eb-be2864677b9b" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_12_59_17" src="https://github.com/user-attachments/assets/e23b1db2-81c5-4cbd-aacd-7365d099dde6" />

---
<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_12_59_32" src="https://github.com/user-attachments/assets/a3ba927b-abc0-49cc-b51d-ecca8a8e5aa9" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_12_59_42" src="https://github.com/user-attachments/assets/fae063f7-8e42-4be2-849f-22b40367dd1f" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_00_02" src="https://github.com/user-attachments/assets/0ffe9757-489c-46de-af93-02fcf4198832" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_00_13" src="https://github.com/user-attachments/assets/1872cde5-48d3-4ef5-945e-e2061876217f" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_00_22" src="https://github.com/user-attachments/assets/4b0639b5-9a95-46d5-90eb-3576ea4e5c8b" />

<img width="1317" height="533" alt="Screenshot 2026-05-16 120616" src="https://github.com/user-attachments/assets/c2bf43b4-59a0-4252-a42e-ea2afee6172a" />

<img width="1364" height="670" alt="Screenshot 2026-05-16 120914" src="https://github.com/user-attachments/assets/387aebf3-1a85-432c-bf8d-91fd1fbf7d35" />

<img width="693" height="529" alt="Screenshot 2026-05-16 121055" src="https://github.com/user-attachments/assets/e48eb8f5-feec-4f8e-9220-83a17bae79ad" />

<img width="1348" height="698" alt="Screenshot 2026-05-16 121617" src="https://github.com/user-attachments/assets/22a9b6b9-f6a0-4e71-8614-554bc96a6a9f" />

<img width="1153" height="386" alt="Screenshot 2026-05-16 121717" src="https://github.com/user-attachments/assets/e8383fcd-ce28-49b4-8ee3-2953203085f5" />

<img width="770" height="187" alt="Screenshot 2026-05-16 121953" src="https://github.com/user-attachments/assets/bac260fd-3d4e-4286-878f-3813fdca4e65" />

<img width="1365" height="712" alt="Screenshot 2026-05-16 124649" src="https://github.com/user-attachments/assets/115387e9-dd73-42bb-952b-5001a39cd141" />

<img width="837" height="336" alt="Screenshot 2026-05-16 124700" src="https://github.com/user-attachments/assets/94ba6191-18e7-4230-806b-dce9ab5fbe31" />

<img width="713" height="187" alt="Screenshot 2026-05-16 124705" src="https://github.com/user-attachments/assets/ca71bedd-107f-4f9d-bed8-bee11b6358d7" />

<img width="743" height="225" alt="Screenshot 2026-05-16 124716" src="https://github.com/user-attachments/assets/1fe2a03e-9de1-4343-9450-2b4f6f2a405e" />

<img width="563" height="168" alt="Screenshot 2026-05-16 124748" src="https://github.com/user-attachments/assets/912ca497-1230-4ab4-ad5c-3688bbbfa8b8" />

<img width="861" height="203" alt="Screenshot 2026-05-16 124758" src="https://github.com/user-attachments/assets/f2ef554d-9950-4771-bb35-d6bb3570c573" />



## 📊 Relational Database Design Architecture

The transactional backend is strictly engineered around a 5-Entity relational design framework to maximize performance, achieve granular scalability, and avoid flat-file memory leaks.

### 1. Unified Entity-Relationship Diagram (ERD) Overview
The structural schema utilizes 5 primary entities to handle enterprise records: Employees (managing credentials and access roles), Suppliers (wholesale manufacturer profiles), Medicines (core stock parameters, batch logs, and expiration arrays), Sales_Master (parent transaction receipts), and Sales_Details (child line-item logs). Primary and Foreign Key constraints are strictly defined across all boundaries to enforce mandatory field populating and prevent orphan rows.

### 2. Advanced EERD Intersection Model (Weak Entity Aggregation)
To satisfy high-tier structural dependencies, an Enhanced ERD modeling concept using a Weak Entity Aggregation pattern was implemented via the Sales_Details table. Because an itemized sales log possesses no standalone valid identity without a parent invoice transaction, it features absolute identity dependency. It utilizes a composite primary key structure grouping (Invoice_No, Medicine_ID) to protect relational integrity.

---

## ⚡ Data Normalization Engineering (UNF to 3NF)

To ensure data integrity, eliminate database anomalies, and protect historical balance tracks against modification conflicts, the database underwent strict structural filtration cycles:

1. First Normal Form (1NF): Eradicated all nested arrays and multi-valued attributes, converting records into uniform atomic structural rows.
2. Second Normal Form (2NF): Extracted all partial functional dependencies by cleanly separating global master invoice parameters from individual distinct medication line items within the composite layout.
3. Third Normal Form (3NF): Removed transitive dependencies where vendor physical records were transitively bound to drug identification codes. Corporate profiles were isolated into an independent distributor tracking module, leaving a single foreign key index connection (Supplier_ID) inside the core inventory ledger.

---

## 🛠️ Core Functional Implementation & Coding Logic

The operational backend engine drives structural connectivity, session state evaluations, and transaction security loops.

### 1. Database Connectivity Pipeline
Built utilizing high-performance python-oracledb drivers wrapped in absolute exception-handling structures to protect system operations from memory leakage or sudden connection drops across the cross-platform socket loopback.

### 2. ACID Transactional Integrity Control (POS Checkout Counter)
Protects data consistency across concurrent product sales. The engine evaluates stock parameters dynamically using check routines before processing checkouts. If user request numbers are fully available, changes are committed atomically using the commit sequence. If request volumes exceed current inventory balances, the entire operational state cancels out and triggers immediate database rollbacks to prevent data desynchronization.

### 3. Advanced Relational JOIN Engine
Drives corporate analytics and live management reporting dashboards by performing multi-table SQL JOIN operations simultaneously connecting the Sales_Master, Sales_Details, and Employees indices to output historical revenue ledgers under a 1.5-second runtime limit.

---

## 🖥️ Graphical User Interface Form Modules

The system front-end is broken down into dynamic tab components built using native Python GUI libraries, housing rigid string entry validations that prevent invalid data formats from hitting the Oracle engine:

1. Secure Administrative Login Gateway Form (Masked entry widgets for credentials protection).
2. Warehouse Stock & Drug Inventory Management Form (Categorization fields and automated low-stock notice prompts).
3. Distributor Procurement & Supplier Provisioning Form (Wholesale contact tracking and address mapping).
4. Interactive POS Billing Counter Checkout Window (Instant cart compilation and balance subtotal calculators).

---

## 🧪 Verification Matrix & Test Documentation

To validate system reliability under unexpected user actions, strict input verification test cases were recorded and passed successfully:

* Test Case 1 (Login Portal): Valid credential configurations successfully bypass the secure boundary to initialize the primary application workspace.
* Test Case 2 (Over-Request Billing): Checkout counts larger than shelf balances instantly reject master data insertions, rolling back the execution sequence.
* Test Case 3 (Relational Integrity): Primary key and foreign key violations (such as duplicating existing IDs or inputting unmapped supplier tokens) are captured cleanly, throwing error dialogues instead of crashing the database.

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_02_50" src="https://github.com/user-attachments/assets/5a6f1a2c-f4f3-48ab-babe-e0e95b9fb100" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_03_16" src="https://github.com/user-attachments/assets/88e2c3fa-d3d5-4bf2-b6fd-ebf0331fb87d" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_04_10" src="https://github.com/user-attachments/assets/4dcee6e7-8f0f-4530-a843-bbe33b40ca8c" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_05_37" src="https://github.com/user-attachments/assets/3da09af8-6e78-4712-9915-4127361ff87b" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_06_17" src="https://github.com/user-attachments/assets/97e4f8c4-1393-48c4-8868-1263e2f3b667" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_06_29" src="https://github.com/user-attachments/assets/33a04074-abbc-4333-8942-60177ae04aaa" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_07_05" src="https://github.com/user-attachments/assets/83922b9e-027b-4565-98a4-8122f30d3883" />

<img width="1280" height="800" alt="VirtualBox_ubuntu_16_05_2026_13_07_18" src="https://github.com/user-attachments/assets/d7051709-7079-4a93-837a-46af2eeb39c2" />

## 👥 Project by 

Khawaja Haris Hassan: Sole Relational Architect, System Deployment Engineer, Core Code Developer & Live Presenter (100% Practical Implementation, Virtual Network Configuration, Modeling & Operational Scripts)
