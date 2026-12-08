# 05. Pangkalan data

Reka bentuk ini untuk PostgreSQL (Supabase). Ia sengaja kecil untuk MVP, tetapi disediakan supaya Fasa 2–6 boleh ditambah tanpa ubah struktur asas.

## Jadual
| Jadual | Kegunaan | Medan utama |
|---|---|---|
| `profiles` | Maklumat pengguna (dipautkan kepada akaun Supabase Auth) | `id`, `nama`, `telefon`, `peranan` (pelanggan / peniaga / admin), `kawasan` |
| `merchants` | Kedai | `id`, `owner_id`, `nama`, `alamat`, `lat`, `lng`, `jenis`, `status` (menunggu / diluluskan / digantung), `ikrar_keselamatan_at` |
| `food_listings` | Makanan yang dijual | `id`, `merchant_id`, `nama`, `gambar_url`, `harga_asal`, `harga_rebite`, `kuantiti_asal`, `kuantiti_baki`, `ambil_dari`, `ambil_hingga`, `jenis` (item / surprise_bag), `status` |
| `food_safety` | Maklumat keselamatan setiap listing | `listing_id`, `alergen[]`, `cara_simpan` (bilik / sejuk / beku), `sedia_pada`, `sesuai_dimakan_hingga` |
| `orders` | Tempahan | `id`, `customer_id`, `merchant_id`, `jumlah`, `status`, `dibuat_at`, `diambil_at` |
| `order_items` | Item dalam tempahan | `order_id`, `listing_id`, `kuantiti`, `harga_seunit` |
| `pickup_codes` | Kod ambil | `order_id`, `kod`, `tamat_at`, `digunakan_at` |
| `payments` | Bayaran (MVP: rekod bayar di kedai) | `order_id`, `kaedah` (tunai / duitnow / gateway), `jumlah`, `status`, `rujukan` |
| `merchant_commissions` | Lejar komisen bulanan | `merchant_id`, `bulan`, `jumlah_jualan`, `kadar`, `komisen`, `status` (belum_bayar / dibayar) |
| `no_show_strikes` | Rekod pesanan tidak diambil | `customer_id`, `order_id`, `dicatat_at` |
| `reviews` | Rating dan ulasan | `order_id`, `rating`, `ulasan` |
| `complaints` | Aduan | `order_id`, `pengadu_id`, `jenis`, `butiran`, `status` |

Medan `jenis = surprise_bag` dan `kaedah = gateway` sudah ada dari awal walaupun belum digunakan. Ini membolehkan Fasa 2 ditambah tanpa migrasi besar.

## Hubungan
```mermaid
erDiagram
    profiles ||--o{ merchants : memiliki
    profiles ||--o{ orders : membuat
    merchants ||--o{ food_listings : menyenaraikan
    food_listings ||--|| food_safety : ada
    orders ||--|{ order_items : mengandungi
    food_listings ||--o{ order_items : dipesan
    orders ||--|| pickup_codes : ada
    orders ||--o| payments : dibayar
    orders ||--o| reviews : dinilai
    merchants ||--o{ merchant_commissions : dikenakan
    profiles ||--o{ no_show_strikes : menerima
```

## Kawalan akses (Row Level Security)
Setiap jadual mesti mengaktifkan RLS sebelum ada data sebenar.

| Jadual | Pelanggan | Peniaga | Admin |
|---|---|---|---|
| `profiles` | Baca/ubah profil sendiri | Baca/ubah profil sendiri | Semua |
| `merchants` | Baca kedai yang diluluskan | Baca/ubah kedai sendiri | Semua, termasuk kelulusan |
| `food_listings` | Baca listing aktif | Tambah/ubah listing kedai sendiri | Semua |
| `orders` | Baca pesanan sendiri | Baca pesanan kedai sendiri | Semua |
| `pickup_codes` | Baca kod pesanan sendiri | Sahkan kod pesanan kedai sendiri (melalui fungsi) | Semua |
| `merchant_commissions` | Tiada | Baca komisen kedai sendiri | Semua |
| `no_show_strikes` | Baca rekod sendiri | Tiada | Semua |

Peraturan penting:
- Pelanggan **tidak boleh** mengubah `kuantiti_baki` secara terus. Perubahan stok hanya melalui fungsi pangkalan data.
- Peniaga **tidak boleh** melihat emel atau telefon pelanggan, kecuali nama dan kod pesanan yang diperlukan untuk serahan.
- Peranan admin disemak dalam pangkalan data, bukan di frontend.

## Tempahan tanpa terlebih jual
Dua pelanggan boleh menekan "Tempah" pada saat yang sama. Untuk mengelakkan jualan melebihi stok, tempahan dibuat melalui **satu fungsi Postgres** (`tempah_atomik`) yang:
1. Menyemak `kuantiti_baki >= kuantiti` dan mengurangkannya dalam satu transaksi (`UPDATE ... WHERE kuantiti_baki >= :q`).
2. Mencipta `orders` dan `order_items`.
3. Menjana kod ambil.
4. Jika stok tidak cukup, keseluruhan transaksi dibatalkan dan pelanggan menerima mesej "Habis".

## Kod ambil
- 6 aksara daripada set tanpa huruf yang mengelirukan (contoh: `ABCDEFGHJKMNPQRSTUVWXYZ23456789`).
- Unik bagi setiap kedai dan hari, dan tamat pada akhir tetingkap ambil.
- Pengesahan dibuat melalui fungsi `sahkan_kod(order_id, kod)` yang hanya boleh dipanggil oleh pemilik kedai berkenaan.

## Tugas berjadual
| Tugas | Kekerapan | Tindakan |
|---|---|---|
| Tamatkan pesanan | Setiap 15 minit | `ditempah` yang lepas tetingkap ambil menjadi `tidak_diambil`, dan strike direkod |
| Tamatkan listing | Setiap 15 minit | Listing lepas `ambil_hingga` dinyahaktifkan |
| Kira komisen | Hari pertama setiap bulan | Jumlah pesanan `diambil` bulan lepas, mengikut kedai |

Supabase menyokong tugas berjadual melalui `pg_cron` (perlu disahkan tersedia pada pelan percuma semasa setup).
