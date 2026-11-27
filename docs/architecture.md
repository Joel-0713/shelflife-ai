# ShelfLife AI System Architecture

## 1. Purpose and Scope

This document describes a proposed architecture for the ShelfLife AI MVP. [docs/requirements.md](./requirements.md) is the source of truth for business behavior. This document proposes how the approved behavior could be organized; it does not finalize database schemas, API endpoints, request/response payloads, or implementation details.

The MVP is a local-development and demonstration application for recording stores, a shared product catalog, inventory batches, stock adjustments, sales, and dashboard metrics. Authentication is deferred. Therefore, the unauthenticated MVP must remain local-only and must not be exposed as a public or production service.

The architecture uses free and open-source development technologies:

- **Frontend:** React, Vite, JavaScript, and Tailwind CSS
- **Backend:** Python and FastAPI, with Pydantic for validation
- **Persistence:** SQLAlchemy, Alembic, and PostgreSQL
- **Future analysis:** Pandas, NumPy, Scikit-learn, and SHAP
- **Future optimization:** Google OR-Tools

The future analysis and optimization technologies are not part of MVP runtime behavior.

## 2. Architecture Overview

ShelfLife AI uses a three-tier architecture:

1. **Presentation tier:** React application in the browser, styled with Tailwind CSS and developed/built with Vite.
2. **Application tier:** A Python/FastAPI modular monolith that owns request handling, validation, business rules, and persistence coordination.
3. **Data tier:** PostgreSQL, accessed through SQLAlchemy; Alembic is reserved for managing future schema changes.

The backend is one application with well-defined internal modules, not a collection of independently deployed services. React communicates with FastAPI over HTTP using JSON. FastAPI coordinates domain services and persistence operations; it is the only application tier that accesses PostgreSQL.

### Architecture diagram

```mermaid
flowchart LR
    subgraph Presentation["Presentation tier"]
        Browser["Browser"]
        React["React UI<br/>JavaScript + Tailwind CSS"]
        Vite["Vite development/build tooling"]
        ApiClient["Frontend API client"]
        Browser --> React
        Vite -. serves/builds .-> React
        React --> ApiClient
    end

    subgraph Application["Application tier — FastAPI modular monolith"]
        Routes["API routes"]
        Schemas["Pydantic validation schemas"]
        Services["Business services<br/>sales, inventory, dashboard, catalog"]
        Persistence["Persistence layer<br/>SQLAlchemy sessions and queries"]
        Routes --> Schemas
        Schemas --> Services
        Services --> Persistence
    end

    subgraph Data["Data tier"]
        PostgreSQL[("PostgreSQL")]
        Migrations["Alembic migration tooling"]
        Persistence --> PostgreSQL
        Migrations -. manages schema changes .-> PostgreSQL
    end

    ApiClient <-->|"HTTP / JSON"| Routes

    subgraph Future["Future components — not part of MVP"]
        Analysis["Pandas + NumPy<br/>Scikit-learn analysis"]
        Explainability["SHAP explanations"]
        Optimization["Google OR-Tools optimization"]
        Analysis --> Explainability
    end

    Services -. "possible later internal integration" .-> Analysis
    Services -. "possible later internal integration" .-> Optimization
```

The diagram shows logical responsibilities, not deployment instructions or finalized API contracts. Future components are optional additions and are not required for MVP startup or operation.

## 3. Why Three Tiers and a Modular Monolith

### Three-tier architecture

Separating the browser UI, application rules, and stored data provides clear ownership:

- The presentation tier handles user interaction and rendering; it does not decide whether stock can be sold.
- The application tier is the authoritative place for business rules and validation. This prevents a modified or bypassed browser from making invalid changes.
- The data tier persists records and supports transactions and queries; it does not contain user-interface behavior.

This separation makes it easier for a first project to test business rules independently, change the UI without rewriting persistence behavior, and avoid duplicating critical rules in multiple places.

### Modular monolith

A modular monolith keeps the MVP deployable and understandable as one backend application while separating responsibilities internally. Inventory, sales, stores, products, and dashboard behavior can have distinct modules and services while sharing the same application process and database.

This is a good fit for the expected MVP scale and a solo developer: it avoids the operational overhead of service-to-service communication, distributed transactions, multiple deployments, and infrastructure that the requirements do not call for. Internal module boundaries leave room to extract a component later if evidence justifies it.

The trade-off is that modules share one deployment and must maintain clear boundaries to avoid becoming tightly coupled. The backend should call business services directly rather than communicating with its own modules over network APIs.

## 4. Technology and Layer Responsibilities

| Technology or layer | Responsibility |
|---|---|
| React | Renders pages and reusable UI components; collects user input and displays loading, success, empty, and error states. |
| JavaScript | Implements frontend behavior and API-client calls. Keep business-critical validation on the backend even if the UI also validates input. |
| Vite | Runs the local frontend development server and builds frontend assets. It is not the application API or database. |
| Tailwind CSS | Provides styling utilities and consistent layout without owning domain behavior. |
| FastAPI | Exposes the backend HTTP application, routes requests to the appropriate use case, and returns responses. |
| Pydantic | Validates and parses incoming and outgoing data at the application boundary. It complements, but does not replace, business-rule validation. |
| Business services | Enforce ShelfLife rules such as FEFO allocation, expiry eligibility, quantity invariants, atomic sale behavior, and dashboard calculations. |
| SQLAlchemy | Provides database sessions, queries, and object-relational mapping between Python application objects and PostgreSQL records. |
| Alembic | Provides a controlled migration workflow when database structures are designed. No schema or migration is defined by this architecture document. |
| PostgreSQL | Persists application records and provides transaction and concurrency primitives used by the backend. |
| Pandas and NumPy (future) | Support later offline or application-level data preparation and numerical analysis. |
| Scikit-learn (future) | Supports later model training or inference if a specific ML feature is approved. |
| SHAP (future) | Supports later explanation of model outputs if a specific explainability feature is approved. |
| Google OR-Tools (future) | Supports later constrained optimization if a specific optimization feature is approved. |

## 5. Proposed Frontend Organization

The frontend should group files by user-facing feature while keeping shared UI and API concerns reusable. This is a conceptual organization only; it does not create directories or prescribe exact filenames.

```text
frontend/
  src/
    app/             application shell and top-level navigation
    pages/           dashboard, stores, products, inventory, sales
    components/      shared forms, tables, dialogs, status badges
    features/        feature-specific UI and interaction logic
    api/             HTTP client and feature-level API functions
    hooks/           reusable React state and loading behavior
    styles/          Tailwind entry point and any small global styles
```

Keep the initial UI direct: feature pages call a shared API client, render returned data, and show validation or server errors. Do not duplicate FEFO, stock eligibility, price calculation, or concurrency rules in the browser. The browser may provide immediate feedback, but FastAPI remains authoritative.

The frontend should offer an individual-store filter and an all-stores dashboard view as required. Any form for quantity adjustments should ask for a reason and submit a quantity change rather than exposing a direct quantity overwrite.

## 6. Proposed Backend Organization

The backend should be one FastAPI application with feature and responsibility boundaries. The following is an illustrative package organization, not a request to create directories or finalize modules:

```text
backend/
  app/
    main.py              application construction and startup
    api/
      routes/            HTTP routes grouped by feature
      schemas/           Pydantic input and output types
    services/            use cases and business rules
    models/              SQLAlchemy persistence models
    persistence/         session lifecycle and query/repository helpers
    core/                configuration, logging, shared exceptions
  alembic/               future database migration scripts
  tests/
```

Responsibilities should remain distinct:

- **API routes:** Translate HTTP requests into service calls and service results into HTTP responses. Keep route functions thin; do not put FEFO loops or transaction policy in route handlers.
- **Validation schemas:** Define and validate request/response shapes with Pydantic. These shapes are conceptual until API design is approved. Validate types and basic constraints at the boundary, then let services enforce rules that depend on stored state.
- **Business services:** Implement use cases such as creating a batch, adjusting stock, recording a sale, and calculating dashboard metrics. Services coordinate persistence and transactions.
- **Database models:** Represent persisted concepts with SQLAlchemy. Their final attributes, relationships, and constraints must be decided during detailed design.
- **Persistence responsibilities:** Manage SQLAlchemy sessions and database reads/writes. Keep query details out of frontend code and, where practical, out of route handlers. A repository/helper boundary may be used for complex queries, but avoid adding abstraction without a need.
- **Alembic:** Track and apply deliberate schema changes after schema design. Do not treat model definitions or this conceptual architecture as a finalized schema.

## 7. Conceptual Entity Relationships

These are conceptual relationships only, based on the requirements document. They do not specify table names, foreign-key names, nullability, or complete fields.

| Concept | Relationship |
|---|---|
| Store | One store has many inventory batches and many sales. |
| Product | One shared-catalog product can appear in inventory batches and sales at many stores. Product identity is global, not duplicated per store. |
| InventoryBatch | Each batch belongs to one store and one product. It has a received date, expiry calendar date, initial and remaining quantities, and a batch acquisition cost. |
| Sale | Each sale belongs to one store and one product. It records a positive quantity, UTC timestamp, and actual unit selling price. |
| SaleAllocation | One sale may have multiple allocations; each allocation refers to a batch and retains the units taken from that batch. Together, a sale's allocations account for its sold quantity. |
| StockAdjustment | Each adjustment refers to one batch and records a quantity change, mandatory reason, timestamp, and audit history. |

```mermaid
erDiagram
    STORE ||--o{ INVENTORY_BATCH : holds
    PRODUCT ||--o{ INVENTORY_BATCH : identifies
    STORE ||--o{ SALE : records
    PRODUCT ||--o{ SALE : identifies
    SALE ||--|{ SALE_ALLOCATION : consumes
    INVENTORY_BATCH ||--o{ SALE_ALLOCATION : supplies
    INVENTORY_BATCH ||--o{ STOCK_ADJUSTMENT : adjusted_by
```

The diagram expresses conceptual cardinality: a completed sale has at least one allocation, and can have more than one. Exact persistence constraints and how an audit history is represented remain detailed-design decisions.

## 8. React-to-FastAPI Request/Response Workflow

1. A user interacts with a React page or form.
2. The page performs basic user-experience validation and calls a feature function through the shared frontend API client.
3. The client sends an HTTP request with JSON data to the local FastAPI application. Exact URL paths, methods, and payloads are not finalized here.
4. A FastAPI route selects the relevant Pydantic input schema and validates the incoming shape and primitive types.
5. The route calls a business service. The service validates business rules and uses the persistence layer for required database reads and writes.
6. SQLAlchemy executes queries or a transaction against PostgreSQL.
7. The service returns a result or a known application error. The route maps it to a suitable HTTP response using a consistent error convention to be designed.
8. The frontend API client returns parsed response data to React. The UI updates its view or displays a useful error; it does not invent success when the request fails.

The backend must validate every operation even when the frontend has already checked the same input. The browser must not connect directly to PostgreSQL.

## 9. Sales Recording Workflow

The sales service owns the complete sale operation. The high-level workflow is:

1. Receive a sale request for one store, one product, a positive integer quantity, and an actual unit price in INR.
2. Validate required references and values. Confirm the store and product exist and calculate the current business date using Asia/Kolkata.
3. Begin a database transaction. Select eligible batches for that store and product: batches with remaining quantity greater than zero and expiry date on or after the current business date.
4. Protect the selected batch rows against concurrent stock-changing operations, then re-check the eligible quantities while protected. Use the required deterministic FEFO order: earliest expiry date, earliest received date, then lower batch ID.
5. If the total eligible quantity is insufficient, reject the entire sale and roll back. Do not create a partial sale or partial allocations.
6. Otherwise, allocate the requested units across the ordered batches as needed. Record the sale with its UTC timestamp and actual unit price, retain every sale-to-batch allocation, and decrease the corresponding remaining quantities.
7. Commit the transaction only after the sale, all allocations, and all quantity changes succeed. Return the completed sale result.

Expiry status and sale eligibility must use the same Asia/Kolkata business-date rule: expiry today is not yet expired for the current business date; only batches with expiry dates before that date are expired. Sale timestamps are stored in UTC. The dashboard later interprets those timestamps against Asia/Kolkata calendar-day boundaries.

PostgreSQL transactions and row-level locking are a reasonable initial concurrency approach: lock eligible batch rows in a deterministic order, re-check availability after acquiring locks, and update them within the same transaction. Competing sales and adjustments must follow a compatible locking discipline. The exact isolation level, lock query, and retry handling must be validated during implementation and performance testing; this document does not finalize those details.

## 10. Stock Adjustment Workflow and Concurrency

An adjustment records an explicit non-zero integer quantity change and a mandatory reason. It is not a direct replacement value for a batch's current quantity.

1. Validate the batch reference, quantity change, and non-blank reason at the API boundary and in the service.
2. Begin a transaction and lock/read the target batch using the same stock-change coordination policy as sales.
3. Calculate the resulting quantity from the current persisted remaining quantity and requested change. Reject the operation if the result would be negative.
4. Record the adjustment change, reason, timestamp, and audit history, and update the remaining quantity in the same transaction.
5. Commit both records together. On any failure, roll back both.

Sales and adjustments that overlap on a batch must serialize through database coordination and re-check current quantities after obtaining the required locks. Thus, whichever operation proceeds second sees the first operation's committed quantity. If the second operation would make quantity negative, it fails without a partial update. New batches or other stock-changing operations must be considered when choosing the final lock strategy so that sales cannot oversell.

An adjustment may affect future sale availability, but an adjustment must not bypass expiry eligibility in the sales workflow. Whether adjustments are allowed on zero-quantity or expired batches is a detailed business/design consideration if a specific case arises; do not infer a new rule from this architecture.

## 11. Dashboard Data Retrieval Workflow

1. React requests dashboard data for either one selected store or all stores. An invalid store filter is returned as an error rather than silently ignored.
2. FastAPI validates the filter and delegates metric calculation to a dashboard service.
3. The service uses PostgreSQL queries through the persistence layer to aggregate data. The selected store scopes inventory and sales metrics; all-stores scope includes each store's records once. Total stores and total products remain global shared counts in either view.
4. Calculate the measures according to the requirements:
   - Physical stock units include remaining units in expired and non-expired batches.
   - Sellable stock units include remaining units in batches that are not expired.
   - Expired and expiring-soon batch counts exclude zero-quantity batches.
   - Units sold today and sales value today use UTC sale timestamps converted to the current Asia/Kolkata calendar date; sales value uses quantity multiplied by actual sale unit price and excludes tax.
5. Return named metric values. React renders the result, empty states, or an explicit error.

The performance target is p95 under 2 seconds for dashboard requests on the proposed test dataset. This is a target, not a measured result. Query shape, indexing, caching, and benchmark workload are future design/testing decisions; no caching infrastructure is proposed for the MVP.

## 12. Error Handling and Server-Side Validation

- Validate shape and primitive input types with Pydantic schemas at the FastAPI boundary.
- Validate business rules in services, including unique store codes and product SKUs, positive integer new-batch and sale quantities, non-negative resulting stock, mandatory adjustment reasons, expiry eligibility, and sufficient stock.
- Treat PostgreSQL constraints as a final integrity guard once schema design is complete; do not rely on the browser for data integrity.
- Use clear error categories for invalid input, missing references, duplicate identifiers, expired or insufficient stock, and unexpected failures. The exact response format and HTTP status mapping remain open API design decisions.
- Translate known domain and persistence conflicts into actionable client-facing messages without exposing internal stack traces, SQL, database credentials, or sensitive configuration.
- Let transaction failures roll back every related sale, allocation, stock change, or adjustment. Do not return a success-shaped response after a failed operation.
- Log unexpected server failures with enough local diagnostic context for development while avoiding secrets and unnecessary sensitive data. Avoid swallowing exceptions silently.

## 13. Environment Configuration and Secret Management

Keep configuration outside source code and vary it by local environment. Likely configuration categories include database connection settings, application mode, local frontend origin, and logging behavior; exact names and loading mechanics are implementation decisions.

- Use environment variables or a local, untracked environment file for machine-specific configuration.
- If an example configuration file is added later, use placeholders only; never put working credentials in it.
- Never commit real database passwords, API keys, tokens, or other credentials. Do not expose them in browser bundles, logs, screenshots, or error responses.
- Use a local PostgreSQL instance and locally configured credentials for development; do not add a paid database or hosted dependency.
- Keep secrets out of frontend configuration because frontend variables can be visible to browser users.
- Do not add a secret manager, cloud service, or external paid API to this MVP.

## 14. Local-Only Development and Deployment Safeguards

Authentication and authorization are out of scope, so the MVP is unauthenticated and is only for local development and demonstration.

- Bind the frontend development server and FastAPI to loopback/local interfaces by default.
- Configure cross-origin access only for the local frontend origin needed during development.
- Do not configure public ingress, port forwarding, public tunnels, or deployment to a public host.
- Use synthetic demonstration data; do not enter sensitive personal, customer, or production business data.
- Keep the database local and do not expose its port to a public network.
- Treat a non-local deployment request as blocked until an authentication and security design is approved; do not infer that the local MVP is safe for production.

These are deployment safeguards, not a substitute for authentication. Future deployment would require a separate security review and approved access-control requirements.

## 15. Testing Strategy

Testing should proceed from small business-rule tests to database and end-to-end workflows:

- **Unit tests:** Test expiry boundaries using a fixed clock and Asia/Kolkata date; FEFO ordering including received-date and batch-ID ties; quantity validation; adjustment reasons; exact monetary calculations; and dashboard aggregation definitions.
- **Service tests:** Test sales across multiple batches, rejection of expired stock, full rejection on insufficient stock, complete rollback on failure, and atomic adjustments.
- **Persistence/integration tests:** Test SQLAlchemy queries, uniqueness and quantity invariants once schemas are designed, and transaction behavior against a local test PostgreSQL database.
- **Concurrency tests:** Run overlapping sales and sale/adjustment operations against the same stock. Assert that quantities never become negative, sales are never partially persisted, allocation totals match sold quantities, and rejected operations leave no partial writes.
- **API tests:** Check server-side validation, missing references, duplicate codes/SKUs, errors, and successful service results through FastAPI's request boundary.
- **Frontend tests:** Check form feedback, loading and error states, dashboard filtering, and that rejected operations do not appear as successful.
- **End-to-end and performance tests:** Exercise representative local workflows and later measure the proposed dataset and p95 targets using a documented environment and workload.

Keep tests deterministic: control the clock and timezone assumptions, isolate test data, and avoid depending on live external services. Use only free and open-source development and testing tools.

## 16. Future Machine Learning, Optimization, and Explainability

These are future components, not MVP requirements or dependencies:

- **Pandas and NumPy:** Prepare and analyze historical inventory and sales data.
- **Scikit-learn:** Train or run a model only after a concrete prediction use case, data quality plan, and acceptance criteria are approved.
- **SHAP:** Explain approved model outputs when explainability is needed.
- **Google OR-Tools:** Explore constrained optimization only after an optimization use case, constraints, and operational review process are defined.

Future analytics should consume approved application data through stable internal service boundaries or explicit data exports. They should not be called on every MVP sale, change stock, or silently alter prices. Any later recommendation affecting operations should be explainable, reviewed, and separately specified. No external paid AI service is proposed.

## 17. Architectural Decisions, Trade-offs, and Open Questions

### Decisions and recommendations

- Use three logical tiers and one modular-monolith FastAPI backend.
- Keep all business-critical rules and PostgreSQL access in the backend.
- Use one shared product catalog, with store-specific batches and sales, as required by the source requirements.
- Use a single transaction for each sale or adjustment and coordinate competing stock changes through PostgreSQL.
- **Recommend per-unit acquisition cost per inventory batch.** A per-unit cost can support cost analysis across partial batch consumption, but this is a design recommendation—not a finalized business requirement. Confirm the meaning before implementation and update requirements if needed.
- Keep ML, optimization, and SHAP outside MVP runtime paths until their use cases are approved.
- Keep the unauthenticated application confined to local development and demonstration.

### Trade-offs

- A modular monolith is simpler to develop and test than microservices, but requires discipline to preserve module boundaries.
- Centralizing validation and business rules in FastAPI avoids trusting the browser, but requires clear service boundaries and tests.
- Row-level transaction coordination is a practical PostgreSQL starting point for stock changes, but lock order, isolation, and retry behavior need careful validation.
- Aggregating dashboard metrics from PostgreSQL keeps the MVP simple, but the specified dashboard performance target must be tested before considering query optimization or caching.
- Per-unit batch acquisition cost is useful for partial allocations, but changes the interpretation of the supplied batch acquisition-cost requirement and therefore needs confirmation.

### Unresolved technical questions

- What are the final SQLAlchemy models, PostgreSQL types, constraints, indexes, and Alembic migration conventions?
- What API paths, methods, payload shapes, pagination/filter conventions, error format, and status codes will be used?
- What PostgreSQL isolation and locking approach, deterministic lock order, and retry policy will be selected and tested for concurrent sales and adjustments?
- What precision and rounding rules apply to exact decimal INR values, and is the batch acquisition cost per unit or a total batch amount?
- How should received dates be validated: are past or future dates permitted, how are they sourced, and are they calendar dates in the business timezone?
- What database read-consistency approach should dashboard metrics use while sales or adjustments are being committed?
- What exact benchmark environment, request mix, concurrency, and measurement procedure will verify the p95 targets?
- What additional safeguards and security requirements are needed before any deployment beyond a local demonstration?

These questions are intentionally left for detailed design. Resolving them must not change approved business behavior without updating and reviewing `docs/requirements.md`.
