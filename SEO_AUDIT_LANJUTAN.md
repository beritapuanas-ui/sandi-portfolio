# Audit SEO lanjutan SANDIC

Tanggal audit: 2026-12-29  
Cakupan: source repository `main` dan halaman HTML portofolio yang tersimpan di repo. Ini bukan hasil crawl HTTP seluruh URL live.

## Ringkasan

- Halaman utama memiliki satu H1: **Sandi Ceriadi**.
- Terdapat 23 H2 di source HTML. Sebagian merupakan bagian/landing section untuk katalog sistem dan tools.
- 14 gambar memiliki atribut alt; tidak ditemukan gambar tanpa alt pada source yang diperiksa.
- Semua tautan fragmen internal yang ditemukan (`#profil`, `#karya`, `#keahlian`, `#sistem`, `#folder-tools`, `#kontak`) memiliki target ID di source.
- Source halaman menautkan 19 path aplikasi internal: `/jasa`, `/denah`, `/properti`, `/musik`, `/rumus`, `/sholat`, `/vendor`, `/jodoh`, `/game`, `/iklan`, `/affiliate`, `/analisa-bisnis`, `/kerja`, `/jadwal`, `/kuliner`, `/berita`, `/komunitas`, `/kajian-islam`, dan `/laporan-sandi`.
- `sitemap.xml` pada branch perbaikan ini telah diisi dengan homepage dan 19 path aplikasi internal yang tertaut dari homepage (20 URL total). Daftar path berasal dari source HTML repo, bukan hasil crawl HTTP live; status, canonical, dan indexability masing-masing URL tetap perlu diverifikasi.
- README dan `src/worker.js` memberi peringatan bahwa Worker live mempunyai gate/KV dan source Worker di repo tidak boleh langsung dideploy menimpa Worker live tanpa memeriksa logika tersebut. File Worker repo yang diperiksa hanya menyajikan HTML statis dan tidak memperlihatkan implementasi route aplikasi tersebut.

## Temuan dan tindakan

### 1. Tautan internal dan halaman aplikasi — perlu crawl live

19 path di atas ditemukan sebagai tautan pada homepage. Sebelum memasukkannya sebagai URL sitemap, periksa masing-masing di live:
- status HTTP 200 dan tidak redirect ke halaman yang salah;
- canonical mengarah ke URL final yang benar;
- tidak ada meta robots `noindex` yang disengaja;
- konten utama unik, dapat dirender tanpa interaksi yang memerlukan login/gate;
- halaman bukan duplikat tipis dari halaman lain.

**Status:** daftar path dari source teridentifikasi dan dimasukkan ke sitemap branch. Status HTTP, canonical, redirect, dan indexability belum terverifikasi dari lingkungan audit ini. Karena laporan sitemap live sebelumnya menyebut 19 URL, perbedaan jumlah dengan sitemap branch (20 URL) perlu dicocokkan sebelum merge.

### 2. Struktur heading dan konten

Satu H1 utama sudah ada. Namun, source memuat banyak H2 untuk berbagai aplikasi dan layanan. Pastikan setiap bagian memiliki tujuan pencarian yang jelas dan isi deskriptif yang cukup, bukan hanya nama produk atau tautan. Untuk halaman aplikasi yang memang ingin diranking, buat landing page unik dengan:
- judul dan meta description yang spesifik pada kebutuhan pengguna;
- H1 tunggal yang menjelaskan fungsi aplikasi;
- ringkasan manfaat, fitur, cara kerja, dan contoh penggunaan;
- FAQ yang benar-benar menjawab pertanyaan;
- tautan kontekstual kembali ke portofolio dan ke aplikasi terkait.

Hindari membuat halaman tipis hanya untuk menambah jumlah URL sitemap.

### 3. Sitemap

Sitemap branch ini memuat 20 URL (homepage + 19 path internal). Ini disusun dari tautan homepage, bukan crawl live. Sebelum merge, cocokkan dengan sitemap live yang sebelumnya dilaporkan berisi 19 URL dan keluarkan path yang tidak merespons 200, bukan canonical, noindex, atau bukan landing page yang layak diindeks.

### 4. Source Worker dan risiko deployment

`README.md` secara eksplisit memperingatkan adanya gate/KV di Worker live. `src/worker.js` di repo tidak memuat handler route yang setara pada source yang diperiksa. Karena itu, jangan deploy file ini secara langsung ke Worker live tanpa sinkronisasi logika gate/KV dan route. Audit ini tidak mengubah konfigurasi Cloudflare, secrets, KV, atau deployment.

## Pemeriksaan yang masih dibutuhkan di lingkungan live

1. Crawl 19 URL dan rekam status HTTP, redirect, title, H1, canonical, robots, dan jumlah kata/konten utama.
2. Jalankan Google Search Console URL Inspection untuk homepage dan URL prioritas; periksa status indexing dan canonical yang dipilih Google.
3. Jalankan PageSpeed Insights mobile dan desktop; catat LCP, INP, CLS, serta peluang perbaikan.
4. Jalankan Rich Results Test untuk memvalidasi JSON-LD yang benar-benar disajikan live.
5. Setelah halaman lolos pemeriksaan, kirim ulang sitemap live melalui Search Console bila ada perubahan.

## Batas audit

Akses langsung ke sitemap dan halaman Worker live tidak berhasil pada sesi audit ini. Karena itu tidak ada klaim bahwa 19 URL telah diuji HTTP, terindeks Google, atau lolos Core Web Vitals. Hasil di atas dibedakan antara temuan source repository dan informasi sitemap live yang dilaporkan pemilik.
