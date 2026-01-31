# Bharat Kirana AI - Requirements Specification

> AI-powered inventory management and demand prediction for small kirana stores in India, with voice/chat support in regional languages.

---

## User Stories & Acceptance Criteria (EARS Notation)

### 1. Store Onboarding & Setup

**US-1.1** As a kirana store owner, I want to register my store with basic details so that I can start using the system.

- WHEN a new store owner accesses the application for the first time THE SYSTEM SHALL display a registration form requesting store name, owner name, contact number, location (city/village), and store type.
- WHEN a store owner submits valid registration details THE SYSTEM SHALL create a store profile and redirect to the dashboard.
- WHEN a store owner submits invalid or duplicate contact details THE SYSTEM SHALL display validation errors and prevent registration.
- WHEN registration is successful THE SYSTEM SHALL send an OTP or verification link to the provided contact number for account activation.

**US-1.2** As a store owner, I want to set up my initial product catalog so that the system can track my inventory.

- WHEN a store owner completes registration THE SYSTEM SHALL prompt to add products either manually or by selecting from a pre-defined kirana product catalog.
- WHEN a store owner adds a product THE SYSTEM SHALL capture product name, category, unit (kg/liter/piece), current stock quantity, reorder threshold, and preferred supplier (optional).
- WHEN a store owner selects from the pre-defined catalog THE SYSTEM SHALL auto-fill product details and allow customization of reorder thresholds.
- WHEN product setup is complete THE SYSTEM SHALL display a summary of added products and allow bulk import via CSV for existing inventory lists.

---

### 2. Inventory Management

**US-2.1** As a store owner, I want to record sales and stock updates so that my inventory stays accurate.

- WHEN a sale is made THE SYSTEM SHALL allow the store owner to record the product(s) sold and quantity, either manually or via quick-entry mode.
- WHEN stock is updated (purchase received, damaged goods, etc.) THE SYSTEM SHALL allow manual adjustment with a reason/note field.
- WHEN inventory for a product falls below the reorder threshold THE SYSTEM SHALL trigger a low-stock alert and display it on the dashboard.
- WHEN the store owner views the inventory list THE SYSTEM SHALL display product name, current stock, reorder level, days until stockout (if predictable), and last updated date.

**US-2.2** As a store owner, I want to receive reorder suggestions so that I never run out of best-selling items.

- WHEN inventory for a product is low or predicted to run out within 7 days THE SYSTEM SHALL suggest a reorder quantity based on historical sales velocity.
- WHEN the store owner views reorder suggestions THE SYSTEM SHALL display product name, suggested quantity, estimated cost (if price data available), and urgency level.
- WHEN the store owner accepts a reorder suggestion THE SYSTEM SHALL add it to a "To Order" list and optionally generate a WhatsApp/shareable order summary for the supplier.
- WHEN no historical data exists for a product THE SYSTEM SHALL suggest a conservative default quantity and indicate "New product - adjust based on experience."

---

### 3. Demand Prediction & Analytics

**US-3.1** As a store owner, I want to see demand forecasts so that I can plan purchases better.

- WHEN the store owner views the analytics dashboard THE SYSTEM SHALL display demand predictions for the next 7/14/30 days per product or category.
- WHEN sufficient historical data exists (minimum 2 weeks) THE SYSTEM SHALL use AI/ML models to predict demand considering seasonality, day-of-week patterns, and local events.
- WHEN insufficient data exists THE SYSTEM SHALL display a message indicating "More data needed for accurate predictions" and show simple trend-based estimates.
- WHEN the store owner selects a product THE SYSTEM SHALL show a chart of historical sales vs. predicted demand with confidence intervals.

**US-3.2** As a store owner, I want to understand my best-selling and slow-moving items so that I can optimize my inventory mix.

- WHEN the store owner views the analytics section THE SYSTEM SHALL display top 10 best-selling products by revenue and volume.
- WHEN the store owner views the analytics section THE SYSTEM SHALL display slow-moving or stagnant inventory (no sales in X days) with recommendations to run promotions or reduce reorder.
- WHEN the store owner filters by date range THE SYSTEM SHALL recalculate and display analytics for the selected period.
- WHEN the store owner exports reports THE SYSTEM SHALL provide CSV/PDF export of inventory, sales, and analytics data.

---

### 4. Voice & Chat Interface (Regional Languages)

**US-4.1** As a store owner with limited literacy or time, I want to use voice commands to record sales so that I can manage my store hands-free.

- WHEN the store owner activates the voice interface THE SYSTEM SHALL listen for commands in the selected language (Hindi, English, or regional language).
- WHEN the store owner says "Add sale: [product name] [quantity]" THE SYSTEM SHALL parse the command, match the product, and record the sale.
- WHEN the store owner asks "Kitna stock bacha hai [product]?" (How much stock is left?) THE SYSTEM SHALL respond with the current stock level in the same language.
- WHEN the voice command is ambiguous or unrecognized THE SYSTEM SHALL ask for clarification in the user's language.
- WHEN the store owner asks for low-stock items THE SYSTEM SHALL list products below reorder threshold with quantities.

**US-4.2** As a store owner, I want to use a chat interface for quick queries so that I can get information without navigating menus.

- WHEN the store owner opens the chat interface THE SYSTEM SHALL display a text input with support for Hindi (Devanagari), English, and Hinglish.
- WHEN the store owner types "Reorder list batao" or "What should I reorder?" THE SYSTEM SHALL return the list of suggested reorders.
- WHEN the store owner asks "Aaj kitna sell hua?" (How much did I sell today?) THE SYSTEM SHALL return today's sales summary.
- WHEN the store owner asks in natural language THE SYSTEM SHALL use NLP to interpret intent and respond with relevant data or actions.
- WHEN the store owner prefers a specific language THE SYSTEM SHALL remember the preference and respond in that language by default.

---

### 5. Offline & Low-Connectivity Support

**US-5.1** As a store owner in an area with poor internet, I want the app to work offline so that I can record sales even when connectivity is lost.

- WHEN the device loses internet connectivity THE SYSTEM SHALL allow recording of sales and stock updates, storing them locally.
- WHEN connectivity is restored THE SYSTEM SHALL automatically sync local data to the cloud and resolve any conflicts (last-write-wins or manual review for critical conflicts).
- WHEN the store owner attempts to use features requiring cloud (e.g., demand prediction, multi-device sync) while offline THE SYSTEM SHALL display a clear message and offer cached/limited functionality where possible.
- WHEN the app starts in offline mode THE SYSTEM SHALL load the last synced inventory state and allow full local operations.

**US-5.2** As a store owner, I want the app to work on low-end devices and slow networks so that it is accessible in rural and semi-urban areas.

- WHEN the app loads THE SYSTEM SHALL minimize initial data transfer and use lazy loading for non-critical content.
- WHEN images or heavy assets are required THE SYSTEM SHALL use compressed formats and responsive images.
- WHEN the store owner has a slow connection THE SYSTEM SHALL show loading indicators and allow cancellation of non-essential requests.
- WHEN the app runs on devices with limited RAM THE SYSTEM SHALL avoid memory-intensive operations and support graceful degradation.

---

### 6. Security & Data Privacy

**US-6.1** As a store owner, I want my business data to be secure so that competitors or unauthorized parties cannot access it.

- WHEN a user attempts to access the application THE SYSTEM SHALL require authentication (phone OTP, password, or biometric).
- WHEN a user session is inactive for more than 30 minutes THE SYSTEM SHALL automatically log out and require re-authentication.
- WHEN data is transmitted over the network THE SYSTEM SHALL use TLS/HTTPS encryption.
- WHEN sensitive data is stored locally THE SYSTEM SHALL use platform-recommended secure storage (e.g., Keychain, Keystore).

**US-6.2** As a store owner, I want to control who can access my store data so that only trusted staff can view or modify inventory.

- WHEN the store owner adds a staff member THE SYSTEM SHALL allow role assignment (view-only, record sales, full access).
- WHEN a staff member performs an action THE SYSTEM SHALL log the action with user ID and timestamp for audit.
- WHEN the store owner revokes access THE SYSTEM SHALL immediately invalidate the staff member's session and prevent further access.

---

### 7. Notifications & Alerts

**US-7.1** As a store owner, I want to receive timely alerts so that I never miss critical inventory events.

- WHEN a product reaches or falls below the reorder threshold THE SYSTEM SHALL send a push notification and/or SMS (if configured) within 15 minutes.
- WHEN the store owner enables daily/weekly summary THE SYSTEM SHALL send a digest of sales, low-stock items, and reorder suggestions at the configured time.
- WHEN the store owner configures notification preferences THE SYSTEM SHALL allow selection of channels (push, SMS, in-app) and frequency.
- WHEN an alert is sent THE SYSTEM SHALL include actionable information (e.g., "Order 5 kg rice - 2 days stock left") and a deep link to the relevant screen.

---

## Non-Functional Requirements

**NFR-1** THE SYSTEM SHALL support Hindi (Devanagari), English, and at least one regional language (e.g., Marathi, Tamil, Telugu) for the voice and chat interfaces.

**NFR-2** THE SYSTEM SHALL achieve a response time of under 3 seconds for 95% of user interactions under normal load.

**NFR-3** THE SYSTEM SHALL be accessible via a responsive web application and optionally a lightweight Progressive Web App (PWA) for mobile.

**NFR-4** THE SYSTEM SHALL comply with Indian data localization and privacy guidelines (e.g., applicable provisions of IT Act, DPDP Act) for storage of business data.

---

## Glossary

| Term | Definition |
|------|------------|
| Kirana | Small neighborhood retail store in India |
| Reorder threshold | Stock level below which the system suggests replenishment |
| Sales velocity | Rate at which a product sells (units per day/week) |
| Stockout | When inventory reaches zero |
| EARS | Easy Approach to Requirements Syntax |
