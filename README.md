# Template Workflow n8n Kategori #3: Konten Rutin & Edukasi (30 Kampus UBSI)

Paket ini berisi 2 file workflow n8n siap-import untuk dibagikan ke 30 space n8n Kepala Kampus UBSI (**tanpa Google Sheets** — cukup **Google Gemini + Telegram + GitHub Actions**):

1. **`workflow-3a-kalender-konten-mingguan.json`** — **Generator Kalender Konten Mingguan & Video Unggulan**
   Berjalan otomatis setiap **Senin pukul 07:00 WIB**, membaca hari besar nasional 7 hari ke depan (plus agenda lokal opsional), membuat **5 ide konten Senin–Jumat** dikirim ke Telegram Kepala Kampus, sekaligus memicu render **1 Video Reels MP4 unggulan** minggu tersebut ke Telegram.
2. **`workflow-3b-repurpose-edaran-ke-carousel-reels.json`** — **Repurpose Edaran / Berita ke Carousel IG + Video Reels**
   Kepala Kampus cukup membuka link **n8n Form** (bisa di-bookmark di HP), upload PDF edaran atau tempel link berita/teks pengumuman, lalu otomatis menerima draf **Carousel IG (6–7 slide)**, **Caption IG**, **Script Reels/TikTok** di Telegram, dan **Video MP4 Remotion** (ber-Avatar 3D UBSI + ikon dinamis + subtitle karaoke).

---

## 1. Cara Import & Setup di Tiap Space Kampus (Cukup ±5 Menit per Kampus)

1. Buka space n8n kampus → klik **+ Create Workflow** → ikon titik tiga (`...`) → **Import from File...**.
2. Import `workflow-3a-kalender-konten-mingguan.json` dan `workflow-3b-repurpose-edaran-ke-carousel-reels.json`.
3. **Hubungkan Kredensial** (hanya 2 kredensial di kedua workflow):
   - **Google Gemini (PaLM) API** pada node `Model AI (Google Gemini)` (API Key dari Google AI Studio, model `models/gemini-2.5-flash`).
   - **Telegram Bot** pada node pengiriman Telegram (HTTP API Token dari `@BotFather`).
4. **Isi Node `Config Kampus`** di bagian awal masing-masing workflow:
   - `nama_kampus`: contoh `UBSI Kampus Dewi Sartika B`
   - `kota`: contoh `Jakarta Timur`
   - `prodi_unggulan`: daftar prodi yang ada di kampus tersebut
   - `wa_pmb`: nomor WhatsApp layanan PMB kampus
   - `link_pmb`: link pendaftaran resmi kampus/UBSI (`https://pmbubsi.id`)
   - `ig_handle`: akun Instagram kampus (contoh `@kuliahbsiaja`)
   - `hashtag_kampus`: contoh `#UBSI #KuliahBSIAja #UBSIKampusLokal`
   - `tone_of_voice`: gaya bahasa yang diinginkan
   - `telegram_chat_id`: angka murni Chat ID Telegram Kepala Kampus / Grup Tim Konten (bukan `@username_bot` dan bukan `update_id`)
   - `github_owner`: username/org akun GitHub kampus
   - `github_repo`: nama repo template Remotion kampus (default `UBSI-remotion-render`)
   - `github_token`: Classic PAT GitHub (`ghp_...`, centang scope `repo`)
   - `voice_gender`: `wanita` atau `pria`
   - *(Khusus 3A, opsional)* `agenda_lokal_opsional`: catatan acara lokal kampus minggu ini (kosongkan jika tidak ada)
5. **Setup Repo GitHub Render Video (1 Repo per Kampus, Rp 0 Beban VPS):**
   - Upload seluruh isi folder `github-repo-template/` ke repository GitHub masing-masing kampus, lalu ikuti panduan di [github-repo-template/README.md](github-repo-template/README.md).
   - Jika `github_owner` / `github_token` belum diisi, kedua workflow tetap berjalan normal (mengirim draf teks ke Telegram) tanpa memicu render video.
6. **Publish / Aktifkan Workflow** di kanan atas.
7. Khusus **Workflow 3B**, buka node **`Form Input Kepala Kampus`**, salin **Production URL**, lalu kirim link tersebut ke Kepala Kampus agar bisa di-bookmark di HP/browser tanpa perlu login ke editor n8n.

---

## 2. Tips Untuk 30 Space di 1 VPS

- **Cara Mendapatkan `telegram_chat_id` yang Benar:**
  - Pribadi: buka `@userinfobot` → klik **Start** → salin angka `Id:`, lalu wajib klik **Start** di bot kampus.
  - Grup: masukkan bot ke grup kampus, kirim `tes`, lalu cek `https://api.telegram.org/bot<TOKEN>/getUpdates` dan ambil angka pada `"chat":{"id": ...}` (bukan `update_id`).
- **Human-in-the-Loop (Review Sebelum Tayang):**
  Baik Workflow 3A maupun 3B mengirim draf teks & video MP4 terlebih dahulu ke Telegram Kepala Kampus untuk dicek fakta, tanggal, dan nominalnya sebelum di-upload ke Instagram/TikTok.
