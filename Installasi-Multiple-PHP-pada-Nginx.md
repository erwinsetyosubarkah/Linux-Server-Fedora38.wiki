# Installasi Multiple PHP pada Nginx

## Step 1: Update Fedora system
   * Dapatkan pembaruan terkini untuk paket-paket yang sedang diinstal.
     ```
     sudo dnf update -y
     ```

## Step 2: Install tools yang diperlukan untuk kompilasi dan instalasi paket tar.gz
   * Jalankan perintah berikut untuk menginstal paket yang diperlukan:
     ```
     sudo dnf install autoconf libtool re2c bison libxml2-devel bzip2-devel libcurl-devel libpng-devel libicu-devel gcc-c++ libmcrypt-devel libwebp-devel libjpeg-devel openssl-devel libnsl -y
     ```

   * Install terlebih dahulu paket sqlite-devel karena untuk melakukan konfigurasi php membutuhkan sqlite3
     ```
     sudo dnf install sqlite-devel mysql-devel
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
     sudo ./configure --prefix=/usr/local/php81 --enable-fpm --disable-short-tags --with-openssl --with-pcre-regex --with-pcre-jit --with-zlib --enable-bcmath --with-bz2 --enable-calendar --with-curl --enable-exif --with-gd --enable-intl --enable-mbstring --with-mysqli --enable-pcntl --with-pdo-mysql --enable-soap --enable-sockets --with-xmlrpc --enable-zip --with-webp-dir --with-jpeg-dir --with-png-dir --with-oci8=shared,instantclient,/usr/local/oracle/instantclient_12_2 --with-pdo-oci=instantclient,/usr/local/oracle/instantclient_12_2,12.2.0.1.0
     ```
     ```
     sudo make
     ```
     ```
     sudo make install
     ```

  * Copy php.ini-production dari folder hasil extract ke folder lib pada folder destinasi install 
    ```
    sudo cp php.ini-production /usr/local/php81/lib/php.ini
    ```

  * Konfigurasi timezone dengan mencari setting _**date.timezone**_ dan isi menjadi _**Asia/Jakarta**_ 
    ```
    sudo vi /usr/local/php81/lib/php.ini
    ```

  * Load konfigurasi php.ini
    ```
    sudo /usr/local/php81/bin/php --ini
    ```

  * Copy php-fpm.conf.default dari folder etc destinasi install ke folder etc destinasi install menjadi php-fpm.conf 
    ```
    sudo cp /usr/local/php81/etc/php-fpm.conf.default /usr/local/php81/etc/php-fpm.conf
    ```

  * Buat folder /usr/local/php81/etc/php-fpm.d/ 
    ```
    sudo mkdir /usr/local/php81/etc/php-fpm.d/
    ```

  * Download file [www.conf](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/www.conf) dan letakan di folder /usr/local/php81/etc/php-fpm.d/ dengan nama [www.conf](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/www.conf) kemudian letakan di dalam folder /usr/local/php81/etc/php-fpm.d/

  * Setting access port untuk php 81 misalkan port 9081
    silahkan buka file www.conf
    ```
    sudo vi /usr/local/php81/etc/php-fpm.d/www.conf
    ```

  * Kemudian rubah baris berikut ini
    ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Multiple%20PHP%20pada%20Nginx/gambar%201.png)
   
  * Buat folder php-fpm
    ```
    sudo mkdir /usr/local/php81/var/run/php-fpm
    ```
  * Buat file php81-fpm.service
    ```
    sudo vi /usr/lib/systemd/system/php81-fpm.service
    ```

  * Berikut isi dari file php81-fpm.service
    ```
    [Unit]
    Description=The PHP 8.1 FastCGI Process Manager
    After=network.target

    [Service]
    Type=simple
    PIDFile=/usr/local/php81/var/run/php-fpm/php-fpm.pid
    ExecStart=/usr/local/php81/sbin/php-fpm --nodaemonize --fpm-config /usr/local/php81/etc/php-fpm.d/www.conf
    ExecReload=/bin/kill -USR2 $MAINPID

    [Install]
    WantedBy=multi-user.target
    ```
  * Kemudian jalankan perintah berikut
    ```
    sudo systemctl daemon-reload
    sudo systemctl enable php81-fpm.service
    sudo systemctl start php81-fpm.service
    sudo systemctl status php81-fpm.service
    ```

  * Cek php version 
    ```
    /usr/local/php81/bin/php -v
    ```

  * Jika sudah berhasil silahkan keluar dari folder php-8.1.24 (mundur satu tingkat directori/folder)
    ```
    cd ..
    ```

  * Lalu hapus folder php-8.1.24 yang sudah tidak digunakan
    ```
    sudo rm -r php-8.1.24
    ```

## Step 3: Download dan install php 7.3
   * Download PHP 7.3 di php.net
     ```
     sudo wget https://museum.php.net/php7/php-7.3.27.tar.gz
     ```
    
   * Extarct paket php-7.3.27.tar.gz
     ```
     sudo tar -zxf php-7.3.27.tar.gz
     ```

   * Buat folder untuk menampung destinasi install modul php 7.3 di /usr/local
     ```
     sudo mkdir /usr/local/php73
     ```

   * Hapus paket php-7.3.27.tar.gz yang yang telah diextract tadi
     ```
     sudo rm php-7.3.27.tar.gz
     ```

   * Masuk ke folder hasil extract
     ```
     cd php-7.3.27
     ```

   * Lakukan konfigurasi dengan perintah ./configure --prefix=/usr/local/php73
     --prefix digunakan untuk mendefinisikan lokasi destinasi php73 akan diinstall
     ```
     sudo ./configure --prefix=/usr/local/php73 --enable-fpm --disable-short-tags --with-openssl --with-pcre-regex --with-pcre-jit --with-zlib --enable-bcmath --with-bz2 --enable-calendar --with-curl --enable-exif --with-gd --enable-intl --enable-mbstring --with-mysqli --enable-pcntl --with-pdo-mysql --enable-soap --enable-sockets --with-xmlrpc --enable-zip --with-webp-dir --with-jpeg-dir --with-png-dir --with-oci8=shared,instantclient,/usr/local/oracle/instantclient_12_2 --with-pdo-oci=instantclient,/usr/local/oracle/instantclient_12_2,12.2.0.1.0
     ```
     ```
     sudo make
     ```
     ```
     sudo make install
     ```

  * Copy php.ini-production dari folder hasil extract ke folder lib pada folder destinasi install 
    ```
    sudo cp php.ini-production /usr/local/php73/lib/php.ini
    ```
  * Konfigurasi timezone dengan mencari setting _**date.timezone**_ dan isi menjadi _**Asia/Jakarta**_ 
    ```
    sudo vi /usr/local/php73/lib/php.ini
    ```

  * Load konfigurasi php.ini
    ```
    sudo /usr/local/php73/bin/php --ini
    ```

  * Copy php-fpm.conf.default dari folder etc destinasi install ke folder etc destinasi install menjadi php-fpm.conf 
    ```
    sudo cp /usr/local/php73/etc/php-fpm.conf.default /usr/local/php73/etc/php-fpm.conf
    ```

  * Buat folder /usr/local/php73/etc/php-fpm.d/ 
    ```
    sudo mkdir /usr/local/php73/etc/php-fpm.d/
    ```

  * Download file [www.conf](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/www.conf) dan letakan di folder /usr/local/php73/etc/php-fpm.d/ dengan nama [www.conf](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/www.conf) kemudian letakan di dalam folder /usr/local/php73/etc/php-fpm.d/

  * Setting access port untuk php 73 misalkan port 9073
    silahkan buka file www.conf
    ```
    sudo vi /usr/local/php73/etc/php-fpm.d/www.conf
    ```

  * Kemudian rubah baris berikut ini
    ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Multiple%20PHP%20pada%20Nginx/gambar%202.png)

  * Buat folder php-fpm
    ```
    sudo mkdir /usr/local/php73/var/run/php-fpm
    ```
  * Buat file php73-fpm.service
    ```
    sudo vi /usr/lib/systemd/system/php73-fpm.service
    ```

  * Berikut isi dari file php73-fpm.service
    ```
    [Unit]
    Description=The PHP 7.3 FastCGI Process Manager
    After=network.target

    [Service]
    Type=simple
    PIDFile=/usr/local/php73/var/run/php-fpm/php-fpm.pid
    ExecStart=/usr/local/php73/sbin/php-fpm --nodaemonize --fpm-config /usr/local/php73/etc/php-fpm.d/www.conf
    ExecReload=/bin/kill -USR2 $MAINPID

    [Install]
    WantedBy=multi-user.target
    ```
  * Kemudian jalankan perintah berikut
    ```
    sudo systemctl daemon-reload
    sudo systemctl enable php73-fpm.service
    sudo systemctl start php73-fpm.service
    sudo systemctl status php73-fpm.service

  * Cek php version 
    ```
    /usr/local/php73/bin/php -v
    ```

  * Jika sudah berhasil silahkan keluar dari folder php-7.3.27 (mundur satu tingkat directori/folder)
    ```
    cd ..
    ```

  * Lalu hapus folder php-7.3.27 yang sudah tidak digunakan
    ```
    sudo rm -r php-7.3.27
    ```

## Step 4: Konfigurasi vhost pada web server nginx dan membuat symlink

  * Melakukan konfigurasi conf nginx untuk website1.com dan website2.com (lihat cara membuatnya di [Instalasi dan Konfigurasi Nginx](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-dan-Konfigurasi-Nginx)
  * Buka file website1.com.conf pada folder /etc/nginx/sites-available/
    ```
    sudo vi /etc/nginx/sites-available/website1.com.conf
    ```
  * Tambahkan baris berikut untuk membuat block vhost website1 menggunakan php81 melalui port 9081
    ```
    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    location ~ \.php$ {
            root    /var/www/website1.com/html/;
            fastcgi_pass   127.0.0.1:9081;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            include         fastcgi_params;
            include /etc/nginx/fastcgi_params;

    }
    ```

  * Maka akan menjadi seperti gambar dibawah ini
    ![gambar 3](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Multiple%20PHP%20pada%20Nginx/gambar%203.png)

  * Buka file website1.com.conf pada folder /etc/nginx/sites-available/
    ```
    sudo vi /etc/nginx/sites-available/website2.com.conf
    ```
  * Tambahkan baris berikut untuk membuat block vhost website1 menggunakan php73 melalui port 9073
    ```
    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    location ~ \.php$ {
            root    /var/www/website2.com/html/;
            fastcgi_pass   127.0.0.1:9073;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            include         fastcgi_params;
            include /etc/nginx/fastcgi_params;

    }
    ```

  * Maka akan menjadi seperti gambar dibawah ini
    ![gambar 4](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Multiple%20PHP%20pada%20Nginx/gambar%204.png)

  * Untuk membuat symlink global dengan membuat symlink di folder /usr/local/bin
    ```
    sudo ln -s /usr/local/php81/bin/php /usr/local/bin/php81
    sudo ln -s /usr/local/php73/bin/php /usr/local/bin/php73
    ```
  * Maka setelah itu kita bisa menjalankan php81 dan php73 dari folder manapun contohnya seperti berikut
    ```
    php81 -v
    php73 -v
    ```

## Step 5: Testing

  * Cek status nginx
    ```
    sudo systemctl status nginx.service
    ```
  * Perhatikan status nginx 
    ![gambar 5](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Multiple%20PHP%20pada%20Nginx/gambar%205.png)

  * Jika status nginx 'Active' maka restart nginx
    ```
    sudo systemctl restart nginx.service
    ```

  * Tapi jika status nginx 'Inactive' maka start nginx
    ```
    sudo systemctl start nginx.service
    ```

  * Jalankan perintah berikut untuk mengecek httpd_can_network_connect sudah on atau belum
    ```
    sudo getsebool -a | grep httpd
    ```
    ![gambar 6](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Multiple%20PHP%20pada%20Nginx/gambar%206.png)

  * Perhatikan gambar diatas, jika httpd_can_network_connect sudah belum on maka jalankan perintah berikut
    ```
    sudo setsebool -P httpd_can_network_connect 1
    ```
