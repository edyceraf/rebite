# ADR 0002: Bayar di kedai untuk MVP

- **Status:** Diterima
- **Tarikh:** 9 Disember 2026

## Konteks
Payment gateway mengenakan yuran setiap transaksi, memerlukan pendaftaran perniagaan, dan menjadikan ReBite bertanggungjawab ke atas wang pelanggan serta bayaran balik. Matlamat MVP ialah membuktikan permintaan dengan modal RM0.

## Keputusan
Pelanggan tempah dalam aplikasi tanpa membayar, dan membayar terus kepada peniaga (tunai atau DuitNow QR peniaga) semasa mengambil makanan. ReBite mengutip komisen daripada peniaga secara bulanan.

## Kesan
- Tiada kos gateway dan tiada wang pelanggan dipegang oleh ReBite.
- Risiko pelanggan tidak datang. Dikawal dengan had tempahan, tetingkap ambil dan strike ([07](../07-bayaran-dan-komisen.md)).
- Komisen bergantung pada kejujuran rekod "diambil" oleh peniaga. Diterima untuk rintis berskala kecil.
- Jadual `payments` disediakan untuk gateway dalam Fasa 2.
