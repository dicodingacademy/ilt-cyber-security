# ILT Cyber Security — Hands-on Demo

## Pengantar

Repository ini menjadi pintu masuk untuk semua hands-on demo pada kegiatan ILT (Instructor-Led Training) Cyber Security.
Setiap sesi ILT punya folder sendiri yang berisi guidebook demo. `README.md` di setiap folder menjadi pintu masuk ke guidebook sesi tersebut.

Guidebook adalah panduan langkah demi langkah yang diikuti instruktur saat live demo: persiapan lab, perintah yang dijalankan, hasil yang diharapkan, dan poin diskusi untuk peserta.

## Daftar Hands-on Demo

| ILT | Topik | Guidebook | Status |
|-----|-------|-----------|--------|
| 1 | Fondasi Cyber Security: Berpikir seperti Analis | – | Belum dibuat |
| 2 | Jaringan dan Web Server | – | Belum dibuat |
| 3 | Linux untuk Keamanan: Shell Script dan SSH | [ilt-03-linux-shell-script-ssh](ilt-03-linux-shell-script-ssh/README.md) | Draft |
| 4 | Fundamental Keamanan Jaringan | – | Belum dibuat |
| 5 | Cyber Security Analyst: Aset, Risiko, Insiden, dan Operasi | – | Belum dibuat |
| 6 | Capstone: Security Assessment & Hardening Engagement | – | Belum dibuat |

> Setelah folder ILT dibuat, ganti tanda `–` dengan tautan ke `README.md` di folder tersebut. Status: **Belum dibuat** → **Draft** → **Siap** (guidebook selesai dan lab sudah diuji).

## Cara Memakai Repository Ini

1. Clone repository ini.
2. Buka folder ILT yang akan dibawakan, misalnya `ilt-03-linux-shell-script-ssh/`.
3. Baca `README.md` di folder itu untuk melihat daftar guidebook dan urutannya.
4. Siapkan lab sesuai guidebook persiapan sebelum sesi dimulai.
5. Saat sesi berlangsung, ikuti guidebook demo secara berurutan.

## Prerequisite Umum

Kebutuhan khusus setiap demo tercantum di guidebook masing-masing. Secara umum, siapkan:

- Visual Studio Code atau editor Markdown lain
- Git
- VM (VirtualBox, VMware, atau Multipass), VPS, atau Docker, untuk menjalankan lab yang terisolasi
- Google Chrome (atau browser berbasis Chromium lain) beserta DevTools
- Burp Suite Community Edition atau OWASP ZAP, untuk demo keamanan aplikasi web

## Aturan Keamanan Lab

Materi di repository ini hanya untuk tujuan edukasi.

- Jalankan setiap demo di VM, container, atau VPS milik sendiri yang terisolasi.
- Jangan arahkan tools atau teknik dari demo ke sistem yang bukan milik Anda atau tanpa izin tertulis.
- Jangan simpan kredensial asli, token, atau data pribadi di repository ini. Gunakan `.env.example` untuk contoh konfigurasi.
- Kembalikan lab ke snapshot atau matikan setelah sesi selesai.

## Struktur Folder

```
.
├── README.md                     # Halaman ini: daftar demo dan panduan umum
└── ilt-<nomor-dua-digit>-<topik>/
    ├── README.md                 # Pintu masuk sesi: daftar guidebook, urutan, checklist instruktur
    ├── 01-<nama-panduan>.md      # Guidebook, diberi nomor sesuai urutan pemakaian
    ├── 02-<nama-panduan>.md
    ├── assets/                   # (Opsional) Screenshot dan diagram yang dirujuk di guidebook
    └── lab/                      # (Opsional) Berkas pendukung lab, misalnya docker-compose.yml
```

Untuk menambah demo baru, buat folder dengan pola `ilt-<nomor-dua-digit>-<topik-kebab-case>`, tulis `README.md` dan guidebook bernomor di dalamnya, lalu tambahkan barisnya di tabel **Daftar Hands-on Demo**.
