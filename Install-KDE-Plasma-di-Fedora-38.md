# Install KDE Plasma di Fedora 38

  * Menginstal lingkungan desktop KDE cukup mudah. Mulailah dengan membuka terminal baris perintah dan mengetikkan perintah dnf berikut untuk menginstal paket grup @kde-desktop. Disarankan juga untuk memastikan sistem Anda benar-benar mutakhir sebelum menginstal GUI.
    ```
    sudo dnf update -y
    sudo dnf install @kde-desktop
    ``` 

* Setelah instalasi selesai, Anda mungkin perlu mengatur sistem Fedora Linux Anda untuk melakukan booting ke target grafis secara default. Ini hanya diperlukan jika sebelumnya Anda belum menginstal GUI apa pun. Jalankan perintah di bawah ini:
    ```
    sudo systemctl set-default graphical.target
    ``` 

* Jika Anda tidak menerima petunjuk tentang perubahan window manager Anda, Anda harus mengaktifkan window manager sddm secara manual untuk memulai secara otomatis. Sebelum melakukan itu, pastikan gdm window manager dinonaktifkan (dengan asumsi Anda saat ini telah menginstal GNOME).
    ```
    sudo systemctl disable gdm
    sudo systemctl enable sddm
    ``` 

* Setelah itu, Anda dapat me-reboot sistem Fedora Linux Anda dan memuatnya ke lingkungan desktop KDE Plasma yang baru Anda instal.
    ```
    sudo reboot
    ``` 
