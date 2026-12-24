# n8n BAST Automation

Otomasi serah terima aset IT (BAST) menggunakan n8n, Google Sheets, Google Drive, dan Telegram.

## Alur Workflow

1. **BAST 1 - Penerbitan & Kirim Form**
   Generate ID BAST & token unik, simpan ke sheet `Ledger` (`MENUNGGU_TTD`), lalu kirim link upload ke email user.
2. **BAST 2 - Terima Bukti**
   Form upload BAST via `n8n Form`, validasi token, upload file ke Google Drive, lalu kirim notif review (Approve/Reject) ke Telegram IT.
3. **BAST 3 - Approval Telegram**
   Proses tombol approval Telegram. Jika approve, status di `Ledger` jadi `ACTIVE` dan token berubah ke `USED`.
4. **BAST 4 - Reminder & Eskalasi**
   Cek jadwal BAST yang belum ditandatangani saat jam kerja. Kirim email reminder ke user, dan eskalasi ke atasan jika melewati batas waktu.

## Stack

- n8n
- Google Sheets & Google Drive
- Telegram Bot API
- Gmail / SMTP

## Struktur Google Sheets

Buat 1 spreadsheet dengan 3 tab:

- **`Config`** (kolom `Key`, `Value`):
  `REMINDER_1_JAM`, `ESKALASI_JAM`, `MAKS_REMINDER`, `JAM_KERJA_MULAI`, `JAM_KERJA_SELESAI`, `HARI_KERJA_SAJA`, `LINK_UPLOAD_FORM`, `FOLDER_ID_ARSIP`, `TELEGRAM_CHAT_ID_IT`, `APPROVER_TELEGRAM_IDS`, `NAMA_IT_PETUGAS`
- **`Ledger`**:
  `ID_BAST`, `Asset_Tag`, `Nama_Aset`, `Nama_User`, `Departemen`, `Email_User`, `Email_Atasan`, `Token`, `Status`, `Waktu_Kirim`, `Last_Reminder_At`, `Jumlah_Reminder`, `Link_File_Drive`, `Approved_By`, `Approved_At`
- **`Audit_Log`**:
  Log histori perubahan status dan approval.

## Setup

1. Import file `.json` workflow ke n8n.
2. Hubungkan kredensial Google Sheets, Google Drive, Telegram, dan email.
3. Ganti ID Google Sheets di setiap node Sheets.
4. Di node `Form Upload` (Workflow 2), set **Respond When** ke **Form Is Submitted**.
5. Publish semua workflow.
