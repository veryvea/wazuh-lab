# 🔧 Wazuh Server Installation — Install Wazuh di Ubuntu 22.04

> **Seri Lab:** Blue Team SOC Lab  
> **YouTube:** [▶️ Tonton Tutorial di YouTube](https://youtu.be/kq0tAFtOZcQ?si=8rhX3YKYN6ogYYEd)  
> **Kategori:** `SIEM, Wazuh, Ubuntu Server`

---

## 📋 Deskripsi

Lab ini menginstall **Wazuh** menggunakan metode **all-in-one** di Ubuntu 22.04 — menginstall Wazuh Indexer, Wazuh Server, dan Wazuh Dashboard sekaligus dalam satu mesin dengan satu script resmi dari Wazuh.

---

## 🎬 Video Tutorial

[![Wazuh Server Installation - Ubuntu 22.04](https://img.youtube.com/vi/kq0tAFtOZcQ/maxresdefault.jpg)](https://youtu.be/kq0tAFtOZcQ?si=8rhX3YKYN6ogYYEd)

> 📺 **[Tonton di YouTube → Wazuh Server Installation di Ubuntu 22.04](https://youtu.be/kq0tAFtOZcQ?si=8rhX3YKYN6ogYYEd)**

---

## 🧱 Apa yang Diinstall?

Metode all-in-one menginstall **tiga komponen Wazuh sekaligus** dalam satu server:

| Komponen | Fungsi |
|----------|--------|
| **Wazuh Indexer** | Database berbasis OpenSearch — menyimpan semua alert dan log yang masuk dari agent |
| **Wazuh Server** | Engine utama — menerima data dari agent, menganalisis dengan ruleset, dan menghasilkan alert |
| **Wazuh Dashboard** | Antarmuka web untuk monitoring dan visualisasi semua data keamanan |

> 💡 Ketiganya berjalan di satu mesin Ubuntu — cocok untuk **lab dan deployment skala kecil**.

---

## 💻 Spesifikasi Minimum

| Komponen | Minimum |
|----------|---------|
| **RAM** | 4 GB (disarankan 8 GB) |
| **CPU** | 2 core |
| **Storage** | 50 GB |
| **OS** | Ubuntu 22.04 LTS |
| **Akses** | User dengan sudo |

---

## 🗺️ Posisi di Lab

```
Internal Network (10.200.200.0/24)
        │
        ├── Windows Server   (10.200.200.20)  → Wazuh Agent
        ├── Windows 10       (10.200.200.30)  → Wazuh Agent
        ├── Kali Linux       (10.200.200.10)  → Wazuh Agent
        │
        └── Ubuntu Server    (10.200.200.100) ← Kita install di sini
             ├── Wazuh Indexer  (port 9200)
             ├── Wazuh Server   (port 1514, 1515)
             └── Wazuh Dashboard (port 443)
```

---

## ⚙️ Langkah-Langkah Instalasi

### Langkah 1 — Persiapan Sistem

Update sistem Ubuntu sebelum install:

```bash
sudo apt update && sudo apt upgrade -y
```

Set hostname:

```bash
hostnamectl set-hostname wazuh-server
```

Cek koneksi internet:

```bash
ping -c 3 google.com
```

---

### Langkah 2 — Download Script Instalasi

Download script resmi dari repository Wazuh:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

Verifikasi file sudah terdownload:

```bash
ls -lh wazuh-install.sh
```

---

### Langkah 3 — Jalankan Instalasi

Jalankan script dengan flag `-a` untuk all-in-one installation:

```bash
sudo bash ./wazuh-install.sh -a
```

> ⏳ Proses instalasi berjalan otomatis dan membutuhkan waktu **10-20 menit** tergantung kecepatan internet dan spesifikasi mesin.

**Yang terjadi selama proses instalasi:**

```
[1] Download & install Wazuh Indexer
[2] Download & install Wazuh Server
[3] Download & install Wazuh Dashboard
[4] Generate sertifikat SSL secara otomatis
[5] Konfigurasi semua komponen agar saling terhubung
[6] Generate password untuk user admin
```

---

### Langkah 4 — Simpan Credentials

Setelah instalasi selesai, script menampilkan credentials di terminal:

```
INFO: --- Summary ---
INFO: You can access the web interface https://<wazuh-server-ip>
    User: admin
    Password: <password-yang-digenerate>
```

> ⚠️ **Catat username dan password ini segera** — password tidak bisa dilihat kembali setelah terminal ditutup.

Untuk melihat ulang password kapanpun:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

---

### Langkah 5 — Verifikasi Service Berjalan

Cek status ketiga komponen Wazuh:

```bash
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-dashboard
```

> ✅ Ketiga service harus berstatus **`active (running)`**.

Cek port yang sedang listen:

```bash
sudo ss -tlnp | grep -E "443|9200|1514|1515"
```

**Port yang harus terbuka:**

| Port | Komponen | Fungsi |
|------|----------|--------|
| `443` | Wazuh Dashboard | Akses web interface |
| `9200` | Wazuh Indexer | Database API |
| `1514` | Wazuh Server | Menerima log dari agent |
| `1515` | Wazuh Server | Registrasi agent baru |

---

### Langkah 6 — Akses Dashboard

Buka browser dan akses:

```
https://10.200.200.100
```

Akan muncul warning **"Your connection is not private"** — ini **normal** karena Wazuh menggunakan sertifikat self-signed.

```
Klik Advanced → Proceed to 10.200.200.100
```

Login dengan:

| Field | Nilai |
|-------|-------|
| **Username** | `admin` |
| **Password** | *(password dari hasil instalasi)* |

> ✅ Dashboard Wazuh berhasil terbuka — instalasi selesai.

---

### Langkah 7 — Verifikasi di Dashboard

Setelah login, pastikan hal-hal berikut terlihat:

```
✅ Menu Agents          → belum ada agent (normal, belum install agent)
✅ Server Management    → Status semua komponen hijau
✅ Halaman utama        → Tidak ada error merah
```

---

## 🛠️ Troubleshooting

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| **Instalasi gagal di tengah jalan** | Koneksi internet putus | Hapus file instalasi, ulangi dari awal |
| **Dashboard tidak bisa diakses** | Service wazuh-dashboard mati | `sudo systemctl restart wazuh-dashboard` |
| **Login gagal** | Password salah atau caps lock | Lihat ulang password di `wazuh-passwords.txt` |
| **Port 443 tidak terbuka** | Firewall Ubuntu aktif | `sudo ufw allow 443` |
| **RAM tidak cukup** | Wazuh Indexer butuh minimal 4GB | Tambah RAM VM minimal 4GB di VirtualBox |

---

## 📌 Kesimpulan

Setelah mengikuti lab ini, kamu telah berhasil:

- ✅ Mempersiapkan Ubuntu 22.04 untuk instalasi Wazuh
- ✅ Mendownload script instalasi resmi dari Wazuh
- ✅ Menginstall Wazuh Indexer, Server, dan Dashboard sekaligus
- ✅ Menyimpan credentials admin dengan aman
- ✅ Memverifikasi ketiga service berjalan
- ✅ Mengakses Wazuh Dashboard melalui browser

Wazuh Server sudah berjalan — lanjut ke lab berikutnya untuk **mendaftarkan agent** di Windows Server, Windows 10, dan Kali Linux.

---

## 📚 Referensi

- [Wazuh Installation Guide](https://documentation.wazuh.com/current/installation-guide/index.html)
- [Wazuh All-in-One Deployment](https://documentation.wazuh.com/current/quickstart.html)
- [Wazuh System Requirements](https://documentation.wazuh.com/current/installation-guide/requirements.html)

---

*📺 Ikuti tutorialnya di [YouTube](https://youtu.be/kq0tAFtOZcQ?si=8rhX3YKYN6ogYYEd) | ⭐ Star repo ini jika membantu!*
