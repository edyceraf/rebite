<p align="center">
  <img src="assets/logo.svg" alt="ReBite" width="520">
</p>

# ReBite

Makanan lebihan yang masih elok, pada harga lebih rendah. Pelanggan tempah melalui aplikasi dan ambil sendiri di kedai.

- **Pasaran pertama:** Kuala Terengganu
- **Platform pertama:** PWA (aplikasi web yang boleh ditambah ke skrin utama telefon)
- **Bayaran MVP:** di kedai semasa ambil (tunai atau DuitNow QR peniaga)
- **Modal permulaan:** RM0 (lihat [bajet](docs/09-bajet-kos-sifar.md))
- **Status:** fasa reka bentuk; belum ada kod aplikasi

## Contoh
- Kedai roti ada 15 roti yang tidak habis dijual.
- Restoran ada lauk yang masih elok menjelang waktu tutup.
- Kafe ada kek dan pastri yang perlu dijual pada hari yang sama.
- Peniaga senaraikan stok lebihan, contohnya RM5 untuk satu surprise bag bernilai asal RM12.
- Pelanggan tempah, datang pada waktu yang ditetapkan, tunjuk kod dan bayar di kaunter.

## Dokumen
| # | Dokumen | Isi |
|---|---|---|
| 01 | [Konsep dan nilai](docs/01-konsep-dan-nilai.md) | Masalah, penyelesaian, siapa yang untung |
| 02 | [Pasaran dan pembeza](docs/02-pasaran-dan-pembeza.md) | Kuala Terengganu dahulu, beza dengan ReMeal |
| 03 | [Reka bentuk produk](docs/03-reka-bentuk-produk.md) | Tiga peranan, aliran pengguna, skrin, status pesanan |
| 04 | [Seni bina dan stack](docs/04-seni-bina-dan-stack.md) | Perbandingan teknologi dan cadangan kos sifar |
| 05 | [Pangkalan data](docs/05-pangkalan-data.md) | Jadual, hubungan, kawalan akses (RLS), kunci stok |
| 06 | [Keselamatan makanan](docs/06-keselamatan-makanan.md) | Apa yang boleh dan tidak boleh dijual |
| 07 | [Bayaran dan komisen](docs/07-bayaran-dan-komisen.md) | Bayar di kedai, pesanan tidak diambil, komisen bulanan |
| 08 | [Roadmap](docs/08-roadmap.md) | MVP untuk pembangun beginner, Fasa 2 hingga 6 |
| 09 | [Bajet kos sifar](docs/09-bajet-kos-sifar.md) | Apa yang percuma dan bila kos mula masuk |
| 10 | [Panduan pemula](docs/10-panduan-pemula.md) | Setup komputer dan akaun, langkah demi langkah |
| 11 | [Pelancaran dan pitching](docs/11-pelancaran-dan-pitching.md) | Rintis 10 peniaga, metrik, laluan MARA/YPU |
| 12 | [Rintis tanpa kod](docs/12-rintis-tanpa-kod.md) | Uji permintaan 2–4 minggu dengan WhatsApp dan Google Form sebelum coding |

## Keputusan
| ADR | Tajuk | Status |
|---|---|---|
| [0001](docs/keputusan/0001-pwa-dahulu.md) | PWA dahulu | Diterima |
| [0002](docs/keputusan/0002-bayar-di-kedai.md) | Bayar di kedai untuk MVP | Diterima |
| [0003](docs/keputusan/0003-stack-teknikal.md) | Stack teknikal | Menunggu keputusan |

## Langkah seterusnya
1. Jalankan [rintis tanpa kod](docs/12-rintis-tanpa-kod.md) selama 2–4 minggu untuk uji permintaan.
2. Pilih stack dalam [ADR 0003](docs/keputusan/0003-stack-teknikal.md).
3. Ikut [panduan pemula](docs/10-panduan-pemula.md) untuk sediakan komputer dan akaun percuma.
4. Semak sama ada nama "ReBite" tersedia (SSM, domain, kedai aplikasi) sebelum pelancaran awam.
