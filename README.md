# n8n BAST Automation

Workflow otomasi menggunakan **n8n** untuk mengelola proses serah terima aset IT (BAST), mulai dari pengiriman formulir tanda tangan ke user, arsip dokumen ke Google Drive, approval via Telegram, hingga pengingat otomatis.

## Daftar Workflow

1. **`BAST 1 - Penerbitan & Kirim Form`**
   Membuat ID BAST dan token unik, mencatat data ke tab `Ledger` (status `MENUNGGU_TTD`), lalu mengirim link form ke email user.
2. **`BAST 2 - Terima Bukti`**
   Menerima unggahan dokumen bertanda tangan lewat `n8n Form`, memvalidasi token, menyimpan file ke Google Drive, dan mengirim kartu review (Approve/Reject) ke Telegram IT.
3. **`BAST 3 - Approval Telegram`**
   Menangani tombol approval di Telegram. Jika disetujui, status di `Ledger` berubah menjadi `ACTIVE` dan token ditandai `USED`.
4. **`BAST 4 - Reminder & Eskalasi`**
   Mengecek BAST yang belum ditandatangani secara berkala di dalam jam kerja, mengirim reminder ke user (maksimal sesuai `MAKS_REMINDER`), dan mengirim eskalasi ke atasan jika melewati batas waktu.

## Kebutuhan Sistem

* **n8n** (Self-hosted atau Cloud)
* **Google Sheets** (untuk database `Ledger`, `Config`, dan `Audit_Log`)
* **Google Drive** (folder penyimpanan arsip PDF)
* **Telegram Bot** (notifikasi & tombol approval)
* **Gmail / SMTP** (pengiriman email ke user dan atasan)

## Struktur Google Sheets

Buat 1 file Google Sheets dengan 3 tab berikut:

### 1. Tab `Config` (Key - Value)

| Key | Keterangan | Contoh Nilai |
| :--- | :--- | :--- |
| `REMINDER_1_JAM` | Jeda waktu (jam) untuk reminder pertama | `24` |
| `ESKALASI_JAM` | Batas waktu (jam) sebelum eskalasi ke atasan | `72` |
| `MAKS_REMINDER` | Batas maksimal pengiriman email reminder | `2` |
| `JAM_KERJA_MULAI` | Jam mulai pengiriman notifikasi (WIB) | `8` |
| `JAM_KERJA_SELESAI` | Jam selesai pengiriman notifikasi (WIB) | `17` |
| `HARI_KERJA_SAJA` | Jalankan hanya Senin–Jumat (`TRUE`/`FALSE`) | `TRUE` |
| `LINK_UPLOAD_FORM` | URL publik dari node Form Trigger (Workflow 2) | `https://...` |
| `FOLDER_ID_ARSIP` | ID folder tujuan di Google Drive | `1aBcDeFg...` |
| `TELEGRAM_CHAT_ID_IT` | Chat ID Telegram tim IT | `9051886233` |
| `APPROVER_TELEGRAM_IDS` | Chat ID Telegram yang berhak melakukan approval | `9051886233` |
| `NAMA_IT_PETUGAS` | Nama petugas pada footer email | `IT Support` |

### 2. Tab `Ledger`
Kolom wajib:
`ID_BAST`, `Asset_Tag`, `Nama_Aset`, `Nama_User`, `Departemen`, `Email_User`, `Email_Atasan`, `Token`, `Status`, `Waktu_Kirim`, `Last_Reminder_At`, `Jumlah_Reminder`, `Link_File_Drive`, `Approved_By`, `Approved_At`

### 3. Tab `Audit_Log`
Mencatat riwayat perubahan status dan aksi approval/reject.

## Cara Setup

1. Impor keempat file workflow JSON ke n8n.
2. Hubungkan kredensial **Google Sheets**, **Google Drive**, **Telegram**, dan **Gmail/SMTP** pada masing-masing node.
3. Sesuaikan ID Google Sheets pada seluruh node Google Sheets di Workflow 1–4.
4. Pada Workflow 2 (`Form Upload`), pastikan opsi **Respond When** diatur ke **Form Is Submitted** agar halaman langsung merespons setelah user menekan Submit.
5. Aktifkan (**Publish**) seluruh workflow.

## Catatan Operasional

* **Mode Demo vs Produksi**: Untuk pengujian cepat, nilai `REMINDER_1_JAM` dan `ESKALASI_JAM` di tab `Config` dapat diperkecil (misal `0.03` dan `0.1`), serta `HARI_KERJA_SAJA` diubah menjadi `FALSE`. Kembalikan ke nilai standar saat digunakan di lingkungan produksi.
* **Retry On Fail**: Disarankan mengaktifkan *Retry On Fail* (3x, jeda 2000 ms) pada node Google Sheets, Google Drive, dan Telegram untuk mengantisipasi gangguan jaringan sementara.
