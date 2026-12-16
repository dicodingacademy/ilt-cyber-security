# Demo 2: Hardening SSH Server

**ILT 3 Linux untuk Keamanan: Shell Script dan SSH**

Server latihan: Ubuntu Server 24.04 LTS

> Alamat IP, fingerprint, dan isi log di panduan ini adalah contoh. Ganti IP dengan milik server dan laptop masing-masing.

| Info | Keterangan |
| ----- | ----- |
| Slide | 38 (Hardening SSH server) dan 39 (Membuktikan konfigurasi dari sisi klien) |
| Durasi | sekitar 27 menit (slide 38: Langkah 1 sampai 3, 18 menit; slide 39: Langkah 4 sampai 4b, 9 menit) |
| Terminal | Terminal A dan Terminal B (pembagiannya ada di `01-persiapan-server.md`). Perhatikan label di setiap blok perintah. |
| Prasyarat | `01-persiapan-server.md` selesai. Langkah 4a dan 4b memakai script `audit-login.sh` dari `02-demo-1-script-log.md`. |

Tujuan demo: siswa melihat cara mengonfigurasikan SSH server agar hanya menerima login dengan key dan menolak login root, membatasi percobaan login dengan fail2ban, lalu membuktikan setiap pengaturan dari sisi klien dan dari log.

## Langkah 1: Kondisi awal

Tujuan langkah ini: membuktikan login dengan password masih bisa dan mengenali fingerprint server.

**Terminal B (Klien):**

```sh
ssh analis@$SERVER
```

Contoh hasil:

```text
The authenticity of host '192.168.56.10 (192.168.56.10)' can't be established.
ED25519 key fingerprint is SHA256:4fQx...k9Zc.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Sebelum menjawab, lihat fingerprint asli server:

**Terminal A (Server):**

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Contoh hasil:

```text
256 SHA256:4fQx...k9Zc root@lab (ED25519)
```

Kalau fingerprint-nya sama, jawab `yes` di Terminal B, lalu masukkan password `analis`. Setelah berhasil masuk, keluar dengan `exit`.

Lihat pengaturan SSH yang sedang aktif:

**Terminal A (Server):**

```sh
sudo sshd -T | grep -E "^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) "
```

Hasil yang diharapkan:

```text
port 22
permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication yes
kbdinteractiveauthentication no
```

`passwordauthentication yes` artinya login dengan password masih diterima.

## Langkah 2: Pasang fail2ban

Tujuan langkah ini: IP yang terlalu sering salah password diblokir sementara.

**Terminal A (Server):**

```sh
sudo apt install -y fail2ban
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[sshd]
enabled  = true
port     = ssh
maxretry = 4
findtime = 10m
bantime  = 10m
EOF
sudo fail2ban-client -t
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

Hasil yang diharapkan (diringkas):

```text
OK: configuration test is successful
Status for the jail: sshd
|- Filter
|  |- Currently failed:	0
|  `- Total failed:	0
`- Actions
   |- Currently banned:	0
   `- Banned IP list:
```

`port = ssh` artinya port 22. Boleh ada baris `WARNING` sebelum baris `OK`; itu tidak masalah.

**Coba tebak:** Dengan `maxretry = 4`, setelah berapa kali salah password IP laptop diblokir?

Jawaban: Setelah 4 kali gagal dalam 10 menit. IP diblokir selama 10 menit.

Login dengan password yang **salah** sampai 4 kali. Satu koneksi memberi 3 kesempatan; kalau koneksi terputus, jalankan lagi perintahnya.

**Terminal B (Klien):**

```sh
ssh analis@$SERVER
```

Setelah 4 kali gagal, coba sekali lagi:

**Terminal B (Klien):**

```sh
ssh analis@$SERVER
```

Hasil yang diharapkan:

```text
ssh: connect to host 192.168.56.10 port 22: Connection refused
```

**Terminal A (Server):**

```sh
sudo fail2ban-client status sshd
```

Hasil yang diharapkan (bagian akhir):

```text
   |- Currently banned:	1
   `- Banned IP list:	192.168.56.1
```

IP di `Banned IP list` adalah IP laptop. Buka blokirnya supaya demo bisa lanjut (ganti IP-nya):

**Terminal A (Server):**

```sh
sudo fail2ban-client set sshd unbanip 192.168.56.1
```

Hasil yang diharapkan:

```text
1
```

## Langkah 3: Pasang key dan ubah sshd_config

Tujuan langkah ini: server hanya menerima login dengan key dan menolak root. Port pindah ke 2222 (opsional).

### 3a. Buat key dan pasang di server

**Terminal B (Klien):**

```sh
ssh-keygen -t ed25519 -C "analis@laptop"
```

Tekan Enter untuk lokasi bawaan, lalu isi passphrase. Hasilnya dua berkas: `~/.ssh/id_ed25519` (private key) dan `~/.ssh/id_ed25519.pub` (public key).

**Terminal B (Klien):**

```sh
ssh-copy-id analis@$SERVER
```

Hasil yang diharapkan (baris akhir):

```text
Number of key(s) added: 1
```

Login lagi. Yang ditanyakan sekarang passphrase key. Password akun tidak ditanyakan.

**Terminal B (Klien):**

```sh
ssh analis@$SERVER
```

Setelah masuk, jalankan perintah berikut di sesi SSH tersebut:

**Terminal B (Klien):**

```sh
ls -ld ~ ~/.ssh ~/.ssh/authorized_keys
exit
```

Contoh hasil:

```text
drwxr-x--- 5 analis analis 4096 Dec  9 09:20 /home/analis
drwx------ 2 analis analis 4096 Dec  9 09:20 /home/analis/.ssh
-rw------- 1 analis analis   95 Dec  9 09:20 /home/analis/.ssh/authorized_keys
```

> SSH menolak key kalau folder home, `~/.ssh`, atau `authorized_keys` bisa ditulis user lain.

### 3b. Matikan login password dan login root

Cadangkan konfigurasi, lalu periksa folder `sshd_config.d`. Berkas di folder ini dibaca lebih dahulu, dan nilai yang terbaca pertama itulah yang dipakai.

**Terminal A (Server):**

```sh
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo grep -rnE "PasswordAuthentication|PermitRootLogin|KbdInteractiveAuthentication" /etc/ssh/sshd_config.d/
```

Kalau tidak ada hasil, lanjut. Kalau ada baris bernilai `yes`, ubah menjadi `no` di berkas tersebut.

**Terminal A (Server):**

```sh
sudo nano /etc/ssh/sshd_config
```

Cari baris berikut (Ctrl+W untuk mencari), hapus tanda `#` di depannya, lalu ubah nilainya. Simpan dengan Ctrl+O lalu Enter, keluar dengan Ctrl+X.

**Isi berkas:**

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

**Terminal A (Server):**

```sh
sudo sshd -t
sudo systemctl restart ssh
```

`sudo sshd -t` yang berhasil tidak menampilkan apa pun. Kalau ada pesan, perbaiki baris yang disebut sebelum restart.

Uji dari Terminal B baru. Biarkan sesi lain tetap terbuka:

**Terminal B (Klien):**

```sh
ssh analis@$SERVER
```

Masuk dengan key berarti berhasil. Keluar dengan `exit`.

### 3c. Pindah ke port 2222 (opsional)

Cek firewall lebih dahulu:

**Terminal A (Server):**

```sh
sudo ufw status
```

Kalau hasilnya `Status: active`, izinkan port baru. Kalau `Status: inactive`, lewati perintah ini.

**Terminal A (Server):**

```sh
sudo ufw allow 2222/tcp
```

Buka lagi `sshd_config`, hapus `#` di depan `Port 22`, lalu ubah menjadi `Port 2222`.

**Terminal A (Server):**

```sh
sudo nano /etc/ssh/sshd_config
```

**Isi berkas:**

```text
Port 2222
```

Arahkan fail2ban ke port baru, lalu terapkan semua perubahan:

**Terminal A (Server):**

```sh
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[sshd]
enabled  = true
port     = 2222
maxretry = 4
findtime = 10m
bantime  = 10m
EOF
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart fail2ban
sudo ss -tlnp | grep 2222
```

Contoh hasil:

```text
LISTEN 0  4096   0.0.0.0:2222  0.0.0.0:*  users:(("sshd",...),("systemd",pid=1,...))
LISTEN 0  4096      [::]:2222     [::]:*  users:(("sshd",...),("systemd",pid=1,...))
```

> Ubuntu 24.04 menjalankan SSH lewat `ssh.socket`. Perubahan port baru berlaku setelah `daemon-reload` dan restart `ssh.socket`. Blokir fail2ban hanya berlaku di port yang ditulis di `jail.local`.

## Langkah 4: Verifikasi

Tujuan langkah ini: membuktikan setiap pengaturan dari sisi klien dan dari log.

Jalankan dari **Terminal B baru**. Kalau Langkah 3c dilewati, hapus `-p 2222` dan abaikan perintah kedua.

**Terminal B (Klien):**

```sh
ssh -p 2222 analis@$SERVER
```

Hasil yang diharapkan: masuk dengan key. Pertanyaan fingerprint muncul sekali lagi karena port berbeda. Fingerprint-nya sama, jawab `yes`. Keluar dengan `exit`.

**Terminal B (Klien):**

```sh
ssh analis@$SERVER
```

Hasil yang diharapkan: `Connection refused`, atau `Connection timed out` kalau firewall aktif.

**Terminal B (Klien):**

```sh
ssh -p 2222 -o PubkeyAuthentication=no analis@$SERVER
```

Hasil yang diharapkan: `analis@192.168.56.10: Permission denied (publickey).`

**Terminal B (Klien):**

```sh
ssh -p 2222 root@$SERVER
```

Hasil yang diharapkan: `root@192.168.56.10: Permission denied (publickey).`

**Terminal B (Klien):**

```sh
ssh -p 2222 magang@$SERVER
```

Hasil yang diharapkan: `magang@192.168.56.10: Permission denied (publickey).`

Cek pengaturan yang aktif dan jejaknya:

**Terminal A (Server):**

```sh
sudo sshd -T | grep -E "^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) "
```

Hasil yang diharapkan:

```text
port 2222
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

**Terminal A (Server):**

```sh
sudo journalctl -u ssh --since "10 min ago"
```

Contoh baris yang muncul:

```text
Accepted publickey for analis from 192.168.56.1 port 50122 ssh2: ED25519 SHA256:...
Connection closed by authenticating user analis 192.168.56.1 port 50130 [preauth]
Connection closed by authenticating user root 192.168.56.1 port 50140 [preauth]
Connection closed by authenticating user magang 192.168.56.1 port 50148 [preauth]
```

### 4a. Buktikan keterbatasan script audit

**Coba tebak:** Login password sudah dimatikan. Kalau ada yang login sebagai user yang tidak ada, apakah script audit menghitungnya?

Jawaban: Tidak, karena tidak ada baris `Failed password`.

Jalankan script dan catat hasilnya. IP laptop biasanya sudah muncul dari percobaan salah password di Langkah 2.

**Terminal A (Server):**

```sh
cd ~/audit
./audit-login.sh
```

Contoh hasil:

```text
IP dengan login gagal >= 3:
192.168.56.1 (4 kali)
```

Coba masuk dengan tiga user yang tidak ada:

**Terminal B (Klien):**

```sh
ssh -p 2222 admin@$SERVER
ssh -p 2222 oracle@$SERVER
ssh -p 2222 test@$SERVER
```

Lihat log lalu jalankan script lagi:

**Terminal A (Server):**

```sh
grep "Invalid user" /var/log/auth.log | tail -n 3
./audit-login.sh
```

Contoh hasil:

```text
... sshd[4120]: Invalid user admin from 192.168.56.1 port 50160
... sshd[4122]: Invalid user oracle from 192.168.56.1 port 50168
... sshd[4124]: Invalid user test from 192.168.56.1 port 50176
IP dengan login gagal >= 3:
192.168.56.1 (4 kali)
```

Log mencatat tiga percobaan baru, tetapi angka di script tidak berubah.

### 4b. Perbaiki script

**Terminal A (Server):**

```sh
nano audit-login.sh
```

Ubah baris `POLA` menjadi:

**Isi berkas:**

```text
POLA="Failed password|Invalid user"
```

**Terminal A (Server):**

```sh
./audit-login.sh
./audit-login.sh auth-setelah.log
```

Contoh hasil:

```text
IP dengan login gagal >= 3:
192.168.56.1 (7 kali)
IP dengan login gagal >= 3:
203.0.113.45 (4 kali)
```

> Angka untuk IP laptop bertambah 3. Saat login password masih aktif, satu percobaan dengan user yang tidak ada bisa tercatat dua kali (`Invalid user` dan `Failed password`). Baris `Connection closed by authenticating user root` juga belum terhitung. Untuk deteksi awal, ini sudah cukup.

## Langkah 5: Kembalikan ke kondisi awal (opsional)

Tujuan langkah ini: server siap dipakai demo berikutnya.

Cara paling cepat: kembalikan snapshot VM. Kalau tidak memakai snapshot, jalankan:

**Terminal A (Server):**

```sh
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo rm /etc/fail2ban/jail.local
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart fail2ban
```

> Kalau di Langkah 3b kamu mengubah berkas di `/etc/ssh/sshd_config.d/`, kembalikan juga nilainya menjadi `yes` sebelum restart. Setelah ini login password aktif lagi di port 22. Di Terminal B, hapus catatan port 2222 dengan `ssh-keygen -R "[$SERVER]:2222"` kalau tidak dipakai lagi.

## Jika ada masalah

| Gejala | Penyebab | Perbaikan |
| ----- | ----- | ----- |
| `Missing privilege separation directory: /run/sshd` saat `sudo sshd -t` | Layanan `ssh` belum berjalan sejak boot | `sudo systemctl start ssh`, lalu ulangi |
| Login password masih bisa setelah `PasswordAuthentication no` | Berkas di `/etc/ssh/sshd_config.d/` lebih dahulu menetapkan nilainya | Jalankan `sudo sshd -T` dan cari `passwordauthentication`. Ubah berkas yang menulis `yes`, lalu `sudo systemctl restart ssh` |
| SSH masih di port 22 setelah diganti | `ssh.socket` belum dimuat ulang | `sudo systemctl daemon-reload` lalu `sudo systemctl restart ssh.socket` |
| `Connection timed out` ke port 2222 | Firewall belum mengizinkan port baru | `sudo ufw allow 2222/tcp` |
| `Connection refused` padahal port sudah benar | IP laptop diblokir fail2ban | Di Terminal A: `sudo fail2ban-client status sshd`, lalu `sudo fail2ban-client set sshd unbanip <IP>` |
| `Permission denied (publickey)` untuk `analis` | Public key belum tersalin, atau permission `~/.ssh` salah | Di Terminal A: `chmod 700 ~/.ssh` dan `chmod 600 ~/.ssh/authorized_keys`. Kalau key belum ada, tempel isi `~/.ssh/id_ed25519.pub` dari laptop ke `~/.ssh/authorized_keys` |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | Permission private key terlalu longgar | Di Terminal B: `chmod 600 ~/.ssh/id_ed25519` |
| `REMOTE HOST IDENTIFICATION HAS CHANGED!` | VM diinstal ulang atau dikembalikan ke snapshot lain | Tanyakan penyebabnya ke admin. Di lab sendiri: `ssh-keygen -R "$SERVER"` dan `ssh-keygen -R "[$SERVER]:2222"` |
| `Failed to access socket path ... Is fail2ban running?` | fail2ban belum selesai menyala setelah restart | Tunggu beberapa detik, lalu ulangi `sudo fail2ban-client status sshd`. Kalau masih gagal, cek `sudo journalctl -u fail2ban -n 30` |
