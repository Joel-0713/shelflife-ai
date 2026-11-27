# ShelfLife AI MVP Requirements

## 1. Project Overview

ShelfLife AI is an inventory intelligence and perishable-waste prevention platform for stores that manage products with expiry dates. This document defines the approved business requirements for a focused MVP that records inventory and sales and makes stock and expiry information visible. It is a requirements document, not a final design or implementation specification.

### Problem Statement

Stores handling perishable products need a straightforward way to know what they have, where it is stored, and which batches are approaching expiry. Without batch-level tracking and a consistent way to record sales against stock, staff may overlook expiring goods, make decisions using incomplete quantities, or sell stock that is no longer eligible. The MVP aims to provide a simple, auditable operational view of this information.

## 2. MVP Goals

- Manage multiple stores that use one shared product catalog.
- Record inventory as distinct batches with quantities, expiry dates, and acquisition costs.
- Make expiry status and physical and sellable stock levels easy to review.
- Record sales, retain their batch allocations, and reduce inventory without overselling or selling expired stock.
- Record auditable stock adjustments with a mandatory reason.
- Provide a dashboard with defined store-scoped and all-stores metrics.
- Keep requirements and data concepts simple enough to implement and test incrementally.

The MVP is limited to the functional areas defined below. The proposed technology stack is React, Vite, JavaScript, and Tailwind CSS for the frontend; Python, FastAPI, and SQLAlchemy for the backend; and PostgreSQL for persistence. Pandas, NumPy, Scikit-learn, SHAP, and Google OR-Tools are planned for possible future work and are not required to deliver this MVP. These technology choices do not finalize database schemas or API endpoints.

## 3. Functional Requirements

Acceptance criteria describe the required MVP behavior and how it can be tested. They do not prescribe database schemas, API endpoints, or implementation mechanisms.

### 3.1 Store Management

**Expected user actions:** Create a store, view the list of stores, view a store's details, and update its basic information.

**System behavior:** Each store has an ID, a unique code, a name, a location, and creation and update timestamps. Store codes are unique; store names do not need to be unique. Inventory batches and sales are associated with one store so that records and dashboard metrics can be scoped correctly.

**Input validation:** Store code, name, and location are required and must not be blank. A duplicate store code is rejected. Names may be duplicated.

| ID | Requirement and acceptance criteria |
|---|---|
| FR-001 | The system shall allow a user to create a store with a unique code, name, and location. **Given** valid values and a code not already in use, **when** the user saves the store, **then** it is persisted with an ID and creation and update timestamps and appears in the store list. **When** a required value is blank or the code is already in use, **then** the store is not saved and a validation error is shown. |
| FR-002 | The system shall allow a user to view and update a store's code, name, and location. **Given** an existing store, **when** the user opens it, **then** its saved details are displayed; **when** valid changes are saved, **then** the updated details and update timestamp are displayed. A duplicate code is rejected, but a duplicate name is allowed. |
| FR-003 | The system shall support multiple stores and keep store-specific inventory and sales distinguishable. **Given** two stores, **when** records are created for each, **then** viewing one store's records or metrics does not include records belonging only to the other store. |

### 3.2 Product Management

**Expected user actions:** Create products, browse the product list, view product details, and update product information.

**System behavior:** All stores use one shared product catalog. Each product has an ID, a unique SKU, a name, a category, a unit of measurement, a default selling price, and creation and update timestamps. Product SKUs are unique across the shared catalog; product names do not need to be unique.

**Input validation:** SKU, name, category, and unit of measurement are required. A duplicate SKU is rejected. The default selling price is a non-negative exact decimal amount in INR.

| ID | Requirement and acceptance criteria |
|---|---|
| FR-004 | The system shall allow a user to create a product with a unique SKU, name, category, unit of measurement, and default selling price. **Given** valid values and an SKU not already in use, **when** the user saves the product, **then** it is persisted with an ID and creation and update timestamps and is available to every store. **When** a required value is blank, the price is invalid, or the SKU is already in use, **then** the product is not saved and a validation error is shown. Duplicate names are allowed. |
| FR-005 | The system shall allow a user to browse, view, and update product information. **Given** a saved product, **when** the user opens it, **then** its current information is displayed; **when** valid changes are saved, **then** the updated information and update timestamp are displayed and the same catalog product remains available across stores. |

### 3.3 Inventory Batch Tracking and Adjustments

**Expected user actions:** Add a batch for a product at a store, view batches and their quantities and expiry dates, and record a stock adjustment when a correction is needed.

**System behavior:** Inventory is tracked by individual batches. Each batch belongs to one store and one catalog product and has an ID, a positive integer initial quantity, a remaining quantity, a received date, an expiry calendar date, and an acquisition cost. Remaining quantity may reach zero but must never become negative. Quantity changes after batch entry are recorded as stock adjustments or sale allocations; users cannot directly overwrite a quantity. Each adjustment's audit record includes the quantity change, mandatory reason, and timestamp.

**Input validation:** A new batch quantity must be a positive integer. An adjustment must have a non-zero integer change, a mandatory non-blank reason, and may not cause the remaining quantity to become negative. Store and product references must exist. New batches with an expiry date before the current business date are rejected.

| ID | Requirement and acceptance criteria |
|---|---|
| FR-006 | The system shall allow a user to record an inventory batch for a selected store and shared-catalog product with a positive integer quantity, received date, valid expiry date, and acquisition cost in INR. **Given** valid values and existing store and product records, **when** the batch is saved, **then** it appears in that store's inventory with the entered values and its remaining quantity equals its initial quantity. |
| FR-007 | The system shall reject a new batch quantity that is zero, negative, fractional, blank, or not an integer. **When** such a value is submitted, **then** no invalid batch is saved and a useful validation error is shown. |
| FR-008 | The system shall show batches individually, including their store, product, remaining quantity, received date, expiry date, and acquisition cost. **Given** multiple batches of the same product, **when** a user views inventory, **then** the batches remain distinguishable and their quantities are not silently combined into one editable batch. |
| FR-009 | The system shall prevent a batch's remaining quantity from becoming negative through an adjustment or sale. **Given** a change that would result in a negative quantity, **when** it is submitted, **then** it is rejected and the saved quantity remains unchanged. Users cannot directly overwrite a batch quantity. |
| FR-020 | The system shall record each stock adjustment as an auditable quantity change with a mandatory reason and timestamp. **Given** a valid non-zero integer adjustment and non-blank reason, **when** it is submitted, **then** the resulting quantity and an adjustment history entry containing the quantity change, reason, and timestamp are recorded. **When** the reason is missing, the change is zero or non-integer, or the resulting quantity would be negative, **then** the adjustment is rejected and neither the quantity nor its history is partially changed. |

### 3.4 Expiry Monitoring

**Expected user actions:** Review inventory grouped or filtered by expiry status and identify batches that are expired, expiring soon, or safe.

**System behavior:** Expiry is a calendar date, interpreted using the initial business timezone, Asia/Kolkata. The system compares the expiry date with the current calendar date in that timezone. Days remaining are the difference in calendar days: fewer than 0 is **Expired**, 0 through 3 inclusive is **Expiring Soon**, and more than 3 is **Safe**. A batch expiring today is not classified as Expired and remains eligible for sale that business day. A newly entered batch whose expiry date is already before today is rejected. Existing expired inventory is retained for tracking and cannot be sold.

**Input validation:** Expiry dates must be valid calendar dates. Malformed dates and already-expired dates on normal stock entry are rejected.

| ID | Requirement and acceptance criteria |
|---|---|
| FR-010 | The system shall calculate and display one expiry status for each batch with a valid expiry date, using the Asia/Kolkata business date. **Given** a batch expiring before today, **when** its status is calculated, **then** it is **Expired**; **when** it expires today or in 1, 2, or 3 calendar days, **then** it is **Expiring Soon**; **when** it expires more than 3 days from today, **then** it is **Safe**. |
| FR-011 | The system shall let a user find batches by expiry status. **Given** batches in different statuses, **when** a user filters or views a status, **then** only matching batches are shown and each result includes enough information to identify its store, product, remaining quantity, and expiry date. |

### 3.5 Basic Dashboard

**Expected user actions:** Open the dashboard and select an individual store or the all-stores scope.

**System behavior:** The dashboard uses saved records and the Asia/Kolkata business date. Store-specific inventory and sales metrics use the selected store; the all-stores view aggregates each store's records once. Total stores and total products are global counts, unaffected by the selected store, because products belong to one shared catalog. A batch is included in expiry counts only when its remaining quantity is greater than zero.

| Metric | Definition |
|---|---|
| Total stores | Count of all registered stores, regardless of selected store scope. |
| Total products | Count of all products in the shared catalog, regardless of selected store scope. |
| Physical stock units | Sum of remaining units across all batches in scope, including expired batches. |
| Sellable stock units | Sum of remaining units in scope for batches that are not expired (days remaining are 0 or greater). |
| Expiring-soon batches | Count of batches in scope with remaining quantity greater than zero and expiry 0–3 calendar days away, inclusive. |
| Expired batches | Count of batches in scope with remaining quantity greater than zero and expiry before the current business date. |
| Units sold today | Sum of sale quantities in scope whose UTC sale timestamp falls on the current Asia/Kolkata calendar date. |
| Sales value today | Sum of sale quantity multiplied by actual sale unit price for those same sales, in INR, excluding tax. |

**Input validation:** A selected store filter must reference a store that exists. An invalid or unavailable filter must not silently produce misleading metrics.

| ID | Requirement and acceptance criteria |
|---|---|
| FR-012 | The system shall display the defined dashboard metrics. **Given** known store, product, inventory, and sales records, **when** the dashboard loads, **then** each metric matches its definition and the underlying records. |
| FR-013 | The system shall support an individual-store filter and an all-stores view for store-scoped metrics. **Given** records in two stores, **when** a user selects one store, **then** physical stock, sellable stock, expiry counts, units sold, and sales value include only that store; **when** all stores is selected, **then** those metrics include each store's records once. Total stores and total products remain global counts in either view. |
| FR-014 | The system shall show a clear empty state when the selected scope has no relevant records, rather than presenting missing data as an error or fabricated non-zero value. Zero-quantity batches are excluded from expired and expiring-soon batch counts. |

### 3.6 Sales Recording

**Expected user actions:** Record a sale for one store, one product, and a positive integer quantity; review the resulting sale and remaining stock.

**System behavior:** Each sale represents exactly one product at one store and may consume stock from multiple eligible batches of that product at that store. The sale records its UTC timestamp, quantity, actual sale unit price in INR, and retained sale-to-batch allocation details. The actual sale price may differ from the product's default selling price. Batch acquisition cost and product default selling price are also retained. Monetary amounts use exact decimal values; tax calculations are out of scope.

Stock is allocated using FEFO (**First Expiry, First Out**): earlier expiry date first; for identical expiry dates, earlier received date first; if both dates are identical, lower batch ID first. Expired stock cannot be sold. The entire sale is rejected if eligible stock is insufficient. The sale and all inventory allocations must be atomic and concurrency-safe.

**Input validation:** Store and product must exist; quantity must be a positive integer; actual sale unit price must be a valid non-negative exact decimal INR amount; and sufficient non-expired stock must be available at the selected store. Negative, zero, fractional, blank, or non-numeric quantities are rejected.

| ID | Requirement and acceptance criteria |
|---|---|
| FR-015 | The system shall allow a user to record a sale with a valid store, product, positive integer quantity, and actual sale unit price when sufficient eligible stock exists. **When** saved, **then** the sale is recorded with its UTC timestamp and the relevant remaining batch quantities decrease by the sold quantity. |
| FR-016 | The system shall reject a sale with invalid or non-positive quantity, invalid price, or missing or unknown store or product references. **Then** no sale or inventory decrement is persisted and a useful validation error is shown. |
| FR-017 | The system shall allocate each sale using the defined FEFO order. **Given** multiple eligible batches for the same store and product, **when** a sale is recorded, **then** units are taken first from the batch with the earliest expiry date, then the earliest received date for tied expiry dates, then the lower batch ID for remaining ties, proceeding to the next batch only as needed. |
| FR-018 | The system shall not sell expired stock or allow a sale that exceeds eligible available stock. **Given** only expired stock or insufficient eligible stock, **when** a sale is attempted, **then** it is rejected, no inventory quantity becomes negative, and no partial sale is recorded. |
| FR-019 | The system shall keep sale recording and inventory allocation consistent. **Given** a sale fails during processing, **when** the operation completes, **then** neither a partial sale nor a partial inventory decrement or allocation remains saved. |
| FR-021 | The system shall retain the batch acquisition cost, product default selling price, and actual sale unit price as exact decimal INR amounts. **Given** a sale, **when** its value is calculated, **then** the sales value uses its quantity multiplied by its actual sale unit price, not the default selling price or acquisition cost. Tax calculations are not included. |
| FR-022 | The system shall prevent concurrent sales from overselling the same stock. **Given** concurrent sales that together request more eligible units than are available, **when** both operations complete, **then** no more than the available quantity is sold, one or more insufficient-stock operations are rejected in full, and all persisted sales, allocations, and quantity changes remain consistent. |

## 4. Approved Business Rules

1. All stores use one shared product catalog.
2. Store codes and product SKUs are unique. Store names and product names need not be unique.
3. Store information includes an ID, code, name, location, and timestamps. Product information includes an ID, SKU, name, category, unit of measurement, default selling price, and timestamps.
4. Inventory is tracked by individual batches associated with one store and one product.
5. A new batch must have a positive integer quantity. A remaining quantity may reach zero but must never become negative.
6. Users cannot directly overwrite batch quantities. Quantity corrections are stock adjustments with a mandatory reason and audit history.
7. Expiry status is calculated in the Asia/Kolkata business timezone: fewer than 0 days remaining is **Expired**; 0–3 days inclusive is **Expiring Soon**; more than 3 days is **Safe**.
8. Normal stock entry rejects already-expired batches. Existing expired inventory is retained for tracking but cannot be sold.
9. Sales timestamps are stored in UTC. Expiry dates are calendar dates.
10. Each sale is for one product at one store and can be allocated across multiple batches.
11. FEFO (**First Expiry, First Out**) allocation orders by expiry date, received date, then batch ID.
12. Insufficient-stock sales are rejected entirely. Sales and their inventory changes are atomic and concurrency-safe.
13. Record batch acquisition cost, product default selling price, and actual sale unit price in INR using exact decimal values. Tax calculations are out of scope.
14. Retain the details of each sale-to-batch allocation.
15. Support an individual-store filter and an all-stores dashboard.

## 5. Initial Data Entities

These are conceptual entities, not finalized database schemas. Final schemas, fields, relationships, constraints, and migration strategy will be designed later.

| Entity | Initial purpose |
|---|---|
| Store | Represents a store location, including its identity, unique code, name, location, and timestamps. |
| Product | Represents a product in the shared catalog, including its identity, unique SKU, name, category, unit of measurement, default selling price, and timestamps. |
| InventoryBatch | Represents a product quantity at one store with received date, expiry date, remaining quantity, and acquisition cost. |
| Sale | Represents one product sold at one store, including quantity, UTC timestamp, and actual sale unit price. |
| SaleAllocation | Retains how a sale's quantity was allocated to one or more inventory batches, in FEFO order. |
| StockAdjustment | Records a batch quantity change, mandatory reason, timestamp, and audit history so that quantities are not directly overwritten. |

## 6. Non-Functional Requirements

- **Security and deployment scope:** Authentication and role-based access control are out of scope. The unauthenticated MVP is for local development and demonstration only and must not be presented or deployed as suitable for public or sensitive production use.
- **Maintainability:** Keep frontend, API, persistence, and business-rule responsibilities understandable and separable. Document non-obvious decisions, especially FEFO allocation, concurrency handling, and expiry-date handling.
- **Validation:** Validate input on the server even when the frontend also provides validation. Return clear, consistent errors for invalid input, unknown records, duplicate codes or SKUs, insufficient stock, and failed operations.
- **Performance testing targets:** For a test dataset of 10 stores, 1,000 products, 10,000 inventory batches, and 50,000 sales records, ordinary API requests shall target p95 response time under 500 ms and dashboard requests shall target p95 response time under 2 seconds. These are proposed test thresholds, not measured results. The detailed benchmark environment and workload will be defined later.
- **Testing:** Provide focused automated tests for validation, expiry boundary dates and timezone handling, shared catalog and multiple stores, FEFO tie-breaking, stock adjustments and audit history, pricing calculations, insufficient stock, expired-stock rejection, dashboard calculations, and atomic and concurrency-safe sale behavior. Use fixed dates or a controllable clock so results are repeatable.

## 7. Out of Scope

The following are explicitly excluded from this MVP:

- Authentication and role-based access control
- Public or production deployment of the unauthenticated MVP
- AI demand forecasting
- ML expiry-risk prediction
- Discount optimization
- Inventory redistribution
- SHAP explainability
- Advanced financial simulations
- Tax calculations

## 8. Resolved Decisions and Remaining Technical Design Questions

### Resolved Business Decisions

The ten business questions from the prior draft are resolved as follows:

1. **Catalog scope:** One shared product catalog is used by all stores.
2. **Fields and uniqueness:** Stores have ID, code, name, location, and timestamps; codes are unique and names need not be. Products have ID, SKU, name, category, unit of measurement, default selling price, and timestamps; SKUs are unique and names need not be.
3. **Quantities and corrections:** New batches require positive integer quantities. Remaining quantities may reach zero but not go negative. Direct quantity overwrites are prohibited; adjustments require a reason and audit history.
4. **Expired stock entry and tracking:** Normal stock entry rejects batches already expired by the Asia/Kolkata business date. Existing expired inventory remains tracked and cannot be sold.
5. **Timezone:** Asia/Kolkata is the initial business timezone. Sales timestamps are stored in UTC; expiry dates are calendar dates.
6. **Sale shape and pricing:** A sale is for one product at one store, may consume multiple batches, and records an actual unit price. Acquisition cost and default selling price are also recorded in exact decimal INR amounts; tax is out of scope.
7. **FEFO and insufficient stock:** FEFO means First Expiry, First Out, with received date and then batch ID as tie-breakers. An insufficient-stock sale is rejected entirely, without partial sale or allocation.
8. **Sales dashboard metrics:** Show both units sold today and sales value today, using Asia/Kolkata calendar days and the selected store scope or all-stores scope.
9. **Performance:** Use the dataset sizes and p95 targets in Section 6 as testing targets, not measured results. Define the detailed benchmark environment and workload later.
10. **Manual corrections:** Support auditable stock adjustments with a mandatory reason; do not allow direct quantity overwrites.

### Remaining Technical Design Questions

These questions do not block the approved business requirements and should be answered during detailed design. Do not treat this requirements document as finalizing database schemas or API endpoints.

- What database representation, constraints, indexes, and migration approach best support the conceptual entities and required uniqueness and audit behavior?
- What API resource shapes, endpoint paths, request/response formats, and error conventions will expose the required operations?
- Which transaction, locking, or other concurrency-control strategy will guarantee atomic sales and prevent overselling under the chosen persistence technology?
- How will the application obtain and consistently apply the Asia/Kolkata business date and convert UTC sale timestamps for dashboard date boundaries?
- Is batch acquisition cost represented as a per-unit cost or a total batch cost, and what decimal precision and rounding rules apply to monetary values?
- What precise benchmark environment, request mix, concurrency, and measurement procedure will be used to evaluate the performance targets?
- What operational safeguards will keep an unauthenticated implementation confined to local development and demonstration use?
