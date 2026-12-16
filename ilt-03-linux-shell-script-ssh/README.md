# Demo ILT 3: Linux untuk Keamanan, Shell Script dan SSH

Folder ini berisi panduan demo untuk ILT 3 Learning Path Cyber Security. Ada dua demo yang dibawakan instruktur selama sesi:

| Demo | Topik | Slide | Durasi |
| ----- | ----- | ----- | ----- |
| Demo 1 | Script pembaca log login gagal | 24 dan 25 | sekitar 13 menit |
| Demo 2 | Hardening SSH server | 38 dan 39 | sekitar 27 menit |

Server latihan: Ubuntu Server 24.04 LTS. Server bisa berupa VM, LXD container, atau VPS yang bisa dijangkau dari laptop instruktur.

## Isi panduan

| Berkas | Isi | Kapan dipakai |
| ----- | ----- | ----- |
| [`01-persiapan-server.md`](01-persiapan-server.md) | Menyiapkan user, SSH server, alamat IP, dan login password | Sebelum sesi |
| [`02-demo-1-script-log.md`](02-demo-1-script-log.md) | Langkah lengkap script pembaca log login gagal | Saat sesi, di bagian 02 slide |
| [`03-demo-2-hardening-ssh.md`](03-demo-2-hardening-ssh.md) | Langkah lengkap hardening SSH server | Saat sesi, di bagian 03 slide |

Struktur folder:

```text
ilt-03-linux-shell-script-ssh/
├── README.md
├── 01-persiapan-server.md
├── 02-demo-1-script-log.md
└── 03-demo-2-hardening-ssh.md
```

Kerjakan berurutan dari `01` sampai `03`. Demo 2 memakai script `audit-login.sh` dari Demo 1.

## Checklist instruktur

Salin checklist ini ke issue baru setiap kali kamu gladi atau membawakan sesi, lalu centang satu per satu. Langkah Demo 1 dan Demo 2 sama dengan yang tampil di slide.

### Sebelum sesi

Panduan: [`01-persiapan-server.md`](01-persiapan-server.md)

- [ ] Server Ubuntu Server 24.04 LTS menyala dan bisa dijangkau dari laptop
- [ ] User `analis` ada dan masuk group `sudo` serta `adm`
- [ ] User `magang` sudah dibuat
- [ ] `openssh-server` dan `rsyslog` terpasang, dan `/var/log/auth.log` ada
- [ ] Alamat IP server sudah dicatat di variabel `SERVER` pada Terminal B
- [ ] `sudo sshd -T | grep passwordauthentication` menampilkan `yes`
- [ ] Snapshot server sudah dibuat
- [ ] Tautan guidebook sudah dipasang di slide 24 dan 38
- [ ] Rekaman atau screenshot gladi siap sebagai cadangan kalau demo gagal

### Demo 1: Membuat script pembaca log login gagal (slide 24 dan 25)

Panduan: [`02-demo-1-script-log.md`](02-demo-1-script-log.md)

- [ ] Hitung semua login gagal: `grep` dan `wc -l` dengan pipe
- [ ] Kelompokkan per alamat IP: urutkan dari yang paling sering gagal
- [ ] Tambah batas dan function: hanya tampilkan IP yang mencapai batas gagal
- [ ] Hasil 0 belum tentu aman: jalankan script pada log setelah login password dimatikan

### Demo 2: Hardening SSH server (slide 38 dan 39)

Panduan: [`03-demo-2-hardening-ssh.md`](03-demo-2-hardening-ssh.md)

- [ ] Kondisi awal: login dengan password masih bisa
- [ ] Pasang fail2ban: salah password sampai IP diblokir
- [ ] Ubah `sshd_config`: pasang key, lalu ubah empat baris penting
- [ ] Verifikasi: uji dari klien, baca log, jalankan script audit

### Setelah sesi

- [ ] Blokir fail2ban untuk IP laptop sudah dibuka
- [ ] Server dikembalikan ke snapshot, atau Langkah 5 di `03-demo-2-hardening-ssh.md` sudah dijalankan
