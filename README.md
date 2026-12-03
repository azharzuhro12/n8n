# n8n AI Automation Workflows

Production-ready [n8n](https://n8n.io) AI automation workflows combining Large Language Models (Google Gemini 2.5 Flash), deterministic validation pipelines, messaging bots (Telegram & WhatsApp), and cloud spreadsheets (Google Sheets).

---

## Workflow Catalog

| Workflow | File | Domain | Trigger | AI / Automation Stack |
| --- | --- | --- | --- | --- |
| **Admin Warehouse AI Agent** | [`admin werhause/Admin-Werehouse.json`](admin%20werhause/Admin-Werehouse.json) | Inventory & Operations | Telegram Webhook | Google Gemini 2.5 Flash, Structured Output Parser, JS Validation/Filter/Summary, Google Sheets, CSV Export |
| **Minori Candidate Matching & Reminder** | [`minori/minori_n8n_workflow.json`](minori/minori_n8n_workflow.json) | HR & Recruitment Ops | Manual & Daily Cron (08:00 WIB) | Matching Engine, WhatsApp (Fonnte), SMTP Email, Daily Management Reporting (Dry-Run Safe) |

---

## 1. Admin Warehouse AI Agent

An end-to-end conversational warehouse administration agent operated directly from Telegram. Staff can record incoming/outgoing goods in natural Indonesian language or request period-filtered inventory summaries and CSV exports.

### Architecture

```mermaid
flowchart LR
    TG["Telegram Trigger"] --> IF{"Contains 'laporan'?\n(case-insensitive)"}

    IF -- "False (Log Transaction)" --> LLM1["LLM Append Data\n(Gemini 2.5 Flash + Structured Parser)"]
    LLM1 --> VAL["Validate Date & Schema\n(JS Code Node)"]
    VAL --> ISVAL{"isValid?"}
    ISVAL -- "True" --> APP["Google Sheets\nAppend Row"]
    APP --> OK["Telegram\nConfirmation Reply"]
    ISVAL -- "False" --> ERR["Telegram\nFormat Guide Reply"]

    IF -- "True (Request Report)" --> LLM2["LLM Report\n(Gemini 2.5 Flash + Structured Parser)"]
    LLM2 --> PREP["Prepare Filter\n(Luxon Date Range)"]
    PREP --> GET["Google Sheets\nGet Rows"]
    GET --> FILT["Filtering\n(Type + Inclusive Date)"]
    FILT --> RES["Resume\n(Totals + Net Balance + Anomalies)"]
    RES --> REP["Telegram\nText Summary"]
    FILT --> CSV["Convert to File\n(CSV)"]
    CSV --> DOC["Telegram\nSend CSV Document"]
```

### Live Demo

![Admin Warehouse AI Agent Demo](assets/demo_admin_warehouse.gif)

Full HD video (1280x720 MP4): [`assets/demo_admin_warehouse.mp4`](assets/demo_admin_warehouse.mp4)

| Transaction Logging (NLP -> Google Sheets) | Automated Report & CSV Export |
| :---: | :---: |
| ![Telegram Transaction Logging Demo](assets/demo_telegram_append.jpg) | ![Telegram Report and CSV Export Demo](assets/demo_telegram_report.jpg) |

### Engineering Safeguards

- **Structured LLM Extraction:** Uses LangChain Structured Output Parser with `models/gemini-2.5-flash` to convert free-text Telegram messages into strict JSON (`date`, `type`, `name`, `quantity`, `unit`, `person`).
- **Deterministic Validation Gate (`Validate Date`):** Rejects incomplete extractions, non-positive quantities, invalid transaction types, or malformed dates before writing to Google Sheets.
- **Robust Period Parsing (`Prepare Filter` & `Filtering`):** Supports `today`, `yesterday`, `this_month`, `last_month`, `this_year`, `last_year`, `YYYY-MM`, `YYYY-MM-DD`, and Indonesian/English date strings (`20 Mei 2025`, `May 2025`) with inclusive end-date matching.
- **Numeric Aggregation & Anomaly Detection (`Resume`):** Safely casts string quantities from Google Sheets to numbers, computes net inventory movement, flags zero/negative anomalies, and formats period labels cleanly.
- **Dynamic Reply Routing:** Uses `{{ $('Telegram Trigger').first().json.message.chat.id }}` so responses are sent dynamically to the requesting chat without hardcoded personal chat IDs.

### Example Prompts

- **Record incoming item:**
  `barang masuk engine produksi dengan jumlah 2 buah diterima oleh Pak Maman pada 2 Desember 2026`
- **Record outgoing item:**
  `barang keluar bahan bakar bensin dengan jumlah 5 liter disetujui oleh Bu Dewi pada 20 Mei 2026`
- **Request monthly report + CSV:**
  `Laporan barang masuk dan keluar bulan ini`

### Google Sheets Schema

Sheet `Sheet1` expects the following header columns (sample output available in [`admin werhause/laporan Gudang 2026-09-01 sampai 2026-09-30.csv`](admin%20werhause/laporan%20Gudang%202026-09-01%20sampai%202026-09-30.csv)):

```csv
date,type,name,quantity,unit,person
```

---

## 2. Minori — Candidate Matching & Reminder

Automated recruitment operations pipeline (`minori/minori_n8n_workflow.json`):

- Dual triggers: manual execution for testing and scheduled daily run at `08:00 WIB`.
- Automated candidate-to-job matching logic.
- Multi-channel notifications: WhatsApp reminders (Fonnte HTTP API) and candidate emails (SMTP).
- Daily summary report dispatched to management.
- **Dry-Run Mode:** Outbound notification nodes are disabled by default to prevent accidental sends prior to configuring Fonnte tokens and SMTP credentials.

---

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Telegram Bot Token from [@BotFather](https://t.me/BotFather)
- Google Gemini API Key from [Google AI Studio](https://aistudio.google.com/apikey)
- Google Cloud OAuth2 credentials (with **Google Sheets API** and **Google Drive API** enabled)
- Public HTTPS tunnel (e.g. [ngrok](https://ngrok.com) or Cloudflare Tunnel) for Telegram webhooks

### 1. Configure Environment

```bash
cp .env.example .env
```

Update `.env` with your values:

- `N8N_ENCRYPTION_KEY`: generate with `openssl rand -base64 32`
- `N8N_WEBHOOK_URL` and `N8N_EDITOR_BASE_URL`: your public HTTPS URL (e.g. `https://<subdomain>.ngrok-free.app/`)

### 2. Start n8n with Docker Compose

```bash
docker compose up -d
```

Open the n8n editor at `http://localhost:5678` (or via your HTTPS ngrok URL).

### 3. Import & Bind Credentials

1. In n8n, open **Workflows -> Import from File** and select `admin werhause/Admin-Werehouse.json`.
2. Re-create and bind the required credentials (credential IDs from exported JSON do not carry over across instances):

| Credential | Used By |
| --- | --- |
| Telegram API | `Telegram Trigger`, `Send a text message`, `Invalid Format Massage`, `Send a text message1`, `Send a document` |
| Google Gemini (PaLM) API | `Google Gemini Chat Model`, `Google Gemini Chat Model1` |
| Google Sheets OAuth2 API | `Append row in sheet`, `Get row(s) in sheet` |
| Fonnte (HTTP Header Auth) | Minori WhatsApp Reminder |
| SMTP | Minori Candidate Email & Management Report |

3. For **Google Sheets OAuth2**, add `<N8N_WEBHOOK_URL>rest/oauth2-credential/callback` to **Authorized redirect URIs** in Google Cloud Console, then click **Sign in with Google** inside n8n.
4. Click **Save** and toggle **Publish / Active**.

---

## Automated Verification & CI

This repository includes an automated Node.js test suite (`tests/test_warehouse_nodes.js`) and GitHub Actions CI (`.github/workflows/validate-workflows.yml`) that validate:

- JSON integrity for all workflow files
- Model configuration (`models/gemini-2.5-flash`) and case-insensitive routing
- Dynamic `chatId` enforcement (no hardcoded Telegram user IDs)
- All 4 embedded JavaScript Code nodes (`Validate Date`, `Prepare Filter`, `Filtering`, `Resume`)

Run locally:

```bash
node tests/test_warehouse_nodes.js
```

---

## Repository Structure

```text
n8n/
├── .github/
│   └── workflows/
│       └── validate-workflows.yml
├── admin werhause/
│   ├── Admin-Werehouse.json
│   └── laporan Gudang 2026-09-01 sampai 2026-09-30.csv
├── assets/
│   ├── demo_telegram_append.jpg
│   └── demo_telegram_report.jpg
├── minori/
│   ├── graphviz.svg
│   └── minori_n8n_workflow.json
├── nodes/
│   └── package.json
├── tests/
│   └── test_warehouse_nodes.js
├── .env.example
├── .gitignore
├── docker-compose.yml
├── panduan setup n8n ngrog dan telegram.txt
└── README.md
```

---

## Security Practices

Runtime files and secrets are excluded via `.gitignore` and must never be committed:

- `.env` (webhook URLs, encryption keys, basic auth)
- `config` (n8n encryption key)
- `database.sqlite`, `*-shm`, `*-wal` (encrypted credential store)
- `n8nEventLog*.log` and `storage/` (runtime execution logs and binaries)

For detailed ngrok + Telegram webhook walkthrough notes, see [`panduan setup n8n ngrog dan telegram.txt`](panduan%20setup%20n8n%20ngrog%20dan%20telegram.txt).
