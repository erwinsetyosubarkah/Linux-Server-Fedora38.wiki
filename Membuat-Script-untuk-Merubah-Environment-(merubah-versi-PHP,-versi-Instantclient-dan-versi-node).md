   * Pertama buatlah sebuah file executable dalam hal ini saya akan membuat di folder /home dengan nama file contohnya change-env.sh
     ```
     sudo vi /home/change-env.sh
     ```

   * Kemudian tulis code untuk merubah environment sebagai berikut (sesuaikan dengan versi yang diinginkan)
     ```
     echo ";;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;"
     echo "; App untuk merubah environment ;"
     echo ";;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;"
     echo -e '\r'
     echo -e '\r'


     pilih_php_version() {
       echo "Pilih versi php ?"
       echo "pilih angka 1-2 sesuai versi php yang diinginkan"
       echo "1. PHP 7.3"
       echo "2. PHP 8.1"

       read -p "Masukan pilihan versi PHP : " phpuserinput

       if [ "$phpuserinput" == "1" ]; then
         phpv="PHP 7.3"
         sudo rm /usr/bin/php
         sudo ln -s /usr/local/php73/bin/php /usr/bin/php

       elif [ "$phpuserinput" == "2" ]; then
         phpv="PHP 8.1"
         sudo rm /usr/bin/php
         sudo ln -s /usr/local/php81/bin/php /usr/bin/php

       else
         phpv="masukan sesuai input yang disarankan !"
         pilih_php_version
       fi  
     }

     pilih_php_version

     echo -e '\r'
     echo -e '\r'
     echo "PHP version yang dipilih adalah $phpv" 
     echo -e '\r'
     echo -e '\r'


     pilih_instantclient_version() {
       echo "Pilih versi instantclient ?"
       echo "pilih angka 1-2 sesuai versi instantclient yang diinginkan"
       echo "1. instantclient_12_2"
       echo "2. instantclient_11_2"

       read -p "Masukan pilihan versi instantclient : " instantuserinput

       if [ "$instantuserinput" == "1" ]; then
         instantv="Instantclient 12.2"
         sudo sh -c "echo /usr/local/oracle/instantclient_12_2 > \
         /etc/ld.so.conf.d/oracle-instantclient.conf"
         sudo ldconfig

       elif [ "$instantuserinput" == "2" ]; then
         instantv="Instantclient 11.2"
         sudo sh -c "echo /usr/local/oracle/instantclient_11_2 > \
         /etc/ld.so.conf.d/oracle-instantclient.conf"
         sudo ldconfig


       else
         instantv="masukan sesuai input yang disarankan !"
         pilih_instantclient_version
       fi

     }

     pilih_instantclient_version

     echo -e '\r'
     echo -e '\r'
     echo "Instantclient version yang dipilih adalah $instantv"
     echo -e '\r'
     echo -e '\r'



     pilih_nodejs_version() {
       echo "Pilih versi NodeJS ?"
       echo "pilih angka 1-2 sesuai versi NodeJS yang diinginkan"
       echo "1. Node v16"
       echo "2. Node v18"

       read -p "Masukan pilihan versi NodeJS : " nodeuserinput

       if [ "$nodeuserinput" == "1" ]; then
         nodev="NodeJS v16"
         sudo rm /usr/bin/node
         sudo rm /usr/bin/npm
         sudo ln -s /usr/local/node/node16/bin/node /usr/bin/node
         sudo ln -s /usr/local/node/node16/bin/npm /usr/bin/npm

       elif [ "$nodeuserinput" == "2" ]; then
         nodev="NodeJS v18"
         sudo rm /usr/bin/node
         sudo rm /usr/bin/npm
         sudo ln -s /usr/local/node/node18/bin/node /usr/bin/node
         sudo ln -s /usr/local/node/node18/bin/npm /usr/bin/npm

       else
         nodev="masukan sesuai input yang disarankan !"
         pilih_nodejs_version
       fi

     }

     pilih_nodejs_version

     echo -e '\r'
     echo -e '\r'
     echo "NodeJS version yang dipilih adalah $nodev"

     echo -e '\r'
     echo -e '\r'
     if [ "$phpuserinput" == "1" ]; then
       sudo service nginx restart
       sudo service php56-fpm restart

     elif [ "$phpuserinput" == "2" ]; then
       sudo service nginx restart
       sudo service php81-fpm restart

     fi

     echo "Environment yang dipilih"
     echo "PHP = $phpv"
     echo "Instantclient = $instantv"
     echo "NodeJS = $nodev"
     ```

   * Kemudian simpan dan set file change-env.sh menjadi executable dengan cara
     ```
     sudo chmod +x /home/change-env.sh
     ```
   * Jalankan file change-env.sh setiap kali akan merubah environment modul php, instantclient dan nodejs
     ```
     /home/change-env.sh
     ```