# Persiapan Server

**ILT 3 Linux untuk Keamanan: Shell Script dan SSH**

Server latihan: Ubuntu Server 24.04 LTS

> Alamat IP, fingerprint, dan isi log di panduan ini adalah contoh. Ganti IP dengan milik server dan laptop masing-masing.

Kerjakan panduan ini sebelum sesi dimulai. Demo 1 dan Demo 2 memakai server dan user yang sama. Langkah-langkahnya perlu sekitar 15 menit.

**Yang dibutuhkan:**

* Server Ubuntu Server 24.04 LTS di VM (VirtualBox, VMware, atau Multipass) atau VPS. Server harus bisa dijangkau dari laptop.
* Laptop dengan terminal Linux atau macOS. Perintah `ssh` sudah tersedia di keduanya.
* Koneksi internet di server untuk `apt install`.
* Fitur snapshot di VM atau container, supaya mudah kembali ke kondisi awal.

**Pembagian terminal:**

| Terminal | Peran | Dipakai untuk |
| ----- | ----- | ----- |
| A: Server | Konsol langsung ke server (layar VM atau konsol VPS), login sebagai `analis` | Demo 1, konfigurasi SSH dan fail2ban, membaca log |
| B: Klien | Terminal di laptop | Login SSH dan menguji hasil konfigurasi |

> Terminal A harus konsol langsung ke server, jangan sesi SSH. Kalau fail2ban memblokir IP laptop atau konfigurasi SSH salah, sesi SSH ikut putus. Konsol tetap bisa dipakai untuk memperbaikinya.

## Persiapan 1: Siapkan user

Tujuan langkah ini: server punya user `analis` (admin) dan `magang` (user biasa).

Saat instalasi Ubuntu Server, buat user pertama bernama `analis`. User pertama otomatis masuk group `sudo` dan `adm`. Cek group milik `analis` dengan:

**Terminal A (Server):**

```sh
groups analis
```

Hasil yang diharapkan (pastikan ada `sudo` dan `adm`):

```text
analis : analis adm cdrom sudo dip lxd
```

Buat user `magang`. Isi password-nya, lalu tekan Enter untuk pertanyaan lainnya.

**Terminal A (Server):**

```sh
sudo adduser magang
```

Pastikan user `magang` sudah dibuat:

**Terminal A (Server):**

```sh
id magang
```

Hasil yang diharapkan (angka uid dan gid boleh berbeda):

```text
uid=1001(magang) gid=1001(magang) groups=1001(magang),100(users)
```

`magang` hanya punya group miliknya sendiri, tanpa `sudo`, karena ia user biasa.

> Perintah `groups` tanpa nama user hanya menampilkan group milik user yang sedang login. Jadi `magang` tidak akan muncul di sana. Untuk memeriksa user lain, tulis namanya, misalnya `groups magang` atau `id magang`.

> Kalau user `analis` belum ada, jalankan `sudo adduser analis` dan `sudo usermod -aG sudo,adm analis`, lalu logout dan login lagi sebagai `analis`. Group baru berlaku setelah login ulang.

> Memakai LXD? `lxc exec <nama-container> -- bash` membuka shell sebagai `root`, sehingga `groups` hanya menampilkan `root`. Untuk Terminal A, masuk sebagai analis dengan `lxc exec <nama-container> -- su - analis`.

## Persiapan 2: Pasang SSH server dan rsyslog

Tujuan langkah ini: SSH server berjalan dan log autentikasi tersimpan di `/var/log/auth.log`.

**Terminal A (Server):**

```sh
sudo apt update
sudo apt install -y openssh-server rsyslog
ls -l /var/log/auth.log
```

Hasil yang diharapkan:

```text
-rw-r----- 1 syslog adm 18240 Dec  9 09:02 /var/log/auth.log
```

Yang penting: owner `syslog`, group `adm`, dan permission `rw-r-----`. Ukuran dan tanggal boleh berbeda.

## Persiapan 3: Catat alamat IP server

Tujuan langkah ini: Terminal B tahu alamat server yang dituju.

**Terminal A (Server):**

```sh
hostname -I
```

Contoh hasil:

```text
192.168.56.10
```

Simpan alamat pertama ke variabel di Terminal B. Ganti angkanya dengan IP server masing-masing.

**Terminal B (Klien):**

```sh
SERVER=192.168.56.10
echo $SERVER
```

> Jalankan ulang baris `SERVER=...` setiap kali membuka Terminal B baru.

## Persiapan 4: Pastikan login password menyala

Tujuan langkah ini: kondisi awal Demo 2 bisa ditunjukkan, yaitu login dengan password masih diterima.

**Terminal A (Server):**

```sh
sudo sshd -T | grep passwordauthentication
```

Hasil yang diharapkan:

```text
passwordauthentication yes
```

Kalau hasilnya `no`, cari berkas yang mematikannya, ubah nilainya menjadi `yes`, lalu restart SSH:

**Terminal A (Server):**

```sh
sudo grep -rn PasswordAuthentication /etc/ssh/sshd_config.d/
sudo nano /etc/ssh/sshd_config.d/<nama-berkas>.conf
sudo systemctl restart ssh
```

> Image cloud Ubuntu (LXD, Multipass, dan sebagian besar VPS) biasanya membawa `60-cloudimg-settings.conf` berisi `PasswordAuthentication no`.

Setelah semua langkah persiapan selesai, buat snapshot server supaya mudah kembali ke kondisi awal.

## Jika ada masalah

| Gejala | Penyebab | Perbaikan |
| ----- | ----- | ----- |
| `/var/log/auth.log` tidak ada | rsyslog belum terpasang | `sudo apt install -y rsyslog` lalu `sudo systemctl enable --now rsyslog` |
| `groups` tidak menampilkan `magang` | `groups` tanpa nama user hanya menampilkan group user yang sedang login | Periksa dengan `id magang` atau `groups magang` |
| `sudo` ditolak untuk `analis` | `analis` belum masuk group `sudo`, atau belum login ulang | Jalankan `sudo usermod -aG sudo,adm analis` dari akun admin lain, lalu logout dan login lagi |
| `apt install` gagal mengunduh paket | Server belum terhubung ke internet | Cek dengan `ping -c 3 ubuntu.com`. Di LXD, pastikan firewall laptop mengizinkan `lxdbr0` |
