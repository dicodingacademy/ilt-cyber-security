# Demo 1: Script Pembaca Log Login Gagal

**ILT 3 Linux untuk Keamanan: Shell Script dan SSH**

Server latihan: Ubuntu Server 24.04 LTS

> Alamat IP, fingerprint, dan isi log di panduan ini adalah contoh. Ganti IP dengan milik server dan laptop masing-masing.

| Info | Keterangan |
| ----- | ----- |
| Slide | 24 (Membuat script pembaca log login gagal) dan 25 (Hasil 0 belum tentu aman) |
| Durasi | sekitar 13 menit (slide 24: 11 menit, slide 25: 2 menit) |
| Terminal | Terminal A saja |
| Prasyarat | `01-persiapan-server.md` selesai |

Tujuan demo: siswa melihat cara membuat shell script yang menghitung percobaan login gagal per alamat IP, sekaligus memahami kenapa hasil kosong belum tentu berarti aman.

Script membaca berkas log contoh, sehingga hasilnya sama dengan slide.

## Langkah 1: Siapkan log contoh

Tujuan langkah ini: ada berkas log dengan isi yang sama seperti log di slide pembuka.

**Terminal A (Server):**

```sh
mkdir -p ~/audit
cd ~/audit
cat > auth-contoh.log <<'EOF'
2026-12-08T08:01:12.104221+07:00 lab sshd[2101]: Invalid user admin from 203.0.113.45 port 51522
2026-12-08T08:01:12.318507+07:00 lab sshd[2101]: Failed password for invalid user admin from 203.0.113.45 port 51522 ssh2
2026-12-08T08:01:15.902114+07:00 lab sshd[2103]: Failed password for root from 203.0.113.45 port 51530 ssh2
2026-12-08T08:01:19.447210+07:00 lab sshd[2103]: Failed password for root from 203.0.113.45 port 51530 ssh2
2026-12-08T08:02:40.120933+07:00 lab sshd[2110]: Failed password for invalid user oracle from 198.51.100.7 port 40212 ssh2
2026-12-08T08:02:44.615872+07:00 lab sshd[2112]: Failed password for invalid user test from 198.51.100.7 port 40220 ssh2
2026-12-08T08:05:03.271660+07:00 lab sshd[2120]: Accepted publickey for analis from 192.0.2.10 port 50112 ssh2
2026-12-08T08:07:58.880412+07:00 lab sshd[2131]: Failed password for root from 203.0.113.45 port 51644 ssh2
EOF
wc -l auth-contoh.log
```

Hasil yang diharapkan:

```text
8 auth-contoh.log
```

> `cat > berkas <<'EOF'` menulis semua baris sampai `EOF` ke dalam berkas. Tanda kutip pada `'EOF'` menjaga isinya tetap apa adanya. Format waktu di log ini sama dengan `/var/log/auth.log` di Ubuntu 24.04.

## Langkah 2: Versi 1, hitung semua login gagal

Tujuan langkah ini: script pertama berjalan dan menghitung baris `Failed password`.

**Terminal A (Server):**

```sh
cat > audit-login.sh <<'EOF'
#!/bin/bash
# Versi 1: menghitung semua login gagal
LOG_FILE="auth-contoh.log"

echo "Jumlah login gagal:"
grep "Failed password" "$LOG_FILE" | wc -l
EOF
chmod +x audit-login.sh
./audit-login.sh
```

Hasil yang diharapkan:

```text
Jumlah login gagal:
6
```

`grep` mengambil baris yang berisi `Failed password`. Pipe `|` mengirim hasilnya ke `wc -l` untuk dihitung.

## Langkah 3: Versi 2, kelompokkan per alamat IP

Tujuan langkah ini: terlihat IP mana yang paling sering gagal login.

**Terminal A (Server):**

```sh
cat > audit-login.sh <<'EOF'
#!/bin/bash
# Versi 2: menghitung login gagal per alamat IP
LOG_FILE="auth-contoh.log"

echo "Login gagal per IP:"
grep "Failed password" "$LOG_FILE" | grep -oE "from [0-9.]+" | awk '{print $2}' | sort | uniq -c | sort -rn
EOF
./audit-login.sh
```

Hasil yang diharapkan:

```text
Login gagal per IP:
      4 203.0.113.45
      2 198.51.100.7
```

| Bagian | Fungsinya |
| ----- | ----- |
| `grep "Failed password"` | Ambil baris login gagal |
| `grep -oE "from [0-9.]+"` | Ambil teks `from` beserta alamat IP-nya saja |
| `awk '{print $2}'` | Buang kata `from`, sisakan IP |
| `sort` | Urutkan supaya IP yang sama berdampingan |
| `uniq -c` | Hitung IP yang sama |
| `sort -rn` | Urutkan dari jumlah terbanyak |

## Langkah 4: Versi 3, batas jumlah gagal dan function

Tujuan langkah ini: script hanya menampilkan IP yang patut dicurigai dan bisa dipakai untuk berkas log apa pun.

**Coba tebak:** Dengan batas 3 kali gagal dan log contoh, IP mana yang muncul?

Jawaban: `203.0.113.45` dengan 4 kali gagal. IP `198.51.100.7` hanya gagal 2 kali, jadi belum mencapai batas.

**Terminal A (Server):**

```sh
cat > audit-login.sh <<'EOF'
#!/bin/bash
# Versi 3: menampilkan IP yang login gagalnya mencapai ambang batas
LOG_FILE="${1:-/var/log/auth.log}"
POLA="Failed password"
AMBANG=3

if [ ! -r "$LOG_FILE" ]; then
  echo "Berkas $LOG_FILE tidak ada atau tidak bisa dibaca."
  exit 1
fi

hitung_per_ip() {
  grep -E "$POLA" "$LOG_FILE" | grep -oE "from [0-9.]+" | awk '{print $2}' | sort | uniq -c | sort -rn
}

HASIL=$(hitung_per_ip | while read -r JUMLAH IP; do
  if [ "$JUMLAH" -ge "$AMBANG" ]; then
    echo "$IP ($JUMLAH kali)"
  fi
done)

echo "IP dengan login gagal >= $AMBANG:"
if [ -z "$HASIL" ]; then
  echo "(kosong)"
else
  echo "$HASIL"
fi
EOF
./audit-login.sh auth-contoh.log
```

Hasil yang diharapkan:

```text
IP dengan login gagal >= 3:
203.0.113.45 (4 kali)
```

| Bagian baru | Artinya |
| ----- | ----- |
| `"${1:-/var/log/auth.log}"` | Pakai argumen pertama. Kalau kosong, pakai `/var/log/auth.log` |
| `POLA="Failed password"` | Pola baris yang dihitung. Dipakai lagi di Demo 2 |
| `[ ! -r "$LOG_FILE" ]` | Terpenuhi kalau berkas tidak ada atau tidak bisa dibaca |
| `hitung_per_ip() { ... }` | Function berisi pipeline dari Versi 2 |
| `-ge` | Lebih dari atau sama dengan |
| `[ -z "$HASIL" ]` | Terpenuhi kalau hasilnya kosong |

Uji dengan input yang salah dan dengan log asli server:

**Terminal A (Server):**

```sh
./audit-login.sh tidak-ada.log
./audit-login.sh
```

Contoh hasil:

```text
Berkas tidak-ada.log tidak ada atau tidak bisa dibaca.
IP dengan login gagal >= 3:
(kosong)
```

> Tanpa argumen, script membaca `/var/log/auth.log`. User `analis` bisa membacanya tanpa `sudo` karena anggota group `adm`. Server yang baru dipasang biasanya belum punya IP yang mencurigakan, jadi hasilnya `(kosong)`.

## Langkah 5: Hasil 0 belum tentu aman

Tujuan langkah ini: melihat keterbatasan script saat login password sudah dimatikan.

Log berikut contoh percobaan masuk setelah server hanya menerima key. Bot masih mencoba enam kali.

**Terminal A (Server):**

```sh
cat > auth-setelah.log <<'EOF'
2026-12-09T09:12:01.201334+07:00 lab sshd[3201]: Invalid user admin from 203.0.113.45 port 52011
2026-12-09T09:12:01.733015+07:00 lab sshd[3201]: Connection closed by invalid user admin 203.0.113.45 port 52011 [preauth]
2026-12-09T09:12:04.118220+07:00 lab sshd[3203]: Invalid user oracle from 203.0.113.45 port 52019
2026-12-09T09:12:04.590417+07:00 lab sshd[3203]: Connection closed by invalid user oracle 203.0.113.45 port 52019 [preauth]
2026-12-09T09:12:07.004561+07:00 lab sshd[3205]: Invalid user test from 203.0.113.45 port 52027
2026-12-09T09:12:07.512908+07:00 lab sshd[3205]: Connection closed by invalid user test 203.0.113.45 port 52027 [preauth]
2026-12-09T09:12:10.338172+07:00 lab sshd[3207]: Invalid user ubuntu from 203.0.113.45 port 52035
2026-12-09T09:12:10.861045+07:00 lab sshd[3207]: Connection closed by invalid user ubuntu 203.0.113.45 port 52035 [preauth]
2026-12-09T09:12:13.702299+07:00 lab sshd[3209]: Connection closed by authenticating user root 203.0.113.45 port 52043 [preauth]
2026-12-09T09:12:16.945870+07:00 lab sshd[3211]: Connection closed by authenticating user root 203.0.113.45 port 52051 [preauth]
EOF
./audit-login.sh auth-setelah.log
```

Hasil yang diharapkan:

```text
IP dengan login gagal >= 3:
(kosong)
```

Hasilnya kosong karena tidak ada satu pun baris `Failed password`. Yang muncul adalah `Invalid user` dan `Connection closed ... [preauth]`. Script hanya menangkap pola yang dituliskan. Script ini diperbaiki di akhir Demo 2.

## Jika ada masalah

| Gejala | Penyebab | Perbaikan |
| ----- | ----- | ----- |
| `Permission denied` saat `./audit-login.sh` | Script belum punya izin eksekusi | `chmod +x audit-login.sh` |
| `Berkas /var/log/auth.log tidak ada atau tidak bisa dibaca.` | `analis` belum masuk group `adm`, belum login ulang, atau rsyslog belum terpasang | Cek dengan `groups analis` dan `ls -l /var/log/auth.log`. Setelah masuk group `adm`, logout lalu login lagi |
| Hasil tidak sama dengan contoh | Isi `auth-contoh.log` berbeda, misalnya ada baris yang terpotong saat ditempel | Ulangi Langkah 1, lalu pastikan `wc -l auth-contoh.log` menampilkan `8` |
