# Sistem Penyewaan Alat Camping — PuncakBase Outdoor

**Sistem Penyewaan Alat Camping (PuncakBase Outdoor)** berbasis **Java** yang dirancang untuk memenuhi Ujian Akhir Semester (UAS) Praktikum Pemrograman Berorientasi Objek (PBO) di Politeknik Elektronika Negeri Surabaya (PENS).

## Fitur & Alur Bisnis Utama

1. **Cek Katalog & Stok Alat Camping (`alurCekKatalog`)**: Menampilkan daftar peralatan camping beserta kode, harga sewa per hari, stok tersedia, kondisi, dan informasi spesifikasi masing-masing alat.
2. **Penyewaan Alat Camping (`alurSewaAlat`)**: Mencatat data pelanggan (termasuk status *Member Pendaki* untuk diskon 10%), memilih satu atau beberapa alat beserta jumlah unit dan durasi sewa, memvalidasi stok, mengurangi stok alat, dan mencetak struk awal.
3. **Pengembalian Alat & Hitung Denda (`alurPengembalian`)**: Memproses pengembalian item sewa berdasarkan hari keterlambatan dan tingkat kondisi barang (`0 = Baik`, `1 = Rusak Ringan`, `2 = Rusak Berat`), menghitung denda, memperbarui kondisi/stok alat, serta memperbarui status penyewaan.
4. **Pembayaran & Cetak Struk (`alurPembayaran`)**: Memilih metode pembayaran (**Tunai** atau **QRIS** dengan biaya admin), memproses pelunasan tagihan (`subtotal sewa - diskon member + total denda`), dan menampilkan struk transaksi.
5. **Cek Status Sewa & Riwayat Transaksi (`alurCekStatusRiwayat`)**: Melihat daftar transaksi penyewaan beserta total tagihan, status sewa, dan status pembayaran.

## Struktur Kelas & Penerapan OOP

### 1. Layer Model / Domain (`Abstract Class`, `Subclass`, & `Entity`)
* **`AlatCamping`** (`abstract class`): Menyimpan atribut dasar (`kodeAlat`, `namaAlat`, `hargaSewaPerHari`, `stok`, `kondisi`) dengan enkapsulasi (`private` + *getter/setter* bervalidasi), method `cekKetersediaan(int jumlah)`, serta *abstract method* `hitungBiayaSewa(int jumlahHari)` dan `getInfoSpesifik()`.
* **`TendaDome`** (`extends AlatCamping`): Menambahkan atribut `kapasitasOrang` dan `waterproofRating`, serta meng-*override* perhitungan biaya sewa dan info spesifik tenda.
* **`CarrierBag`** (`extends AlatCamping`): Menambahkan atribut `kapasitasLiter` dan `includeRainCover`, serta meng-*override* perhitungan biaya sewa dan info spesifik carrier.
* **`KomporPortable`** (`extends AlatCamping`): Menambahkan atribut `jenisBahanBakar` dan `punyaWindshield`, serta meng-*override* perhitungan biaya sewa dan info spesifik kompor.
* **`SleepingBag`** (`extends AlatCamping`): Menambahkan atribut `ratingSuhuMin` dan `tipeModel`, serta meng-*override* perhitungan biaya sewa dan info spesifik sleeping bag.
* **`LampuCamping`** (`extends AlatCamping`): Menambahkan atribut `lumen` dan `tipeBaterai`, serta meng-*override* perhitungan biaya sewa dan info spesifik lampu camping.
* **`Pelanggan`**: Menyimpan data penyewa (`idPelanggan`, `nama`, `noHp`, `isMemberPendaki`) dan menghitung besaran diskon member melalui `getDiskonMember()`.

### 2. Layer Kontrak & Pembayaran (`Interface` & *Strategy Pattern*)
* **`Denda`** (`interface`): Mendefinisikan kontrak perhitungan denda (`hitungDendaTerlambat(int hariTerlambat)` dan `hitungDendaKerusakan(int tingkatKerusakan)`).
* **`MetodePembayaran`** (`interface` — *Strategy Pattern*): Mendefinisikan kontrak metode pembayaran (`getNamaMetode()` dan `bayar(double nominal)`).
* **`PembayaranTunai`** (`implements MetodePembayaran`): Memproses pembayaran tunai, memeriksa kecukupan nominal uang yang diterima, dan menghitung kembalian.
* **`PembayaranQRIS`** (`implements MetodePembayaran`): Memproses pembayaran QRIS dengan menambahkan `biayaAdmin` ke nominal tagihan.

### 3. Layer Transaksi & Aplikasi Utama
* **`ItemSewa`** (`implements Denda`): Menghubungkan `AlatCamping` (*aggregation*) dengan detail sewa (`jumlahUnit`, `durasiHari`, `sudahDikembalikan`, `dendaItem`), menghitung subtotal sewa secara polimorfik (`alat.hitungBiayaSewa(durasiHari) * jumlahUnit`), dan mengolah proses pengembalian item.
* **`Penyewaan`**: Berelasi *association* dengan `Pelanggan`, mengelola daftar `List<ItemSewa> daftarItem` (*composition*), menggunakan `MetodePembayaran`, menghitung total tagihan, memproses pengembalian & pembayaran, serta mencetak struk.
* **`Main`**: Mengelola koleksi `List<AlatCamping> katalogAlat` dan `List<Penyewaan> riwayatPenyewaan`, mengisi data awal (`seedData()`), dan menjalankan menu interaktif berbasis konsol.

## Cara Kompilasi & Menjalankan

Buka terminal / Command Prompt di dalam direktori tempat file `.java` berada, lalu jalankan:

```bash
javac *.java
java Main
```

## Contoh Hasil Eksekusi (Output Program)

### Alur 1 — Cek Katalog & Penyewaan Alat
```text
=== PUNCAKBASE OUTDOOR RENTAL SYSTEM ===
1. Cek Katalog & Stok Alat Camping
2. Penyewaan Alat Camping
3. Pengembalian Alat & Hitung Denda
4. Pembayaran & Cetak Struk
5. Cek Status Sewa & Riwayat Transaksi
0. Keluar
Pilih menu: 1

--- KATALOG ALAT CAMPING PUNCAKBASE ---
1. [ALT-01] Tenda Dome Eiger 4P | Rp45.000/hari | Stok: 4 (Baik)
   Spesifikasi: Kapasitas: 4 orang | Waterproof: 3000mm PU
2. [ALT-02] Carrier Osprey 60L | Rp35.000/hari | Stok: 4 (Baik)
   Spesifikasi: Kapasitas: 60L | Rain Cover: Ya
3. [ALT-03] Kompor Windproof Mini | Rp15.000/hari | Stok: 8 (Baik)
   Spesifikasi: Bahan Bakar: Gas Kaleng | Windshield: Ada
4. [ALT-04] Sleeping Bag Polar | Rp15.000/hari | Stok: 4 (Baik)
   Spesifikasi: Rating Suhu Min: 5°C | Model: Mummy
5. [ALT-05] Headlamp LED 350lm | Rp10.000/hari | Stok: 10 (Baik)
   Spesifikasi: Kecerahan: 350 lm | Baterai: Baterai AA

--- FORM PENYEWAAN ALAT ---
Nama Pelanggan : Satrya
No. HP         : 087654322110
Member Pendaki? (y/n): y
Pilih nomor alat: 2
Jumlah unit: 1
Durasi sewa (hari): 3
Berhasil menambah Carrier Osprey 60L (Subtotal: Rp114.000)
Tambah alat lain? (y/n): n
Transaksi berhasil dibuat dengan Kode Sewa: TRX-002

====================================================
           PUNCAKBASE OUTDOOR - STRUK SEWA
====================================================
Kode Sewa    : TRX-002
Pelanggan    : Satrya (PLG-002)
Status Member: Member Pendaki (Diskon 10%)
Status Sewa  : AKTIF
----------------------------------------------------
1. Carrier Osprey 60L     | 1 unit x 3 hari | Rp114.000 [Disewa]
----------------------------------------------------
Subtotal Sewa : Rp114.000
Diskon Member : -Rp11.400
Total Denda   : Rp0
TOTAL TAGIHAN : Rp102.600
Metode Bayar  : -
Status Bayar  : BELUM LUNAS
====================================================
```

### Alur 2 — Pengembalian Alat & Perhitungan Denda
```text
--- STATUS SEWA & RIWAYAT TRANSAKSI ---
1. [TRX-001] Raka Pratama | Total Tagihan: Rp227.700 | Status: AKTIF | Bayar: BELUM LUNAS
2. [TRX-002] Satrya | Total Tagihan: Rp102.600 | Status: AKTIF | Bayar: BELUM LUNAS
Pilih nomor transaksi: 2

Daftar Item pada TRX-002:
1. Carrier Osprey 60L (1 unit) - Status: Belum Kembali
Pilih nomor item yang dikembalikan: 1
Jumlah hari terlambat (0 jika tepat waktu): 1
Kondisi barang (0=Baik, 1=Rusak Ringan, 2=Rusak Berat): 0
Pengembalian diproses. Denda item ini: Rp17.500
Total denda transaksi TRX-002 saat ini: Rp17.500
```
*(Stok `Carrier Osprey 60L` otomatis kembali bertambah menjadi `4` pada katalog.)*

### Alur 3 — Pembayaran & Cetak Struk Pelunasan
```text
====================================================
           PUNCAKBASE OUTDOOR - STRUK SEWA
====================================================
Kode Sewa    : TRX-002
Pelanggan    : Satrya (PLG-002)
Status Member: Member Pendaki (Diskon 10%)
Status Sewa  : MENUNGGU PELUNASAN
----------------------------------------------------
1. Carrier Osprey 60L     | 1 unit x 3 hari | Rp114.000 [Kembali]
----------------------------------------------------
Subtotal Sewa : Rp114.000
Diskon Member : -Rp11.400
Total Denda   : Rp17.500
TOTAL TAGIHAN : Rp120.100
Metode Bayar  : -
Status Bayar  : BELUM LUNAS
====================================================

Pilih Metode Pembayaran:
1. Tunai
2. QRIS (Admin Rp2.000)
Pilihan: 2
Memproses QRIS [PB-OUTDOOR-01] termasuk biaya admin Rp2.000 -> Total: Rp122.100
Pembayaran QRIS terkonfirmasi.

====================================================
           PUNCAKBASE OUTDOOR - STRUK SEWA
====================================================
Kode Sewa    : TRX-002
Pelanggan    : Satrya (PLG-002)
Status Member: Member Pendaki (Diskon 10%)
Status Sewa  : SELESAI & LUNAS
----------------------------------------------------
1. Carrier Osprey 60L     | 1 unit x 3 hari | Rp114.000 [Kembali]
----------------------------------------------------
Subtotal Sewa : Rp114.000
Diskon Member : -Rp11.400
Total Denda   : Rp17.500
TOTAL TAGIHAN : Rp120.100
Metode Bayar  : QRIS (PB-OUTDOOR-01)
Status Bayar  : LUNAS
====================================================
```

### Alur 4 — Cek Status Sewa & Riwayat Transaksi
```text
--- STATUS SEWA & RIWAYAT TRANSAKSI ---
1. [TRX-001] Raka Pratama | Total Tagihan: Rp227.700 | Status: AKTIF | Bayar: BELUM LUNAS
2. [TRX-002] Satrya | Total Tagihan: Rp120.100 | Status: SELESAI & LUNAS | Bayar: LUNAS
```

## Catatan Penyusun

* **Nama**: Chery Ardin Dimalta
* **NRP**: 3125600004
* **Kelas**: 2 D4 IT A — Politeknik Elektronika Negeri Surabaya (PENS)
