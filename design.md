# Bharat Kirana AI - Design Specification

> Technical architecture, component design, and implementation considerations for Bharat Kirana AI.

---

## 1. System Overview

Bharat Kirana AI is an AI-powered inventory management and demand prediction platform designed for small kirana stores in India. The system supports voice and chat interfaces in regional languages, offline-first operation, and lightweight deployment suitable for low-connectivity and low-end devices.

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                       │
│  │  Web App     │  │  PWA         │  │  Voice/Chat  │                       │
│  │  (React/Vue) │  │  (Mobile)    │  │  Interface   │                       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                       │
│         │                 │                 │                                 │
│         └─────────────────┼─────────────────┘                                 │
│                           │ REST / WebSocket                                 │
└───────────────────────────┼─────────────────────────────────────────────────┘
                            │
┌───────────────────────────┼─────────────────────────────────────────────────┐
│                           │         API GATEWAY                              │
│  ┌────────────────────────▼────────────────────────┐                         │
│  │  API Gateway (Auth, Rate Limit, Routing)        │                         │
│  └────────────────────────┬────────────────────────┘                         │
│                           │                                                  │
│  ┌────────────────────────▼────────────────────────┐                         │
│  │              SERVICE LAYER                      │                         │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐       │                         │
│  │  │ Store    │ │Inventory │ │ Demand   │       │                         │
│  │  │ Service  │ │ Service  │ │ Predictor│       │                         │
│  │  └──────────┘ └──────────┘ └──────────┘       │                         │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐       │                         │
│  │  │ Voice/   │ │ NLP/     │ │ Sync     │       │                         │
│  │  │ Chat     │ │ Intent   │ │ Service  │       │                         │
│  │  │ Service  │ │ Service  │ │          │       │                         │
│  │  └──────────┘ └──────────┘ └──────────┘       │                         │
│  └────────────────────────┬────────────────────────┘                         │
│                           │                                                  │
│  ┌────────────────────────▼────────────────────────┐                         │
│  │              DATA LAYER                          │                         │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐       │                         │
│  │  │ Postgres │ │ Redis    │ │ S3/Blob  │       │                         │
│  │  │ (Primary)│ │ (Cache)  │ │ (Export) │       │                         │
│  │  └──────────┘ └──────────┘ └──────────┘       │                         │
│  └─────────────────────────────────────────────────┘                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Component Design

### 2.1 Client Application (Web / PWA)

| Component | Technology | Responsibility |
|-----------|------------|----------------|
| Frontend Framework | React or Vue.js | SPA with responsive UI |
| State Management | Zustand / Pinia | Local state, offline queue |
| PWA | Workbox / Service Worker | Offline caching, background sync |
| Voice Input | Web Speech API / Whisper | Speech-to-text in regional languages |
| Chat UI | Custom component | Text-based interaction with NLP backend |

**Key Design Decisions:**
- **Offline-first**: Use IndexedDB for local storage; sync when online.
- **Lightweight**: Code-split routes; lazy-load analytics and heavy modules.
- **Accessibility**: Support keyboard navigation, screen readers, and large touch targets for low-literacy users.

### 2.2 API Gateway

| Responsibility | Implementation |
|----------------|----------------|
| Authentication | JWT or session-based; OTP verification via SMS gateway |
| Rate Limiting | Per-user and per-IP limits to prevent abuse |
| Routing | Route requests to appropriate microservices |
| CORS | Configure for web and PWA origins |

### 2.3 Store Service

**Responsibilities:**
- Store registration and profile management
- Staff management and role-based access
- Store settings (language, notifications, timezone)

**Data Model (Core Entities):**
```
Store
├── id (UUID)
├── name
├── owner_name
├── phone (unique)
├── location (city, state, pincode)
├── store_type (kirana, general_store, etc.)
├── language_preference
├── created_at, updated_at
└── Staff[] (user_id, role, store_id)
```

### 2.4 Inventory Service

**Responsibilities:**
- Product catalog management (CRUD)
- Stock updates (sales, purchases, adjustments)
- Reorder threshold management
- Low-stock alerts

**Data Model:**
```
Product
├── id (UUID)
├── store_id
├── name
├── category
├── unit (kg, liter, piece, etc.)
├── current_stock
├── reorder_threshold
├── last_updated
└── SalesRecord[] (product_id, quantity, timestamp)

SalesRecord
├── id
├── product_id
├── quantity
├── sale_type (sale, purchase, adjustment)
├── note (optional)
└── created_at
```

**Sequence Diagram: Record Sale**
```
Store Owner          Client App           API Gateway        Inventory Service      DB
     |                    |                    |                    |               |
     |--[Voice: "Add sale rice 2kg"]-->|                    |                    |               |
     |                    |--[POST /sales]----->|                    |               |
     |                    |                    |--[Validate]-------->|               |
     |                    |                    |                    |--[Insert]----->|
     |                    |                    |                    |<--[OK]---------|
     |                    |                    |<--[200]-------------|               |
     |                    |<--[Success + Stock]|                    |               |
     |<--[Voice: "Recorded 2kg rice"]--|                    |                    |               |
```

### 2.5 Demand Predictor Service

**Responsibilities:**
- Time-series forecasting for product demand
- Reorder quantity suggestions based on sales velocity
- Best-selling and slow-moving item analysis

**Technology Options:**
- **Lightweight**: Moving average, exponential smoothing (suitable for MVP)
- **ML-based**: Prophet, ARIMA, or simple LSTM for stores with 2+ months of data
- **Cloud**: AWS SageMaker, or serverless inference via Lambda

**Algorithm (Simplified for MVP):**
1. Compute daily/weekly sales velocity per product
2. Apply 7-day moving average for short-term forecast
3. Factor in day-of-week seasonality (e.g., weekends vs. weekdays)
4. Suggest reorder quantity = (forecast_demand * lead_time_days) - current_stock + buffer

### 2.6 Voice / Chat Service (NLP & Intent)

**Responsibilities:**
- Parse voice/text input in Hindi, English, Hinglish
- Intent classification (record_sale, check_stock, reorder_list, sales_summary, etc.)
- Entity extraction (product name, quantity)
- Response generation in user's language

**Technology:**
- **Speech-to-Text**: Whisper API (multilingual) or Google Speech-to-Text
- **NLP**: Fine-tuned small LLM (e.g., Llama 3 8B) or rule-based + keyword matching for MVP
- **Intent Slots**: Product name (fuzzy match against store catalog), quantity (number extraction)

**Intent Examples:**
| User Input (Hindi/Hinglish) | Intent | Entities |
|----------------------------|--------|----------|
| "Chawal 5 kg add karo" | record_sale | product=chawal, qty=5 |
| "Kitna stock bacha hai?" | check_stock | product=all or specific |
| "Reorder list batao" | reorder_list | - |
| "Aaj kitna sell hua?" | sales_summary | date=today |

### 2.7 Sync Service

**Responsibilities:**
- Handle offline-to-online sync
- Conflict resolution (last-write-wins for non-critical; manual for critical)
- Push notifications for low-stock and sync status

**Sync Protocol:**
1. Client sends batch of local changes with timestamps
2. Server validates and applies; returns conflicts if any
3. Client merges server state; user resolves conflicts if needed
4. Server pushes any server-side updates (e.g., from another device)

---

## 3. Data Flow Diagrams

### 3.1 Record Sale (Online)

```
[Store Owner] --> [Voice/Chat] --> [NLP Service] --> [Intent: record_sale]
                                                           |
                                                           v
[Inventory Service] <-- [API Gateway] <-- [Client] <-- [Product + Qty]
       |
       v
[DB: Update Stock] --> [Check Reorder] --> [Alert if Low]
```

### 3.2 Record Sale (Offline)

```
[Store Owner] --> [Voice/Chat] --> [Local NLP / Rule-based] --> [Intent]
                                                                    |
                                                                    v
[IndexedDB] <-- [Client: Store locally] <-- [Product + Qty]
       |
       v (when online)
[Sync Service] --> [Batch Upload] --> [Inventory Service] --> [DB]
```

### 3.3 Demand Prediction

```
[Analytics Request] --> [Demand Predictor] --> [Fetch Sales History]
                                                    |
                                                    v
[Time-Series Model] <-- [Preprocess] <-- [Sales Records]
       |
       v
[Forecast] --> [Reorder Suggestions] --> [Client Dashboard]
```

---

## 4. Technology Stack Recommendation

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Frontend | React + Vite | Fast build, PWA support, large ecosystem |
| Backend | Node.js (Express/Fastify) or Python (FastAPI) | Rapid development, async support |
| Database | PostgreSQL | Relational, ACID, good for inventory |
| Cache | Redis | Session, rate limit, real-time alerts |
| Auth | JWT + OTP (Twilio/MSG91) | Phone-based auth for India |
| NLP | Whisper + Custom intent model | Multilingual, cost-effective |
| ML | Python (scikit-learn, Prophet) or SageMaker | Demand forecasting |
| Hosting | AWS (EC2/Lambda, RDS, S3) | Hackathon sponsor alignment |
| Offline | IndexedDB + Workbox | PWA offline support |

---

## 5. Security Considerations

| Concern | Mitigation |
|---------|------------|
| Authentication | OTP-based login; JWT with short expiry; refresh tokens |
| Authorization | Role-based access (owner, staff); store-scoped data |
| Data in Transit | TLS 1.3 for all API calls |
| Data at Rest | Encrypt sensitive fields; use RDS encryption |
| Input Validation | Sanitize all inputs; prevent SQL injection, XSS |
| Rate Limiting | Throttle API calls; CAPTCHA for OTP requests |

---

## 6. Scalability & Performance

| Aspect | Strategy |
|--------|----------|
| Database | Index on (store_id, product_id, created_at); partition by store for large scale |
| Caching | Cache product catalog per store; cache demand forecasts for 1 hour |
| API | Paginate list endpoints; use GraphQL or field selection for flexible queries |
| Offline Sync | Batch sync; delta sync to reduce payload |
| Voice | Stream audio to reduce latency; use edge deployment for NLP |

---

## 7. Deployment Architecture (AWS)

```
                    ┌─────────────────┐
                    │   CloudFront    │
                    │   (CDN)         │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   S3 (Static)   │
                    │   Web App       │
                    └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │  API Gateway    │
                    │  / Lambda       │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼───────┐   ┌────────▼────────┐   ┌───────▼───────┐
│  Lambda/ECS   │   │  RDS Postgres   │   │  ElastiCache  │
│  (Services)   │   │  (Primary DB)   │   │  (Redis)      │
└───────────────┘   └─────────────────┘   └───────────────┘
```

---

## 8. Implementation Phases

### Phase 1: MVP (2–3 weeks)
- Store registration and product setup
- Manual inventory recording (sales, adjustments)
- Basic reorder suggestions (threshold-based)
- Web UI in Hindi and English
- Phone OTP authentication

### Phase 2: Intelligence (2 weeks)
- Demand prediction (moving average / Prophet)
- Best-selling and slow-moving analytics
- Chat interface with intent-based responses
- Export (CSV/PDF)

### Phase 3: Voice & Offline (2 weeks)
- Voice input (Whisper integration)
- PWA with offline support
- Sync service
- Push notifications

### Phase 4: Scale & Polish (1–2 weeks)
- Regional language expansion
- Performance optimization
- Security audit
- User feedback iteration

---

## 9. Sequence Diagram: End-to-End Voice Sale

```
User          PWA           NLP Service      Inventory API     DB
 |              |                 |                 |           |
 |--[Voice]---->|                 |                 |           |
 |              |--[Audio]------->|                 |           |
 |              |                 |--[Transcribe]   |           |
 |              |                 |--[Intent+Entities]           |
 |              |<--[record_sale, rice, 2kg]--------|           |
 |              |                 |                 |           |
 |              |--[POST /sales {product, qty}]--------------->|
 |              |                 |                 |--[Update]->|
 |              |                 |                 |<--[OK]-----|
 |              |<--[200 + new_stock]----------------|           |
 |              |                 |                 |           |
 |<--[Voice: "2 kg chawal record ho gaya"]----------|           |
```

---

## 10. Glossary

| Term | Definition |
|------|------------|
| PWA | Progressive Web App – web app with offline and install capabilities |
| EARS | Easy Approach to Requirements Syntax |
| MVP | Minimum Viable Product |
| NLP | Natural Language Processing |
| STT | Speech-to-Text |
| TTS | Text-to-Speech |
