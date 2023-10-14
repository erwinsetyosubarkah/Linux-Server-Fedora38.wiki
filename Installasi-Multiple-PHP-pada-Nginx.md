# Installasi Multiple PHP pada Nginx

## Step 1: Update Fedora system
   * Dapatkan pembaruan terkini untuk paket-paket yang sedang diinstal.
     ```
     sudo dnf update -y
     ```

## Step 2: Install tools yang diperlukan untuk kompilasi dan instalasi paket tar.gz
   * Jalankan perintah berikut untuk menginstal paket yang diperlukan:
     ```
     sudo dnf install autoconf libtool re2c bison libxml2-devel bzip2-devel libcurl-devel libpng-devel libicu-devel gcc-c++ libmcrypt-devel libwebp-devel libjpeg-devel openssl-devel -y
     ```

   * Install terlebih dahulu paket sqlite-devel karena untuk melakukan konfigurasi php membutuhkan sqlite3
     ```
     sudo dnf install sqlite-devel
     ```

## Step 3: Download dan install php 8.1
   * Download PHP 8.1 di php.net
     ```
     sudo wget https://www.php.net/distributions/php-8.1.24.tar.gz
     ```
    
   * Extarct paket php-8.1.24.tar.gz
     ```
     sudo tar -zxf php-8.1.24.tar.gz
     ```

   * Buat folder untuk menampung destinasi install modul php 8.1 di /usr/local
     ```
     sudo mkdir /usr/local/php81
     ```

   * Hapus paket php-8.1.24.tar.gz yang yang telah diextract tadi
     ```
     sudo rm php-8.1.24.tar.gz
     ```

   * Masuk ke folder hasil extract
     ```
     cd php-8.1.24
     ```

   * Lakukan konfigurasi dengan perintah ./configure --prefix=/usr/local/php81
     --prefix digunakan untuk mendefinisikan lokasi destinasi php81 akan diinstall
     ```
     sudo ./configure --prefix=/usr/local/php81
     ```
     ```
     sudo make
     ```
     ```
     sudo make install
     ```