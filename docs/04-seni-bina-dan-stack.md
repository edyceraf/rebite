# 04. Seni bina dan stack

Keputusan akhir direkod dalam [ADR 0003](keputusan/0003-stack-teknikal.md). Dokumen ini membandingkan pilihan dan memberi satu cadangan.

## Kriteria
1. **Kos RM0** pada peringkat rintis.
2. **Mesra beginner:** sedikit bahagian untuk dipelajari dan dijaga.
3. **Selamat secara lalai:** kawalan akses data tidak bergantung pada kod yang ditulis sendiri sahaja.
4. **Boleh berkembang** ke Fasa 2–6 tanpa bina semula.

## Pilihan
| | A. Next.js + Supabase | B. FastAPI + Supabase | C. Supabase + HTML/JS ringkas |
|---|---|---|---|
| Bahagian untuk dijaga | 1 aplikasi + Supabase | API Python + frontend + Supabase | 1 laman statik + Supabase |
| Bahasa | TypeScript | Python + JavaScript | JavaScript |
| Hosting percuma | Cloudflare Pages/Workers | Frontend percuma; API Python perlukan pelayan sendiri | Cloudflare Pages |
| PWA | Ya, dengan konfigurasi | Ya, pada frontend | Ya, manual |
| Keluk belajar | Sederhana | Tinggi (dua projek) | Rendah pada awal, sukar bila aplikasi membesar |
| Komuniti dan contoh | Sangat banyak (Next.js + Supabase) | Banyak, tetapi gabungan ini kurang contoh | Sedikit untuk aplikasi sebesar ini |

## Cadangan: A. Next.js + Supabase, dihos di Cloudflare
- **Satu projek sahaja** untuk dipelajari, dibina dan dideploy.
- **Supabase** menyediakan pangkalan data PostgreSQL, log masuk, storan gambar dan **Row Level Security (RLS)**. RLS bermaksud pangkalan data sendiri yang menghalang pelanggan membaca data orang lain, walaupun kod frontend ada pepijat.
- **Cloudflare Pages/Workers** untuk hosting. Vercel juga popular untuk Next.js, tetapi setahu saya pelan percuma Vercel (Hobby) hanya untuk kegunaan bukan komersial. ReBite mengambil komisen, jadi ia aktiviti komersial. **Perlu disahkan** dalam terma semasa sebelum memilih.
- Pilihan B lebih dekat dengan pengalaman Python, tetapi ia menggandakan kerja (dua projek) dan API Python memerlukan pelayan yang sentiasa hidup. Ini bercanggah dengan matlamat kos sifar.

## Komponen lain (kos sifar)
| Keperluan | Pilihan | Nota |
|---|---|---|
| Peta | OpenStreetMap + Leaflet | Percuma. Google Maps perlukan akaun billing dengan kad |
| Log masuk | Emel (magic link / kata laluan) atau Google | Tiada SMS, kerana SMS berkos |
| Gambar | Supabase Storage | Mampatkan gambar sebelum muat naik |
| Analitik | Cloudflare Web Analytics atau PostHog (pelan percuma) | Tanpa kuki pengiklanan |
| Emel sistem | Emel lalai Supabase pada awal | Ada had kadar pada pelan percuma; perlu SMTP sendiri bila pengguna bertambah |
| Domain | Subdomain percuma (contoh `rebite.pages.dev`) | Beli domain sendiri bila rintis bermula |

## Had pelan percuma (perlu disahkan semasa setup)
Had free tier berubah dari semasa ke semasa. Angka di bawah sengaja tidak ditulis; **semak halaman harga semasa**:
- **Supabase Free:** saiz pangkalan data, storan fail, bilangan pengguna aktif bulanan, dan **projek dijeda jika tidak aktif untuk satu tempoh**. Ini penting semasa rintis: buka projek secara berkala atau naik taraf bila ada peniaga aktif.
- **Cloudflare Pages/Workers Free:** bilangan build sebulan dan permintaan sehari.
- **PostHog Free:** bilangan event sebulan.

## Gambaran seni bina
```mermaid
flowchart LR
    U[Pelanggan / Peniaga / Admin<br/>telefon, pelayar] --> W[Aplikasi Next.js PWA<br/>Cloudflare]
    W --> AU[Supabase Auth]
    W --> DB[(Supabase PostgreSQL<br/>+ RLS)]
    W --> ST[Supabase Storage<br/>gambar makanan]
    W --> MAP[OpenStreetMap tiles]
    DB --> FN[Fungsi Postgres<br/>tempah_atomik, jana_kod]
```

## Keselamatan
- Kunci rahsia (service role key Supabase) **tidak pernah** diletak dalam kod frontend atau repo. Simpan dalam pemboleh ubah persekitaran hosting.
- Fail `.env` diabaikan oleh Git (lihat `.gitignore`); sediakan `.env.example` tanpa nilai.
- Semua jadual dilindungi RLS sebelum data sebenar dimasukkan. Lihat [05](05-pangkalan-data.md).
