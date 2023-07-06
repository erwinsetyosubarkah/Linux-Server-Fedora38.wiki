# Installasi Linux Fedora 38
***
* Download Iso Installer Linux Fedora 38 -> [Download](https://fedoraproject.org/workstation/download/)

* Buat file iso tersebut menjadi usb bootable installer atau DVD bottable installer

* Lakukan Booting Komputer melalui bootable yang telah dibuat

* Selanjutnya ikuti langkah berikut

  * Pilih "Start Fedora-Workstation-Live 38" kemudian Enter
     * ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%201.png)

  * Pilih "Install Fedora..."
     * ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%202.png)

  * Pilih bahasa pada saat instalasi berlangsung _(dalam hal ini saya menggunakan English US)_ kemudian pilih Continue
     * ![gambar 3](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%203.png)

  * Pilih "Installation Destination" untuk mendefinisikan fedora akan diinstall di disk mana dan untuk melakukan partisi
     * ![gambar 4](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%204.png)

  * Pada bagian ini anda diminta untuk menentukan lokasi dimana fedora akan diinstalasi dan membuat partisi dalam hal ini saya pilih "Automatic" kemudian pilih "Done"
     * ![gambar 5](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%205.png)

  * Selanjutnya Pilih "Time & Date" untuk melakukan setting timezone
     * ![gambar 6](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%206.png)

  * Atur timezone sesuai lokasi lalu pilih "Done"
     * ![gambar 7](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%207.png)

  * Pilih "Begin Installation" lalu tunggu proses installasi selesai
     * ![gambar 8](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%208.png)

     * ![gambar 9](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%209.png)

  * Pilih "Finish Installation"
     * ![gambar 10](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2010.png)

  * Lalu restart Komputer dan cabut usb bootable atau DVD bootable kemudian booting via Hardisk/SSD
    * ![gambar 11](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2011.png)

  * Kemudian Tampil seperti gambar dibawah ini. Kemudian pilih "Start Setup"
    * ![gambar 12](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2012.png)

  * Pada halaman Privacy pilih "Next"
    * ![gambar 13](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2013.png)

  * Kemudian pilih "Enable Third-Party Repositories" dan pilih "Next"
    * ![gambar 14](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2014.png)

  * Isikan Form Fullname dan Username sesuai keinginan kemudian pilih "Next"
    * ![gambar 15](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2015.png)

  * Isikan Form Password dan Confirm Password sesuai keinginan kemudian pilih "Next"
    * ![gambar 16](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2016.png)

  * Pilih "Start Using Fedora Linux"
    * ![gambar 17](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2017.png)

  * Jika keluar jendela Gnome Tour pilih "No Thanks" dan proses instalasi Fedora 38 selesai
    * ![gambar 18](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2018.png)

* Selanjutnya untuk mengupdate sistem Fedora silahkan buka terminal dan jalankan update dan jika diminta memasukan password maka masukan password user yang digunakan
  * `sudo dnf update`

* Kemudian untuk menambahkan minimise dan maximise install gnome-tweaks
  * `sudo dnf install gnome-tweaks`

* Lalu jalankan gnome-tweaks
  * `gnome-tweaks`

* Pilih "Continue"
  * ![gambar 19](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2019.png)

* Pilih "Window Titlebars"
  * ![gambar 20](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2020.png)

* Atifkan togle Maximise dan Minimise lalu pilih "close"
  * ![gambar 21](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Install%20Fedora%2038/gambar%2021.png)

***
Selesai sudah Tutorial Installasi Linux Fedora 38