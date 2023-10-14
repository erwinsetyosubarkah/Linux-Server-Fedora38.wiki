# Installasi Multiple PHP pada Nginx

## Step 1: Update Fedora system
   * Dapatkan pembaruan terkini untuk paket-paket yang sedang diinstal.
     ```
     sudo dnf update -y
     ```

## Step 2: Tambahkan Repositori REMI
   * Untuk menambahkan repositori REMI ke sistem Fedora Anda, jalankan perintah yang diberikan di bawah ini.
     ```
     dnf install https://rpms.remirepo.net/fedora/remi-release-$(rpm -E %fedora).rpm
     ```