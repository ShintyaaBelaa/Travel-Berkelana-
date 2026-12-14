# Panduan Pengguna — Berkelana Travel

Semua data dan akun contoh di panduan ini adalah simulasi.

## Persiapan lokal

```bash
python -m venv .venv
# Linux/macOS
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m streamlit run app.py
```

Di Windows, gunakan `.venv\Scripts\python.exe` menggantikan
`.venv/bin/python`. Aplikasi membuka `http://localhost:8501`. Database
`berkelana.db` dan data simulasi dibuat saat pertama dijalankan.

Untuk akun demo lokal, atur `BERKELANA_DEMO_MODE=1` sebelum menjalankan
Streamlit. Akun hanya dibuat bila database belum memiliki pengguna:

| Role | Username | Password |
|---|---|---|
| Owner | `owner_demo` | `DemoOwner2026!` |
| Admin | `admin_demo` | `DemoAdmin2026!` |
| Pelanggan | `pelanggan_demo` | `DemoCustomer2026!` |

## Owner

1. Masuk memakai akun Owner.
2. Buka **Dashboard** untuk melihat metrik periode dan KPI kondisi saat ini.
3. Pilih bulan berjalan, bulan penuh terakhir, atau rentang tanggal khusus.
4. Baca perbandingan setara, grafik tiket per rute, dan tabel prioritas
   keberangkatan.
5. Unduh **CSV ringkasan** untuk mencocokkan periode, KPI, rute, dan prioritas.
6. Gunakan **Log Aktivitas** untuk meninjau jejak perubahan. Owner tidak dapat
   membuka riwayat transaksi detail atau mengubah data bisnis.
7. Gunakan **Akun Saya** untuk mengganti username/password, dan **Keluar**
   setelah selesai.

## Admin

1. Masuk sebagai Admin; Admin demo awal sudah tersedia bila mode demo aktif.
2. Kelola pelanggan, rute/tarif, jadwal, dan kursi pada menu masing-masing.
3. Buka **Pemesanan Tiket**, pilih pelanggan, rute, tanggal, jadwal, lalu kursi.
   Periksa total dan konfirmasi untuk menyimpan.
4. Buka **Riwayat Pemesanan** untuk mencari transaksi dan melihat nota.
5. Untuk koreksi, pilih transaksi aktif, isi alasan pembatalan, lalu konfirmasi.
   Pembatalan mengubah status menjadi batal, menyimpan pelaku/waktu/alasan, dan
   membuka kembali kursi; transaksi tidak dihapus.
6. Gunakan **Kelola Pengguna** untuk membuat akun, menyetujui pendaftaran,
   mengubah role, atau menonaktifkan akun.
7. Gunakan **Dashboard** dan **Log Aktivitas** untuk memantau operasi.

**Catatan pemetaan role:** mengikuti arahan dosen, role Pelanggan menggantikan
Petugas Loket. Admin menangani operasi dan koreksi; Pelanggan membuat dan
mengelola pesanannya sendiri. Jelaskan alasan dan batas tiap role saat demo.

## Pelanggan

1. Daftar melalui halaman login dengan username, password, nama, dan nomor
   telepon simulasi.
2. Tunggu persetujuan Admin sebelum masuk.
3. Pada **Pemesanan Tiket**, pilih tanggal, rute, jadwal, dan kursi untuk profil
   sendiri. Harga dihitung dari tarif saat pemesanan.
4. Di **Riwayat Pemesanan**, lihat dan unduh nota transaksi sendiri.
5. Pembatalan hanya dapat dilakukan sebelum waktu keberangkatan; alasan wajib
   diisi. Refund, bila ada, diproses di luar aplikasi.
6. **Akun Saya** dapat digunakan untuk mengganti username/password sendiri.

## Database kosong dan data simulasi

Untuk mengulang setup lokal, hentikan aplikasi dan hapus hanya file database
proyek: `berkelana.db`, `berkelana.db-wal`, dan `berkelana.db-shm`. Jalankan
aplikasi kembali; data contoh multi-periode dibuat otomatis. Untuk pengujian
tanpa seed, setel `database.init_db(seed=False)` dalam skrip pengujian.

## Deploy Streamlit Community Cloud

1. Pastikan repositori publik, `requirements.txt` valid, dan cabang utama
   memiliki commit terakhir yang sudah diuji.
2. Buat aplikasi Streamlit Community Cloud dengan repo
   `ShintyaaBelaa/Travel-Berkelana-`, branch `main`, file `app.py`.
3. Pada **Settings → Secrets**, atur `BERKELANA_DEMO_MODE = "1"` hanya untuk
   demo simulasi. Jangan tambahkan secret setup Owner atau data nyata ke repo.
4. Setelah deploy, buka URL dari jendela incognito, uji login Admin, Owner, dan
   Pelanggan, lalu uji pembatasan menu, transaksi, pembatalan, dashboard, dan
   CSV. Catat URL dan bukti aktual di README serta dokumen pengujian.
5. URL live yang diberikan kelompok: https://travelberkelana.streamlit.app/.
   Uji URL dari incognito sebelum pengumpulan. URL belum dapat diakses dari
   lingkungan pemeriksaan ini karena DNS gagal menemukan host. SQLite di
   hosting gratis dapat bersifat sementara; seed demo memastikan data contoh
   kembali tersedia saat database baru dibuat.

## Kendala umum

| Kendala | Tindakan |
|---|---|
| `streamlit` tidak ditemukan | Aktifkan `.venv`, atau jalankan `python -m streamlit run app.py` |
| Port 8501 dipakai | Jalankan `streamlit run app.py --server.port 8502` |
| Akun Pelanggan belum bisa masuk | Minta Admin menyetujui pendaftaran |
| Kursi tidak tersedia | Pilih kursi/jadwal lain; kursi sudah dipesan atau nonaktif |
| Transaksi batal | Hubungi Admin; transaksi tidak dapat diaktifkan kembali lewat UI |
| Lupa password | Hubungi Admin; jangan mengubah hash secara manual |
