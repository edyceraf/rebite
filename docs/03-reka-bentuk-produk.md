# 03. Reka bentuk produk

## Tiga peranan
| Peranan | Siapa | Akses |
|---|---|---|
| Pelanggan | Orang awam | Cari, tempah, lihat pesanan sendiri |
| Peniaga | Pemilik atau staf kedai | Urus kedai sendiri, listing, pesanan masuk |
| Admin | Pasukan ReBite | Luluskan peniaga, pantau transaksi, urus aduan |

Satu akaun boleh ada satu peranan sahaja pada MVP. Peniaga yang mahu membeli sebagai pelanggan guna akaun lain.

## Aliran utama: tempah dan ambil
```mermaid
sequenceDiagram
    actor P as Pelanggan
    participant A as Aplikasi ReBite
    actor K as Peniaga
    K->>A: Senaraikan makanan (harga, kuantiti, waktu ambil)
    P->>A: Cari kedai berdekatan
    P->>A: Tempah item
    A->>A: Kurangkan stok (atomik) dan jana kod ambil
    A-->>P: Kod ambil + waktu + alamat
    A-->>K: Pesanan baharu
    P->>K: Datang, tunjuk kod
    K->>A: Masukkan kod, sahkan diambil
    P->>K: Bayar di kaunter (tunai / DuitNow QR)
    A->>A: Rekod komisen untuk peniaga
```

## Status pesanan
```mermaid
stateDiagram-v2
    [*] --> ditempah
    ditempah --> diambil: peniaga sahkan kod
    ditempah --> dibatalkan_pelanggan: pelanggan batal sebelum had masa
    ditempah --> dibatalkan_peniaga: peniaga batal (contoh: makanan habis/rosak)
    ditempah --> tidak_diambil: tetingkap ambil tamat
    diambil --> [*]
    dibatalkan_pelanggan --> [*]
    dibatalkan_peniaga --> [*]
    tidak_diambil --> [*]
```
Pesanan yang dibatalkan atau tidak diambil memulangkan stok jika tetingkap ambil masih terbuka.

## Skrin

### A. Aplikasi pelanggan
| Skrin | Isi |
|---|---|
| Daftar / log masuk | Emel atau Google; pilih kawasan |
| Utama | Kedai berdekatan yang ada makanan hari ini, disusun ikut jarak dan masa tutup |
| Peta | Lokasi kedai (OpenStreetMap) |
| Kedai | Senarai makanan, harga asal vs harga ReBite, waktu ambil, alamat |
| Butiran makanan | Gambar, alergen, cara simpan, baki kuantiti |
| Sahkan tempahan | Ringkasan, waktu ambil, peringatan bayar di kedai |
| Pesanan saya | Kod ambil (besar dan jelas), status, arah ke kedai |
| Sejarah | Pesanan lalu, ulasan |

### B. Portal peniaga
| Skrin | Isi |
|---|---|
| Daftar kedai | Nama, alamat, lokasi, jenis kedai, ikrar keselamatan makanan |
| Listing hari ini | Tambah makanan: gambar, nama, harga asal, harga ReBite, kuantiti, waktu ambil, alergen, cara simpan |
| Pesanan masuk | Senarai pesanan, butang "Sahkan kod" |
| Jualan & komisen | Ringkasan harian/bulanan, komisen tertunggak |

### C. Dashboard admin
| Skrin | Isi |
|---|---|
| Kelulusan peniaga | Semak dan luluskan pendaftaran |
| Transaksi | Semua pesanan, penapis ikut status dan kawasan |
| Aduan | Aduan pelanggan, tindakan, status |
| Impak | Jumlah makanan diselamatkan, nilai, bilangan peniaga aktif |
| Daerah | Prestasi setiap kawasan |

## Prinsip reka bentuk
- Kod ambil mesti boleh dibaca dari jauh: huruf besar, 6 aksara, tanpa huruf yang mengelirukan (O/0, I/1).
- Harga asal dan harga ReBite sentiasa dipaparkan bersebelahan.
- Peringatan "bayar di kedai" pada setiap langkah tempahan, supaya pelanggan tidak terkejut.
- Berfungsi pada sambungan perlahan: gambar dimampatkan, halaman ringan.
