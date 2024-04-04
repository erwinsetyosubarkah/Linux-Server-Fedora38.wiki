## Step 1: Download NodeJS 16 dan NodeJS 18
   * Download NodeJs dari website [nodejs.org](https://nodejs.org/dist/). Dalam hal ini kita akan menginstall nodeJS 16 dan nodejs 18 maka download paket source code [node-v16.20.2-linux-x64.tar.gz](https://nodejs.org/dist/latest-v16.x/node-v16.20.2-linux-x64.tar.gz) dan [node-v18.20.1-linux-x64.tar.gz](https://nodejs.org/dist/latest-v18.x/node-v18.20.1-linux-x64.tar.gz)

   * Buat folder baru /usr/local/node/
     ```
     sudo mkdir /usr/local/node/
     ```

## Step 2: Instalasi nodeJS 16

   * Extract file hasil download nodejs 16 yaitu file node-v16.20.2-linux-x64.tar.gz arahkan ke folder /usr/local/node/
     ```
     sudo tar -zxf node-v16.20.2-linux-x64.tar.gz -C /usr/local/node/
     ```
   * Maka hasil extract akan berada dalam folder /usr/local/node/
   * Rename folder hasil extract node-v16.20.2-linux-x64.tar.gz menjadi node16
     ```
     sudo mv /usr/local/node/node-v16.20.2-linux-x64 /usr/local/node/node16
     ```

   * Hapus file node-v16.20.2-linux-x64.tar.gz yang sudah diextract
     ```
     sudo rm node-v16.20.2-linux-x64.tar.gz
     ```

## Step 3: Instalasi nodeJS 18

   * Extract file hasil download nodejs 18 yaitu file node-v18.20.1-linux-x64.tar.gz arahkan ke folder /usr/local/node/
     ```
     sudo tar -zxf node-v18.20.1-linux-x64.tar.gz -C /usr/local/node/
     ```
   * Maka hasil extract akan berada dalam folder /usr/local/node/
   * Rename folder hasil extract node-v18.20.1-linux-x64.tar.gz menjadi node16
     ```
     sudo mv /usr/local/node/node-v18.20.1-linux-x64 /usr/local/node/node18
     ```

   * Hapus file node-v18.20.1-linux-x64.tar.gz yang sudah diextract
     ```
     sudo rm node-v18.20.1-linux-x64.tar.gz
     ```

## Step 4: Membuat Symboliclink dan testing
   * buat symbolic link untuk node16 dan npm16
     ```
     sudo ln -s /usr/local/node/node16/bin/node /usr/bin/node16
     ```

     ```
     sudo ln -s /usr/local/node/node16/lib/node_modules/npm/bin/npm /usr/bin/npm16
     ```

   * buat symbolic link untuk node18 dan npm18
     ```
     sudo ln -s /usr/local/node/node18/bin/node /usr/bin/node18
     ```
     ```
     sudo ln -s /usr/local/node/node18/lib/node_modules/npm/bin/npm /usr/bin/npm18
     ```

   * lalu coba testing dengan menjalankan perintah berikut:
     ```
     node16 -v
     ```
     ```
     npm16 -v
     ```

     ```
     node18 -v
     ```
     ```
     npm18 -v
     ```