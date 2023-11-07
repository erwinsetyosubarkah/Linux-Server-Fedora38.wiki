#Custom Resolution Screen pada Fedora 38

## Step 1: Mendapatkan detail resolusi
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

   * Lanjutkan dengan menambahkan mode baru yang telah kita buat dengan nama "1280x1024" 
     ```
     xrandr --addmode VGA-1 1280x1024
     ```

   * 