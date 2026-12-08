# 10. Panduan pemula

Panduan ini untuk menyediakan komputer dan akaun sebelum menulis kod pertama. Ia mengandaikan stack cadangan (Next.js + Supabase). Jika [ADR 0003](keputusan/0003-stack-teknikal.md) memilih stack lain, langkah 4 dan seterusnya akan dikemas kini.

## 1. Pasang alat (Windows)
| Alat | Kegunaan | Sahkan dengan |
|---|---|---|
| Git | Simpan sejarah kod | `git --version` |
| Node.js versi LTS | Jalankan Next.js | `node --version` dan `npm --version` |
| VS Code | Editor kod | Buka aplikasi |
| GitHub CLI (`gh`) | Urus repo dari terminal | `gh auth status` |

Sambungan VS Code yang membantu: ESLint, Prettier, Tailwind CSS IntelliSense.

## 2. Akaun percuma
1. **GitHub**: sudah ada; repo `rebite` ialah private.
2. **Supabase** (supabase.com): cipta organisasi dan satu projek bernama `rebite-dev`. Pilih region yang paling dekat dengan Malaysia, contohnya Singapura.
3. **Cloudflare** (cloudflare.com): untuk hosting nanti.

Simpan kata laluan pangkalan data Supabase dalam pengurus kata laluan. **Jangan** letak dalam repo.

## 3. Klon repo
```bash
cd ~/Desktop
gh repo clone edyceraf/rebite ReBite   # jika belum ada dalam komputer
cd ReBite
git pull
```

## 4. Cipta projek Next.js (bila stack disahkan)
```bash
npx create-next-app@latest app --typescript --tailwind --eslint --app
cd app
npm run dev
```
Buka `http://localhost:3000`. Jika halaman Next.js muncul, setup berjaya.

## 5. Sambung ke Supabase
1. Dalam Supabase: Project Settings → API. Salin **Project URL** dan **anon public key**.
2. Cipta fail `app/.env.local`:
   ```
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   ```
3. `.env.local` sudah diabaikan oleh `.gitignore`. Semak dengan `git status`: fail ini **tidak boleh** muncul.
4. Kunci `service_role` **jangan sekali-kali** diletak dalam frontend atau repo.

## 6. Cara kerja harian dengan Git
```bash
git checkout -b ciri/nama-ciri   # cabang baharu untuk setiap ciri
# ... tulis kod ...
git add .
git commit -m "Tambah borang listing peniaga"
git push -u origin ciri/nama-ciri
gh pr create --fill               # buka pull request, semak, kemudian merge
```

## 7. Cara belajar sambil membina
- Bina satu skrin pada satu masa, dan deploy setiap minggu.
- Bila tersekat, salin mesej ralat yang tepat dan cari, atau tanya. Jangan ubah banyak benda serentak.
- Uji RLS dengan dua akaun berbeza: pastikan akaun A tidak boleh melihat data akaun B.
- Tulis nota ringkas dalam `docs/` setiap kali membuat keputusan penting.
