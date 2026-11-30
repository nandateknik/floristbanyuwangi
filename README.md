# Daizy Florist Banyuwangi — GitHub Pages

Website company profile dan katalog statis berbasis Jekyll, HTML, CSS, dan JavaScript.

## Data bisnis
- Nama: Daizy Florist Banyuwangi
- WhatsApp: 6285124168225
- Alamat: Jl. Yos Sudarso, Klatak, Banyuwangi
- Instagram: @daizyflorist
- Jam yang diberikan: 08.00–20.00 WIB (hari operasional belum ditentukan)
- Harga: simulasi mulai Rp200.000, belum harga final
- Foto: foto stok Unsplash sebagai placeholder, wajib diganti dengan foto asli sebelum peluncuran final.

## 1. Buat repository
1. Login ke https://github.com/
2. Buat repository Public bernama `daizy-florist`.
3. Upload seluruh isi ZIP ini ke root repository. Jangan mengunggah folder `daizy-florist` sebagai satu folder bersarang.
4. Pastikan `index.html`, `_config.yml`, `assets/`, dan folder lain berada langsung di root repository.

## 2. Atur username GitHub
Edit `_config.yml`:
```yaml
url: "https://USERNAME.github.io"
baseurl: "/daizy-florist"
```
Ganti `USERNAME` dengan username GitHub Anda. Contoh username `tokobunga123`:
```yaml
url: "https://tokobunga123.github.io"
baseurl: "/daizy-florist"
```

## 3. Aktifkan GitHub Pages
1. Buka repository → Settings → Pages.
2. Pada Build and deployment, pilih Deploy from a branch.
3. Pilih branch `main` dan folder `/ (root)`.
4. Klik Save.
5. Setelah build selesai, website akan tersedia di `https://USERNAME.github.io/daizy-florist/`.

## 4. Jika nanti membeli domain sendiri
Misalnya domain final `daizyflorist.com`:
1. Atur DNS domain sesuai instruksi terbaru GitHub Pages.
2. Ubah `_config.yml` menjadi:
```yaml
url: "https://daizyflorist.com"
baseurl: ""
```
3. Buat file `CNAME` di root dengan isi `daizyflorist.com`.
4. Masukkan custom domain pada Settings → Pages.
5. Aktifkan Enforce HTTPS setelah sertifikat tersedia.
Jangan membuat CNAME sebelum domain benar-benar dimiliki dan DNS dikonfigurasi.

## 5. SEO setelah website online
1. Daftarkan website di Google Search Console.
2. Kirim sitemap `https://USERNAME.github.io/daizy-florist/sitemap.xml`.
3. Periksa homepage dan halaman produk dengan URL Inspection.
4. Uji JSON-LD menggunakan Rich Results Test dan Schema Markup Validator.
5. Lengkapi Google Business Profile dengan alamat, jam, kategori, foto, dan nomor bisnis yang benar.
6. Minta ulasan hanya dari pelanggan nyata.

## Catatan sebelum publikasi
- Harga Rp200.000 masih simulasi. Konfirmasi harga, paket, ukuran, ongkos kirim, dan ketersediaan sebelum dipublikasikan sebagai penawaran final.
- Foto Unsplash hanya ilustrasi. Ganti dengan foto asli toko dan produk Daizy Florist agar pengunjung tidak mengira foto stok sebagai dokumentasi aktual.
- Alamat belum memiliki nomor bangunan/kode pos. Lengkapi jika tersedia.
- Jam 08.00–20.00 WIB sudah ditampilkan, tetapi hari operasional belum dikonfirmasi.
- Jangan menambahkan rating, testimoni, jumlah penjualan, pengiriman gratis, atau same-day delivery yang belum terverifikasi.
- Website statis: tidak memiliki database, keranjang, login, atau dashboard admin. Pemesanan dilakukan melalui WhatsApp.

## Mengubah katalog
Edit halaman di folder `produk/`. Setiap detail produk memiliki file `index.html`. Sitemap Jekyll akan memasukkan halaman baru secara otomatis selama halaman memiliki front matter.
