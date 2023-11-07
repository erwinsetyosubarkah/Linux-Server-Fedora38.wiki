# Installasi Instant Client

## Step 1: Download Instant Client 12_2 basic dan sdk
   * Download _**instantclient-basic-linux.x64-12.2.0.1.0.zip**_ dan _**instantclient-sdk-linux.x64-12.2.0.1.0.zip**_ [disini](https://www.oracle.com/id/database/technologies/instant-client/linux-x86-64-downloads.html).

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
     echo /usr/local/oracle/instantclient_12_2 > /etc/ld.so.conf.d/oracle-instantclient.conf
     ```
     ```
     ldconfig
     ```

   * Keluar dari akun root
     ```
     exit
     ```

   * Buat evironment variable
     ```
     export LD_LIBRARY_PATH=/usr/local/oracle/instantclient_12_2:$LD_LIBRARY_PATH
     ```

   * Instal php-pear dan php-devel
     ```
     sudo dnf install php-devel php-pear
     ```
# Installasi Instant Client


## Step 1: Download Oci8
   * Download _**oci8-2.0.12.tgz**_ [disini](https://pecl.php.net/get/oci8-2.0.12.tgz).

   * Extract oci8-2.0.12.tgz
     ```
     sudo tar -zxf oci8-2.0.12.tgz
     ```

   * Masuk ke folder hasil extract
     ```
     cd oci8-2.0.12
     ```

   * Lakukan phpize dengan perintah
     ```
     sudo /usr/local/php56/bin/phpize
     ```
   * Lakukan configure
     ```
     sudo ./configure --prefix=/usr/local/php56/lib/php/extensions/ --with-oci8=instantclient,/usr/local/oracle/instantclient_12_2 --with-php-config=/usr/local/php56/bin/php-config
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