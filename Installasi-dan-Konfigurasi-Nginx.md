# Installasi dan Konfigurasi Nginx

* Sebelum menginstal Nginx di Fedora 38, penting untuk memastikan bahwa sistem telah terupgrad dengan paket terbaru. Ini akan memastikan bahwa  fitur terbaru dan perbaikan bug dan dapat menginstal Nginx tanpa masalah apa pun:
  ```
  sudo dnf upgrade --refresh
  ```

* Setelah sistem Anda diperbarui, saatnya untuk menginstal Nginx. Untuk melakukannya, jalankan perintah berikut:
  ```
  sudo dnf install nginx
  ```

* Perintah diatas akan mengunduh dan menginstal Nginx versi terbaru, bersama dengan semua dependensi yang diperlukan. Setelah instalasi selesai, kita dapat memulai layanan Nginx menggunakan perintah berikut:
  ```
  sudo systemctl start nginx
  ```

* Untuk membuat nginx selalu dijalankan saat booting gunakan perintah berikut:
  ```
  sudo systemctl enable nginx
  ```

* Untuk melihat apakah web server nginx sudah berjalan normal jalankan perintah berikut:
  ```
  sudo systemctl status nginx
  ```
  <br> ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%201.png)

* Test juga dengan menggunakan browser dengan mengakses url -> localhost 
  <br>![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%202.png)


***
### Membuat Virtual Hosts pada Nginx
***
### Step 1 : Buat Struktur Direktori

<br> Nginx Virtual Host dapat mengembangkan banyak situs web pada satu mesin. Karena setiap situs web memiliki dokumentasi situs individual, Kita perlu membuat struktur direktori individual untuk menyimpan data.
<br> Setiap blok server harus memiliki direktori di dalam root dokumen (dalam hal ini didefinisikan ke direktori **_/var/www_**).
<br>Panduan ini menunjukkan cara membuat host virtual untuk dua server (_**website1.com**_ dan _**website2.com**_). Kita dapat menyesuaikan konfigurasi dan menyesuaikan untuk sumber daya masing-masing.

* Mulailah dengan menggunakan perintah berikut untuk membuat folder di dalam direktori _**/var/www**_ dengan perintah:
  ```
  sudo mkdir -p /var/www/website1.com/html
  ```

* Kemudian, buat satu untuk situs web kedua dengan mengetik:
  ```
  sudo mkdir -p /var/www/website2.com/html
  ```

* Selanjutnya, ubah kepemilikan file sehingga nginx dapat menambah, menghapus, atau memodifikasi file di direktori.
  ```
  sudo chown -R apache:apache /var/www/website1.com/html
  ```

* Ulangi proses untuk direktori web kedua (pastikan untuk mengubah nama domain) dengan mengetik
  ```
  sudo chown -R apache:apache /var/www/website2.com/html
  ```

* Terakhir, berikan izin membaca untuk semua file di dalam direktori **_/var/www_** menggunakan perintah chmod:
  ```
  sudo chmod -R 755 /var/www 
  ```

### Step 2 : Buat Halaman Demo untuk Virtual Host

<br>Langkah selanjutnya adalah membuat konten yang ingin Anda tampilkan di situs web yang dihosting di blok server Nginx. Cara termudah untuk mengilustrasikan prosesnya adalah dengan membuat halaman index.html untuk dua domain yang disebutkan sebelumnya.
* Gunakan editor teks Linux pilihan Anda untuk membuat dan membuka file index.html untuk situs web pertama. Dalam contoh ini, kami menggunakan Vi (tetapi Nano atau lainnya juga berfungsi dengan baik):
  ```
  vi /var/www/website1.com/html/index.html
  ```

* Setelah halaman Vi kosong terbuka, tekan i (untuk menyisipkan) dan tambahkan konten berikut:
  ````html 
  <html>
    <head>
      <title>Selamat datang di website pertama kami!</title>
    <head>
    <body>
      <h1>Kerja Bagus! Kamu telah membuat website1.com server block.</h1>
    <body>
  <html>

* Kemudian, simpan dan keluar dari file pertama.

* Ulangi langkah-langkah untuk domain kedua. Tapi, ingatlah untuk mengubah nama file menjadi _**website2**_:
  ```
  vi /var/www/website2.com/html/index.html
  ```

* Selain itu, tambahkan konten yang serupa dengan langkah sebelumnya, tetapi ubah spesifikasinya agar sesuai dengan domain kedua:
  ````html
  <html>
    <head>
      <title>Selamat datang di website kedua kami!</title>
    <head>
    <body>
      <h1>Kerja Bagus! Kamu telah membuat website2.com server block.</h1>
    <body>
  <html>

* Sekali lagi, simpan dan keluar dari file.


### Step 3: Siapkan Environment untuk File Blok Server

Sebelum kita menyiapkan host virtual untuk dua domain, kita perlu membuat dua direktori:
<br>_**Sites-available**_ direktori untuk menyimpan blok server.
<br>_**Sites-enabled**_ direktori yang akan memberi tahu Nginx tautan mana yang akan dipublikasikan dan mana yang memblokir berbagi konten dengan pengunjung.

* Gunakan perintah mkdir untuk membuat direktori baru menggunakan perintah:
  ```
  sudo mkdir /etc/nginx/sites-available
  ```
  ```
  sudo mkdir /etc/nginx/sites-enabled
  ```

* Kemudian, buka file konfigurasi Nginx dan modifikasi dengan menambahkan direktori yang mendukung situs:
  ```
  sudo vi /etc/nginx/nginx.conf
  ```

* Di dalam blok http, tambahkan dua baris berikut:
  ```
  include /etc/nginx/sites-enabled/*.conf;
  server_names_hash_bucket_size 64;
  ```
  ![gambar 3](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%203.jpg)
  Sementara baris pertama menginstruksikan Nginx untuk memeriksa direktori yang mengaktifkan situs, baris kedua meningkatkan berapa banyak memori yang dicadangkan untuk memeriksa beberapa nama domain.

* Simpan file dan keluar.

* Verifikasi file konfigurasi Nginx setelah melakukan perubahan apa pun untuk memastikan sintaksnya benar. Melakukannya dapat membantu menghindari kemungkinan kesalahan di masa mendatang.

  Uji file dengan perintah berikut:
  ```
  sudo nginx --t
  ```
  Namun, jika menemukan masalah dalam sintaks, output menentukan di mana kesalahannya dan bagaimana cara kembali dan memperbaikinya.


### Step 4 : Buat File Blok Server
Paket server web Nginx dilengkapi dengan blok server default dengan nama default.conf. Karena Anda perlu membuat blok server untuk setiap domain, cara termudah untuk melakukannya adalah dengan menyalin template yang ada dan memodifikasi spesifikasinya.

* Buat host virtual untuk situs web pertama dengan perintah cp untuk membuat salinan persis dari file tersebut:
  ```
  sudo cp /etc/nginx/conf.d/default.conf /etc/nginx/sites-available/website1.com.conf
  ```

* Buka file kloning dengan editor teks dengan perintah berikut:
  ```
  sudo vi /etc/nginx/sites-available/website1.com.conf
  ```

  Konten file akan muncul seperti pada gambar di bawah ini:
  ![gambar 4](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%204.jpg)

  ```
  server {
    listen  80;
    
    server_name website1.com www.website1.com;
    
    location / {
        root  /var/www/website1.com/html;
        index  index.php index.html index.htm;
        try_files $uri $uri/ =404;
    }

    error_page  500 502 503 504  /50x.html;
    location = /50x.html {
        root  /usr/share/nginx/html;
    }
  }
  ```

* Ada tiga (3) baris yang perlu Anda edit dalam file:
  <br>Nama_server harus sesuai dengan nama domain situs web pertama Anda. Pastikan untuk menyertakan alamat dengan dan tanpa www. awalan. Dengan demikian server akan mengenali kedua jenis permintaan dari pengunjung dan mengarahkan mereka ke konten yang sama.

  <br>Dalam contoh kami, nama_server akan menjadi:
  ```
  server name website1.com www.website1.com;
  ```

  <br>Ubah direktori root agar bertepatan dengan website1.com menggunakan perintah:
  ```
  root /var/www/website1.com/html;
  ```

  <br>Tambahkan perintah try_files dengan kesalahan 404 untuk contoh ketika server menerima permintaan untuk file dan direktori yang tidak dapat dilacak:
  ```
  try_files $uri $uri/ =404;
  ```

  <br>Pastikan untuk menyimpan file sebelum keluar. Setelah semua perubahan dilakukan, file konfigurasi akan muncul sebagai berikut:
  ![gambar 5](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%205.jpg)

* Ulangi proses untuk blok server kedua sambil mengubah detail agar sesuai dengan **_website2.com_**.

  <br>Ini termasuk menyalin file konfigurasi default dengan perintah:
  ```
  sudo cp /etc/nginx/conf.d/default.conf /etc/nginx/sites-available/website2.com.conf
  ```

  <br>Diikuti dengan membuka file dengan editor teks:
  ```
  sudo vi /etc/nginx/sites-available/website2.com.conf
  ```

  Edit konten dengan cara berikut:
  ```
  server name website2.com www.website2.com;
  ```

  ```
  try_files $uri $uri/ =404;
  ```

  ```
  root /var/www/website2.com/html;
  ```
  ![gambar 6](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%206.jpg)
  ```
  server {
    listen  80;
    
    server_name website2.com www.website2.com;
    
    location / {
        root  /var/www/website2.com/html;
        index  index.php index.html index.htm;
        try_files $uri $uri/ =404;
    }

    error_page  500 502 503 504  /50x.html;
    location = /50x.html {
        root  /usr/share/nginx/html;
    }
  }
  ```

### Step 5 : Aktifkan File Blok Server
<br>Untuk mengaktifkan file host virtual, buat tautan simbolis di direktori yang mengaktifkan situs dengan perintah:
```
sudo ln -s /etc/nginx/sites-available/website1.com.conf /etc/nginx/sites-enabled/website1.com.conf
```

```
sudo ln -s /etc/nginx/sites-available/website2.com.conf /etc/nginx/sites-enabled/website2.com.conf
```
<br>Agar perubahan terjadi, pastikan untuk me-restart Nginx:
```
sudo systemctl restart nginx
```

### Step 6 : Konfigurasi File Host
<br>Jika Anda menggunakan domain contoh alih-alih yang berfungsi, ubah file host untuk mengalihkan permintaan ke server pribadi virtual (VPS) yang telah Anda buat.

* Buka file host di editor teks:
  ```
  sudo vi /etc/hosts
  ```
* Edit dua baris berikut di bawah konten yang ada, sambil menentukan alamat IP VPS:
  ```
  ip_address website1.com
  ip_address website2.com
  ```
* Simpan dan keluar dari file.

### Step 7 : Verifikasi Penyiapan Blok Server
<br>Untuk memverifikasi penyiapan blok server, navigasikan ke situs web yang Anda buat untuk dihosting di blok server.

<br>Buka browser dan ketik URL domain pertama:
```
www.website1.com
```
![gambar 7](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%207.jpg)

<br>Buka browser dan ketik URL domain kedua:
```
www.website2.com
```
![gambar 8](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20dan%20Konfigurasi%20Nginx/gambar%208.jpg)

<br>Anda akan melihat konten yang dibuat untuk halaman demo di Langkah 2.
