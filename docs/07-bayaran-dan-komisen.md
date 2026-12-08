# 07. Bayaran dan komisen

Keputusan: [ADR 0002 Bayar di kedai](keputusan/0002-bayar-di-kedai.md).

## MVP: bayar di kedai
- Pelanggan tempah dalam aplikasi **tanpa membayar**.
- Semasa ambil, pelanggan tunjuk kod dan bayar terus kepada peniaga, sama ada tunai atau DuitNow QR milik peniaga.
- ReBite tidak memegang wang pelanggan. Ini mengelakkan yuran payment gateway, proses bayaran balik dan tanggungjawab mengurus dana orang lain pada peringkat awal.

## Risiko: pelanggan tidak datang
Bila tempahan percuma, sesetengah pelanggan mungkin tempah tetapi tidak datang. Kawalan untuk MVP:
1. **Had tempahan:** maksimum 2 pesanan aktif serentak bagi setiap pelanggan.
2. **Tetingkap ambil yang jelas:** stok dikunci hanya sehingga tamat tetingkap ambil, kemudian dilepaskan semula.
3. **Strike:** setiap pesanan `tidak_diambil` direkod. Contoh peraturan: 3 strike dalam 30 hari menyebabkan akaun tidak boleh menempah selama 7 hari.
4. **Batal mudah:** pelanggan boleh batal sendiri sebelum tetingkap ambil, tanpa strike.

Angka di atas ialah titik permulaan dan perlu dilaras berdasarkan data rintis.

## Komisen
- Komisen hanya dikira pada pesanan berstatus **`diambil`**.
- Dikira automatik pada awal setiap bulan dalam `merchant_commissions`.
- Peniaga menerima ringkasan dalam portal dan membayar melalui pindahan bank atau DuitNow kepada ReBite.
- **Rintis:** cadangan saya ialah 0% komisen untuk 1–2 bulan pertama bagi 10 peniaga rintis. Matlamat peringkat ini ialah bukti penggunaan, bukan pendapatan.
- **Selepas rintis:** uji kadar yang lebih rendah daripada pesaing. Dokumen asal memetik ReMeal pada 20% dengan minimum RM1.50 setiap pesanan; **sahkan semula** angka ini sebelum menetapkan kadar ReBite.

## Contoh pengiraan
| | Nilai |
|---|---|
| Harga asal | RM12.00 |
| Harga ReBite | RM5.00 |
| Komisen contoh 10% | RM0.50 |
| Peniaga terima | RM5.00 di kaunter, kemudian bayar RM0.50 kepada ReBite bulan berikutnya |

## Fasa 2: payment gateway
Bila rintis berjaya dan perniagaan didaftarkan, bayaran dalam aplikasi boleh ditambah:
- Jadual `payments` sudah menyokong `kaedah = gateway`.
- Pilihan gateway tempatan, contohnya ToyyibPay, Billplz atau Stripe Malaysia. **Bandingkan yuran semasa dan syarat pendaftaran sebelum memilih.**
- Dengan gateway, komisen boleh dipotong terus sebelum wang dipindahkan kepada peniaga, dan masalah pelanggan tidak datang berkurangan kerana pelanggan sudah membayar.
- Polisi bayaran balik perlu ditulis sebelum gateway diaktifkan.
