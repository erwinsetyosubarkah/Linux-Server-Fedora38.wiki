## Step 1: Installasi mysqlnd

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/mysqlnd

     ```
     cd ext/mysqlnd
     ```

   * Buat file config.m4 dari file config9.m4 (jika file config.m4 tidak ada)

     ```
     sudo cp config9.m4 config.m4
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php81/bin/phpize
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-php-config=/usr/local/php81/bin/php-config --with-mysql=/usr/bin/mysql_config
     ```

   * Lakukan make
     ```
     sudo make
     ```

   * Lakukan make install
     ```
     sudo make install
     ```

 * Maka akan menghasilkan output seperti berikut
     ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20MYSQLND%2C%20MYSQLI%2C%20OPENSSL%2C%20PDO_MYSQL%2C%20XSL/gambar1.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi MYSQLND (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install mysqlnd pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=mysqlnd.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=mysqlnd.so
     ```
   * Kemudian simpan
    
   * Kemudian restart nginx
     ```
     sudo service nginx restart
     ```

   * Kemudian restart php dalam hal ini saya menggunakan php81 (sesuaikan dengan versi php masing-masing)
     ```
     sudo service php81-fpm restart
     ```

## Step 2: Installasi MYSQLI

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/mysqli

     ```
     cd ext/mysqli
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php81/bin/phpize
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-mysqli=/usr/bin/mysql_config --with-php-config=/usr/local/php81/bin/php-config
     ```

   * Lakukan make
     ```
     sudo make
     ```

   * Lakukan make install
     ```
     sudo make install
     ```

 * Maka akan menghasilkan output seperti berikut
     ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20MYSQLND%2C%20MYSQLI%2C%20OPENSSL%2C%20PDO_MYSQL%2C%20XSL/gambar2.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi MYSQLI (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install mysqli pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=mysqli.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=mysqli.so
     ```
   * Kemudian simpan
    
   * Kemudian restart nginx
     ```
     sudo service nginx restart
     ```

   * Kemudian restart php dalam hal ini saya menggunakan php81 (sesuaikan dengan versi php masing-masing)
     ```
     sudo service php81-fpm restart
     ```

## Step 3: Installasi OPENSSL

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/openssl

     ```
     cd ext/openssl
     ```

   * Buat file config.m4 dari file config0.m4 (jika file config.m4 tidak ada)

     ```
     sudo cp config0.m4 config.m4
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php81/bin/phpize
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-php-config=/usr/local/php81/bin/php-config
     ```

   * Lakukan make
     ```
     sudo make
     ```

   * Lakukan make install
     ```
     sudo make install
     ```

 * Maka akan menghasilkan output seperti berikut
     ![gambar 3](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20MYSQLND%2C%20MYSQLI%2C%20OPENSSL%2C%20PDO_MYSQL%2C%20XSL/gambar3.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi OPENSSL (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install openssl pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=openssl.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=openssl.so
     ```
   * Kemudian simpan
    
   * Kemudian restart nginx
     ```
     sudo service nginx restart
     ```

   * Kemudian restart php dalam hal ini saya menggunakan php81 (sesuaikan dengan versi php masing-masing)
     ```
     sudo service php81-fpm restart
     ```

## Step 4: Installasi PDO_MYSQL

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/pdo_mysql

     ```
     cd ext/pdo_mysql
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php81/bin/phpize
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-php-config=/usr/local/php81/bin/php-config
     ```

   * Lakukan make
     ```
     sudo make
     ```

   * Lakukan make install
     ```
     sudo make install
     ```

 * Maka akan menghasilkan output seperti berikut
     ![gambar 4](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20MYSQLND%2C%20MYSQLI%2C%20OPENSSL%2C%20PDO_MYSQL%2C%20XSL/gambar4.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi PDO_MYSQL (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install pdo_mysql pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=pdo_mysql.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=pdo_mysql.so
     ```
   * Kemudian simpan
    
   * Kemudian restart nginx
     ```
     sudo service nginx restart
     ```

   * Kemudian restart php dalam hal ini saya menggunakan php81 (sesuaikan dengan versi php masing-masing)
     ```
     sudo service php81-fpm restart
     ```

## Step 5: Installasi XSL

   * Install libxslt dan libxslt-devel terlebih dahulu karena extension mbstring membutuhkan dependency tersebut

     ```
     sudo dnf install libxslt libxslt-devel
     ```

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/xsl

     ```
     cd ext/xsl
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php81/bin/phpize
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-php-config=/usr/local/php81/bin/php-config
     ```

   * Lakukan make
     ```
     sudo make
     ```

   * Lakukan make install
     ```
     sudo make install
     ```

 * Maka akan menghasilkan output seperti berikut
     ![gambar 5](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20MYSQLND%2C%20MYSQLI%2C%20OPENSSL%2C%20PDO_MYSQL%2C%20XSL/gambar5.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi XSL (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install xsl pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=xsl.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=xsl.so
     ```
   * Kemudian simpan
    
   * Kemudian restart nginx
     ```
     sudo service nginx restart
     ```

   * Kemudian restart php dalam hal ini saya menggunakan php81 (sesuaikan dengan versi php masing-masing)
     ```
     sudo service php81-fpm restart
     ```