# BAST-Flow: Otomasi Serah Terima Aset IT (BAST)

> **Demo / proof of concept.** Semua data (nama, email, aset) adalah data fiktif. Dibangun dengan tool gratis untuk portfolio.

Proyek ini mengotomatiskan **Berita Acara Serah Terima (BAST)** laptop dan aset IT lainnya memakai **n8n**, **Google Sheets**, **Google Docs/Drive**, **Gmail**, dan **Telegram**. IT cukup mengubah satu status di spreadsheet. Sisanya (membuat PDF, mengirim email, menerima file tanda tangan, meminta persetujuan IT, mengingatkan user) berjalan otomatis.

*EN (TL;DR): An n8n automation for IT asset handover. IT marks an asset as ready in Google Sheets; the system generates a PDF from a Google Docs template, emails it with a one-time upload link, collects the signed copy, asks IT to approve or reject through Telegram buttons, sends reminders and escalations, and keeps an audit log. Free stack, demo data only.*

## Masalah yang diselesaikan

- Serah terima manual memakan waktu: isi dokumen, kirim email, menagih tanda tangan, lalu mengecek satu per satu.
- Sering tidak jelas siapa yang sudah menandatangani dan siapa yang belum.
- Tidak ada catatan rapi tentang siapa menyetujui dan kapan.

## Cara kerja singkat

1. IT mengisi data aset di Google Sheets lalu mengubah **Status** menjadi `SIAP_SERAH_TERIMA`.
2. n8n membuat **PDF BAST** dari template Google Docs dan mengirimnya lewat email ke user, lengkap dengan tombol **Unggah BAST Bertanda Tangan**.
3. User menandatangani PDF lalu mengunggahnya lewat link berisi **token sekali pakai**.
4. IT menerima **kartu review di Telegram** dengan tombol **Approve** dan **Reject**.
5. **Approve**: status aset menjadi `ACTIVE` dan user menerima email konfirmasi. **Reject**: status menjadi `REVISI` dan user menerima link baru untuk mengunggah ulang.
6. Kalau user tidak merespons, sistem mengirim **reminder**, lalu **eskalasi** ke atasan dan Telegram IT.
7. Semua kejadian penting dicatat di tab `Audit_Log`. Kalau ada workflow yang gagal, Telegram langsung memberi alert.

## Arsitektur

```mermaid
flowchart LR
  IT["IT Support<br/>ubah Status jadi SIAP_SERAH_TERIMA"] --> S[("Google Sheets<br/>BAST_Ledger")]
  S -->|polling| W1["WF1 Kirim BAST"]
  W1 -->|isi template, ekspor PDF| D[("Google Drive")]
  W1 -->|email PDF dan link upload| U["User"]
  U -->|unggah file bertanda tangan| W2["WF2 Terima Bukti"]
  W2 --> D
  W2 -->|kartu review| T["Telegram IT"]
  T -->|Approve atau Reject| W3["WF3 Review Telegram"]
  W3 --> S
  W3 -->|email konfirmasi atau revisi| U
  W4["WF4 Reminder dan Eskalasi"] -->|reminder| U
  W4 -->|eskalasi| M["Atasan"]
  W4 --> T
  W5["WF5 Error Handler"] --> T
```

## Alur Workflow

| No | Nama | Tugasnya |
|---|---|---|
| 1 | **BAST 1 - Kirim BAST** | Membaca baris berstatus `SIAP_SERAH_TERIMA`, membuat ID BAST dan token, mengunci baris (`PROCESSING`), membuat PDF dari template Google Docs, mengirim email beserta lampiran PDF dan link upload, lalu mengubah status menjadi `MENUNGGU_TTD`. |
| 2 | **BAST 2 - Terima Bukti** | Menerima file lewat n8n Form. Token diperiksa (harus ada, cocok, dan statusnya memang menunggu). File disimpan ke Google Drive, status menjadi `MENUNGGU_VERIFIKASI`, token diganti `USED` (link tidak bisa dipakai lagi), lalu kartu review dikirim ke Telegram. |
| 3 | **BAST 3 - Review Telegram** | Memproses tombol Approve atau Reject. Hanya ID Telegram di daftar approver yang diterima. Approve: status `ACTIVE` dan email konfirmasi. Reject: status `REVISI`, token baru dibuat, dan email berisi link unggah ulang dikirim. |
| 4 | **BAST 4 - Reminder & Eskalasi** | Berjalan berkala pada jam kerja. Mengirim reminder ke user, lalu eskalasi ke atasan (CC user) dan Telegram IT jika sudah lewat batas waktu. |
| 5 | **BAST 5 - Error Handler** | Mengirim alert Telegram jika workflow lain gagal. |

Detail setiap node ada di [`docs/workflows.md`](docs/workflows.md).

## Alur status

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> SIAP_SERAH_TERIMA: IT menandai siap
  SIAP_SERAH_TERIMA --> PROCESSING: WF1 mengunci baris
  PROCESSING --> MENUNGGU_TTD: PDF dan email terkirim
  MENUNGGU_TTD --> REMINDED: lewat batas reminder
  REMINDED --> ESCALATED: lewat batas eskalasi
  MENUNGGU_TTD --> ESCALATED: lewat batas eskalasi
  MENUNGGU_TTD --> MENUNGGU_VERIFIKASI: user mengunggah
  REMINDED --> MENUNGGU_VERIFIKASI: user mengunggah
  ESCALATED --> MENUNGGU_VERIFIKASI: user mengunggah
  MENUNGGU_VERIFIKASI --> ACTIVE: Approve
  MENUNGGU_VERIFIKASI --> REVISI: Reject
  REVISI --> MENUNGGU_VERIFIKASI: user mengunggah ulang
  ACTIVE --> [*]
```

## Stack

| Bagian | Tool |
|---|---|
| Otomasi | n8n (self-hosted, Docker) |
| Database | Google Sheets |
| Template dan arsip | Google Docs dan Google Drive |
| Email | Gmail (OAuth2) |
| Persetujuan dan alert | Telegram Bot |
| Akses publik untuk form dan webhook | ngrok (domain statis gratis) |

## Struktur Google Sheets

Gunakan file [`assets/BAST_Demo_Database.xlsx`](assets/BAST_Demo_Database.xlsx) (sudah berisi header, dropdown status, dan 3 baris contoh). Nama tab dan kolom **harus persis sama** karena dipakai oleh node n8n.

- **`BAST_Ledger`**: satu baris per serah terima.
  Diisi IT: `Asset_Tag, Nama_Aset, Serial_Number, Kelengkapan, Nama_User, Email_User, Departemen, Email_Atasan, Status, Created_By`.
  Diisi otomatis oleh n8n: `ID_BAST, Created_At, Waktu_Kirim, Last_Reminder_At, Jumlah_Reminder, Token, Link_PDF, Link_Arsip, Verified_By, Verified_At, Reject_Reason`.
- **`Audit_Log`**: riwayat kejadian (`Timestamp, ID_BAST, Event, Actor, Status_Lama, Status_Baru, Detail`). Hanya ditambah, tidak diedit.
- **`Config`** (`Key`, `Value`, `Keterangan`): semua pengaturan, jadi tidak ada angka yang ditanam di workflow.

Kunci pada `Config`:

| Key | Fungsi |
|---|---|
| `NAMA_PERUSAHAAN`, `NAMA_IT_PETUGAS`, `EMAIL_IT` | Identitas yang tampil di dokumen dan email |
| `TEMPLATE_DOC_ID` | ID template BAST di Google Docs |
| `FOLDER_ID_PDF_AWAL` | Folder untuk PDF BAST yang dikirim |
| `FOLDER_ID_ARSIP` | Folder untuk file bukti bertanda tangan |
| `LINK_UPLOAD_FORM` | Alamat form upload (domain ngrok + `/form/bast-upload`) |
| `TELEGRAM_CHAT_ID_IT` | Chat atau grup tempat kartu review dan alert dikirim |
| `APPROVER_TELEGRAM_IDS` | ID Telegram yang boleh menekan Approve atau Reject (pisahkan dengan koma) |
| `REMINDER_1_JAM`, `ESKALASI_JAM`, `MAKS_REMINDER` | Batas waktu reminder, eskalasi, dan jumlah reminder maksimum |
| `JAM_KERJA_MULAI`, `JAM_KERJA_SELESAI`, `HARI_KERJA_SAJA` | Reminder hanya dikirim pada jam dan hari kerja |

Penjelasan tiap kolom ada di [`docs/data-model.md`](docs/data-model.md).

## Setup

### 1. Siapkan Google Sheets, template, dan folder
- Unggah `assets/BAST_Demo_Database.xlsx` ke Google Drive, buka dengan Google Sheets, lalu **File → Save as Google Sheets**.
- Unggah `assets/BAST_Template.docx`, buka dengan Google Docs, lalu **File → Save as Google Docs**. Penanda isian memakai `[[KURUNG_SIKU_GANDA]]`, misalnya `[[NAMA_USER]]`.
- Buat dua folder di Drive: `BAST_PDF_Terkirim` dan `BAST_Arsip_TTD`.
- Ambil ID dari URL dan isi ke tab `Config`:
  - Template: `https://docs.google.com/document/d/<ID>/edit`
  - Folder: `https://drive.google.com/drive/folders/<ID>`
  - Spreadsheet: `https://docs.google.com/spreadsheets/d/<ID>/edit`

### 2. Siapkan Google Cloud
- Aktifkan API: **Google Sheets, Google Drive, Google Docs, dan Gmail**.
- Isi halaman **Branding** (nama app, email dukungan, email developer) lalu klik **Publish app** di **Audience**. Jika dibiarkan berstatus *Testing*, login Google di n8n kedaluwarsa tiap 7 hari.
- Buat **OAuth Client** (Web application). Isi *Authorized redirect URI* dengan `https://<DOMAIN-NGROK>/rest/oauth2-credential/callback`.

### 3. Jalankan n8n dan ngrok
- Salin `.env.example` menjadi `.env` dan isi nilainya, lalu jalankan `docker compose --env-file ../.env up -d` dari folder `docker/`. Cara lain: Docker Desktop untuk n8n dan `ngrok http 5678` di terminal.
- Buka n8n lewat domain ngrok. Atur zona waktu workflow ke `Asia/Jakarta`.

### 4. Siapkan bot Telegram
- Buat bot lewat `@BotFather` dan simpan token-nya. **Pakai bot khusus BAST**: satu bot hanya bisa punya satu webhook, jadi jangan dipakai bersama proyek lain.
- Kirim satu pesan ke bot, lalu buka `https://api.telegram.org/bot<TOKEN>/getUpdates` untuk melihat Chat ID. Jangan pernah membagikan token.

### 5. Buat credential di n8n
Google Sheets, Google Drive, Google Docs, dan Gmail (semuanya OAuth2, boleh memakai Client ID yang sama), serta Telegram (isi bot token). Klik **Sign in with Google** dan abaikan peringatan "app belum diverifikasi" untuk aplikasi buatan sendiri.

### 6. Import workflow dan sesuaikan node
- Import kelima file `.json` dari folder `workflows/`.
- **Semua workflow**: pada setiap node Google Sheets, pilih ulang dokumen spreadsheet milikmu dan pastikan nama tab (`BAST_Ledger`, `Config`, `Audit_Log`) sesuai. Pilih ulang credential di tiap node.
- **Workflow 1**: pilih ulang template dan folder Drive jika node memintanya.
- **Workflow 2**:
  - Pada node `Form Upload`, pastikan path `bast-upload`, dan **Respond When** diatur ke **Form Is Submitted** supaya tombol submit tidak berputar terus.
  - Pada node `Unggah ke Drive`, pastikan nama field binary sama dengan field file di form.
- **Workflow 4**: atur interval `Jadwal Cek` (1 jam untuk normal, 2 menit untuk demo).
- **Opsional tapi disarankan**: aktifkan **Retry On Fail** (3 kali, jeda 2000 ms) di tab Settings node Google Sheets, Drive, dan Telegram.
- Buka **Settings → Error Workflow** di workflow 1 sampai 4 dan pilih `BAST 5 - Error Handler`.

### 7. Isi `Config`

| Key | Operasional normal | Mode demo cepat |
|---|---|---|
| `REMINDER_1_JAM` | 24 | 0.03 (sekitar 2 menit) |
| `ESKALASI_JAM` | 72 | 0.1 (sekitar 6 menit) |
| `MAKS_REMINDER` | 2 | 2 |
| `JAM_KERJA_MULAI` | 8 | 0 |
| `JAM_KERJA_SELESAI` | 17 | 24 |
| `HARI_KERJA_SAJA` | TRUE | FALSE |

Isi juga ID template, ID folder, `LINK_UPLOAD_FORM`, `TELEGRAM_CHAT_ID_IT`, dan `APPROVER_TELEGRAM_IDS`. Ganti semua `emailkamu@gmail.com` di data contoh dengan emailmu sendiri. Format `emailkamu+budi@gmail.com` tetap masuk ke inbox yang sama.

### 8. Publish workflow (urutannya penting)

1. **Workflow 5** (Error Handler), karena baru muncul di pilihan Error Workflow setelah dipublikasikan.
2. **Workflow 3** (Review Telegram).
3. **Workflow 2** (Terima Bukti).
4. **Workflow 1** (Kirim BAST), paling akhir dari ketiganya karena email yang dikirimnya berisi link ke workflow 2. Setelah dipublikasikan, workflow ini langsung mengirim email sungguhan untuk setiap baris berstatus `SIAP_SERAH_TERIMA`.
5. **Workflow 4** (Reminder dan Eskalasi).

Setelah Publish, jangan tekan *Execute workflow* di editor untuk workflow 2 dan 3, karena mode uji bisa berebut webhook dengan versi yang aktif.

## Cara uji cepat

1. Ubah **Status** satu baris (misalnya Budi) menjadi `SIAP_SERAH_TERIMA`.
2. Tunggu email masuk, lalu buka PDF dan klik tombol unggah. Kalau muncul halaman peringatan ngrok, klik **Visit Site**.
3. Unggah file apa saja. Kartu review muncul di Telegram.
4. Tekan **Approve**. Status menjadi `ACTIVE` dan tab `Audit_Log` mencatat ketiga kejadian: `BAST_SENT`, `EVIDENCE_UPLOADED`, `BAST_APPROVED`.
5. Untuk menguji reminder dan eskalasi, pakai nilai **mode demo cepat** di `Config` pada baris lain yang dibiarkan tanpa respons.

Naskah demo 3 menit ada di [`docs/demo-script.md`](docs/demo-script.md). Masalah umum ada di [`docs/troubleshooting.md`](docs/troubleshooting.md).

## Keterbatasan

Ini proyek demo, jadi ada hal yang sengaja disederhanakan. Yang terpenting:

- Token upload hanya kode acak sekali pakai tanpa masa berlaku, dan bukan pengganti login.
- Pada form dengan **Form Is Submitted**, user dengan link tidak valid tetap melihat halaman sukses karena penolakan terjadi di belakang layar.
- Google Sheets bukan penyimpanan audit yang tidak bisa diubah.
- Baris bisa menggantung di `PROCESSING` jika workflow 1 gagal setelah mengunci baris.
- Demo bergantung pada laptop yang menyala dan ngrok versi gratis.

Daftar lengkap beserta rencana perbaikan untuk produksi ada di [`docs/limitations.md`](docs/limitations.md), dan kontrol keamanan ada di [`docs/security-audit.md`](docs/security-audit.md).

## Hasil pengukuran

Isi dengan hasil ukuran sendiri (stopwatch pada beberapa percobaan). Jangan memakai angka perkiraan.

| Metrik | Manual | BAST-Flow |
|---|---|---|
| Waktu IT menyiapkan dan mengirim satu BAST | [isi] menit | [isi] menit |
| Langkah manual yang tersisa untuk IT | [isi] | [isi] |

Diuji pada n8n versi: [isi versi].

## Lisensi

MIT. Lihat [`LICENSE`](LICENSE).
