# Installasi PHP Extension PDO dan PDO_OCI

## Step 1: Installasi PDO

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/pdo

     ```
     cd ext/pdo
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
     ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20PDO%20dan%20PDO_OCI/gambar1.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi PDO (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install pdo pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=pdo.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=pdo.so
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


## Step 2: Installasi PDO_OCI

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)

     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/pdo_oci

     ```
     cd ext/pdo_oci
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php81/bin/phpize
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-pdo-oci=instantclient,/usr/local/oracle/instantclient_12_2,12.2 --with-php-config=/usr/local/php81/bin/php-config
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
     ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20PHP%20Extension%20PDO%20dan%20PDO_OCI/gambar2.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi PDO_OCI (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install pdo_oci pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=pdo_oci.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=pdo_oci.so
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