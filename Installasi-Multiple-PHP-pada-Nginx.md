# Installasi Multiple PHP pada Nginx

## Step 1: Update Fedora system
   * Dapatkan pembaruan terkini untuk paket-paket yang sedang diinstal.
     ```
     sudo dnf update -y
     ```

## Step 2: Tambahkan Repositori REMI dan Enable Modul PHP
   * Untuk menambahkan repositori REMI ke sistem Fedora Anda, jalankan perintah yang diberikan di bawah ini.
     ```
     sudo dnf install https://rpms.remirepo.net/fedora/remi-release-$(rpm -E %fedora).rpm
     ```

   * Enable Modul PHP 7.3 dan 8.1
     default php 8.1
     ```
     sudo dnf module enable php:remi-8.1
     ```

   * install php 8.1
     ```
     sudo dnf install php php-common php-fpm
     ```
     ```
     sudo dnf install php-mysql php-pecl-memcache php-pecl-memcached php-gd php-mbstring php-mcrypt php-xml php-cli php-pear php-pdo
     ```

   * install php 7.3
     ```
     sudo dnf install php73 php73-php-common php73-php-fpm
     ```
     ```
     sudo dnf install php73-php-mysql php73-php-pecl-memcache php73-php-pecl-memcached php73-php-gd php73-php-mbstring php73-php-mcrypt php73-php-xml php73-php-cli php73-php-pear php73-php-pdo
     ```