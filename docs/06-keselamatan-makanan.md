# 06. Keselamatan makanan

Makanan lebihan mesti selamat. Satu kes keracunan boleh menamatkan projek ini. Peraturan di bawah ialah garis panduan dalaman awal ReBite.

> **Perlu disahkan:** garis panduan ini bukan nasihat undang-undang. Sebelum pelancaran awam, semak keperluan Akta Makanan 1983, Peraturan-Peraturan Kebersihan Makanan dan garis panduan Kementerian Kesihatan Malaysia (KKM) serta pihak berkuasa tempatan, sebaik-baiknya dengan pegawai kesihatan daerah.

## Kategori
| Dibenarkan (dengan syarat) | Tidak dibenarkan |
|---|---|
| Roti, kek, pastri, kuih | Makanan yang sudah rosak, berbau atau berkulat |
| Nasi berlauk dan lauk yang dimasak pada hari yang sama | Makanan yang telah dihidangkan kepada pelanggan lain (sisa pinggan) |
| Makanan bungkus yang belum melepasi tarikh "guna sebelum" | Makanan yang melepasi tarikh "guna sebelum" |
| Buah dan sayur yang masih elok | Makanan mentah berisiko tinggi (contoh: daging/makanan laut mentah) pada MVP |
| Minuman tertutup | Makanan yang dibuka semula dan disimpan pada suhu tidak sesuai |

## Maklumat wajib setiap listing
- Alergen: kacang, susu, telur, gluten, makanan laut, soya, atau "tiada yang diketahui".
- Cara simpan: suhu bilik, sejuk, atau beku.
- Masa makanan disediakan dan "sesuai dimakan sebelum".
- Waktu ambil. Untuk makanan yang dimasak, tetingkap ambil mesti pada hari yang sama.

## Tanggungjawab peniaga
Semasa mendaftar, peniaga membuat ikrar dalam aplikasi bahawa:
1. Makanan disediakan dan disimpan mengikut amalan kebersihan premis mereka.
2. Hanya makanan yang mereka sendiri sanggup jual pada harga penuh disenaraikan.
3. Maklumat alergen dan cara simpan adalah tepat.
4. Mereka akan membatalkan pesanan jika makanan tidak lagi sesuai dijual.

Tarikh ikrar disimpan dalam `merchants.ikrar_keselamatan_at`.

## Tanggungjawab ReBite
- Menyemak peniaga sebelum meluluskan (premis wujud, jenis perniagaan).
- Menyediakan saluran aduan dalam aplikasi.
- Menggantung peniaga yang menerima aduan keselamatan makanan sehingga disiasat.
- Memaparkan nota kepada pelanggan: makan secepat mungkin dan ikut cara simpan.

## Proses aduan
1. Pelanggan buat aduan melalui pesanan berkaitan.
2. Admin menghubungi kedua-dua pihak dalam tempoh 24 jam.
3. Jika melibatkan kesihatan, listing kedai digantung serta-merta sehingga selesai siasatan.
4. Semua aduan dan tindakan direkod dalam jadual `complaints`.
