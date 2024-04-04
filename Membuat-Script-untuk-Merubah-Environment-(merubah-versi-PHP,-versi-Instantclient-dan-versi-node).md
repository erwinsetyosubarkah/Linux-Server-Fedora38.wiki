# Membuat Script untuk Merubah Environment (merubah versi PHP, versi Instantclient dan versi node)

   * Pertama buatlah sebuah file executable dalam hal ini saya akan membuat di folder /home dengan nama file contohnya change-env.sh
     ```
     sudo vi /home/change-env.sh
     ```

   * Kemudian tulis code untuk merubah environment sebagai berikut (sesuaikan dengan versi yang diinginkan)
     ```
     xrandr --newmode "1280x1024"  109.00  1280 1368 1496 1712  1024 1027 1034 1063 -hsync +vsync
     xrandr --addmode VGA-1 1280x1024
     xrandr --output VGA-1 --mode "1280x1024"
     ```

   * Kemudian simpan dan set file change-env.sh menjadi executable dengan cara
     ```
     sudo chmod +x /home/change-env.sh
     ```
   * Jalankan file change-env.sh setiap kali akan merubah environment modul php, instantclient dan nodejs
     ```
     /home/change-env.sh
     ```