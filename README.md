# BAST-Flow: Automated IT Asset Handover (BAST)

> **Demo / Proof of Concept.** All names, emails, and asset records are dummy data. Built with free tools for portfolio purposes.

This project automates **IT Asset Handover (Berita Acara Serah Terima / BAST)** using **n8n**, **Google Sheets**, **Google Docs/Drive**, **Gmail**, and **Telegram**. IT only needs to change one status in a spreadsheet—PDF generation, emails, signed uploads, Telegram approvals, and reminders run automatically.


## Problems Solved

- Manual handovers take too much time (filling forms, emailing, chasing signatures, and tracking files one by one).
- Hard to track who has signed and who has not.
- No clean audit trail showing who approved a handover and when.


## How It Works

1. IT enters the asset details in Google Sheets and sets **Status** to `SIAP_SERAH_TERIMA`.
2. n8n generates a **BAST PDF** from a Google Docs template and emails it to the user with an upload link.
3. The user signs the PDF and uploads it via a **one-time token link**.
4. IT receives a **review card on Telegram** with **Approve** and **Reject** buttons.
5. **Approve**: Status changes to `ACTIVE` and the user receives a confirmation email. **Reject**: Status changes to `REVISI` and the user receives a new upload link.
6. If the user does not respond, the system sends **reminders**, then **escalates** to their manager and IT Telegram.
7. All key events are logged in `Audit_Log`. If any workflow fails, Telegram sends an instant alert.


## Architecture

```mermaid
flowchart LR
  IT["IT Support<br/>set Status to SIAP_SERAH_TERIMA"] --> S[("Google Sheets<br/>BAST_Ledger")]
  S -->|polling| W1["WF1 Send BAST"]
  W1 -->|fill template, export PDF| D[("Google Drive")]
  W1 -->|email PDF & upload link| U["User"]
  U -->|upload signed file| W2["WF2 Receive Proof"]
  W2 --> D
  W2 -->|review card| T["IT Telegram"]
  T -->|Approve or Reject| W3["WF3 Telegram Review"]
  W3 --> S
  W3 -->|confirmation or revision email| U
  W4["WF4 Reminder & Escalation"] -->|reminder| U
  W4 -->|escalation| M["Manager"]
  W4 --> T
  W5["WF5 Error Handler"] --> T
```

## Workflows

| No | Workflow | Purpose |
|---|---|---|
| 1 | **BAST 1 - Send BAST** | Reads `SIAP_SERAH_TERIMA` rows, creates a BAST ID and token, locks the row (`PROCESSING`), generates the PDF, emails it with the upload link, and sets status to `MENUNGGU_TTD`. |
| 2 | **BAST 2 - Receive Proof** | Handles file uploads via n8n Form. Validates the token, saves the file to Google Drive, sets status to `MENUNGGU_VERIFIKASI`, marks the token `USED`, and sends a Telegram review card. |
| 3 | **BAST 3 - Telegram Review** | Processes Approve/Reject clicks from authorized Telegram IDs. Approve sets `ACTIVE` and emails confirmation; Reject sets `REVISI`, generates a new token, and emails a re-upload link. |
| 4 | **BAST 4 - Reminder & Escalation** | Runs periodically during working hours to remind users and escalate overdue handovers to managers (CC user) and IT Telegram. |
| 5 | **BAST 5 - Error Handler** | Sends a Telegram alert whenever any workflow fails. |

## Screenshots

### 1. BAST 1 - Send BAST
*<img width="1547" height="467" alt="Workflow 1 " src="https://github.com/user-attachments/assets/81e84c6f-d88a-4beb-8500-ea9d402cd0bc" />*

### 2. BAST 2 - Receive Proof
*<img width="1520" height="517" alt="Workflow 2" src="https://github.com/user-attachments/assets/b01d5046-3e87-40a2-aed7-c6512ea05483" />*

### 3. BAST 3 - Telegram Review
*<img width="1491" height="532" alt="Workflow 3" src="https://github.com/user-attachments/assets/2542577c-b20c-4d1e-b1af-427dd5afcf35" />*

### 4. BAST 4 - Reminder & Escalation
*<img width="1545" height="495" alt="Workflow 4" src="https://github.com/user-attachments/assets/a6740671-b8ad-4fc6-9e14-9b5ade59f82c" />*

### 5. Telegram Approval Card & Ledger Status
*(drag & drop gambar kartu Telegram & Google Sheets ACTIVE di sini)*

## Status Flow

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> SIAP_SERAH_TERIMA: IT marks ready
  SIAP_SERAH_TERIMA --> PROCESSING: WF1 locks row
  PROCESSING --> MENUNGGU_TTD: PDF & email sent
  MENUNGGU_TTD --> REMINDED: reminder threshold passed
  REMINDED --> ESCALATED: escalation threshold passed
  MENUNGGU_TTD --> ESCALATED: escalation threshold passed
  MENUNGGU_TTD --> MENUNGGU_VERIFIKASI: user uploads
  REMINDED --> MENUNGGU_VERIFIKASI: user uploads
  ESCALATED --> MENUNGGU_VERIFIKASI: user uploads
  MENUNGGU_VERIFIKASI --> ACTIVE: Approve
  MENUNGGU_VERIFIKASI --> REVISI: Reject
  REVISI --> MENUNGGU_VERIFIKASI: user re-uploads
  ACTIVE --> [*]
```

## Tech Stack

| Component | Tool |
|---|---|
| Automation | n8n (self-hosted, Docker) |
| Database | Google Sheets |
| Templates & Storage | Google Docs & Google Drive |
| Email | Gmail (OAuth2) |
| Approvals & Alerts | Telegram Bot |
| Public Tunnel | ngrok (free static domain) |


## Google Sheets Structure

Use [`assets/BAST_Demo_Database.xlsx`](assets/BAST_Demo_Database.xlsx) (includes headers, status dropdowns, and 3 sample rows). Keep tab and column names **exact**, as n8n nodes reference them directly.

- **`BAST_Ledger`**: One row per handover.
  Filled by IT: `Asset_Tag, Nama_Aset, Serial_Number, Kelengkapan, Nama_User, Email_User, Departemen, Email_Atasan, Status, Created_By`.
  Filled by n8n: `ID_BAST, Created_At, Waktu_Kirim, Last_Reminder_At, Jumlah_Reminder, Token, Link_PDF, Link_Arsip, Verified_By, Verified_At, Reject_Reason`.
- **`Audit_Log`**: Append-only event history (`Timestamp, ID_BAST, Event, Actor, Status_Lama, Status_Baru, Detail`).
- **`Config`** (`Key`, `Value`, `Keterangan`): Centralized settings so no values are hardcoded in workflows.

Key settings in `Config`:

| Key | Purpose |
|---|---|
| `NAMA_PERUSAHAAN`, `NAMA_IT_PETUGAS`, `EMAIL_IT` | Sender details shown on documents and emails |
| `TEMPLATE_DOC_ID` | Google Docs BAST template ID |
| `FOLDER_ID_PDF_AWAL` | Drive folder for generated BAST PDFs |
| `FOLDER_ID_ARSIP` | Drive folder for signed BAST files |
| `LINK_UPLOAD_FORM` | Public upload form URL (`https://<ngrok-domain>/form/bast-upload`) |
| `TELEGRAM_CHAT_ID_IT` | Target chat/group for review cards and error alerts |
| `APPROVER_TELEGRAM_IDS` | Comma-separated Telegram IDs allowed to Approve/Reject |
| `REMINDER_1_JAM`, `ESKALASI_JAM`, `MAKS_REMINDER` | Reminder delay, escalation threshold, and max reminder count |
| `JAM_KERJA_MULAI`, `JAM_KERJA_SELESAI`, `HARI_KERJA_SAJA` | Working hours and weekday filter for reminders |

Column descriptions are available in [`docs/data-model.md`](docs/data-model.md).


## Setup

### 1. Prepare Google Sheets, Template, and Folders
- Upload `assets/BAST_Demo_Database.xlsx` to Google Drive, open it in Google Sheets, and click **File → Save as Google Sheets**.
- Upload `assets/BAST_Template.docx` to Google Drive, open it in Google Docs, and click **File → Save as Google Docs** (placeholders use `[[DOUBLE_BRACKETS]]`, e.g., `[[NAMA_USER]]`).
- Create two Drive folders: `BAST_PDF_Terkirim` and `BAST_Arsip_TTD`.
- Copy their IDs from each URL and paste them into `Config`:
  - Template: `https://google.com<ID>/edit`
  - Folders: `https://google.com<ID>`
  - Spreadsheet: `https://google.com<ID>/edit`

### 2. Configure Google Cloud
- Enable **Google Sheets, Google Drive, Google Docs, and Gmail APIs**.
- Complete the **Branding** screen and click **Publish app** under **Audience** (leaving it in *Testing* causes n8n OAuth tokens to expire every 7 days).
- Create an **OAuth Client** (Web application) with the redirect URI: `https://<NGROK-DOMAIN>/rest/oauth2-credential/callback`.

### 3. Run n8n and ngrok
- Copy `.env.example` to `.env`, fill in your values, and run `docker compose --env-file ../.env up -d` inside `docker/` (or run n8n via Docker Desktop and `ngrok http 5678`).
- Open n8n via your ngrok domain and set the workflow timezone to `Asia/Jakarta`.

### 4. Create a Telegram Bot
- Create a dedicated bot via `@BotFather` and save the token (one bot supports only one webhook).
- Send a message to the bot, then open `https://telegram.org<TOKEN>/getUpdates` to get your Chat ID.

### 5. Add Credentials in n8n
Create OAuth2 credentials for **Google Sheets, Google Drive, Google Docs, and Gmail** (can share one Client ID), plus a **Telegram** credential with your bot token.

### 6. Import and Configure Workflows
- Import all five `.json` files from `workflows/`.
- **All workflows**: Re-select your spreadsheet, tab names (`BAST_Ledger`, `Config`, `Audit_Log`), and credentials on every Google Sheets node.
- **Workflow 1**: Re-select the Google Docs template and Drive folders if prompted.
- **Workflow 2**: Set `Form Upload` path to `bast-upload` and **Respond When** to **Form Is Submitted** so the submit button doesn't spin indefinitely. Match the binary field name in `Unggah ke Drive` with the form's file field.
- **Workflow 4**: Set `Jadwal Cek` interval (`1 hour` for normal use, `1-2 minutes` for demo).
- **Recommended**: Enable **Retry On Fail** (3 tries, 2000 ms wait) on Google Sheets, Drive, and Telegram nodes, and set **Settings → Error Workflow** in Workflows 1–4 to `BAST 5 - Error Handler`.

### 7. Fill `Config`

| Key | Normal Mode | Fast Demo Mode |
|---|---|---|
| `REMINDER_1_JAM` | `24` | `0.03` (~2 mins) |
| `ESKALASI_JAM` | `72` | `0.1` (~6 mins) |
| `MAKS_REMINDER` | `2` | `2` |
| `JAM_KERJA_MULAI` | `8` | `0` |
| `JAM_KERJA_SELESAI` | `17` | `24` |
| `HARI_KERJA_SAJA` | `TRUE` | `FALSE` |

Also fill in your template/folder IDs, `LINK_UPLOAD_FORM`, `TELEGRAM_CHAT_ID_IT`, and `APPROVER_TELEGRAM_IDS`. Replace sample `emailkamu@gmail.com` entries in `BAST_Ledger` with your own email (aliases like `you+budi@gmail.com` work in the same inbox).

### 8. Publish Workflows (In Order)

- [BAST 1 - Send BAST](BAST%201%20-%20Sent%20BAST.json)
- [BAST 2 - Receive Proof](BAST%202%20-%20Receive%20Proof.json)
- [BAST 3 - Telegram Review](BAST%203%20-%20Telegram%20Review.json)
- [BAST 4 - Reminder & Escalation](BAST%204%20-%20Reminder%20%26%20Escalation.json)


## Quick Test

1. Change one row's **Status** (e.g., Budi) to `SIAP_SERAH_TERIMA`.
2. Open the incoming email, check the PDF, and click the upload link (click **Visit Site** if ngrok shows a warning page).
3. Upload any file. A review card will appear on Telegram.
4. Click **Approve**. Status updates to `ACTIVE` and `Audit_Log` records `BAST_SENT`, `EVIDENCE_UPLOADED`, and `BAST_APPROVED`.
