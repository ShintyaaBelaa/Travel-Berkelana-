# Rancangan Akses dan Dasbor — Berkelana Travel

Semua akun dan transaksi demo adalah simulasi. Fungsi backend di `database.py`
menolak tindakan/data yang tidak sesuai role; tampilan bukan satu-satunya
lapisan pembatas.

## Matriks akses

| Tindakan | Admin | Owner | Pelanggan | Catatan bisnis |
|---|---:|---:|---:|---|
| Lihat/ubah master pelanggan, rute, jadwal, kursi | Ya | Tidak | Baca rute/jadwal/kursi publik | Admin mengelola operasi; pelanggan hanya perlu informasi perjalanan |
| Catat pemesanan | Ya | Tidak | Ya, hanya profil sendiri | Admin dapat mencatat atas nama pelanggan |
| Baca riwayat/detail transaksi | Semua | Tidak | Milik sendiri saja | Backend menerapkan pembatasan ID pelanggan |
| Batalkan transaksi | Ya | Tidak | Milik sendiri sebelum berangkat | Alasan wajib; status dan jejak tetap tersimpan |
| Kelola akun dan persetujuan | Ya | Hanya setup Admin pertama | Tidak | Owner tidak dapat mengelola akun setelah setup awal |
| Baca dashboard agregat/CSV bisnis | Ya | Ya | Tidak | Owner tidak dapat membaca detail pelanggan/transaksi |
| Baca log aktivitas | Ya | Ya | Tidak | Data audit; bukan pengganti pemisahan tugas |
| Ganti username/password sendiri | Ya | Ya | Ya | Password diverifikasi dan disimpan sebagai bcrypt |

**Pemetaan role mengikuti arahan dosen:** role Petugas Loket yang sempat
dirancang diganti dengan Pelanggan. Admin saat ini menangani operasi sekaligus
koreksi/pengawasan; Pelanggan mencatat pemesanan untuk profilnya sendiri; Owner
membaca dasbor. Rubrik tertulis U04 memberi contoh pemisahan Petugas dan
Pengawas, jadi kelompok perlu menjelaskan arahan dosen ini saat demo dan
memastikan dosen menerima pemetaan Admin/Pelanggan/Owner.

Pelanggan hanya memperoleh data rute, jadwal, dan ketersediaan kursi yang
diperlukan untuk pemesanan. Backend tidak mengembalikan daftar pelanggan atau
angka agregat operasional lain kepada role ini. Owner hanya memperoleh fungsi
ringkasan, KPI, prioritas, dan log, bukan data transaksi rinci.

## Empat pertanyaan uji dasbor

| Pertanyaan | Jawaban |
|---|---|
| Siapa pembacanya dan keputusan apa? | Owner membaca kondisi bisnis untuk memilih rute/keberangkatan yang perlu dipromosikan atau kapasitasnya perlu ditinjau. Admin memakai dashboard operasional. |
| Apa rumus KPI dan sumber datanya? | KPI periode: jumlah pemesanan aktif (`COUNT`), tiket aktif (`SUM(jumlah_pesan_tiket)`), dan pendapatan aktif (`SUM(total_harga)`), dari `pemesanan` dan `rute`. KPI kondisi saat ini berasal dari pelanggan/rute/pemesanan aktif; kursi kosong = kapasitas kursi aktif dikurangi tiket aktif. Semua transaksi batal dikecualikan dari KPI aktif. |
| Kapan periode dan pembandingnya? | Bulan berjalan dibandingkan tanggal 1 sampai tanggal hari ini dengan rentang setara bulan sebelumnya; bulan penuh terakhir dibandingkan bulan penuh sebelumnya; rentang khusus dibandingkan rentang sama panjang tepat sebelumnya. KPI kondisi saat ini tidak berubah saat filter periode berubah. |
| Lalu apa tindak lanjutnya? | Prioritaskan jadwal aktif 7 hari ke depan dengan kursi kosong terbanyak untuk promosi, lalu evaluasi tiket terjual periode selanjutnya. Verifikasi efektivitas dari penurunan kursi kosong/kenaikan tiket pada jadwal yang sama. |

## Kartu KPI, grafik, CSV

Dashboard Owner memisahkan tiga KPI periode dari KPI kondisi saat ini. Grafik
batang membandingkan jumlah tiket per rute pada periode terpilih; tabel rute
menampilkan transaksi, tiket, dan pendapatan aktif. Tabel prioritas memberi
jumlah kursi kosong dan saran tindak lanjut per keberangkatan. CSV
`ringkasan-berkelana.csv` dibentuk dari daftar metrik, rute periode, dan
prioritas yang sama dengan tampilan dashboard.

Jika pembanding bernilai nol, dashboard menulis bahwa persentase tidak
dihitung. Periode kosong menghasilkan nilai nol/tabel kosong, bukan nilai
buatan. Sumber hitungan yang dipakai adalah `ringkasan_periode`,
`ringkasan_dashboard`, dan `prioritas_keberangkatan` pada `database.py`.

Data awal otomatis berisi 14 pemesanan simulasi dari tiga bulan, termasuk dua
pembatalan dengan alasan, serta beberapa rute dan jadwal untuk demo.
Nilai contoh berubah mengikuti tanggal aplikasi dijalankan.
