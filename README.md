# Enterprise Omnichannel Real Estate Sales, Support & CRM Synchronization Engine

A production-grade, cryptographically secured omnichannel customer engagement and CRM synchronization engine built in **n8n** for real estate enterprises (`PrimeNest Real Estate`)—unifying public Facebook Page comments and private Messenger DMs behind HMAC-SHA256 verification, PostgreSQL idempotency locking, Airtable knowledge lookups, and real-time HubSpot CRM lifecycle orchestration.

![n8n](https://img.shields.io/badge/n8n-91--Node%20Architecture-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Meta Graph API](https://img.shields.io/badge/Meta%20Graph%20API-v25.0%20%2F%20v26.0-0081FB?style=for-the-badge&logo=meta&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-CRM%20API%20v3-FF7A59?style=for-the-badge&logo=hubspot&logoColor=white)
![Airtable](https://img.shields.io/badge/Airtable-Properties%20%26%20Info-18BFFF?style=for-the-badge&logo=airtable&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Idempotency%20%26%20Memory-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5--mini%20%26%204o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)

---

## Visual Workflow Preview

![Workflow Architecture](./assets/workflow-preview.png)

> **At a Glance (91 Nodes):** **HMAC-SHA256 Verified Meta Webhook** → **JS Event Explosion & PostgreSQL Atomic Lock (`PROCESSING` / `COMPLETED` / `FAILED`)** → **5-Path Comment Moderation & AI Routing + HubSpot-Hydrated Master DM Agent** → **Meta Graph API Dispatch, HubSpot CRM Sync & Self-Healing Error Recovery**

---

## Key Features & Use Case

- **Cryptographic Webhook Security & Idempotency:** Validates incoming Meta webhooks with a Crypto HMAC-SHA256 signature pipeline and constant-time JavaScript bitwise comparison (returning HTTP `401` on invalid signatures), then enforces atomic PostgreSQL `INSERT ... ON CONFLICT` locking (`facebook_webhook_events`) with 15-minute stale-lock recovery.
- **Full-Funnel HubSpot CRM Lifecycle Sync:** Hydrates live customer context by upserting HubSpot Contacts via `facebook_psid`, querying associated Deals, Tickets, and live Pipeline/Stage catalogs via HubSpot v3 REST API, and enabling the Master DM Agent to update contacts, manage viewing appointments, or create/reopen Tickets and Deals.
- **5-Way Public Comment Triage & Moderation:** Automatically hides harmful/spam comments (`is_hidden: true`), sends private property pricing DMs alongside public company answers via Airtable lookups, escalates complaints with public empathy + private intake DMs, responds warmly to praise, and reacts to engagement-only comments.
- **Fault-Tolerant Production Telemetry:** Logs PostgreSQL claim failures directly to Airtable (`Claim Errors`) and routes runtime DM/CRM exceptions to an automated maintenance reply while marking the PostgreSQL event state as `FAILED` for safe retry.

---

## How the Workflow Works

```mermaid
flowchart LR
    WH["Meta Webhook (GET / POST)"] -->|GET hub.challenge| VER["Verify Challenge"]
    WH -->|POST Payload| HMAC["Crypto HMAC-SHA256 + Constant-Time JS Check"]
    HMAC -->|Invalid| R401["Respond HTTP 401"]
    HMAC -->|Valid| R200["Ack HTTP 200 + JS Event Exploder"]
    R200 --> LOOP["Loop Over Facebook Events (SplitInBatches)"]
    LOOP --> TYPE{"Event Channel"}

    TYPE -->|Public Comment| CCLAIM["PG Claim Comment Event (ON CONFLICT)"]
    CCLAIM -->|Duplicate| LOOP
    CCLAIM -.->|Claim Error| ATCLAIM["Log Claim Error (Airtable)"]
    CCLAIM -->|Claimed| CLASS["Classification Agent (gpt-5-mini)"]
    CLASS --> CSW{"5-Way Comment Switch"}
    CSW -->|Harmful / Spam| HIDE["Hide Comment (Graph API)"]
    CSW -->|Inquiry| INQ["Inquiry Handler Agent (Airtable Properties & Info)"]
    CSW -->|Praise| PRAISE["Praise Handler Agent (gpt-4o-mini)"]
    CSW -->|Complaint| COMP["Feedback & Complaints Agent (Public + Private DM)"]
    CSW -->|Engagement| REACT["Randomized Emoji Reaction"]
    HIDE --> CDONE["PG Mark Comment COMPLETED"]
    INQ --> CDONE
    PRAISE --> CDONE
    COMP --> CDONE
    REACT --> CDONE
    CDONE --> LOOP

    TYPE -->|Private DM| DCLAIM["PG Claim DM Event (ON CONFLICT)"]
    DCLAIM -->|Duplicate| LOOP
    DCLAIM -->|Claimed| HYDRATE["Hydrate FB Profile + HubSpot Contact, Deals, Tickets & Pipelines"]
    HYDRATE --> JSCTX["JS CRM Context & Stage Catalog Normalizers"]
    JSCTX --> DMAGENT["Master DM AI Agent (gpt-5-mini / OpenRouter + PG Memory + Airtable + HubSpot Tools)"]
    DMAGENT --> GATES{"Should Create Ticket / Deal?"}
    GATES --> DMSEND["Send DM Reply (Meta Graph API)"]
    DMSEND --> DDONE["PG Mark DM COMPLETED"] --> LOOP
    HYDRATE -.->|Error| DMERR["Maintenance Fallback + PG Mark DM FAILED"]
    DMAGENT -.->|Error| DMERR
    DMSEND -.->|Error| DMERR
```

1. **Webhook Security & Batch Event Explosion:** Incoming Meta webhook calls split between `GET` (`hub.challenge` verification) and `POST` (HMAC-SHA256 validation via n8n's Crypto node and a constant-time JavaScript bitwise comparison). Unauthorized payloads receive HTTP `401`; authentic batches immediately acknowledge with HTTP `200`, explode into individual comment or DM records, and enter `Loop Over Facebook Events`.
2. **PostgreSQL Idempotency & State Machine:** Each item builds a composite key (`pageId:eventType:sourceId`) and executes an atomic PostgreSQL `INSERT ... ON CONFLICT` claim (`PROCESSING` state). Duplicate active events are skipped, timed-out locks (>15 minutes) or `FAILED` events can recover, and database claim errors log directly to Airtable's `Claim Errors` table.
3. **Public Comment Classification & 5-Path Routing:** Non-page comments are classified by `Classification` (`gpt-5-mini` + Structured Output Parser) and routed across 5 actions:
   - **Harmful / Spam:** Hidden immediately via Meta Graph API (`is_hidden: true`).
   - **Property / Company Inquiries:** `Inquiry Handler` queries Airtable (`properties`, `company info`), sending property pricing privately via Private Reply and company details publicly.
   - **Complaints:** `Feedback & Complaints Handler` posts an empathetic public apology and opens a private DM requesting full name, phone number, and issue details.
   - **Praise:** `Praise Handler` (`gpt-4o-mini`) responds warmly in natural Egyptian Arabic.
   - **Engagement-Only:** Triggers an automated randomized emoji reaction.
4. **HubSpot CRM Context Hydration (Private DMs):** For private Messenger DMs, the workflow retrieves the sender's Facebook conversation profile, searches or upserts their HubSpot Contact by `facebook_psid`, queries the HubSpot v3 REST API for all associated Deals, Tickets, and live Pipeline/Stage metadata, and runs three JavaScript nodes to normalize open/closed Deal and Ticket catalogs alongside a deterministic CRM context payload.
5. **Autonomous Master DM Agent & Lifecycle Execution:** The Master DM `AI Agent` (`gpt-5-mini`, OpenRouter `qwen/qwen3.8-27b:free`, `Postgres Chat Memory` in `Chat_Histories`, `Think` tool, and Airtable tools) operates in `Africa/Cairo` timezone. It invokes HubSpot tools (`update a contact`, `Manage Deal`, `Manage Ticket`) or flags downstream conditional gates (`Should Create Ticket`, `Should Create Deal`), dispatches the final Messenger reply, and transitions the PostgreSQL event to `COMPLETED` (or `FAILED` with an automated maintenance message on exception).

---

## Integrations & Tech Stack

| Component / Service | Role in Workflow | Authentication Type |
| :--- | :--- | :--- |
| **n8n** | 91-node orchestration, cryptography, batch looping, and JS normalization | Self-hosted / Cloud Instance |
| **Meta Graph API (v25.0 / v26.0)** | Webhooks, comments, private replies, moderation (`is_hidden`), profiles, DMs | App Secret (HMAC) & Page Access Token |
| **HubSpot CRM API (v3)** | Contacts, Deals, Tickets, and dynamic Pipeline/Stage catalog synchronization | Private App Token / OAuth2 |
| **Airtable API** | `properties` catalog, `company info` base, and `Claim Errors` log | Personal Access Token |
| **PostgreSQL** | `facebook_webhook_events` atomic idempotency store & `Chat_Histories` memory | Database Connection Credentials |
| **OpenAI (`gpt-5-mini`, `gpt-4o-mini`)** | Comment Classifier, Inquiry/Complaint/Praise Handlers, and Master DM Agent | API Key |
| **OpenRouter (`qwen/qwen3.8-27b:free`)** | Alternative/fallback LLM configured alongside OpenAI on the DM agent | API Key |

---

## Project Structure

```text
.
├── assets/
│   └── workflow-preview.png
├── .gitignore
└── README.md
```

---

## Setup & Usage

> **Note:** This repository provides the high-resolution 91-node architecture diagram (`assets/workflow-preview.png`) and comprehensive engineering specification for implementing and configuring the workflow inside n8n.

### Prerequisites
- Running **n8n** instance with LangChain AI Agent, Crypto, SplitInBatches, and PostgreSQL nodes
- **PostgreSQL** instance provisioned with:
  - `facebook_webhook_events` table (unique composite key on `pageId:eventType:sourceId`, `status` enum/text for `PROCESSING` / `COMPLETED` / `FAILED`, and lock timestamp for 15-minute stale-lock recovery)
  - `Chat_Histories` table for `Postgres Chat Memory`
- **HubSpot** portal with custom `facebook_psid` contact property and configured Deal/Ticket pipelines
- **Airtable** base with `properties`, `company info`, and `Claim Errors` tables
- **Meta Developer App** subscribed to Page `feed`/comments and Messenger `messages` webhooks

### Required Credentials & Placeholders
Configure the following credentials inside n8n (never commit real values):

```env
META_APP_SECRET=YOUR_META_APP_SECRET_FOR_HMAC
META_PAGE_ACCESS_TOKEN=YOUR_META_PAGE_ACCESS_TOKEN
META_VERIFY_TOKEN=YOUR_META_WEBHOOK_VERIFY_TOKEN
HUBSPOT_ACCESS_TOKEN=YOUR_HUBSPOT_PRIVATE_APP_TOKEN
AIRTABLE_API_TOKEN=YOUR_AIRTABLE_PERSONAL_ACCESS_TOKEN
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENROUTER_API_KEY=YOUR_OPENROUTER_API_KEY
POSTGRES_HOST=YOUR_POSTGRES_HOST
POSTGRES_DB=YOUR_POSTGRES_DATABASE
POSTGRES_USER=YOUR_POSTGRES_USER
POSTGRES_PASSWORD=YOUR_POSTGRES_PASSWORD
```

### Deployment Steps
1. Provision the PostgreSQL `facebook_webhook_events` and `Chat_Histories` tables and the Airtable `properties`, `company info`, and `Claim Errors` tables.
2. Recreate the 91-node topology shown in [the workflow diagram](./assets/workflow-preview.png), preserving the constant-time HMAC-SHA256 verification and `Loop Over Facebook Events` error boundaries.
3. Bind your Meta, HubSpot, Airtable, PostgreSQL, OpenAI, and OpenRouter credentials to their respective nodes and verify timezone handling (`Africa/Cairo`).
4. Test webhook signature rejection (`401`), duplicate event skipping, all 5 comment classifications, and HubSpot Deal/Ticket lifecycle updates in staging prior to production cutover.
