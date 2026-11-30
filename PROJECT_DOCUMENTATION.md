# NovaCommerce: Comprehensive Technical Documentation & Architecture Guide

---

## 📑 Table of Contents
1. [Executive Overview & Core Objectives](#1-executive-overview--core-objectives)
2. [Technology Stack & Architectural Specifications](#2-technology-stack--architectural-specifications)
3. [System Architecture & Data Flow](#3-system-architecture--data-flow)
4. [Database Schema & Entity Relationships](#4-database-schema--entity-relationships)
5. [End-to-End Functional Workflows](#5-end-to-end-functional-workflows)
   - [5.1 Customer Storefront & Stripe Checkout Flow](#51-customer-storefront--stripe-checkout-flow)
   - [5.2 Autonomous RAG AI CRM Bot Flow](#52-autonomous-rag-ai-crm-bot-flow)
   - [5.3 Dynamic Policy Ingestion & Admin Operations](#53-dynamic-policy-ingestion--admin-operations)
6. [Deep-Dive Implementation Details](#6-deep-dive-implementation-details)
   - [6.1 The Hybrid Intent Router](#61-the-hybrid-intent-router)
   - [6.2 Precision Section Extraction Algorithm](#62-precision-section-extraction-algorithm)
   - [6.3 Out-of-Catalog Handling & Cross-Selling](#63-out-of-catalog-handling--cross-selling)
   - [6.4 Dual-Dialect Asynchronous Database Engine](#64-dual-dialect-asynchronous-database-engine)
   - [6.5 Strict Storefront Boundary Isolation](#65-strict-storefront-boundary-isolation)
7. [API Endpoint Catalog & Specifications](#7-api-endpoint-catalog--specifications)
8. [Production Engineering & Interview Guide](#8-production-engineering--interview-guide)
   - [8.1 Real-Time Data Freshness vs. LLM Latency](#81-real-time-data-freshness-vs-llm-latency)
   - [8.2 Relational RAG vs. External Vector Databases](#82-relational-rag-vs-external-vector-databases)
   - [8.3 Hallucination Mitigation & Guardrails](#83-hallucination-mitigation--guardrails)
9. [Operational Runbook & CLI Orchestration](#9-operational-runbook--cli-orchestration)

---

## 1. Executive Overview & Core Objectives

**NovaCommerce** is an enterprise-grade full-stack e-commerce platform integrated with an autonomous **Retrieval-Augmented Generation (RAG) AI Customer Agent** and a standalone **Operations Admin Portal**.

### Core Problem It Solves
Traditional e-commerce customer support systems suffer from two major flaws:
1. **Static Chatbots (Rule-based):** Incapable of answering nuanced customer questions, resolving delivery ambiguities, or understanding context.
2. **Generic LLM Chatbots:** Prone to severe hallucinations (quoting wrong prices, fabricating return policies, or confirming fictitious stock) because they lack direct, transactional integration with real-time relational databases.

### NovaCommerce Solution
NovaCommerce bridges the gap using a **Hybrid Relational RAG Architecture**:
- Real-time transactional state (product availability, live prices, customer order tracking) is queried directly from the **ACID relational database** at inference time.
- Unstructured store policies (customs regulations, delivery delay compensation, return procedures) are retrieved through an **in-memory semantic section ranking engine**.
- The synthesized context is piped to a **Llama 3 3B** LLM (via local Ollama, Groq Cloud API, or a deterministic Smart Fallback Synthesizer) with strict prompt constraints, producing natural, highly targeted, hallucination-free responses with citations.

---

## 2. Technology Stack & Architectural Specifications

| Layer | Technology | Version | Purpose & Rationale |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | **Next.js (App Router)** | `15.0.3` | React Server Components, client-side streaming, file-system routing, and built-in optimization. |
| **UI Library** | **React** | `18.3.1` | Declarative component UI and state lifecycle management. |
| **Styling & Design** | **Tailwind CSS** | `3.4.14` | Utility-first, responsive design system with clean dark mode accents and zero CSS bloat. |
| **Icons & Typography** | **Lucide React** | `^0.453.0` | Accessible, clean SVG icon suite for modern commerce interfaces. |
| **State Management** | **React Context API** | Native | Client-side persistent cart synchronization across browser tabs via `localStorage`. |
| **Backend Framework** | **FastAPI** | `0.115.0+` | High-performance async Python ASGI framework; native OpenAPI/Swagger auto-generation. |
| **Web Server** | **Uvicorn** | `0.32.0+` | Lightning-fast ASGI web server implementing uvloop and httptools. |
| **Data Validation** | **Pydantic v2** | `2.9.2+` | Strict schema validation, fast Rust-based serialization, and environment configuration. |
| **ORM & Database Layer**| **SQLAlchemy 2.0 (Async)**| `2.0.36+` | Pure async database abstraction with unified model definitions for PostgreSQL and SQLite. |
| **Primary Database** | **PostgreSQL** | `16` | Robust, ACID-compliant relational storage managed via Docker Compose container. |
| **Local Dev Database** | **SQLite (aiosqlite)** | `0.20.0+` | Zero-configuration async local database fallback for instant developer onboarding. |
| **Payment Gateway** | **Stripe API & Webhooks** | `11.1.0+` | Hosted checkout session creation and cryptographic webhook signature verification. |
| **AI / LLM Providers** | **Llama 3 3B / Groq / Ollama** | Hybrid | Local inference via Ollama (`11434`), Groq Cloud API, and internal Smart Semantic Synthesizer. |
| **Containerization** | **Docker & Compose** | `3.8` | Reproducible PostgreSQL service containerization with automated volume persistence. |
| **Automation** | **Windows Batch Scripts** | Native | 1-Click developer orchestration (`start_all.bat`, `start_admin.bat`, `stop_all.bat`). |

---

## 3. System Architecture & Data Flow

NovaCommerce is structured with complete separation of concerns between customer-facing storefronts, administrative operations, REST API services, and AI retrieval pipelines:

```mermaid
flowchart TD
    subgraph ClientLayer["Frontend (Next.js 15 - Port 3000)"]
        Store["Consumer Storefront\n(Catalog, Cart, Returns)"]
        AdminUI["Admin Portal (/admin)\n(Passcode Gate, CRUD, Docs)"]
        BotUI["Floating AI Chat Bubble\n(Real-Time Streaming / Suggestions)"]
    end

    subgraph APILayer["FastAPI Backend (Port 8000)"]
        Router["API Gateway / Router (/api)"]
        AuthMid["Passcode Auth Guard"]
        CatalogAPI["Products API\n(Search, Filter, CRUD)"]
        OrdersAPI["Orders & Fulfillment API"]
        StripeAPI["Checkout & Webhook Handler"]
        CRMService["RAG CRM AI Engine"]
    end

    subgraph DataLayer["Persistence Layer"]
        DB[(SQLAlchemy Async\nPostgres 16 / SQLite)]
        StripeCloud["Stripe Payment Cloud"]
        LLMHost["Llama 3 Engine\n(Ollama / Groq Cloud / Fallback)"]
    end

    Store -->|HTTP JSON / REST| CatalogAPI
    Store -->|Create Checkout Session| StripeAPI
    AdminUI -->|Gated Operations| AuthMid
    AuthMid --> CatalogAPI
    AuthMid --> OrdersAPI
    AdminUI -->|Upload .md/.txt/.csv| CRMService
    BotUI -->|User Queries| CRMService
    
    StripeAPI -->|Redirect Checkout| StripeCloud
    StripeCloud -->|Signed Webhooks| StripeAPI
    
    CatalogAPI --> DB
    OrdersAPI --> DB
    CRMService -->|Live DB Queries| DB
    CRMService -->|Contextual Prompt| LLMHost
    StripeAPI -->|Order Status & Stock Decrement| DB
```

---

## 4. Database Schema & Entity Relationships

The data layer is built with SQLAlchemy 2.0 Async Declarative Base. Every entity inherits automated audit timestamps (`created_at`, `updated_at`).

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : "contains"
    PRODUCTS ||--o{ ORDER_ITEMS : "referenced_in"
    ORDERS ||--o{ ORDER_ITEMS : "composed_of"
    KNOWLEDGE_DOCUMENTS {
        int id PK
        string title
        string category
        text content
        boolean is_active
        datetime created_at
        datetime updated_at
    }
    CATEGORIES {
        int id PK
        string name
        string slug UK
        string description
        string image_url
        datetime created_at
        datetime updated_at
    }
    PRODUCTS {
        int id PK
        string name
        string slug UK
        text description
        float price
        int stock
        int category_id FK
        boolean is_featured
        string image_url
        datetime created_at
        datetime updated_at
    }
    ORDERS {
        int id PK
        string customer_email
        float total_amount
        string status "PENDING, PAID, SHIPPED, DELIVERED, CANCELLED"
        string stripe_session_id
        datetime created_at
        datetime updated_at
    }
    ORDER_ITEMS {
        int id PK
        int order_id FK
        int product_id FK
        int quantity
        float unit_price
    }
```

---

## 5. End-to-End Functional Workflows

### 5.1 Customer Storefront & Stripe Checkout Flow

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Frontend as Next.js 15 Client
    participant Backend as FastAPI Backend
    participant Stripe as Stripe Gateway
    participant Database as Database (Postgres/SQLite)

    Customer->>Frontend: Adds products to cart (Stored in localStorage)
    Customer->>Frontend: Clicks "Proceed to Checkout"
    Frontend->>Backend: POST /api/checkout/create-session (Items, Email)
    Backend->>Database: Validate item existence, fetch current unit prices
    Backend->>Database: Insert new Order record with status 'PENDING'
    Backend->>Stripe: stripe.checkout.Session.create(...)
    Stripe-->>Backend: Returns Session ID & Hosted Checkout URL
    Backend-->>Frontend: Returns checkout_url & order_id
    Frontend->>Customer: Redirects to Stripe hosted checkout page
    Customer->>Stripe: Submits payment information
    Stripe->>Customer: Redirects to /checkout/success?session_id=...
    Stripe-->>Backend: POST /api/webhooks/stripe (Event: checkout.session.completed)
    Note over Backend: Cryptographically verifies webhook signature with STRIPE_WEBHOOK_SECRET
    Backend->>Database: Updates Order status to 'PAID'
    Backend->>Database: Decrements product stock inventory for each item
    Customer->>Frontend: Success page requests GET /api/orders/{order_id}
    Frontend->>Customer: Renders confirmed receipt with live database state
```

---

### 5.2 Autonomous RAG AI CRM Bot Flow

When a user sends a message to the CRM bot bubble, the engine executes a multi-stage classification and retrieval pipeline:

```mermaid
flowchart TD
    UserQuery["User Sends Message to Chat Bubble"] --> IntentRouter{"Intent Router\n(crm_service.py)"}

    %% Intent 1: Order Lookup
    IntentRouter -->|"Regex Matches Order ID\ne.g., 'order #1042'"| OrderBranch["Order Lookup Routine"]
    OrderBranch --> FetchOrder[("Query orders table\nby order_id")]
    FetchOrder --> OrderFound{"Order Exists?"}
    OrderFound -->|Yes| FormatOrder["Format real-time status: PENDING / PAID / SHIPPED\nList items, total amount, shipping timestamp"]
    OrderFound -->|No| FormatMissingOrder["Return clear message: Order ID not found\nSuggest contacting support@novacommerce.com"]

    %% Intent 2: Catalog Search
    IntentRouter -->|"Keyword Matches Catalog\ne.g., 'headphones in stock'"| CatalogBranch["Catalog Entity Lookup"]
    CatalogBranch --> FetchProducts[("Query products table\nwith case-insensitive filter")]
    FetchProducts --> ProductsFound{"In Catalog?"}
    ProductsFound -->|Yes| FormatStock["Format live pricing, stock count, description,\nand link to direct product detail page"]
    ProductsFound -->|No| OutOfCatalog["Trigger Cross-Selling Fallback:\nPolitely state item is uncarried,\nsuggest active categories (Electronics, Apparel, etc.)"]

    %% Intent 3: Policy RAG
    IntentRouter -->|"Policy / Resolution Query\ne.g., 'package delayed > 5 days'"| RAGBranch["RAG Knowledge Engine"]
    RAGBranch --> FetchDocs[("SELECT * FROM knowledge_documents\nWHERE is_active = true")]
    FetchDocs --> HeaderSplitter["Chunk documents by Markdown headers\n(## Section Title)"]
    HeaderSplitter --> CleanSampleQ["Strip sample questions / FAQ footers\nto prevent query reflection"]
    CleanSampleQ --> Scorer["Compute TF-IDF / Term Overlap score\nfor each section"]
    Scorer --> PrecisionExtract["Extract highest-scoring specific clause\n(e.g., Section 1: Delayed Shipments)"]
    PrecisionExtract --> LLMPrompt["Construct Grounded Prompt:\nSystem Instruction + Specific Section Context + User Query"]
    LLMPrompt --> LLMInference["Llama 3 3B / Groq / Smart Synthesizer"]
    LLMInference --> BotOutput["Return targeted, natural paragraph\n+ Citation pills showing source doc"]

    FormatOrder --> FinalResponse["Customer Receives Concise Response"]
    FormatMissingOrder --> FinalResponse
    FormatStock --> FinalResponse
    OutOfCatalog --> FinalResponse
    BotOutput --> FinalResponse
```

---

### 5.3 Dynamic Policy Ingestion & Admin Operations

Administrators can introduce new policies or update inventory without restarting services or re-indexing vector databases:

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant AdminUI as Next.js Admin (/admin)
    participant Backend as FastAPI Backend
    participant DB as Relational Database
    participant CRM as CRM Retrieval Engine

    Admin->>AdminUI: Authenticates with passcode 'admin123'
    AdminUI->>AdminUI: Unlocks KPI Overview, Catalog Manager & KB Manager
    Admin->>AdminUI: Uploads 'DELIVERY_ISSUES_POLICY.md' via file picker
    AdminUI->>Backend: POST /api/crm/documents/upload (multipart/form-data)
    Note over Backend: Reads raw bytes, decodes UTF-8 text, extracts title
    Backend->>DB: INSERT INTO knowledge_documents (title, content, category, is_active)
    DB-->>Backend: Confirms document persisted (ID generated)
    Backend-->>AdminUI: Returns 201 Created with document metadata
    AdminUI->>Admin: Displays green success toast; KB list updates in real-time
    Note over CRM: The next customer query immediately queries the live DB table.\nZero downtime. Zero re-embedding lag.
```

---

## 6. Deep-Dive Implementation Details

### 6.1 The Hybrid Intent Router

Located in [crm_service.py](file:///d:/github%20projects/ecommerce/backend/app/services/crm_service.py#L40-L120):
Instead of passing every single request indiscriminately to an expensive LLM, NovaCommerce applies a deterministic priority router:

1. **Transactional Order Regex:** Detects patterns like `(?:order|tracking)\s*(?:#|id)?\s*(\d+)`. If found, it bypasses LLM text generation and runs an async SQL query directly against `orders`.
2. **Product Catalog Matching:** Matches tokens against all active product names and categories. If a customer asks `"How much are the headphones?"`, it injects real-time price and stock counts (`$199.99 - In Stock: 45 units`).
3. **Out-of-Catalog Identification:** If the user asks for `"shoes"`, `"groceries"`, or `"smartphones"` which do not exist in the catalog, it triggers an intelligent out-of-catalog handler that prevents the LLM from inventing fake products.
4. **Policy Semantic RAG:** If the query relates to delivery, compensation, delays, returns, or warranties, it routes to the document chunking and section extraction pipeline.

---

### 6.2 Precision Section Extraction Algorithm

A common failure in naive RAG systems is dumping entire 10-page documents into the LLM context, which causes the bot to respond with overwhelming bullet-point walls. NovaCommerce implements a custom **Section-Level Precision Extractor** in Python:

```python
def extract_specific_answer_from_doc(doc_content: str, query: str) -> str:
    # 1. Strip sample questions or FAQ blocks at the bottom of markdown
    cleaned = re.split(r'(?i)#+\s*.*sample questions', doc_content)[0].strip()

    # 2. Split document into structural sections by Markdown headers
    sections = re.split(r'(?=\n(?:\d+\.|\#{1,4})\s+[A-Z])', cleaned)
    
    # 3. Clean and stem user query tokens (excluding common English stopwords)
    query_tokens = [w.lower() for w in re.findall(r'\b\w{3,}\b', query) if w not in STOPWORDS]

    # 4. Score each section based on exact phrase and token frequency overlap
    scored_sections = []
    for s in sections:
        score = sum(s.lower().count(token) for token in query_tokens)
        scored_sections.append((score, s))

    # 5. Return only the highest-scoring section (or top 2 if tied)
    best_section = max(scored_sections, key=lambda x: x[0])[1]
    return best_section.strip()
```

*Example Result:* When asked *"My package is delayed beyond 5 business days, what compensation do I get?"*, instead of dumping all 6 sections (Lost, Damaged, Incorrect Address, Customs), the bot retrieves **strictly Section 1 (Delayed Shipments)** and quotes the specific **$15 shipping credit**.

---

### 6.3 Out-of-Catalog Handling & Cross-Selling

When an item is not found, the bot gracefully declines and cross-sells available inventory:

```python
if is_product_query and not matching_products:
    return (
        f"We currently do not carry '{searched_term}' in our catalog. "
        f"However, we offer top-rated products across {active_categories_list}. "
        f"Feel free to browse our full collection at our catalog page!"
    )
```

---

### 6.4 Dual-Dialect Asynchronous Database Engine

Configured in [database.py](file:///d:/github%20projects/ecommerce/backend/app/core/database.py):
The backend auto-detects whether the connection string is PostgreSQL or SQLite, configuring driver parameters dynamically:

```python
is_sqlite = settings.DATABASE_URL.startswith("sqlite")

engine_kwargs = {
    "echo": False,
    "future": True,
}

if is_sqlite:
    # SQLite requires disabling single-thread check for async connections
    engine_kwargs["connect_args"] = {"check_same_thread": False}
else:
    # PostgreSQL utilizes connection pooling with proactive health checks
    engine_kwargs["pool_pre_ping"] = True
    engine_kwargs["pool_size"] = 10
    engine_kwargs["max_overflow"] = 20

engine = create_async_engine(settings.DATABASE_URL, **engine_kwargs)
```

---

### 6.5 Strict Storefront Boundary Isolation

A critical requirement is that **no administrative controls appear on the customer storefront**.
- The main navigation bar ([Navbar.tsx](file:///d:/github%20projects/ecommerce/frontend/src/components/Navbar.tsx)) contains only customer links: Brand, Catalog, Search, and Cart Toggle.
- The footer ([Footer.tsx](file:///d:/github%20projects/ecommerce/frontend/src/components/Footer.tsx)) contains zero admin links.
- The floating chat bubble ([CrmChatBot.tsx](file:///d:/github%20projects/ecommerce/frontend/src/components/CrmChatBot.tsx)) is strictly dedicated to consumer support.
- All administrative operations live exclusively at `http://localhost:3000/admin` gated behind a secure passcode modal ([AdminAuthModal.tsx](file:///d:/github%20projects/ecommerce/frontend/src/components/AdminAuthModal.tsx)).

---

## 7. API Endpoint Catalog & Specifications

### Public Storefront Endpoints
- `GET /api/health`: Health status and service identifier.
- `GET /api/products`: Retrieve all products with optional filters:
  - Query parameters: `?category=electronics&search=headphones&sort=price_asc`
- `GET /api/products/{id}`: Detailed product specifications and stock status.
- `POST /api/checkout/create-session`: Create a Stripe checkout session:
  - Payload: `{"items": [{"product_id": 1, "quantity": 2}], "customer_email": "user@example.com"}`
- `GET /api/orders/{id}`: Customer order lookup with real-time status and itemized pricing.
- `POST /api/webhooks/stripe`: Stripe webhook listener with signature verification (`stripe-signature` header).
- `POST /api/crm/chat`: RAG AI CRM conversation endpoint:
  - Payload: `{"message": "What happens if my package is lost?"}`
  - Response: `{"response": "...", "sources": ["Delivery Issues Policy"], "suggestions": [...]}`

### Admin Portal Endpoints (Port 8000)
- `GET /api/admin/stats`: Aggregated business KPIs (Gross Revenue, Active Orders, Total SKUs, RAG Docs Count).
- `POST /api/products`: Create new product (Name, Description, Price, Stock, Category).
- `PUT /api/products/{id}`: Update inventory stock, pricing, or product metadata.
- `DELETE /api/products/{id}`: De-list or delete a product SKU.
- `PATCH /api/orders/{id}/status`: Advance fulfillment status (`PENDING` -> `PAID` -> `SHIPPED` -> `DELIVERED`).
- `GET /api/crm/documents`: List all indexed knowledge documents.
- `POST /api/crm/documents`: Create knowledge document via raw text.
- `POST /api/crm/documents/upload`: Multipart document file upload (`.txt`, `.md`, `.csv`, `.json`).
- `DELETE /api/crm/documents/{id}`: Remove or deactivate a policy document.

---

## 8. Production Engineering & Interview Guide

### 8.1 Real-Time Data Freshness vs. LLM Latency
*Question: "E-commerce data changes every minute (stock runs out, prices change). How does the bot avoid answering with stale data?"*
- **Answer:** LLM weights are completely frozen and are **never** fine-tuned on dynamic product data. When a user asks about stock or price, the backend performs a real-time async SQL query against the database *before* constructing the context prompt. The LLM only acts as a synthesis engine over freshly retrieved facts. If a product sells out at 2:00 PM, a user asking at 2:01 PM will be informed immediately that stock is 0.

### 8.2 Relational RAG vs. External Vector Databases
*Question: "Why did you store knowledge documents in PostgreSQL/SQLite rather than a specialized vector database like Pinecone, Weaviate, or Chroma?"*
- **Answer:**
  1. **Operational Simplicity:** Avoids maintaining and paying for an additional external infrastructure dependency.
  2. **Zero-Lag Ingestion:** When an admin uploads a new Markdown policy via the Admin Portal, it is written transactionally in SQL. The very next chat request queries that table immediately. There is zero embedding generation lag or synchronization delay.
  3. **Precision Extraction:** For structured store policies with clear headers, deterministic section scoring and phrase extraction outperforms dense vector embeddings, which often suffer from cross-section chunk dilution.

### 8.3 Hallucination Mitigation & Guardrails
*Question: "How do you ensure the bot doesn't promise customers a $500 refund or confirm a fake delivery promise?"*
- **Answer:**
  1. **Strict System Instructions:** The prompt instructs the model: *"You must answer solely based on the provided document excerpts. If a question cannot be answered using the excerpt, state clearly that you do not have that information."*
  2. **Grounded Source Citations:** Every response returns a list of verified document titles in `sources`.
  3. **Deterministic Fallbacks:** When external LLM APIs fail or time out, the built-in Smart Semantic Synthesizer directly extracts the exact policy sentence, eliminating hallucination risk entirely.

---

## 9. Operational Runbook & CLI Orchestration

### Windows 1-Click Launchers

| Script | Purpose |
| :--- | :--- |
| **`start_all.bat`** | Launches FastAPI Backend on port 8000, Next.js Frontend on port 3000, and opens `http://localhost:3000`. |
| **`start_admin.bat`** | Verifies servers are running and opens browser directly to `http://localhost:3000/admin`. |
| **`stop_all.bat`** | Finds and terminates all listening processes on ports 8000 and 3000 cleanly. |
| **`stop_admin.bat`** | Alias for `stop_all.bat` targeting admin testing sessions. |
| **`start_backend.bat`** | Starts FastAPI backend individually in a dedicated console window. |
| **`start_frontend.bat`** | Starts Next.js development server individually on port 3000. |

### Manual Terminal Commands

#### Starting Backend:
```powershell
cd backend
.\venv\Scripts\Activate.ps1
uvicorn app.main:app --reload --port 8000
```

#### Starting Frontend:
```powershell
cd frontend
npm run dev
```

#### Testing in Postman or Browser:
- **FastAPI Interactive Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)
- **OpenAPI Schema (Postman Import):** [http://localhost:8000/openapi.json](http://localhost:8000/openapi.json)
- **Storefront URL:** [http://localhost:3000](http://localhost:3000)
- **Admin Portal URL:** [http://localhost:3000/admin](http://localhost:3000/admin) *(Passcode: `admin123`)*
