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