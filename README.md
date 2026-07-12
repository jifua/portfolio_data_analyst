# my-portfolio — Fitria Rozi (Data Analyst)

Portofolio interaktif dengan struktur file sesuai standar, desain
presisi tinggi bertema analitis: Navy Blue (kepercayaan), Slate Gray
(modern), Teal/Emerald (pertumbuhan & data) di atas latar putih/abu
sangat muda — supaya grafik dan visual proyek menonjol.

## Struktur File

```
my-portfolio/
├── index.html                              ← halaman utama
├── styles.css                              ← semua CSS (terpisah dari HTML)
├── assets/
│   ├── photo-hero.jpg                      ← foto profil
│   └── cert-1.jpg ... cert-5.jpg           ← foto sertifikat
├── projects/
│   └── proj-*.jpg                          ← screenshot dashboard/chart tiap studi kasus
├── CV_Fitria_Rozi_Data_Analyst.pdf         ← CV
└── Portfolio_Fitria_Rozi_Data_Analyst.pdf  ← Portofolio lengkap PDF
```

## Struktur Halaman (sesuai brief)

1. **Hero** — foto profil, nama, tagline berorientasi hasil bisnis
   ("Mengubah Data Mentah Jadi Keputusan Bisnis yang Terukur")
2. **About Me** — narasi persuasif tentang value & cara kerja, plus
   3 value proposition dengan ikon
3. **Skills/Services** — 6 kartu kemampuan dengan badge ikon warna
   (CLN, EDA, SQL, BI, PY, ML) + strip sertifikasi dengan foto
4. **Portfolio** — 5 studi kasus ditulis dengan metode **STAR**
   (Situation, Task, Action, Result), masing-masing dengan screenshot
   asli dan link GitHub
5. **Contact** — CTA ganda: **Email** dan **WhatsApp** (`wa.me` link
   langsung ke nomor kamu)

## Soal Bagian "Testimonials/Logo Klien"

Sesuai kesepakatan kita, bagian ini **sengaja dilewati dulu** karena
belum ada klien/testimoni nyata untuk ditampilkan. Kalau nanti sudah
ada pengalaman kerja/freelance dengan hasil yang bisa didokumentasikan,
tinggal minta bantuan saya untuk menambahkan section ini di antara
"Portfolio" dan "Contact".

## Kenapa Ikon Skill Berupa Teks (Bukan Gambar)

Badge skill (CLN, EDA, SQL, dst.) sengaja dibuat sebagai teks berwarna,
bukan file gambar ikon terpisah — ini pilihan desain "monogram" yang
konsisten dengan gaya tipografi mono (JetBrains Mono) di seluruh
halaman, sekaligus membuat halaman lebih ringan (nol request gambar
tambahan untuk ikon).

## Cara Ganti Nomor WhatsApp

Kalau nomor WhatsApp berubah, cari-ganti di `index.html`:
```
https://wa.me/6282384117474
```
Format: `62` (kode negara Indonesia) + nomor HP tanpa angka `0` di depan.

## Cara Deploy

```bash
git init
git add .
git commit -m "Redesign portofolio: layout STAR, ikon skill, tema terang navy-slate-teal"
git remote add origin https://github.com/USERNAME/my-portfolio.git
git branch -M main
git push -u origin main
```

Lalu vercel.com → **Add New Project** → import repo → **Deploy**
(Framework Preset "Other", tanpa Environment Variables).
