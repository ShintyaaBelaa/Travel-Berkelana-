# Skenario dan Hasil Pengujian — Berkelana Travel

## Lingkungan dan eksekusi

Pengujian terakhir dijalankan di lingkungan virtual bersih dengan dependensi
`requirements.txt` (Python 3.12.3, Streamlit 1.68.0, pytest 9.2.0) dan
database SQLite sementara:

```bash
python -m pytest -q
```

**Hasil: 97 passed.** Pengujian backend otomatis memverifikasi aturan bisnis,
otorisasi, akses data per pelanggan, pembatalan, seed, KPI, pembanding, dan
CSV. `python -m unittest discover -s tests -q` juga lulus dengan **84 tests**.
Reproduksi setelah membuat virtual environment:

```bash
python -m venv .venv
# Linux/macOS:
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pytest -q
# Windows:
# .venv\Scripts\python.exe -m pip install -r requirements.txt
# .venv\Scripts\python.exe -m pytest -q
```

> **Batas bukti:** skenario di bawah adalah prosedur black-box dan hasil
> pengujian fungsi/backend otomatis yang tercantum. Pengujian visual manual
> melalui browser dan pengujian URL live belum dilakukan. URL yang diberikan
> kelompok adalah https://travelberkelana.streamlit.app/ tetapi DNS tidak
> menemukan host saat diperiksa dari lingkungan ini. Status “Belum diuji
> manual” tidak boleh diganti menjadi “Lulus” tanpa bukti aktual, misalnya
> tangkapan layar dan hasil uji pada URL publik.

## Matriks skenario

| ID | Kondisi awal | Langkah dan input | Hasil yang diharapkan | Hasil aktual/status dan bukti |
|---|---|---|---|---|
| BB01 Login benar | Akun aktif | Masuk username/password valid | Dashboard/menu role tampil | Lulus otomatis: `tests/test_auth.py::test_login_berhasil_membuka_sesi` |
| BB02 Login salah | Akun ada | Masuk dengan password salah | Ditolak; sesi tidak terbuka | Lulus otomatis: `tests/test_auth.py::test_login_gagal_tidak_membuka_sesi` |
| BB03 Hash password | Database uji kosong | Buat akun dengan password simulasi | Hash bcrypt tersimpan, bukan password | Lulus otomatis: `tests/test_auth.py::UjiHashing` |
| BB04 Ganti password | Pengguna login | Password lama valid, password baru berbeda | Hash berubah; password lama ditolak | Lulus otomatis: `tests/test_auth.py::UjiPengguna` |
| BB05 Logout | Pengguna login | Pilih Keluar | Kunci sesi dihapus | Lulus otomatis: `tests/test_auth.py::test_logout_menutup_sesi` |
| BB06 Admin kelola master | Login sebagai Admin | Tambah/ubah data rute melalui backend | Tindakan berhasil dan tercatat | Lulus otomatis: `tests/test_database.py` CRUD dan validasi |
| BB07 Owner ditolak mengubah data | Login sebagai Owner | Panggil perubahan rute; bandingkan data sebelum/sesudah | Ditolak, data tidak berubah | Lulus otomatis: `tests/test_uas_pytest.py::test_owner_ditolak_mengubah_rute_dan_data_tetap` |
| BB08 Owner tidak membaca rincian | Login sebagai Owner | Panggil daftar pelanggan/rute/transaksi | Ditolak; hanya ringkasan dashboard yang bisa dibaca | Lulus otomatis: `tests/test_uas_pytest.py::test_owner_hanya_mengakses_ringkasan_dan_bukan_data_operasional` |
| BB09 Isolasi Pelanggan | Dua profil berbeda | Login pelanggan; minta profil/transaksi ID pelanggan lain | Ditolak; daftar otomatis hanya milik sendiri | Lulus otomatis: `tests/test_uas_pytest.py::test_pelanggan_hanya_membaca_profil_dan_pemesanan_sendiri` |
| BB10 Kursi ganda | Satu kursi dipesan aktif | Pesan kursi sama pada rute/tanggal/jam sama | Ditolak oleh backend dan trigger SQLite | Lulus otomatis: `tests/test_database.py::test_trigger_database_menolak_kursi_ganda` |
| BB11 Batalkan transaksi | Pemesanan aktif | Batalkan dengan alasan minimal 3 karakter | Status `batal`, aktor/waktu/alasan tersimpan, kursi tersedia | Lulus otomatis: `tests/test_database.py::test_pembatalan_menyimpan_riwayat_dan_mengembalikan_kursi` |
| BB12 Tanpa alasan | Pemesanan aktif | Kirim alasan kosong/terlalu pendek | Ditolak; status dan kursi tetap | Lulus otomatis: `tests/test_database.py::test_alasan_pembatalan_wajib_dan_batas_panjang` |
| BB13 KPI mengecualikan batal | Ada transaksi aktif dan batal | Hitung periode yang sama | KPI hanya menghitung transaksi aktif | Lulus otomatis: `tests/test_database.py::test_ringkasan_periode_hanya_menghitung_transaksi_aktif` |
| BB14 Periode kosong/pembanding nol | Rentang kosong/pembanding 0 | Pilih tanggal kosong dan hitung perubahan | KPI nol, tanpa pembagian nol/persentase palsu | Lulus otomatis: `tests/test_uas_pytest.py::test_rekap_periode_kosong_mengembalikan_nol` dan `test_pembanding_nol_tidak_mengarang_persentase` |
| BB15 CSV sama dengan KPI | Ada pemesanan aktif dan batal | Unduh/bentuk ringkasan CSV dan jumlahkan nilai | Nilai CSV, kartu, tabel sama; batal dikecualikan | Lulus otomatis: `tests/test_uas_pytest.py::test_csv_dashboard_menggunakan_nilai_kpi_dan_rekap_yang_sama` |
| BB16 Seed database baru | Database belum ada | Jalankan aplikasi dengan seed demo | Data simulasi beberapa periode dan transaksi batal tersedia | Lulus otomatis: `tests/test_database.py::UjiDataContoh` dan `tests/test_auth.py::test_mode_demo_membuat_akun_fiktif_berhash_satu_kali` |
| BB17 Uji browser dan URL live | URL yang diberikan: `https://travelberkelana.streamlit.app/` | Buka incognito, login tiap role, uji transaksi/dashboard/CSV | Tidak ada traceback; alur dan batas akses sesuai | **Belum diuji manual**: DNS gagal resolve dari lingkungan pemeriksaan; uji ulang dari jaringan lain |

## Temuan terkait role

Tes backend memastikan Owner tidak dapat mengubah atau membaca data operasional
rinci, dan Pelanggan tidak dapat membaca data pelanggan/transaksi orang lain.
Role Petugas Loket diganti dengan Pelanggan atas arahan dosen; jelaskan
pemetaan tersebut saat demo karena contoh U04 di soal menguraikan peran
operasional dan pengawas secara terpisah.

## Bukti manual yang masih harus dilengkapi

1. Tangkapan layar login dan masing-masing menu role dari aplikasi yang sudah
   berjalan.
2. Pembatalan dari browser yang memperlihatkan aktor, waktu, alasan, dan kursi
   kembali tersedia.
3. Filter periode dashboard, CSV yang diunduh, serta pencocokan angka.
4. Instalasi clone bersih dan output pytest pada mesin anggota.
5. Uji ulang URL live publik `https://travelberkelana.streamlit.app/` secara
   incognito untuk semua akun demo; simpan hasil dan tangkapan layar.
