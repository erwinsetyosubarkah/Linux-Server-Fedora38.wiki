## Step 1: Download NodeJS 16 dan NodeJS 18
   * Download NodeJs dari website [nodejs.org](https://www.nodejs.org/). Dalam hal ini kita akan menginstall nodeJS 16 dan nodejs 18 maka download paket source code [node-v16.20.2.tar.gz](https://nodejs.org/dist/v16.20.2/node-v16.20.2.tar.gz) dan [node-v18.20.1.tar.gz](https://nodejs.org/dist/v18.20.1/node-v18.20.1.tar.gz)

## Step 2: Instalasi nodeJS 16

   * Buat folder baru /usr/local/node/
     ```
     sudo mkdir /usr/local/node/
     ```

   * Extract file hasil download nodejs 16 yaitu file node-v16.20.2.tar.gz arahkan ke folder /usr/local/node/
     ```
     sudo tar -zxf node-v16.20.2.tar.gz -C /usr/local/node/
     ```
   * Maka hasil extract akan berada dalam folder /usr/local/node/
   * Hapus file node-v16.20.2.tar.gz yang sudah diextract
     ```
     sudo rm node-v16.20.2.tar.gz
     ```

   * Install dependency yang dibutuhkan
     ```
     sudo dnf install python3 gcc-c++
     ```

   * masuk ke folder hasil extrak
     ```
     cd node-v16.20.2
     ```

   * lakukan configure
     ```
     sudo ./configure
     ```   

   * lakukan make -j4
     ```
     sudo make -j4
     ```  

   * lakukan make install dan arahkan ke folder /usr/local/node/node16
     ```
     sudo make install PREFIX=/usr/local/node/node16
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