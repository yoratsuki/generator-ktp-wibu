# Generator KTP Wibu - Tes Profil Animanga (Blogger & Web HTML)

Kuis kepribadian animanga berbahasa Indonesia dengan sistem penilaian **4 sumbu realistis** (tanpa opsi jebakan) yang langsung mencetak **Kartu Identitas Wibu (PNG HD 1200x760)** lewat HTML5 Canvas. Dirancang 100% client-side, ringan, dan tinggal tempel ke halaman statis Blogger atau web HTML biasa tanpa server.

**Live Demo:** [https://www.yoratsuki.my.id/p/generator-ktp-wibu.html](https://www.yoratsuki.my.id/p/generator-ktp-wibu.html)

## Preview

&lt;p&gt;
  &lt;img src=&quot;preview-awal.png&quot; alt=&quot;Preview Halaman Awal Generator KTP Wibu&quot; width=&quot;100%&quot; /&gt;
&lt;/p&gt;
&lt;p&gt;
  &lt;img src=&quot;preview-hasil.png&quot; alt=&quot;Preview Hasil Kartu KTP Wibu&quot; width=&quot;100%&quot; /&gt;
&lt;/p&gt;

## Fitur Utama

- **Sistem Penilaian 4 Sumbu Realistis:** Memetakan profil penikmat anime & manga lewat 10 pertanyaan nyata (Kedalaman vs Atmosfer, Ritme Konsumsi, Jalur Eksplorasi, dan Peran di Komunitas) menjadi 8 arketipe unik.
- **Cetak Kartu PNG HD (1200x760):** Kartu identitas bergaya Pure Manga Midnight lengkap dengan nomor registrasi otomatis, 4 bar indikator profil, catatan arketipe, dan tanda tangan otomatis.
- **Pas Foto 3x4 Lokal & Aman Privasi:** Pengunjung bisa mengunggah foto profil yang otomatis dipotong ke rasio 3x4 langsung di browser perangkat (tanpa pernah diunggah ke server).
- **3 Edisi Warna Kartu + Edit Cepat:** Pilihan tema **Midnight Gold**, **Ink Crimson**, dan **Moonlight Ice** yang bisa diganti instan bersama nama dan foto tanpa perlu mengulang tes.
- **Siap Bagikan:** Tombol unduh PNG HD satu klik dan tombol salin ringkasan teks profil untuk Discord, WhatsApp, atau media sosial.
- **Tanpa Database & Tanpa Login:** 100% HTML, CSS, dan Vanilla JavaScript dalam satu file siap pakai.

## Cara Pasang di Blogger

1. Unduh file `generator-ktp-wibu.html` dari repositori ini.
2. Masuk ke dashboard **Blogger** > menu **Halaman (Pages)** > klik **Halaman Baru**.
3. Ubah mode editor di kiri atas dari Tampilan Menulis ke **Tampilan HTML**.
4. Salin seluruh isi `generator-ktp-wibu.html`, tempel ke editor, lalu klik **Publikasikan**.

*(Bisa juga dijalankan langsung di web statis atau GitHub Pages dengan membungkusnya di dalam tag `<body>` standar.)*

## Kustomisasi Cepat

Buka file `generator-ktp-wibu.html`, lalu ubah bagian `CONFIG` di awal `<script>`:

```javascript
var CONFIG = {
  brandName: "NAMABRAND",
  siteDomain: "domainkamu.com",
  siteUrl: "https://domainkamu.com",
  nikPrefix: "KTW"
};
```

Lalu gunakan `Ctrl + F` untuk mengganti teks `NAMABRAND` di bagian HTML (badge & deskripsi bawah).

## Lisensi & Kredit

Dirilis di bawah lisensi **MIT License** oleh **YORATSUKI**. Bebas digunakan, dimodifikasi, dan dipasang di blog atau web kamu selama tetap mencantumkan kredit pembuat aslinya.
