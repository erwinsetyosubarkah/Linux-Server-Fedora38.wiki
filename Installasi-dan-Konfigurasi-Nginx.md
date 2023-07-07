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