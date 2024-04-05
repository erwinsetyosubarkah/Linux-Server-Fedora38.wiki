## Step 1: Installasi CURL

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/curl

     ```
     cd ext/curl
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
     ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20CURL%2C%20FILEINFO%2C%20GD/gambar1.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi CURL (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install curl pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=curl.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=curl.so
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

## Step 2: Installasi FILEINFO

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/fileinfo

     ```
     cd ext/fileinfo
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
     ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20CURL%2C%20FILEINFO%2C%20GD/gambar2.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi FILEINFO (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install fileinfo pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=fileinfo.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=fileinfo.so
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

## Step 3: Installasi GD

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/gd

     ```
     cd ext/gd
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php81/bin/phpize
     ```

   * Buat folder jpeg6, libpng dan feetypemake di dalam folder installasi php81

     ```
     sudo mkdir /usr/local/php81/jpeg6
     ```
     ```
     sudo mkdir /usr/local/php81/libpng
     ```
     ```
     sudo mkdir /usr/local/php81/feetypemake
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-php-config=/usr/local/php81/bin/php-config --with-jpeg=/usr/local/php81/jpeg6 --with-png=/usr/local/php81/libpng --with-freetype=/usr/local/php81/freetypemake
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
     ![gambar 3](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20CURL%2C%20FILEINFO%2C%20GD/gambar3.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi GD (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install gd pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=gd.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=gd.so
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