## Menjalankan VSCode sebagai Root di Fedora 38
 	
   * Buat file vscode_user_data pada direktori /home/.
     ```
     sudo mkdir /home/vscode_user_data
     ```

   * Buat file vscode.sh pada direktori /usr/local/bin/.
     ```
     sudo vi /usr/local/bin/vscode.sh
     ```

   * Tuliskan baris berikut
     ```
     sudo code . --no-sandbox --user-data-dir='/home/vscode_user_data'
     ```
   * Kemudian simpan

   * Selanjutnya ubah file vscode.sh menjadi executable
     ```
     sudo chmod +x /usr/local/bin/vscode.sh
     ```

   * Kemudian buat symboliclink dari vscode.sh dengan nama vscode
     ```
     sudo ln -s /usr/local/bin/vscode.sh /usr/local/bin/vscode
     ```

   * Untuk menjalankan silahkan tuliskan perintah _**vscode**_ pada direktori yang akan dibuka    