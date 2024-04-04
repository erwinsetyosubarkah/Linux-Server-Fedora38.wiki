## Step 1: Installasi ZLIB

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/zlib

     ```
     cd ext/zlib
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
     ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20MCRYPT/gambar1.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi ZLIB (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install zlib pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=zlib.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=zlib.so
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