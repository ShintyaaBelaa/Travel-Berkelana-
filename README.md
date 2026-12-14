# 🧭 Berkelana Travel — Sistem Administrasi

Aplikasi administrasi travel berbasis **Python, Streamlit, dan SQLite** untuk
membantu petugas loket mencatat pelanggan, mengelola rute dan kursi, membuat
pemesanan tiket, memeriksa ketersediaan kursi, mencetak nota, serta mencari dan
membatalkan transaksi.

Aplikasi memakai **login username + password** dengan role Admin, Owner, dan
Pelanggan. Mengikuti arahan dosen, role Pelanggan menggantikan Petugas Loket
sebagai role ketiga. Admin mengelola operasi dan koreksi; Owner membaca dasbor;
Pelanggan memesan dan mengelola pesanannya sendiri. Owner pertama pada instalasi
normal dibuat memakai kode rahasia konfigurasi.

> **URL aplikasi live:** https://travelberkelana.streamlit.app/
> URL sudah diberikan kelompok, tetapi belum berhasil diverifikasi dari
> lingkungan pemeriksaan ini (DNS tidak menemukan host). Panduan ada di
> [docs/04_panduan_pengguna.md](docs/04_panduan_pengguna.md#deploy-streamlit-community-cloud).
> Kumpulan screenshot Admin, Owner, dan pemesanan: [docs/screenshots/README.md](docs/screenshots/README.md).

**Status terhadap soal UAS:** dasar perjalanan, soft-cancel, autentikasi,
dashboard, data simulasi, pytest, dan dokumentasi tersedia. Pemilihan role
Admin, Pelanggan, dan Owner mengikuti arahan dosen. Catatan: rubrik tertulis
mencontohkan pemisahan Petugas dan Pengawas; jelaskan perubahan role ini saat
demo. U15 menunggu URL live berhasil diuji. Kontribusi individual anggota
telah dicantumkan sesuai pembagian tugas kelompok.

## Anggota kelompok

| Nama | NIM | Kontribusi utama UAS |
|---|---|---|
| Athifah Luthfia Hikmah | 4.52.25.3.03 | Ketua kelompok; koordinasi dan terlibat dalam seluruh proses pengembangan, mulai dari perancangan database, fitur, integrasi, hingga pengujian. |
| Hana Noor Istiqomah | 4.52.24.3.12 | Pengembangan dan pengelolaan fitur transaksi, pemesanan, riwayat, serta akun pengguna. |
| Diaz Purnama Shifa | 4.52.24.3.07 | Pengembangan dashboard Owner, ringkasan KPI, laporan CSV, dan log aktivitas. |
| Shintya Bela Yuliyanti | 4.52.24.3.26 | Pengembangan fitur operasional Admin: pelanggan, rute, tarif, jadwal, dan kursi. |

---

## ✨ Fitur

| Menu | Fitur |
|---|---|
| **Dashboard** | Dashboard operasional Admin dan ringkasan agregat Owner dengan KPI periode, pembanding periode setara, serta unduhan CSV. |
| **Pelanggan** | Tambah, cari, lihat detail, ubah, dan hapus pelanggan. Mencegah nama + nomor telepon ganda. |
| **Rute & Tarif** | Tambah, cari, ubah rute/tarif/status, lihat tiga kode jadwal per rute, nonaktifkan jadwal tertentu (misalnya hanya pukul 07:00), dan hapus rute yang belum terpakai. Rute terpakai hanya boleh dinonaktifkan. |
| **Data Kursi** | Denah kursi, tambah, cari, ubah nomor/status, dan hapus kursi yang belum terpakai. |
| **Pemesanan Tiket** | Pelanggan memesan untuk profilnya sendiri; Admin juga dapat membuat pemesanan atas nama pelanggan. Denah kursi real-time, harga otomatis, dan nota unduhan. |
| **Riwayat Pemesanan** | Admin melihat seluruh transaksi; Pelanggan hanya melihat transaksi miliknya. CSV, detail transaksi, nota, dan pembatalan sebelum keberangkatan untuk Pelanggan. |
| **Log Aktivitas** | Jejak audit otomatis untuk perubahan data, transaksi, dan aktivitas login. Admin dan Owner dapat membaca serta mengunduh CSV. |
| **Kelola Pengguna** | Admin mengelola akun, persetujuan, dan username pengguna. Setiap role dapat mengubah username serta password akunnya sendiri. Owner hanya membuat Admin pertama, satu kali. |
| **Masuk & Daftar** | Setup Owner menggunakan secret konfigurasi. Pelanggan dapat mendaftar mandiri dan menunggu persetujuan Admin. |
| **Kreator** | Identitas tim penyusun: institusi, jurusan, program studi, kelas, dan empat anggota kelompok. Bisa diunduh sebagai teks. |

### Hak akses

- **Admin (operasional + pengawas)** mengelola data operasional, akun,
  persetujuan, transaksi, dan log. Hak pencatatan dan pembatalan belum dipisah
  ke dua role.
- **Owner** melihat dashboard ringkasan, mengunduh CSV ringkasan, serta membaca/
  mengunduh log. Owner tidak melihat riwayat transaksi terperinci.
- **Pelanggan** mendaftar mandiri, lalu login setelah disetujui Admin; Pelanggan
  hanya dapat memesan dan melihat transaksi/notanya sendiri.
- Pelanggan hanya dapat membatalkan pemesanannya sebelum waktu keberangkatan.

Untuk kebutuhan demo lokal, mode data simulasi menyediakan akun berikut. Akun
ini hanya dibuat saat database belum mempunyai pengguna dan
`BERKELANA_DEMO_MODE=1`; jangan aktifkan mode ini pada database berisi data nyata.

| Role | Username | Password simulasi |
|---|---|---|
| Owner | `owner_demo` | `DemoOwner2026!` |
| Admin | `admin_demo` | `DemoAdmin2026!` |
| Pelanggan | `pelanggan_demo` | `DemoCustomer2026!` |

### Yang sengaja tidak dibuat (sesuai ruang lingkup)

- Pembagian organisasi/instansi berlapis
- Pembayaran digital/integrasi bank
- Refund otomatis (pengembalian dana di luar sistem)
- Pengiriman tiket via WhatsApp/email
- Laporan pendapatan bulanan lengkap
- Pengelolaan armada menyeluruh

---

## 🚀 Cara Menjalankan

**Versi:** Python 3.12; dependencies dipasang dari `requirements.txt` (verifikasi
terakhir dengan Streamlit 1.68.0 dan pytest 9.2.0).

### 1. Masuk ke folder proyek

```bash
git clone https://github.com/ShintyaaBelaa/Travel-Berkelana-.git
cd Travel-Berkelana-
```

### 2. Buat virtual environment (opsional, disarankan)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Pasang dependensi

```powershell
pip install -r requirements.txt
```

### 4. Jalankan aplikasi

```powershell
streamlit run app.py
```

Browser akan terbuka otomatis pada alamat `http://localhost:8501`.

> Jika PowerShell menolak aktivasi virtual environment, jalankan
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` lalu ulangi aktivasi.

### 5. Konfigurasi Owner atau akun demo

Untuk deployment publik, atur secret yang kuat di konfigurasi deployment
sebelum menjalankan aplikasi. Jangan simpan secret di source control.

- Environment variable: `BERKELANA_OWNER_SETUP_CODE`
- Atau Streamlit secrets: `owner_setup_code = "kode-rahasia-kuat"` pada
  `.streamlit/secrets.toml` (file ini diabaikan Git).

Pada database yang belum memiliki akun, gunakan kode tersebut untuk membuat
Owner pertama. Setelah login, Owner membuat Admin pertama melalui menu
**Kelola Pengguna**. Pendaftaran Pelanggan selanjutnya hanya bisa login setelah
Admin menyetujuinya.

Password minimal 8 karakter dan disimpan sebagai hash bcrypt, tidak pernah
dalam bentuk teks biasa. Admin menyetujui akun Pelanggan melalui menu
**Kelola Pengguna**.

Untuk menyiapkan akun demo pada database baru di komputer lokal, setel
`BERKELANA_DEMO_MODE=1` sebelum menjalankan aplikasi. Pada Streamlit Community
Cloud, tambahkan ke **Settings → Secrets**:

```toml
BERKELANA_DEMO_MODE = "1"
```

Mode demo menyiapkan akun simulasi hanya jika belum ada akun dan tersedia
profil simulasi `P001`. Akun demo yang dibuat tidak mengubah akun database
yang sudah ada.

### Data contoh

Saat aplikasi pertama kali dijalankan, file `berkelana.db` dibuat otomatis
beserta **data simulasi** (6 pelanggan fiktif, 5 rute, 15 jadwal, 8 kursi K1–K8,
dan 14 transaksi yang tersebar pada 3 bulan, termasuk 2 transaksi batal dengan
alasan). Jika database SQLite sudah dibuat tetapi masih kosong dan belum memiliki
akun, data simulasi juga akan diinisialisasi. Data tidak dibuat ulang jika sudah
ada akun atau data pelanggan.

Kelima rute berangkat dari Semarang dengan tarif dan kode bisnis berikut:

| Rute | Tarif | Kode jadwal (07:00 / 12:00 / 17:00 WIB) |
|---|---|---|
| Semarang → Yogyakarta | Rp85.000 | `SY001` / `SY002` / `SY003` |
| Semarang → Solo | Rp75.000 | `SS001` / `SS002` / `SS003` |
| Semarang → Jepara | Rp75.000 | `SJ001` / `SJ002` / `SJ003` |
| Semarang → Kudus | Rp80.000 | `SK001` / `SK002` / `SK003` |
| Semarang → Pati | Rp90.000 | `SP001` / `SP002` / `SP003` |

Tiga digit terakhir menunjukkan urutan keberangkatan: `001` untuk pukul 07:00,
`002` untuk pukul 12:00, dan `003` untuk pukul 17:00.

Untuk memulai dari database kosong:

1. Hentikan aplikasi (`Ctrl+C`).
2. Hapus `berkelana.db`, `berkelana.db-wal`, dan `berkelana.db-shm` (jika ada).
3. Jalankan `streamlit run app.py` kembali.

Alternatif menginisialisasi ulang database secara terprogram adalah
`python -c "import database; database.init_db(seed=True)"`. Data simulasi
dibuat otomatis ketika database baru dibuka. Tidak ada data pelanggan atau
transaksi riil yang disertakan.

Database kosong tetap berisi 8 kursi awal K1–K8 dan counter kode. Pelanggan,
rute, dan transaksi dapat ditambahkan melalui aplikasi.

---

## 🧪 Menjalankan Pengujian

Pengujian menggunakan `pytest` dan `unittest` pada database sementara,
sehingga tidak mengubah data aplikasi:

```bash
python -m pytest -q
```

```powershell
python -m unittest discover -s tests -v
```

Hasil terakhir di lingkungan bersih: **97 passed**. Daftar skenario dan cakupan
ada di [docs/03_hasil_pengujian.md](docs/03_hasil_pengujian.md). Pengujian
aplikasi live belum dapat diklaim sebelum URL live tersedia.

Cakupan pengujian antara lain:

- Pelanggan ganda dan validasi nomor telepon
- Validasi rute (kota asal ≠ tujuan, tarif > 0, rute ganda ditolak)
- Pembuatan tiga jadwal otomatis dengan kode `SS001`–`SS003`
- Penghapusan rute/pelanggan yang sudah dipakai
- Nomor kursi unik dan berpola K + angka
- Kursi nonaktif tidak dapat dipesan
- Minimal satu kursi dan larangan kursi ganda dalam satu transaksi
- Kursi yang sama tidak boleh dipesan pada rute + tanggal + jam yang sama
- Kursi yang sama tetap boleh dipesan pada tanggal berbeda
- Penolakan jadwal yang sudah lewat dan jam di luar 07:00/12:00/17:00
- Penonaktifan satu jam keberangkatan tanpa menutup jam lain pada rute yang sama
- Status jadwal tetap tersimpan saat rute dinonaktifkan lalu diaktifkan kembali
- Perhitungan total dan penguncian harga saat pemesanan
- Kode jadwal tersimpan pada detail pemesanan
- Kursi kembali tersedia setelah pembatalan
- Pembatalan tetap tersimpan pada riwayat dengan status dan username pelaku
- Kode pemesanan tidak digunakan ulang setelah pembatalan
- Trigger database sebagai pengaman terakhir kursi ganda
- Inisialisasi data contoh (5 rute, 15 jadwal, 14 transaksi)
- Hash bcrypt: salt acak, password tidak tersimpan apa adanya
- Verifikasi password benar/salah dan penolakan hash rusak
- Password terlalu pendek (< 8 karakter) dan melebihi 72 byte ditolak
- Username ganda (tidak peka huruf besar/kecil) dan username berpola terlarang ditolak
- Pendaftar Pelanggan tidak dapat login sebelum Admin menyetujuinya
- Login berhasil, login gagal, akun nonaktif ditolak, logout menutup sesi
- Ganti password: password lama salah dan password baru sama dengan lama ditolak
- Akun terakhir tidak dapat dinonaktifkan maupun dihapus
- Waktu login terakhir tercatat pada tabel `pengguna`
- Role Petugas lama dimigrasikan ke Admin, Supervisor lama ke Owner

---

## 🗂️ Struktur Proyek

```text
berkelana_travel/
├── app.py                  # Titik masuk Streamlit, gerbang login, navigasi, sidebar
├── database.py             # Skema SQLite, CRUD, transaksi, aturan bisnis
├── auth.py                 # Hashing bcrypt, validasi password, sesi login
├── utils.py                # Format rupiah/tanggal, label waktu, teks nota
├── components.py           # CSS, kartu metrik, denah kursi, nota, badge
├── assets/
│   ├── logo.png            # Logo asli Berkelana Travel
│   ├── logo-sidebar.png    # Logo ukuran sidebar (di-embed ke HTML)
│   └── favicon.png         # Ikon tab browser
├── tampilan/
│   ├── dashboard.py        # Dashboard ringkasan
│   ├── pemesanan.py        # Form pemesanan 4 langkah
│   ├── riwayat.py          # Pencarian, detail, nota, pembatalan
│   ├── pelanggan.py        # Pengelolaan pelanggan
│   ├── rute.py             # Pengelolaan rute & tarif
│   ├── kursi.py            # Pengelolaan kursi
│   ├── log.py              # Log aktivitas
│   ├── login.py            # Gerbang login & pembuatan akun pertama
│   ├── pengguna.py         # Pengelolaan akun pengguna
│   └── kreator.py          # Identitas tim kreator
├── tests/
│   ├── test_database.py    # Aturan bisnis dan transaksi
│   ├── test_auth.py        # Autentikasi dan pengelolaan pengguna
│   └── test_uas_pytest.py  # Otorisasi, isolasi data, rekap, CSV, pembanding
├── docs/                   # ERD, rancangan hak akses/KPI, pengujian, panduan
├── .streamlit/
│   └── config.toml         # Tema warna aplikasi
├── requirements.txt
├── berkelana.db            # Dibuat otomatis (tidak disertakan di repo)
└── README.md
```

Pemisahan antarmuka (`tampilan/`, `components.py`) dan pengelolaan database
(`database.py`) mengikuti kebutuhan non-fungsional agar kode mudah diperiksa.

---

## 🗄️ Struktur Database

### `pengguna`

| Kolom | Keterangan |
|---|---|
| `id_user` | Primary key teknis |
| `username` | Unik, tidak peka huruf besar/kecil, pola 3–30 karakter |
| `password_hash` | Hash bcrypt (salt + cost factor 12), bukan password asli |
| `role` | `admin`, `pemilik`, atau `pelanggan` |
| `aktif` | `1` aktif / `0` nonaktif |
| `disetujui` | `1` akun dapat login (jika aktif); `0` menunggu persetujuan Admin |
| `id_pelanggan` | Profil Pelanggan yang tertaut ke akun setelah disetujui |
| `dibuat_pada` | Waktu akun dibuat |
| `login_terakhir` | Waktu login sukses terakhir |

### `pelanggan`

| Kolom | Keterangan |
|---|---|
| `id_pelanggan` | Primary key teknis |
| `kode_pelanggan` | Kode bisnis unik, contoh `P001` |
| `nama_pelanggan` | Nama, tidak boleh kosong |
| `nomor_telepon` | Hanya angka, tidak boleh kosong |
| `dibuat_pada` | Waktu dibuat |

Constraint unik: pasangan **nama + nomor telepon** (nama tidak peka huruf besar/kecil).

### `rute`

| Kolom | Keterangan |
|---|---|
| `id_rute` | Primary key teknis |
| `kode_rute` | Prefix kode bisnis unik, contoh `SY` |
| `kota_asal`, `kota_tujuan` | Wajib berbeda; satu pasangan rute hanya boleh terdaftar sekali |
| `harga_tiket` | Harus > 0 |
| `aktif` | `1` aktif / `0` nonaktif |
| `dibuat_pada` | Waktu dibuat |

### `jadwal`

| Kolom | Keterangan |
|---|---|
| `id_jadwal` | Primary key teknis |
| `id_rute` | Foreign key rute (cascade) |
| `kode_jadwal` | Kode bisnis unik, contoh `SY001` |
| `jam_keberangkatan` | `07:00`, `12:00`, atau `17:00` |
| `urut_keberangkatan` | `1`, `2`, atau `3` |
| `aktif` | Mengikuti status rute |
| `dibuat_pada` | Waktu dibuat |

Setiap rute otomatis memiliki tiga jadwal. Kode dibentuk dari prefix rute dan
nomor urut tiga digit. Kode dan jam tidak berubah saat tarif atau nama kota
diperbarui agar riwayat transaksi tetap konsisten.

Status jadwal dapat diatur per jam. Menonaktifkan `SS001` hanya menutup
keberangkatan pukul 07:00; `SS002` (12:00) dan `SS003` (17:00) tetap dapat
dipesan selama rutenya aktif. Status masing-masing jadwal tidak berubah saat
rute dinonaktifkan lalu diaktifkan kembali.

### `kursi`

| Kolom | Keterangan |
|---|---|
| `id_kursi` | Primary key teknis |
| `nomor_kursi` | Unik, pola `K` + angka, contoh `K1` |
| `status_aktif` | `1` aktif / `0` nonaktif |

### `pemesanan`

| Kolom | Keterangan |
|---|---|
| `id_pemesanan` | Primary key teknis |
| `kode_pemesanan` | Kode bisnis unik, contoh `PSN001` |
| `id_pelanggan` | Foreign key pelanggan |
| `id_rute` | Foreign key rute |
| `tanggal_keberangkatan` | Format `YYYY-MM-DD` |
| `jam_keberangkatan` | Format `HH:MM` |
| `jumlah_pesan_tiket` | Jumlah kursi yang dipilih |
| `harga_saat_pemesanan` | Snapshot tarif saat transaksi |
| `total_harga` | `jumlah_pesan_tiket × harga_saat_pemesanan` |
| `status_pemesanan` | `aktif` atau `batal`; transaksi batal tetap tersimpan |
| `dibuat_oleh`, `dibatalkan_oleh` | Username pengguna pembuat dan pembatal, bila ada |
| `dibatalkan_pada` | Waktu pembatalan dalam format lokal |
| `alasan_pembatalan` | Alasan pembatalan wajib, minimal 3 karakter |
| `dibuat_pada` | Waktu transaksi dibuat |

### `detail_pemesanan`

| Kolom | Keterangan |
|---|---|
| `id_detail_pemesanan` | Primary key teknis |
| `id_pemesanan` | Foreign key pemesanan (cascade delete) |
| `id_kursi` | Foreign key kursi |
| `harga_satuan` | Snapshot harga per kursi |

Trigger `trg_cegah_kursi_ganda` menolak kursi yang sama pada kombinasi
**rute + tanggal + jam** yang sama untuk transaksi aktif, walaupun pengecekan
antarmuka terlewati. Pembatalan mengubah status transaksi; detail dan nota
tetap ada, tetapi kursi kembali tersedia.

### Tabel pendukung

- `counter` — nomor urut kode bisnis (`P`, `PSN`) agar kode tidak dipakai ulang.
- `log_aktivitas` — jejak audit perubahan data, termasuk aktor untuk transaksi.

---

## 📋 Aturan Bisnis yang Diterapkan

| Aturan | Implementasi |
|---|---|
| **B01** Data pelanggan wajib valid | Nama & telepon wajib diisi; telepon hanya angka. |
| **B02** Pelanggan tidak boleh ganda | Constraint unik nama + telepon dan pesan penolakan jelas. |
| **B03** Rute harus benar | Asal ≠ tujuan; tarif > 0; rute ganda ditolak; kode otomatis. |
| **B04** Rute tidak dihapus jika terpakai | Penghapusan ditolak; admin diarahkan menonaktifkan rute. |
| **B05** Data harus terdaftar | Pelanggan harus ada dan rute/jadwal harus aktif. |
| **B06** Jam keberangkatan | Hanya 07:00, 12:00, dan 17:00 WIB; jadwal yang sudah lewat atau dinonaktifkan ditolak. |
| **B07** Minimal satu kursi | Pemesanan tanpa kursi atau dengan kursi duplikat ditolak. |
| **B08** Kursi tidak boleh sama | Dicek per rute + tanggal + jam, diperkuat trigger database. |
| **B09** Harga saat pemesanan | Harga disimpan di `harga_saat_pemesanan` dan `total_harga`. |
| **B10** Pembatalan | Status menjadi batal; pelaku, waktu, dan alasan wajib tersimpan; transaksi tetap ada di riwayat; kursi kembali tersedia, refund di luar sistem. |

---

## 🧭 Alur Pemakaian Singkat

1. Masuk dengan akun yang sudah dibuat melalui setup Owner.
2. Buka menu **Pelanggan** → tambahkan pelanggan.
3. Buka menu **Rute & Tarif** → pastikan rute aktif dan tarif benar.
4. Buka menu **Data Kursi** → atur kursi yang dijual.
5. Buka menu **Pemesanan Tiket**:
   - Pilih pelanggan.
   - Pilih rute, tanggal, dan kode jadwal (07:00/12:00/17:00 WIB).
   - Pilih kursi yang berwarna hijau.
   - Periksa total, lalu konfirmasi.
   - Unduh/cetak nota.
6. Buka menu **Riwayat Pemesanan** untuk mencari transaksi, membuka nota,
   atau membatalkan pemesanan.
7. Pantau operasional pada menu **Dashboard** dan **Log Aktivitas**.
8. Kelola akses pengguna pada menu **Kelola Pengguna**, lalu keluar lewat tombol
   **Keluar** di sidebar.

---

## 🛠️ Troubleshooting

| Masalah | Solusi |
|---|---|
| Port 8501 sudah dipakai | Jalankan `streamlit run app.py --server.port 8502`. |
| Database terkunci | Pastikan hanya satu proses aplikasi yang memakai file DB; hentikan proses lain. |
| Data contoh tidak muncul | Database sudah ada. Hapus `berkelana.db*` lalu jalankan ulang. |
| `streamlit` tidak dikenali | Aktifkan virtual environment atau gunakan `python -m streamlit run app.py`. |
| Tampilan CSS tidak berubah | Lakukan hard refresh browser (`Ctrl+F5`). |
| Lupa password | Hubungi Admin/pengelola sistem untuk pemulihan akun. Jangan menghapus tabel pengguna secara langsung. |

---

## 🔐 Catatan

- Autentikasi memakai username + password dengan hash bcrypt (cost factor 12,
  salt acak per password). Hak akses dibedakan menjadi Admin, Owner, dan
  Pelanggan. Log transaksi mencatat username pembuat dan pembatal.
- Sesi login disimpan di `st.session_state`; menutup tab/browser mengakhiri sesi.
- Semua data tersimpan di `berkelana.db` pada folder proyek.
- Pembayaran, refund, dan pengiriman tiket dilakukan di luar sistem.
- Nota tersedia sebagai file teks yang dapat diunduh dan dicetak.

## 📚 Dokumen UAS

- [ERD dan kamus data](docs/01_erd_dan_kamus_data.md)
- [Rancangan akses dan dasbor](docs/02_rancangan_akses_dan_dasbor.md)
- [Skenario dan hasil pengujian](docs/03_hasil_pengujian.md)
- [Panduan pengguna dan deployment](docs/04_panduan_pengguna.md)

## Sumber dan Alat Bantu

- Dokumentasi resmi Python, SQLite, Streamlit, pandas, bcrypt, dan pytest.
- Bahan ajar Pemrograman Bisnis dan Perancangan Sistem Administrasi
  (Pertemuan 9–14) sebagai acuan konsep.
- ChatGPT digunakan untuk meninjau kesesuaian terhadap soal, memperketat
  pemeriksaan akses baca di backend, menambah tes isolasi data, dan menyusun
  dokumentasi. Kelompok wajib meninjau perubahan dan memastikan seluruh anggota
  memahami kode sebelum demo.
