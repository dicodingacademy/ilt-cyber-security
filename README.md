# ILT Cyber Security — Hands-on Demo

## Pengantar

Repository ini menjadi pintu masuk untuk semua hands-on demo pada kegiatan ILT (Instructor-Led Training) Cyber Security.
Setiap sesi ILT punya folder sendiri yang berisi guidebook demo.

Guidebook adalah panduan langkah demi langkah yang diikuti instruktur saat live demo: persiapan lab, perintah yang dijalankan, hasil yang diharapkan, dan poin diskusi untuk peserta.

## Daftar Hands-on Demo

| ILT | Topik | Guidebook | Status |
|-----|-------|-----------|--------|
| 1 | Fondasi Cyber Security: Berpikir seperti Analis | – | Belum dibuat |
| 2 | Jaringan dan Web Server | – | Belum dibuat |
| 3 | Linux untuk Keamanan: Shell Script dan SSH | – | Belum dibuat |
| 4 | Fundamental Keamanan Jaringan | – | Belum dibuat |
| 5 | Cyber Security Analyst: Aset, Risiko, Insiden, dan Operasi | – | Belum dibuat |
| 6 | Capstone: Security Assessment & Hardening Engagement | – | Belum dibuat |

> Setelah folder ILT dibuat, ganti tanda `–` dengan tautan ke `GUIDEBOOK.md`-nya. Status: **Belum dibuat** → **Draft** → **Siap** (guidebook selesai dan lab sudah diuji).

## Cara Memakai Repository Ini

1. Clone repository ini.
2. Buka folder ILT yang akan dibawakan, misalnya `ilt-03-linux-shell-script-ssh/`.
3. Baca `GUIDEBOOK.md` dan siapkan lab sebelum sesi dimulai.
4. Saat sesi berlangsung, ikuti langkah demo di guidebook secara berurutan.

## Prerequisite Umum

Kebutuhan khusus setiap demo tercantum di guidebook masing-masing. Secara umum, siapkan:

- Visual Studio Code atau editor Markdown lain
- Git
- Docker Desktop atau Docker Engine, untuk menjalankan lab yang terisolasi
- Google Chrome (atau browser berbasis Chromium lain) beserta DevTools
- Burp Suite Community Edition atau OWASP ZAP, untuk demo keamanan aplikasi web

## Aturan Keamanan Lab

Materi di repository ini hanya untuk tujuan edukasi.

- Jalankan setiap demo di lingkungan lokal atau container yang terisolasi.
- Jangan arahkan tools atau teknik dari demo ke sistem yang bukan milik Anda atau tanpa izin tertulis.
- Jangan simpan kredensial asli, token, atau data pribadi di repository ini. Gunakan `.env.example` untuk contoh konfigurasi.
- Matikan container lab setelah sesi selesai.

## Struktur Folder

```
.
├── README.md                     # Halaman ini: daftar demo dan panduan umum
└── ilt-<nomor-dua-digit>-<topik>/
    ├── GUIDEBOOK.md              # Panduan demo langkah demi langkah
    ├── assets/                   # Screenshot dan diagram yang dirujuk di guidebook
    └── lab/                      # (Opsional) Berkas pendukung lab, misalnya docker-compose.yml
```

Untuk menambah demo baru, buat folder dengan pola `ilt-<nomor-dua-digit>-<topik-kebab-case>`, tulis `GUIDEBOOK.md` di dalamnya, lalu tambahkan barisnya di tabel **Daftar Hands-on Demo**.
