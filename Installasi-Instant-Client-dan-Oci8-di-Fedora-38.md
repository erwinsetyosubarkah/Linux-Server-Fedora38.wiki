# Installasi Instant Client

## Step 1: Download Instant Client 12_2 basic dan sdk
   * Download _**instantclient-basic-linux.x64-12.2.0.1.0.zip**_ dan _**instantclient-sdk-linux.x64-12.2.0.1.0.zip**_ [disini](https://www.oracle.com/id/database/technologies/instant-client/linux-x86-64-downloads.html).
   * Pada contoh ini saya menggunakan php-8.1. Jika menggunakan php-5.6 kebawah silahkan gunakan _**instantclient-basic-linux.x64-11.2.0.4.0.zip**_ dan _**instantclient-sdk-linux.x64-11.2.0.4.0.zip**_ 

   * Buatlah folder oracle di /usr/local/

     ```
     sudo mkdir /usr/local/oracle
     ```

   * Install tools unzip

     ```
     sudo dnf install unzip
     ```

   * Extract _**instantclient-basic-linux.x64-12.2.0.1.0.zip**_

     ```
     sudo unzip instantclient-basic-linux.x64-12.2.0.1.0.zip
     ```

   * Extract _**instantclient-sdk-linux.x64-12.2.0.1.0.zip**_

     ```
     sudo unzip instantclient-sdk-linux.x64-12.2.0.1.0.zip
     ```
   * Maka akan menghasilkan satu folder instantclient_12_2, kemudian pindahkan folder tersebut ke folder /usr/local/oracle yang telah kita buat

     ```
     sudo mv instantclient_12_2 /usr/local/oracle/instantclient_12_2
     ```

   * Buat symlink libclntsh.so dari libclntsh.so.12.1
     ```
     sudo ln -s /usr/local/oracle/instantclient_12_2/libclntsh.so.12.1 /usr/local/oracle/instantclient_12_2/libclntsh.so
     ```

   * Buat symlink libocci.so dari libocci.so.12.1
     ```
     sudo ln -s /usr/local/oracle/instantclient_12_2/libocci.so.12.1 /usr/local/oracle/instantclient_12_2/libocci.so
     ```

   * install libaio
     ```
     sudo yum install libaio
     ```

   * Pindah sebagai akun root
     ```
     sudo su
     ```

   * Definisikan lokasi installasi instantclient di dalam file oracle-instantclient.conf
     ```
     sudo sh -c "echo /usr/local/oracle/instantclient_12_2 > \
      /etc/ld.so.conf.d/oracle-instantclient.conf"
     ```
     ```
     sudo ldconfig
     ```

   * Keluar dari akun root
     ```
     exit
     ```

   * (Optional) Buat evironment variable  pada ~/.bash_profile
     ```
     export LD_LIBRARY_PATH=/usr/local/oracle/instantclient_12_2:$LD_LIBRARY_PATH
     ```

   * Instal php-pear dan php-devel
     ```
     sudo dnf install php-devel php-pear
     ```
# Installasi Instant Client


## Step 1: Download Oci8

   * Masuk ke folder hasil extract PHP (contohnya php-8.1.24)
     ```
     cd php-8.1.24
     ```

   * Masuk ke folder ext/oci8
     ```
     cd ext/oci8
     ```

   * Lakukan phpize dengan perintah
     ```
     sudo /usr/local/php81/bin/phpize
     ```
   * Lakukan configure
     ```
     sudo ./configure --with-oci8=shared,instantclient,/usr/local/oracle/instantclient_12_2 --with-php-config=/usr/local/php81/bin/php-config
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
     ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Instant%20Client%20dan%20Oci8%20di%20Fedora%2038/gambar1.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi oci8 (sesuaikan dengan output masing-masing)
   
   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 8.1 dengan lokasi file php.ini berada pada /usr/local/php81/lib/php.ini
     ```
     sudo vi /usr/local/php81/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install oci8 pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php81/lib/php/extensions/no-debug-non-zts-20210902/"
     ```
   
   * Cari bagian extension=oci8.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=oci8.so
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

   * Kemudian cek dengan phpinfo jika oci8 berhasil diinstall maka di phpinfo akan terdapat bagian oci8 seperti gambar dibawah ini
     ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Installasi%20Instant%20Client%20dan%20Oci8%20di%20Fedora%2038/gambar2.png)