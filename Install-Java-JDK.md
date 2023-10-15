#Install Java JDK 

## Step 1: Download JDK
   * Download jdk dari website [oracle.com](https://www.oracle.com/). Dalam hal ini kita akan menginstall jdk 7 dan jdk 8 maka download paket source code [jdk-8u202-linux-x64.tar.gz](https://www.oracle.com/id/java/technologies/javase/javase8-archive-downloads.html) dan [jdk-7u80-linux-x64.tar.gz](https://www.oracle.com/id/java/technologies/javase/javase7-archive-downloads.html)

## Step 2: Instalasi JDK 8
   * Buat folder untuk destinasi instalasi jdk8 dalam folder /usr/local/
     ```
     sudo mkdir /usr/local/jdk8
     ```
   * Extract file hasil download jdk8 yaitu file 
     ```
     sudo tar -zxf jdk-8u202-linux-x64.tar.gz
     ```
   * Hapus file jdk-8u202-linux-x64.tar.gz yang sudah diextract
     ```
     sudo rm jdk-8u202-linux-x64.tar.gz
     ```

   * Lalu masuk ke folder hasil extract 
     ```
     sudo tar -zxf jdk-8u202-linux-x64
     ```
   
   * Jalankan konfigurasi dan arahkan instalasi ke folder yang telah kita buat yaitu /usr/local/jdk8
     ```
     sudo ./configure --prefix=/usr/local/jdk8
     ```

   * Jalankan perintah make
     ```
     sudo make
     ```

   * Jalankan perintah make
     ```
     sudo make install
     ```

