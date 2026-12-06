# microfinance-susu-platform
# SusuField GHS — Mobile Field Collection & Rotating Savings (ROSCA) Platform

A mobile-first, cloud-hosted financial operations platform built to digitize daily **Susu** micro-savings collections, **Rotating Savings and Credit Association (ROSCA)** group pots, and end-of-day collector cash reconciliation in Accra, Ghana.

---+-----------------------------------------------------------------------+

|                       MOBILE FIELD DEVICES (ACCRA)                    |
|   [ Field Collectors (Agents) ]          [ Operations Admin ]         |
|   - Record Daily Susu Deposits           - Cash Reconciliation        |
|   - Manage Rotating Pot Groups           - Void / Audit Reversals     |
+-----------------------------------+-----------------------------------+
                                    |
                             HTTPS (SSL/TLS)
                                    v
+-----------------------------------------------------------------------+

|                    RENDER CLOUD HOSTING (PRODUCTION)                  |
|                                                                       |
|   +---------------------------------------------------------------+   |
|   |                   Gunicorn WSGI Web Server                    |   |
|   +-------------------------------+-------------------------------+   |
|                                   |                                   |
|   +-------------------------------v-------------------------------+   |
|   |               Flask Application Layer (app.py)                |   |
|   |  - Role-Based Access Control (RBAC) & Session Auth            |   |
|   |  - 31-Day Cycle Engine & 5-Min Duplicate Deposit Guard        |   |
|   |  - ROSCA Rotating Pot Calculator & In-Memory ZIP Exporter     |   |
|   +---------------+-------------------------------+---------------+   |
|                   |                               |                   |
|   +---------------v---------------+   +-----------v---------------+   |
|   |  Database Adapter (db_sms.py) |   |   SMS Gateway Module      |   |
|   |  - PgWrapper / SQLite Hybrid  |   |   - +233 Phone Formatter  |   |
|   +---------------+---------------+   |   - 158-Char Cap Guard    |   |
+-------------------|-------------------+-----------+---------------+---+

                    |                               |
          SSL PostgreSQL Wire               HTTPS REST API

                    |                               |
                    v                               v
+-----------------------------------+   +-------------------------------+

|    NEON SERVERLESS POSTGRESQL     |   |      ARKESEL SMS GATEWAY      |
|  - users         - susu_groups    |   |  - Instant Client Receipts    |
|  - clients       - group_members  |   |  - Payout & Void Alerts       |
|  - transactions  - reconciliations|   +-------------------------------+
+-----------------------------------+


## Problem Statement
Traditional field Susu collectors in Ghana rely on paper passbooks and manual tally sheets, creating three major operational risks:
1. **Transparency Gaps:** Clients lack instant, verifiable receipts after handing over daily cash deposits.
2. **Reconciliation Errors:** Supervisors struggle to verify daily cash handovers across multiple field zones and collectors.
3. **Duplicate Entries & Calculation Delays:** Manual tracking of 31-day commission cycles and rotating group payout turns is prone to human error.

---

## System Architecture & Tech Stack
* **Backend Framework:** Python 3, Flask, Gunicorn WSGI
* **Database Layer:** Dual-engine persistence supporting **Neon Serverless PostgreSQL** (production) and **SQLite 3** (local development/offline fallback) via a custom query adapter
* **Frontend:** Mobile-first responsive HTML5/CSS3 designed for low-bandwidth mobile browsers
* **Messaging Integration:** **Arkesel SMS API** with automated Ghana (`+233`) E.164 phone formatting and strict 158-character GSM length enforcement to prevent multi-page SMS billing
* **Cloud Hosting & CI/CD:** GitHub-connected continuous deployment on **Render** over HTTPS

---

## Core Features
* **Role-Based Access Control (RBAC):**
  * **Field Collectors (Agents):** Register phone-verified clients, record daily deposits, manage assigned Rotating Pot groups, and view personal daily handover totals.
  * **Administrators:** Full cross-zone visibility, client/agent management, payout approvals, transaction voiding, daily cash reconciliation, and database backups.
* **Automated 31-Day Susu Cycle Engine:** Tracks deposit days credited per client and automatically calculates and deducts the standard 1-day service commission upon completing a 31-day cycle.
* **Rotating Pot (ROSCA) Group Management:** Supports Daily and Weekly group contributions, tracks round-by-round member payment status, enforces turn order, and calculates net pot disbursements after flat administrative fees.
* **Fraud & Error Safeguards:**
  * **5-Minute Duplicate Deposit Guard:** Automatically blocks accidental double-taps on slow mobile networks within a 5-minute window.
  * **Auditable Admin Reversals:** Allows administrators to void mistaken deposits while preserving an immutable audit trail and sending automated correction SMS receipts.
* **Daily Cash Reconciliation & Cloud Backups:** Compares expected digital collections against physical cash handed over per collector (flagging shortages or overages) and generates one-click in-memory `.zip` CSV exports of all 7 database tables.

---

## Database Schema (7 Relational Tables)
1. `users` — Role-based credentials (`admin` / `agent`) and assigned collection zones.
2. `clients` — Individual Susu savers, daily rates, active cycle day counters, and balances.
3. `transactions` — Immutable ledger of individual deposits, withdrawals, commissions, and reversals.
4. `susu_groups` — Rotating pot group configurations (`Daily` / `Weekly`), contribution rates, and live pot balances.
5. `group_members` — Group rosters, payout turn order, and current-round payment flags.
6. `group_transactions` — Ledger of group contributions, net pot payouts, and flat administrative fees.
7. `reconciliations` — Daily collector cash handover audits, variances, and supervisor verification notes.

---

## Local Setup & Environment Variables
1. Clone the repository and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure environment variables:
   ```bash
   export SECRET_KEY="your-secret-key"
   export DATABASE_URL="postgresql://user:password@host/dbname?sslmode=require" # Optional; defaults to local SQLite
   export SMS_PROVIDER="MOCK" # Set to ARKESEL for live SMS
   export ARKESEL_API_KEY="your-arkesel-api-key"
   export SMS_SENDER_ID="YourSenderID"
   ```
3. Run the application locally:
   ```bash
   python app.py
   ```

---

## Development Methodology
Designed, architected, and deployed by **John Richard Okine** using an **AI-assisted software engineering workflow** to translate domain-specific microfinance rules into modular production Python, configure cloud WSGI hosting, migrate from SQLite to PostgreSQL, and validate mobile UX end-to-end.
