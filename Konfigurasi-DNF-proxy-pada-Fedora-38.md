# Konfigurasi DNF proxy pada Fedora 38

   * Buka file dnf.conf dengan text editor
     ```
     sudo vi /etc/dnf/dnf.conf
     ```

   * Tambahkan setting proxy pada [main] section. Contohnya seperti setting dibawah ini:

     ```
     proxy=http://10.15.3.20:80
     proxy_username=
     proxy_password=
     ```