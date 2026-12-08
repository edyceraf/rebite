# ADR 0001: PWA dahulu

- **Status:** Diterima
- **Tarikh:** 9 Disember 2026

## Konteks
ReBite perlu berfungsi di telefon Android dan iPhone. Membina dua aplikasi asli memerlukan dua kod sumber, akaun pembangun kedai aplikasi (ada yuran) dan proses semakan kedai aplikasi. Pembangun ialah beginner dan modal ialah RM0.

## Keputusan
Bina **Progressive Web App (PWA)**: aplikasi web yang dibuka melalui pautan dan boleh ditambah ke skrin utama telefon.

## Kesan
- Satu kod sumber untuk semua peranti; kemas kini terus tanpa semakan kedai aplikasi.
- Tiada yuran akaun pembangun.
- Notifikasi push pada iPhone ada had berbanding aplikasi asli. MVP tidak bergantung pada notifikasi push.
- Aplikasi asli boleh dipertimbangkan selepas ada bukti permintaan.
