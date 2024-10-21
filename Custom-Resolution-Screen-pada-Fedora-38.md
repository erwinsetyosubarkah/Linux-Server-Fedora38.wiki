# Custom Resolution Screen pada Fedora 38
## 1. Cara Pertama (Untuk wayland gnome atau plashma)
   * Lihat perangkat 'grafis' mana yang digunakan untuk tampilan Anda saat ini:
     ```
     ls /sys/class/drm/card*
     ```

   * Dari output tersebut, Anda dapat melihat resolusi yang diketahui untuk setiap tampilan dengan melihat file modes, jika ada (jika tidak ada, kemungkinan besar Anda memilih perangkat yang salah):
     ```
     cat /sys/class/drm/card1-VGA-1/modes
     ```

   * Setelah mengonfirmasi nama monitor untuk digunakan saat menambahkan baris GRUB_CMDLINE_LINUX di konfigurasi grub, menambahkan resolusi monitor palsu untuk perangkat tersebut saya edit /etc/default/grub. Misalnya, saya menambahkan video=VGA-1:1280x1024@60" ke baris tersebut, yang menambahkan opsi resolusi 1280x1024 @60Hz di konfigurasi saya:
     ```
     sudo vi /etc/default/grub
     ```

   * Ubah isi dari baris **GRUB_CMDLINE_LINUX_DEFAULT** menjadi seperti berikut:
     ```
     GRUB_CMDLINE_LINUX_DEFAULT="quiet video=VGA-1:1280x1024@60"
     ```

   * Setelah merubah isi dari file **/etc/default/grub** jalankan perintah berikut untuk mengupdate setting pada grub:
     ```
     sudo grub2-mkconfig -o /boot/grub2/grub.cfg
     ```

   * Terakhir restart PC maka display baru akan terupdate


## 2. Cara Kedua (untuk x11 plasma atau x11 gnome
)
   * cara ini hanya bisa digunakan untuk desktop x11 pada gnome atau plasma jadi pastikan ketika login rubah ke x11 plasma atau x11 gnome

   * Install xrandr
     ```
     sudo dnf install xrandr
     ```

   * Gunakan perintah berikut untuk mendapatkan detail resolusi yang diinginkan **_cvt <width> <height> <refresh_rate>_**. Misalnya kita akan gunakan resolusi 1280x1024 dengan refresh rate 60 hz maka ketikan perintah berikut :
     ```
     sudo cvt 1280 1024 60
     ```
   * Maka akan menghasilkan output seperti berikut 
     ![gambar 1](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Custom%20Resolution%20Screen%20pada%20Fedora%2038/gambar1.png)

   * copy baris yang ditandai merah pada gambar diatas. Kemudian ketikan perintah untuk membuat mode resolusi baru dengan nama "1280x1024" dan pastekan baris yang ditandai merah yang sudah dicopy sebelumnya sehingga menjadi baris perintah berikut
     ```
     xrandr --newmode "1280x1024"  109.00  1280 1368 1496 1712  1024 1027 1034 1063 -hsync +vsync
     ```
   
   * cek port display yang aktif untuk menerapkan mode display yang kita buat
     ```
     xrandr
     ```

   * maka akan tampil output seperti berikut
     ![gambar 2](https://github.com/erwinsetyosubarkah/Linux-Server-Fedora38/blob/main/Image/Custom%20Resolution%20Screen%20pada%20Fedora%2038/gambar2.png)

   * Perhatikan gambar output diatas dalam kasus di display port yang ditandai merah adalah display port yang aktif dengan keterangan connected yaitu VGA-1 (sesuaikan dengan display port yang aktif sesuai pc masing-masing)

   * Lanjutkan dengan menambahkan mode baru yang telah kita buat dengan nama "1280x1024" ke display port yang aktif yaitu VGA-1
     ```
     xrandr --addmode VGA-1 1280x1024
     ```

   * Terakhir terapkan mode baru tersebut ke display
     ```
     xrandr --output VGA-1 --mode "1280x1024"
     ```

   * Jika berhasil maka dispay akan di set ke resolusi yang telah kita buat dalam contoh kasus ini adalah 1280x1024. 
   * Hal yang perlu diperhatikan adalah dengan cara setting ini display akan di set ke custom resolusi tersebut sampai komputer dimatikan atau direset. Ketika komputer dimatikan atau reset maka setting display akan kembali ke setting default awal.
   * Untuk menset ke konfigurasi display custom tersebut lagi maka kita harus ulangi langkah dari awal.
   * Atau bisa dengan membuat file bash script atau executable untuk mempersingkat proses tersebut. Caranya adalah sebagai berikut
   * Pertama buatlah sebuah file executable dalam hal ini saya akan membuat di folder /home dengan nama file contohnya custom-res.sh
     ```
     sudo vi /home/custom-res.sh
     ```
  
   * Kemudian tulis code yang kita jalankan sebelumnya untuk membuat custom resolution display. Contohnya sebagai berikut sesuaikan dengan resolusi yang diinginkan
     ```
     xrandr --newmode "1280x1024"  109.00  1280 1368 1496 1712  1024 1027 1034 1063 -hsync +vsync
     xrandr --addmode VGA-1 1280x1024
     xrandr --output VGA-1 --mode "1280x1024"
     ```

   * Kemudian simpan dan set file custom-res.sh menjadi executable dengan cara
     ```
     sudo chmod +x /home/custom-res.sh
     ```
   * buka file ~/.bash_profile
     ```
     sudo vi ~/.bash_profile
     ```

   * tambahkan baris berikut pada file ~/.bash_profile
     ```
     /home/custom-res.sh
     ```

   * Jalankan perintah berikut
     ```
     source ~/.bash_profile
     ```
     