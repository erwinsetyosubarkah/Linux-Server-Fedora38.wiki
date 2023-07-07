# Installasi dan Konfigurasi Nginx

* Sebelum menginstal Nginx di Fedora 38, penting untuk memastikan bahwa sistem telah terupgrad dengan paket terbaru. Ini akan memastikan bahwa  fitur terbaru dan perbaikan bug dan dapat menginstal Nginx tanpa masalah apa pun:
  * `sudo dnf upgrade --refresh`

* Setelah sistem Anda diperbarui, saatnya untuk menginstal Nginx. Untuk melakukannya, jalankan perintah berikut:
  * `sudo dnf install nginx`

* Perintah diatas akan mengunduh dan menginstal Nginx versi terbaru, bersama dengan semua dependensi yang diperlukan. Setelah instalasi selesai, kita dapat memulai layanan Nginx menggunakan perintah berikut:
  * `sudo systemctl start nginx`

* Untuk membuat nginx selalu dijalankan saat booting gunakan perintah berikut:
  * `sudo systemctl enable nginx`

* Untuk melihat apakah web server nginx sudah berjalan normal jalankan perintah berikut:
  * `sudo systemctl status nginx`
  * ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%201.png)

* Test juga dengan menggunakan browser dengan mengakses url -> localhost 
  * ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%202.png)


***
### Membuat Virtual Hosts pada Nginx
***
### Step 1 : Buat Struktur Direktori

* Nginx Virtual Host dapat mengembangkan banyak situs web pada satu mesin. Karena setiap situs web memiliki dokumentasi situs individual, Kita perlu membuat struktur direktori individual untuk menyimpan data.
* Setiap blok server harus memiliki direktori di dalam root dokumen (dalam hal ini didefinisikan ke direktori **_/var/www_**).
* Panduan ini menunjukkan cara membuat host virtual untuk dua server (_**website1.com**_ dan _**website2.com**_). Kita dapat menyesuaikan konfigurasi dan menyesuaikan untuk sumber daya masing-masing.

* Mulailah dengan menggunakan perintah berikut untuk membuat folder di dalam direktori _**/var/www**_ dengan perintah:
  * `sudo mkdir -p /var/www/website1.com/html`

* Kemudian, buat satu untuk situs web kedua dengan mengetik:
  * `sudo mkdir -p /var/www/website2.com/html`

* Selanjutnya, ubah kepemilikan file sehingga nginx dapat menambah, menghapus, atau memodifikasi file di direktori.
  * `sudo chown -R apache:apache /var/www/website1.com/html`

* Ulangi proses untuk direktori web kedua (pastikan untuk mengubah nama domain) dengan mengetik
  * `sudo chown -R apache:apache /var/www/website2.com/html`

* Terakhir, berikan izin membaca untuk semua file di dalam direktori **_/var/www_** menggunakan perintah chmod:
  * `sudo chmod -R 755 /var/www`

### Step 2 : Buat Halaman Demo untuk Virtual Host

* Langkah selanjutnya adalah membuat konten yang ingin Anda tampilkan di situs web yang dihosting di blok server Nginx. Cara termudah untuk mengilustrasikan prosesnya adalah dengan membuat halaman index.html untuk dua domain yang disebutkan sebelumnya.
* Gunakan editor teks Linux pilihan Anda untuk membuat dan membuka file index.html untuk situs web pertama. Dalam contoh ini, kami menggunakan Vi (tetapi Nano atau lainnya juga berfungsi dengan baik):
  * `vi /var/www/website1.com/html/index.html`

