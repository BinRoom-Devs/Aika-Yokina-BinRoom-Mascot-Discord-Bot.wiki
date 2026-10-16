# Dokumentasi Lengkap Bot Aika Yokina

## Daftar Isi
1. [Ikhtisar](#ikhtisar)
2. [Struktur Proyek](#struktur-proyek)
3. [Fitur](#fitur)
4. [Instalasi](#instalasi)
5. [Konfigurasi](#konfigurasi)
6. [Arsitektur](#arsitektur)
7. [Deskripsi Modul](#deskripsi-modul)
8. [Skema Database](#skema-database)
9. [Integrasi API](#integrasi-api)
10. [Panduan Pengembangan](#panduan-pengembangan)
11. [Pemecahan Masalah](#pemecahan-masalah)

---

## Ikhtisar

Aika Yokina adalah bot Discord yang berperan sebagai maskot/OC (Original Character) untuk server BinRoom. Tujuan utama bot ini adalah untuk memperkuat representasi maskot, mendekatkannya dengan para member, dan menjadi penyaji informasi utama di halaman depan server.

### Tanggung Jawab Utama
1. **Manajemen Channel Ranjau/Honeypot**: Menjaga channel khusus untuk mencegat akun-akun berbahaya yang mencoba membombardir link kripto/phishing/scam (terutama yang menggunakan foto profil Elon Musk atau MrBeast)
2. **AI Chatbot Roleplay**: Fitur chatbot AI yang ditenagai oleh Groq Qwen 3.8 27B yang bisa diajak ngobrol dengan member di channel khusus, mempertahankan persona Aika

### Latar Belakang Karakter
Aika Yokina adalah OC server yang tercipta dari hasil kreasi bersama. Pada April 2022, owner mencoba tantangan menggambar online 'Let's Make an OC Challenge.' Sepuluh kategori diisi oleh berbagai member:

1. Spesies: Manusia (Yoga)
2. Jenis kelamin: Perempuan (Yogi)
3. Warna kulit: Putih (Anwar)
4. Warna rambut: Pink (Hadi)
5. Warna mata: Pelangi (Gilang, kemudian diubah ke biru toska oleh owner)
6. Gaya rambut: Ponytail (Zian)
7. Pakaian: Seragam sekolah (Gafen)
8. Kepribadian: Dingin (Anwar)
9. Aksesoris: Hairclip merah (Yoga)
10. Pose pada ilustrasi awal: Duduk (Yoga)

### Filosofi Nama
Nama "Aika Yokina" digagas oleh Ilham/ZeoTrix dengan filosofi:
- **Aika**: Karakter yang selalu mengiramakan cinta dan kasih sayang
- **Yokina**: Karakter yang selalu membawa keceriaan pada orang lain

---

## Struktur Proyek

```
aika-bot-v3/
├── bot.py                      # Titik masuk utama bot
├── config.py                   # Konfigurasi terpusat (Pydantic Settings)
├── database.py                 # Operasi database dan migrasi
├── card_api.py                 # Layanan pembuatan kartu FastAPI/NiceGUI
├── requirements.txt             # Dependensi Python
├── pyproject.toml              # Metadata proyek dan dependensi
├── .env.example               # Template variabel environment
├── .env                        # Variabel environment sebenarnya (tidak di git)
├── cogs/                       # Modul bot (ekstensi)
│   ├── aika_chatbot_ai/       # Modul chatbot AI
│   │   ├── ai_chatbot.py      # Logika inti AI
│   │   ├── commands.py        # Command terkait AI
│   │   ├── _config.py         # Konfigurasi AI
│   │   ├── _persona.py        # Definisi persona
│   │   ├── _rate_limiter.py   # Pembatasan rate API
│   │   ├── _utils.py          # Fungsi utilitas
│   │   └── _views.py          # Komponen UI
│   ├── aika_core/             # Command inti bot
│   │   ├── about.py
│   │   ├── clear_cache.py
│   │   ├── downtime_tracker.py
│   │   ├── eval.py
│   │   ├── fastfetch.py
│   │   ├── help.py
│   │   ├── info.py
│   │   ├── on_off.py
│   │   ├── pingg.py
│   │   ├── source_code.py
│   │   ├── system.py
│   │   ├── terminal.py
│   │   ├── uptime.py
│   │   └── version.py
│   ├── aika_utility_commands/ # Command utilitas
│   │   ├── category_info.py
│   │   ├── channel_info.py
│   │   ├── emoji.py
│   │   ├── frame.py
│   │   ├── new_snipe.py
│   │   ├── pfp.py
│   │   ├── role_info.py
│   │   ├── server_info.py
│   │   ├── sticker.py
│   │   ├── thread_info.py
│   │   ├── user_info.py
│   │   └── vc_stats.py
│   ├── binroom_gd_leaderboard/ # Leaderboard Geometry Dash
│   │   ├── _cog.py
│   │   ├── _config.py
│   │   ├── _models.py
│   │   ├── _utils.py
│   │   ├── setup.py
│   │   └── views/
│   ├── binroom_infos/         # Manajemen informasi server
│   │   ├── edit_embed.py
│   │   ├── edit_inforole.py
│   │   ├── force_edit_infoserver.py
│   │   ├── info_channel.py
│   │   ├── info_role.py
│   │   ├── info_server.py
│   │   ├── role_gaming.py
│   │   ├── role_hobi.py
│   │   ├── role_pewarna_nickname.py
│   │   ├── role_ping.py
│   │   ├── role_pulau_asal.py
│   │   ├── role_spesifik_gd.py
│   │   └── rule.py
│   ├── binroom_modules/       # Modul khusus BinRoom
│   │   ├── binroom_member_id/ # Generator kartu keanggotaan
│   │   ├── daily_stats.py
│   │   ├── honeypot.py
│   │   ├── invite.py
│   │   ├── log.py
│   │   └── member_streak.py
│   ├── custom_status.py
│   ├── leaderboard_central.py
│   └── moderasi/              # Command moderasi
│       ├── ban.py
│       ├── kick.py
│       ├── lock.py
│       ├── purge.py
│       ├── purge_user.py
│       ├── slowmode.py
│       ├── temp_ban.py
│       ├── timeout.py
│       ├── unban.py
│       ├── unlock.py
│       └── untimeout.py
├── data/                      # Direktori data
│   └── aika.db               # Database SQLite
├── media/                     # Aset media
├── update_nanti/             # Update tertunda
└── changelog.md             # Riwayat versi
```

---

## Fitur

### 1. AI Chatbot Roleplay
Ditenagai oleh **Groq Qwen 3.8 27B**, Aika dapat merespons pesan pengguna dengan persona-nya. Dia dapat memproses teks dan lampiran gambar.

**Command:**
- `ak!ai kuota` - Cek kuota API Groq real-time
- `ak!ai statistik` - Lihat statistik penggunaan AI
- `ak!ai memory` - Cek kapasitas memori Aika tentang Anda (terbatas 75 pesan per pengguna)
- `ak!ai memory-reset` - Hapus seluruh riwayat percakapan dengan Aika

**Fitur:**
- Pemrosesan teks dan gambar
- Mode penalaran (diaktifkan dengan mention role @reasoning)
- Kesadaran konteks di seluruh percakapan channel
- Sistem cooldown (3 detik di channel target, 10 detik saat di-mention)
- Optimisasi penggunaan token

### 2. Channel Ranjau/Honeypot
Memantau channel yang ditentukan secara otomatis dan:
- Menghapus pesan dari pengguna yang tidak berwenang
- Memberi timeout pelanggar selama 28 hari
- Mencatat insiden ke channel admin
- Mencegah serangan phishing/scam

### 3. Leaderboard Geometry Dash
Melacak dan menampilkan statistik player GD BinRoom.

**Command:**
- `ak!gd-leaderboard` - Lihat leaderboard berdasarkan kategori (stars, demons, creator points)
- `ak!gd-leaderboard refresh` - Update leaderboard secara manual (admin only)
- `ak!gd-leaderboard rebuild` - Render ulang dari database lokal (admin only)
- `ak!gd-leaderboard daftarkan <username>` - Daftarkan player (admin only)
- `ak!gd-leaderboard hapus-player` - Hapus player (admin only)

**Fitur:**
- Update otomatis harian pada tengah malam WIB
- Peringkat terkategori (stars, demons, creator points)
- UI interaktif dengan Discord Components v2
- Integrasi ikon profil

### 4. Sistem Kartu Keanggotaan
Membuat kartu keanggotaan yang dapat dicetak untuk member BinRoom.

**Command:**
- `ak!membership [@user]` - Lihat kartu keanggotaan
- `ak!membership custom-name <name>` - Atur nama kustom pada kartu
- `ak!membership reset-name` - Reset ke nama tampilan Discord

**Fitur Kartu:**
- Foto profil
- Nama kustom atau nama tampilan Discord
- Tanggal bergabung (format Indonesia)
- Nomor member
- Jenis member (Owner, Admin, Member)
- ID pengguna
- Kode QR yang mengarah ke profil
- Format siap cetak (8.56 x 5.4 cm pada 300 dpi)

### 5. Alat Moderasi
Command moderasi yang komprehensif.

**Command:**
- `ak!ban <user> [alasan]` - Ban pengguna secara permanen
- `ak!kick <user> [alasan]` - Kick pengguna
- `ak!tempban <user> <durasi> [alasan]` - Ban sementara
- `ak!unban <user>` - Unban pengguna
- `ak!timeout <user> <durasi> [alasan]` - Timeout pengguna
- `ak!untimeout <user>` - Hapus timeout
- `ak!purge <jumlah>` - Hapus pesan
- `ak!purge-user <user> <jumlah>` - Hapus pesan pengguna
- `ak!slowmode <durasi>` - Atur slowmode channel
- `ak!lock` - Kunci channel
- `ak!unlock` - Buka kunci channel

### 6. Command Utilitas
- `ak!ping` - Cek latensi bot
- `ak!uptime` - Lihat uptime dan riwayat downtime bot
- `ak!status` - Cek status bot
- `ak!info` - Lihat informasi bot
- `ak!system` - Lihat penggunaan sumber daya sistem
- `ak!about` - Tentang Aika
- `ak!help [command]` - Menu bantuan
- `ak!snipe` - Lihat pesan yang baru dihapus (hingga 5)
- `ak!pfp [@user]` - Lihat foto profil dengan opsi server/global
- `ak!banner [@user]` - Lihat banner dengan opsi server/global
- `ak!frame [@user]` - Lihat frame/dek avatar
- `ak!userinfo [@user]` - Lihat informasi pengguna detail
- `ak!serverinfo` - Lihat informasi server
- `ak!roleinfo [@role]` - Lihat informasi role
- `ak!channelinfo [#channel]` - Lihat informasi channel
- `ak!categoryinfo [@category]` - Lihat informasi kategori
- `ak!threadinfo [@thread]` - Lihat informasi thread
- `ak!emoji <nama>` - Lihat emoji
- `ak!sticker <nama>` - Lihat stiker
- `ak!vc-stats` - Lihat statistik voice channel

### 7. Manajemen Informasi Server
Manajemen otomatis channel informasi dan role.

**Fitur:**
- Tampilan aturan
- Informasi server
- Sistem penugasan role (gaming, hobi, warna nickname, pulau asal, GD spesifik)
- Manajemen informasi channel

### 8. Sistem Logging
Pencatatan aktivitas komprehensif untuk administrator.

**Aktivitas yang Dicatat:**
- Member bergabung/keluar/di-kick/di-ban
- Perubahan username
- Perubahan foto profil
- Aktivitas voice channel
- Status streaming
- Penghapusan pesan
- Perubahan role
- Penambahan reaksi
- Dan lainnya...

### 9. Sistem Streak Harian
Melacak streak aktivitas member.

**Command:**
- `ak!streak` - Lihat streak Anda
- `ak!streak leaderboard` - Lihat leaderboard streak
- `ak!streak user [@user]` - Lihat streak pengguna
- `ak!streak reset [@user]` - Reset streak (admin only)

### 10. Card API
Layanan FastAPI/NiceGUI yang menghasilkan kartu profil bergaya Discord.

**Endpoint:**
- `GET /api/card.svg` - Mengembalikan kartu profil SVG
- `GET /` - Pengecekan kesehatan

**Fitur:**
- Data bot real-time dari Discord API
- Gambar fallback jika API gagal
- Desain kartu bergaya Discord
- Indikator status
- Tampilan status kustom

---

## Instalasi

### Prasyarat
- Python 3.10 atau lebih tinggi (disarankan 3.12+)
- Token Bot Discord
- API Key Groq (untuk fitur AI)
- Kredensial API Sightengine (untuk moderasi konten)
- Kredensial API Geometry Dash (untuk leaderboard GD)

### Petunjuk Pengaturan

1. **Clone repository**
   ```bash
   git clone https://github.com/AbinDai/Aika-Yokina-BinRoom-Mascot-Discord-Bot.git
   cd Aika-Yokina-BinRoom-Mascot-Discord-Bot
   ```

2. **Buat virtual environment**
   ```bash
   python -m venv .venv
   # Di Windows:
   .venv\Scripts\activate
   # Di Unix/macOS:
   source .venv/bin/activate
   ```

3. **Install dependensi**
   ```bash
   pip install -r requirements.txt
   ```

4. **Konfigurasi variabel environment**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` dan isi nilai yang diperlukan (lihat bagian Konfigurasi)

5. **Jalankan bot**
   ```bash
   python bot.py
   ```

---

## Konfigurasi

### Variabel Environment

Edit file `.env` dengan variabel berikut:

#### Kredensial Bot
```env
TOKEN_BOT=token_bot_discord_anda
BINROOM=904972136328888340
CHANNEL_LOGGING=932191307789656064
CHANNEL_SAMBUTAN=904973494813614141
AIKA_CHANNEL_ID=1540785170335006833
CHANNEL_RANJAU=904973494813614141
```

#### Konfigurasi AI
```env
GROQ_API_KEY=api_key_groq_anda
```

#### Moderasi Konten
```env
SIGHTENGINE_USER=user_id_sightengine_anda
SIGHTENGINE_SECRET=secret_sightengine_anda
```

#### OAuth2 (Opsional)
```env
DISCORD_CLIENT_ID=client_id_anda
DISCORD_CLIENT_SECRET=client_secret_anda
DISCORD_REDIRECT_URL=url_redirect_anda
SESSION_SECRET_KEY=secret_session_anda
```

#### Leaderboard Geometry Dash
```env
HASH_GJP2_BOT=hash_gjp2_anda
BOOMLINGS_SECRET=secret_boomlings_anda
```

#### Card API (Opsional)
```env
CARD_PORT=16426
ENABLE_CARD_API=true
```

### File Konfigurasi (config.py)

Bot menggunakan Pydantic Settings untuk konfigurasi yang aman secara tipe. Pengaturan utama meliputi:

- Kredensial bot dan ID
- ID channel
- Skema warna (warna embed)
- Pengaturan AI (cooldown, batas, batas token)
- Jalur database
- Link eksternal (gambar, ikon)

---

## Arsitektur

### Struktur Bot

Bot mengikuti arsitektur modular menggunakan sistem Cog Discord.py:

1. **Titik Masuk Utama** (`bot.py`)
   - Menginisialisasi bot dengan intents
   - Memuat semua cog secara otomatis
   - Mengatur database
   - Mengelola subprocess Card API
   - Memblokir DM dari non-owner

2. **Konfigurasi** (`config.py`)
   - Pengaturan Pydantic terpusat
   - Pemuatan variabel environment yang aman secara tipe
   - Validasi dan default

3. **Database** (`database.py`)
   - SQLite dengan aiosqlite untuk operasi async
   - Auto-migrasi dari JSON
   - Context manager untuk koneksi
   - Mode WAL untuk performa

4. **Cogs** (Ekstensi modular)
   - Setiap cog menangani set fitur tertentu
   - Dimuat otomatis dari direktori `cogs/`
   - Dapat di-reload secara dinamis

### Arsitektur Async

Bot sepenuhnya asinkron:
- Semua operasi database menggunakan aiosqlite
- Request HTTP menggunakan aiohttp
- Panggilan API AI dijalankan di thread executor
- Tidak ada operasi blocking di event handler

### Manajemen State

- Memori chat: Dict in-memory dengan penyimpanan DB berkala
- Pembatasan rate: Algoritma token bucket
- Konteks channel: Buffer berputar
- Statistik: Pelacakan berbasis sesi

---

## Deskripsi Modul

### Modul Inti

#### `bot.py`
Inisialisasi bot utama dan manajemen siklus hidup.

**Fungsi Utama:**
- `load_cogs()` - Menemukan dan memuat semua cog secara otomatis
- `start_bot()` - Urutan startup bot
- `start_card_api()` - Menghasilkan subprocess Card API
- `on_ready()` - Tugas pasca-inisialisasi

#### `config.py`
Konfigurasi terpusat menggunakan Pydantic Settings.

**Kelas:**
- `Pengaturan` - Kelas pengaturan utama dengan validasi

**Properti:**
- `jalur_database_terselesaikan` - Jalur database yang terselesaikan
- `direktori_utama` - Direktori root proyek
- `jalur_env` - Jalur file .env

#### `database.py`
Operasi database dan migrasi.

**Fungsi Utama:**
- `init_db()` - Inisialisasi skema dan migrasi
- `auto_migrate_from_json()` - Migrasi JSON ke SQLite
- `get_connection()` - Context manager async untuk koneksi DB

**Tabel:**
- `aika_lore` - Lore karakter
- `user_chats` - Riwayat percakapan AI
- `gd_players` - Statistik player Geometry Dash
- `downtime_history` - Catatan downtime bot
- `daily_stats` - Statistik harian server
- `vc_durations` - Pelacakan durasi voice channel
- `binroom_memberships` - Data kartu keanggotaan
- `streak_member` - Pelacakan streak harian

#### `card_api.py`
Layanan FastAPI/NiceGUI untuk pembuatan kartu SVG.

**Endpoint:**
- `/api/card.svg` - Kartu profil bergaya Discord
- `/` - Pengecekan kesehatan

**Fitur:**
- Integrasi API Discord real-time
- Encoding gambar base64
- Gambar fallback
- Pemetaan warna status

### Modul Chatbot AI (`cogs/aika_chatbot_ai/`)

#### `ai_chatbot.py`
Logika inti chatbot AI.

**Kelas:** `AIPersona`

**Metode Utama:**
- `buka_memori_chat()` - Muat riwayat percakapan dari DB
- `simpan_chat()` - Simpan percakapan ke DB
- `bikin_respon()` - Generate respon AI via API Groq
- `_eksekusi_regenerate()` - Regenerate respon terakhir
- `on_message()` - Tangani pesan masuk

**Fitur:**
- Multi-modal (teks + gambar)
- Kesadaran konteks
- Mode penalaran
- Pembatasan rate
- Optimisasi token

#### `commands.py`
Command pengguna terkait AI.

**Command:**
- `ai kuota` - Cek kuota dengan progress bar
- `ai statistik` - Statistik penggunaan
- `ai memory` - Status memori
- `ai memory-reset` - Reset memori dengan konfirmasi

#### `_persona.py`
Definisi persona Aika dan instruksi sistem.

**Fungsi:**
- `infokan_instruksi_sistem()` - Generate prompt sistem
- `muat_lore_cerita()` - Muat lore karakter

#### `_rate_limiter.py`
Pembatasan rate API untuk mencegah kehabisan kuota.

**Kelas:** `PembatasRate`

**Metode:**
- `cek_batas()` - Cek apakah request dalam batas
- `rekam_penggunaan()` - Catat penggunaan token

#### `_utils.py`
Fungsi utilitas untuk pemrosesan AI.

**Fungsi:**
- `ekstrak_teksnya_doang()` - Ekstrak teks dari konten
- `hapus_alur_berpikir()` - Hapus tag penalaran
- `ilangin_mention()` - Hapus mention
- `masukin_ke_component_v2()` - Format sebagai Components v2
- `proses_gambar()` - Proses lampiran gambar
- `sanitasi_matematika()` - Sanitasi math LaTeX

#### `_views.py`
Komponen UI untuk interaksi AI.

**Kelas:**
- `HapusIngatan` - View konfirmasi reset memori
- `buat_ulang_konteks_standalone()` - Menu konteks regenerate

### Modul Moderasi (`cogs/moderasi/`)

File cog individual untuk setiap aksi moderasi:
- `ban.py` - Ban pengguna
- `kick.py` - Kick pengguna
- `temp_ban.py` - Ban sementara
- `unban.py` - Unban pengguna
- `timeout.py` - Timeout pengguna
- `untimeout.py` - Hapus timeout
- `purge.py` - Penghapusan pesan massal
- `purge_user.py` - Hapus pesan pengguna
- `slowmode.py` - Atur slowmode
- `lock.py` - Kunci channel
- `unlock.py` - Buka kunci channel

### Leaderboard Geometry Dash (`cogs/binroom_gd_leaderboard/`)

#### `_cog.py`
Logika leaderboard utama.

**Kelas:** `BinrumLeaderboard`

**Metode Utama:**
- `refresh_data_only()` - Fetch data player dari API
- `update_tampilan_leaderboard()` - Update tampilan leaderboard
- `render_tampilan_leaderboard_lokal()` - Render dari DB lokal
- `update_otomatis()` - Tugas update harian (tengah malam WIB)

**Command:**
- `gd-leaderboard` - Lihat leaderboard
- `gd-leaderboard refresh` - Update manual
- `gd-leaderboard rebuild` - Render ulang lokal
- `gd-leaderboard daftarkan` - Daftarkan player
- `gd-leaderboard hapus-player` - Hapus player

#### `_models.py`
Model data untuk player GD.

**Kelas:** `GDPlayer`

#### `_utils.py`
Utilitas interaksi API.

**Fungsi:**
- `cari_profil_gd()` - Cari profil player
- `baca_data_tunggal_player_async()` - Fetch statistik player tunggal
- `load_daftar_player_async()` - Muat daftar player dari DB
- `simpan_daftar_player_async()` - Simpan daftar player ke DB
- `buat_embed_gd()` - Buat embed bergaya GD

#### `views/`
Komponen UI untuk leaderboard:
- `_admin.py` - View admin
- `_categories.py` - Seleksi kategori
- `_registration.py` - UI pendaftaran

### Kartu Keanggotaan (`cogs/binroom_modules/binroom_member_id/`)

#### `cog.py`
Pembuatan kartu keanggotaan.

**Kelas:** `BinroomID`

**Command:**
- `membership [@user]` - Generate kartu
- `membership custom-name <name>` - Atur nama kustom
- `membership reset-name` - Reset nama

**Fitur:**
- Deteksi jenis member (Owner, Admin, Member)
- Kalkulasi urutan bergabung
- Format tanggal Indonesia
- Generasi kode QR

#### `_card_generator.py`
Generasi gambar kartu menggunakan Pillow.

**Fungsi:** `bikin_kartu_member()`

**Fitur:**
- Generasi kartu berbasis template
- Overlay avatar
- Rendering teks
- Integrasi kode QR
- Output siap cetak

### Honeypot (`cogs/binroom_modules/honeypot.py`)

**Kelas:** `Honeypot`

**Event Handler:** `on_message`

**Aksi:**
- Hapus pesan dari channel ranjau
- Timeout pelanggar (28 hari)
- Catat insiden
- Penanganan error izin

### Command Inti (`cogs/aika_core/`)

Command utilitas dan informasional:
- `about.py` - Tentang Aika
- `clear_cache.py` - Bersihkan cache bot (owner only)
- `downtime_tracker.py` - Lacak downtime bot
- `eval.py` - Eksekusi kode Python (owner only)
- `fastfetch.py` - Tampilan informasi sistem
- `help.py` - Menu bantuan
- `info.py` - Informasi bot
- `on_off.py` - Restart/shutdown (owner only)
- `pingg.py` - Cek latensi
- `source_code.py` - Link source code
- `system.py` - Penggunaan sumber daya sistem
- `terminal.py` - Output bergaya terminal
- `uptime.py` - Uptime dan riwayat downtime
- `version.py` - Informasi versi

### Command Utilitas (`cogs/aika_utility_commands/`)

Utilitas terkait server dan Discord:
- `category_info.py` - Informasi kategori
- `channel_info.py` - Informasi channel
- `emoji.py` - Penampil emoji
- `frame.py` - Penampil frame avatar
- `new_snipe.py` - Penampil pesan yang dihapus
- `pfp.py` - Penampil foto profil
- `role_info.py` - Informasi role
- `server_info.py` - Informasi server
- `sticker.py` - Penampil stiker
- `thread_info.py` - Informasi thread
- `user_info.py` - Informasi pengguna
- `vc_stats.py` - Statistik voice channel

### Informasi Server (`cogs/binroom_infos/`)

Mengelola channel informasi dan penugasan role:
- `edit_embed.py` - Edit pesan embed
- `edit_inforole.py` - Edit role info
- `force_edit_infoserver.py` - Force edit info server
- `info_channel.py` - Informasi channel
- `info_role.py` - Informasi role
- `info_server.py` - Informasi server
- `role_gaming.py` - Penugasan role gaming
- `role_hobi.py` - Penugasan role hobi
- `role_pewarna_nickname.py` - Role warna nickname
- `role_ping.py` - Role notifikasi ping
- `role_pulau_asal.py` - Role pulau asal
- `role_spesifik_gd.py` - Role spesifik GD
- `rule.py` - Tampilan aturan

### Modul Lainnya

- `custom_status.py` - Manajemen status kustom
- `leaderboard_central.py` - Logika leaderboard terpusat
- `binroom_modules/daily_stats.py` - Pelacakan statistik harian
- `binroom_modules/invite.py` - Pelacakan invite
- `binroom_modules/log.py` - Logging aktivitas
- `binroom_modules/member_streak.py` - Sistem streak

---

## Skema Database

### aika_lore
Menyimpan lore dan latar belakang karakter Aika.

```sql
CREATE TABLE aika_lore (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    original_illustrator TEXT,
    origin_story TEXT,
    contributors TEXT,  -- Array JSON
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

### user_chats
Menyimpan riwayat percakapan AI per pengguna.

```sql
CREATE TABLE user_chats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    role TEXT NOT NULL,  -- 'user', 'assistant', 'system'
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
-- Index pada user_id untuk pencarian lebih cepat
```

### gd_players
Menyimpan statistik player Geometry Dash.

```sql
CREATE TABLE gd_players (
    account_id_gd INTEGER PRIMARY KEY,
    nama_user_gd TEXT NOT NULL,
    player_id_gd INTEGER DEFAULT 0,
    id_user_discord INTEGER,
    stars INTEGER DEFAULT 0,
    moons INTEGER DEFAULT 0,
    diamonds INTEGER DEFAULT 0,
    secret_coins INTEGER DEFAULT 0,
    user_coins INTEGER DEFAULT 0,
    demons INTEGER DEFAULT 0,
    creator_points INTEGER DEFAULT 0,
    icon INTEGER DEFAULT 0,
    col1 INTEGER DEFAULT 0,
    col2 INTEGER DEFAULT 0,
    glow INTEGER DEFAULT 0,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
-- Index pada nama_user_gd dan id_user_discord
```

### downtime_history
Mencatat insiden downtime bot.

```sql
CREATE TABLE downtime_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    status TEXT NOT NULL,
    timestamp TEXT NOT NULL,
    alasan TEXT NOT NULL
)
```

### daily_stats
Penyimpanan key-value untuk statistik harian.

```sql
CREATE TABLE daily_stats (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL  -- Bisa string JSON untuk data kompleks
)
```

### vc_durations
Melacak durasi voice channel.

```sql
CREATE TABLE vc_durations (
    category TEXT NOT NULL,  -- 'status_vc', 'status_live', 'status_vc_kosong'
    target_id INTEGER NOT NULL,
    timestamp TEXT NOT NULL,
    PRIMARY KEY (category, target_id)
)
```

### binroom_memberships
Menyimpan data kartu keanggotaan.

```sql
CREATE TABLE binroom_memberships (
    user_id INTEGER PRIMARY KEY,
    custom_name TEXT,
    join_number INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

### streak_member
Melacak streak aktivitas harian.

```sql
CREATE TABLE streak_member (
    user_id INTEGER PRIMARY KEY,
    streak_skrg INTEGER DEFAULT 0,  -- Streak saat ini
    streak_terlama INTEGER DEFAULT 0,  -- Streak terpanjang
    mulai_skrg TEXT,  -- Mulai streak saat ini
    terakhir_aktif TEXT,  -- Aktivitas terakhir
    mulai_terlama TEXT,  -- Mulai streak terpanjang
    selesai_terlama TEXT  -- Selesai streak terpanjang
)
```

---

## Integrasi API

### API Groq
Digunakan untuk fungsionalitas chatbot AI.

**Model:** `qwen/qwen3.8-27b`

**Batas Rate:**
- 28 request/menit
- 950 request/hari
- 7500 token/menit
- 190.000 token/hari

**Fitur:**
- Completion teks
- Pemrosesan gambar (multimodal)
- Mode penalaran
- Respon suhu rendah (0.2)

### API Geometry Dash
Digunakan untuk leaderboard GD.

**Endpoint:**
- Pencarian profil
- Statistik player
- Data ikon

**Autentikasi:**
- Hash GJP2
- Secret Boomlings

### API Discord
Fungsionalitas inti bot.

**Intents:**
- Semua intents diaktifkan
- Konten pesan
- Member
- Guilds

**Fitur:**
- Command slash
- Components v2
- Webhooks
- OAuth2 (opsional)

### API Sightengine
Moderasi konten (saat ini deprecated di v3.3.0).

**Fitur:**
- Moderasi teks
- Moderasi gambar
- Deteksi NSFW

---

## Panduan Pengembangan

### Menambahkan Cog Baru

1. Buat file baru di `cogs/` atau subdirektori
2. Definisikan kelas yang mewarisi dari `commands.Cog`
3. Implementasikan fungsi `setup(bot)`
4. Bot akan memuat otomatis saat startup

Contoh:
```python
from discord.ext import commands

class MyCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command()
    async def mycommand(self, ctx):
        await ctx.send("Hello!")

async def setup(bot):
    await bot.add_cog(MyCog(bot))
```

### Operasi Database

Gunakan context manager yang disediakan:
```python
async with get_connection() as conn:
    await conn.execute("INSERT INTO table (...) VALUES (...)")
    await conn.commit()
```

### Akses Konfigurasi

Akses konfigurasi via `config.pengaturan`:
```python
from config import pengaturan

token = pengaturan.token_bot
channel_id = pengaturan.id_channel_aika
color = pengaturan.warna_aika
```

### Penanganan Error

Sebagian besar cog memiliki penangan error:
```python
@commands.command()
async def mycommand(self, ctx):
    # ...

@mycommand.error
async def mycommand_error(self, ctx, error):
    if isinstance(error, commands.MissingPermissions):
        await ctx.send("Anda tidak memiliki izin!", ephemeral=True)
```

### Praktik Terbaik Async

- Selalu gunakan `async/await` untuk operasi I/O
- Gunakan `asyncio.to_thread()` untuk kerja CPU-bound
- Hindari operasi blocking di event handler
- Gunakan semaphore untuk panggilan API konkuren

### Pengujian

Uji command secara manual di Discord sebelum deployment:
1. Jalankan bot secara lokal
2. Bergabung ke server tes
3. Uji setiap command
4. Periksa penanganan error
5. Verifikasi operasi database

### Gaya Kode

- Ikuti PEP 8
- Gunakan snake_case untuk variabel dan fungsi
- Gunakan kebab-case untuk nama command
- Tambahkan docstring untuk fungsi
- Type hints di mana sesuai

---

## Pemecahan Masalah

### Bot Tidak Mau Start

**Masalah:** Bot gagal start dengan error token

**Solusi:**
1. Periksa file `.env` ada
2. Verifikasi `TOKEN_BOT` diatur dengan benar
3. Pastikan token tidak dicabut
4. Periksa izin file

### Error Database

**Masalah:** Database SQLite terkunci atau rusak

**Solusi:**
1. Periksa apakah direktori `data/` ada
2. Verifikasi izin tulis
3. Hapus database yang rusak (data akan hilang)
4. Bot akan membuat ulang saat startup berikutnya

### AI Tidak Merespons

**Masalah:** Chatbot AI tidak merespons

**Solusi:**
1. Periksa `GROQ_API_KEY` diatur
2. Verifikasi API key tidak dicabut
3. Cek batas rate dengan `ak!ai kuota`
4. Pastikan ID channel benar
5. Periksa bot memiliki intent konten pesan

### Cog Tidak Mau Load

**Masalah:** Cog gagal dimuat saat startup

**Solusi:**
1. Periksa error sintaks di file cog
2. Verifikasi semua import benar
3. Periksa cog mengikuti struktur yang benar
4. Lihat output error di konsol

### Card API Tidak Berfungsi

**Masalah:** Kartu SVG tidak dapat diakses

**Solusi:**
1. Periksa `ENABLE_CARD_API=true` di `.env`
2. Verifikasi port tidak digunakan
3. Periksa pengaturan firewall
4. Pastikan dependensi terinstall

### Masalah Memori

**Masalah:** Bot menggunakan terlalu banyak memori

**Solusi:**
1. Kurangi jendela konteks AI
2. Bersihkan cache dengan command owner
3. Restart bot secara berkala
4. Periksa kebocoran memori di kode kustom

### Pembatasan Rate

**Masalah:** Menabrak batas rate API Discord

**Solusi:**
1. Tambahkan cooldown ke command
2. Gunakan bucket command
3. Implementasikan logika retry
4. Kurangi frekuensi command

---

## Riwayat Versi

Lihat [changelog.md](changelog.md) untuk riwayat versi detail.

### Versi Terbaru
- **v3.3.1** (16 Okt 2026) - Perbaikan bug
- **v3.3.0** (14 Okt 2026) - Fitur dan perbaikan besar
- **v3.2.1** (3 Okt 2026) - Perbaikan bug
- **v3.2.0** - Perbaikan UI dan reorganisasi command
- **v3.1.0** (1 Okt 2026) - Sistem streak dan command utilitas

---

## Lisensi

MIT License - Lihat [LICENSE](LICENSE) untuk detail.

## Kredit

- **Pengembang:** Bindai Tsumugi (@arumugi_4405)
- **Desain Karakter:** Usaha kolaboratif member BinRoom
- **Hosting:** Wispbyte (tier gratis)

## Dukungan

Untuk masalah atau pertanyaan:
- GitHub Issues: [Repository](https://github.com/AbinDai/Aika-Yokina-BinRoom-Mascot-Discord-Bot)
- Server Discord: BinRoom

---

*Dokumentasi dibuat untuk Bot Aika Yokina v3.3.1*
