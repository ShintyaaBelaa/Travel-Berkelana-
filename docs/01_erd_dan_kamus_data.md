# ERD dan Kamus Data — Berkelana Travel

Dokumen ini merangkum skema SQLite yang dibuat oleh `database.py`. Semua isi
database contoh dibuat otomatis dan bersifat simulasi. Pastikan diagram ini
diperbarui bila skema berubah.

## ERD

```mermaid
erDiagram
    PELANGGAN ||--o{ PEMESANAN : melakukan
    RUTE ||--o{ JADWAL : menyediakan
    RUTE ||--o{ PEMESANAN : dipilih
    PEMESANAN ||--|{ DETAIL_PEMESANAN : berisi
    KURSI ||--o{ DETAIL_PEMESANAN : ditempati
    PENGGUNA }o--o| PELANGGAN : tertaut

    COUNTER {
        string nama PK
        int nilai
    }
    PELANGGAN {
        int id_pelanggan PK
        string kode_pelanggan UK
        string nama_pelanggan
        string nomor_telepon
        datetime dibuat_pada
    }
    RUTE {
        int id_rute PK
        string kode_rute UK
        string kota_asal
        string kota_tujuan
        int harga_tiket
        bool aktif
    }
    JADWAL {
        int id_jadwal PK
        int id_rute FK
        string kode_jadwal UK
        string jam_keberangkatan
        int urut_keberangkatan
        bool aktif
    }
    KURSI {
        int id_kursi PK
        string nomor_kursi UK
        bool status_aktif
    }
    PEMESANAN {
        int id_pemesanan PK
        string kode_pemesanan UK
        int id_pelanggan FK
        int id_rute FK
        date tanggal_keberangkatan
        string jam_keberangkatan
        int jumlah_pesan_tiket
        int harga_saat_pemesanan
        int total_harga
        string status_pemesanan
        string dibuat_oleh
        string dibatalkan_oleh
        datetime dibatalkan_pada
        string alasan_pembatalan
        datetime dibuat_pada
    }
    DETAIL_PEMESANAN {
        int id_detail_pemesanan PK
        int id_pemesanan FK
        int id_kursi FK
        int harga_satuan
    }
    PENGGUNA {
        int id_user PK
        string username UK
        string password_hash
        string role
        bool aktif
        bool disetujui
        int id_pelanggan FK
        datetime dibuat_pada
        datetime login_terakhir
    }
    LOG_AKTIVITAS {
        int id_log PK
        datetime waktu
        string aksi
        string entitas
        string referensi
        string aktor
        string keterangan
    }
```

`counter` tidak memiliki relasi foreign key. Tabel ini menyimpan pasangan
`nama` (primary key, misalnya prefix kode) dan `nilai` (nomor terakhir) untuk
menerbitkan kode pelanggan dan pemesanan yang tidak dipakai ulang. Foreign key
dan trigger kursi ganda dibuat di `database.py`; satu kursi tidak dapat
dipesan dua kali pada rute, tanggal, dan jam yang sama.
`log_aktivitas.aktor` menyimpan username sebagai snapshot teks, bukan foreign
key ke akun.

## Kamus dan aturan penting

| Tabel | Kolom/batasan penting | Arti |
|---|---|---|
| `pengguna` | `username` unik, `password_hash` bcrypt, `role` admin/pemilik/pelanggan, `aktif`, `disetujui` | Akun dan status akses |
| `counter` | `nama` primary key, `nilai` bilangan urut | Menjaga kode bisnis berurutan dan mencegah kode pemesanan yang dibatalkan dipakai ulang |
| `pelanggan` | kode unik; pasangan nama + telepon unik | Profil pemesan |
| `rute` | asal tidak sama dengan tujuan; tarif positif; `aktif` | Rute dan tarif saat ini |
| `jadwal` | tepat tiga jam bisnis per rute; kode unik; status aktif | Waktu keberangkatan |
| `kursi` | nomor unik; `status_aktif` | Kapasitas kendaraan |
| `pemesanan` | total = jumlah tiket × harga snapshot; status aktif/batal | Transaksi utama dan audit pembatalan |
| `detail_pemesanan` | kombinasi pemesanan + kursi unik; harga snapshot | Kursi dan harga per tiket pada transaksi |
| `log_aktivitas` | aksi, entitas, aktor, waktu, keterangan | Jejak perubahan dan transaksi |

Pembatalan tidak menghapus `pemesanan` atau detailnya. Status menjadi `batal`,
sedangkan `dibatalkan_oleh`, `dibatalkan_pada`, dan `alasan_pembatalan` diisi.
Kursi kembali tersedia karena hanya pemesanan aktif yang mengunci kursi dan
dihitung dalam KPI.

Untuk memeriksa skema aktual secara lokal:

```bash
python -c "import database; database.init_db(seed=False); print(database.lokasi_database())"
```

Skema dan migrasi yang berlaku berada pada `database.py` (`SKEMA` dan
`init_db`). ERD di atas ditulis dari skema tersebut; cocokkan kembali setelah
perubahan database.
