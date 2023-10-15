#Install Java JDK 

## Step 1: Download JDK dan JRE
   * Download jdk dari website [oracle.com](https://www.oracle.com/). Dalam hal ini kita akan menginstall jdk 7, jre 7, jdk 8 dan jre 8 maka download paket source code [jdk-8u202-linux-x64.tar.gz](https://www.oracle.com/id/java/technologies/javase/javase8-archive-downloads.html), [jre-8u202-linux-x64.tar.gz](https://www.oracle.com/id/java/technologies/javase/javase8-archive-downloads.html), [jdk-7u80-linux-x64.tar.gz](https://www.oracle.com/id/java/technologies/javase/javase7-archive-downloads.html) dan [jre-7u80-linux-x64.tar.gz](https://www.oracle.com/id/java/technologies/javase/javase7-archive-downloads.html)

## Step 2: Instalasi JDK 8 dan JRE 8

   * Extract file hasil download jdk8 dan jre8 yaitu file jdk-8u202-linux-x64.tar.gz dan jre-8u202-linux-x64.tar.gz arahkan ke folder /usr/local/
     ```
     sudo tar -zxf jdk-8u202-linux-x64.tar.gz -C /usr/local/
     sudo tar -zxf jre-8u202-linux-x64.tar.gz -C /usr/local/
     ```
   * Maka hasil extract akan berada dalam folder /usr/local/jdk-8u202 dan /usr/local/jre-8u202
   * Hapus file jdk-8u202-linux-x64.tar.gz dan jre-8u202-linux-x64.tar.gz yang sudah diextract
     ```
     sudo rm jdk-8u202-linux-x64.tar.gz
     sudo rm jre-8u202-linux-x64.tar.gz
     ```
## Step 3: Instalasi JDK 7 dan JRE 7
      * Extract file hasil download jdk7 dan jre7 yaitu file jdk-7u80-linux-x64.tar.gz dan jre-7u80-linux-x64.tar.gz arahkan ke folder /usr/local/
     ```
     sudo tar -zxf jdk-7u80-linux-x64.tar.gz -C /usr/local/
     sudo tar -zxf jre-7u80-linux-x64.tar.gz -C /usr/local/
     ```
   * Maka hasil extract akan berada dalam folder /usr/local/jdk-7u80 dan /usr/local/jre-7u80
   * Hapus file jdk-7u80-linux-x64.tar.gz dan jre-7u80-linux-x64.tar.gz yang sudah diextract
     ```
     sudo rm jdk-7u80-linux-x64.tar.gz
     sudo rm jre-7u80-linux-x64.tar.gz
     ```
## Step 4: Membuat system environment variable 

   * Berikut kita akan membuat variable environment default java dalam hal ini saya akan menggunakan jdk 8 dan jre 8 sebagai defaultnya
   * Buka file /etc/profile
     ```
     sudo vi /etc/profile
     ```
   * kemudian tambahkan baris berikut di paling bawah
     ```
     JAVA_HOME=/usr/local/jdk-8u202/
     export JAVA_HOME
     JRE_HOME=/usr/local/jre-8u202/
     export JRE_HOME
     ```

   * Buka file /etc/bash.bashrc
     ```
     sudo vi /etc/bash.bashrc
     ```
   * kemudian tambahkan baris berikut di paling bawah
     ```
     JAVA_HOME=/usr/local/jdk-8u202/
     export JAVA_HOME
     JRE_HOME=/usr/local/jre-8u202/
     export JRE_HOME
     ```

   * kemudian symbolic link di folder /usr/bin
     ```
     sudo ln -s /usr/local/jdk1.8.0_202/bin/java /usr/bin/java
     ```
   * jika gagal karena sudah ada symbolic link dengan nama java di folder /usr/bin maka hapus terlebih dulu
     ```
     sudo rm /usr/bin/java
     ```
   * coba buat lagi symbolic link lagi
   * jika sudah berhasil silahkan restart pc
   * lalu coba jalankan perintah berikut:
     ```
     java -version
     ```
