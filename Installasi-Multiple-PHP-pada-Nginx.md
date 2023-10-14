# Installasi Multiple PHP pada Nginx

## Step 1: Update Fedora system
   * Dapatkan pembaruan terkini untuk paket-paket yang sedang diinstal.
     ```
     sudo dnf update -y
     ```

## Step 2: Tambahkan Repositori REMI dan install tools yang diperlukan untuk kompilasi
   * Untuk menambahkan repositori REMI ke sistem Fedora Anda, jalankan perintah yang diberikan di bawah ini.
     ```
     sudo dnf install https://rpms.remirepo.net/fedora/remi-release-$(rpm -E %fedora).rpm
     ```

   * jalankan perintah berikut untuk menginstal paket yang diperlukan:
     ```
     sudo dnf install autoconf libtool re2c bison libxml2-devel bzip2-devel libcurl-devel libpng-devel libicu-devel gcc-c++ libmcrypt-devel libwebp-devel libjpeg-devel openssl-devel -y
     ```

