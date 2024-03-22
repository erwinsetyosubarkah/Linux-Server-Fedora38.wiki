# Setting Proxy Client pada Fedora 38

## Proxy Setting
 	
   * Konfigurasi Proxy Clients untuk terkoneksi ke Proxy server.
     ```
     sudo vi /etc/profile.d/proxy.sh
     ```

   * Set proxy settings ke dalam environment variables pada Sistem
     ```
     MY_PROXY_URL=http://10.15.3.20:80

     HTTP_PROXY=$MY_PROXY_URL
     HTTPS_PROXY=$MY_PROXY_URL
     FTP_PROXY=$MY_PROXY_URL
     http_proxy=$MY_PROXY_URL
     https_proxy=$MY_PROXY_URL
     ftp_proxy=$MY_PROXY_URL

     export HTTP_PROXY HTTPS_PROXY FTP_PROXY http_proxy https_proxy ftp_proxy
     ```
   * Kemudian jalankan perintah berikut
     ```
     source /etc/profile.d/proxy.sh
     ```

## Setting proxy untuk DNF

   * Buka file dnf.conf
     ```
     sudo vi /etc/dnf/dnf.conf
     ```
   * Tambahkan baris berikut pada bagian akhir baris
     ```
     proxy=http://10.15.3.20:80
     ```
   * Kemudian jalankan perintah berikut
     ```
     source /etc/dnf/dnf.conf
     ```

## Setting proxy untuk CURL

   * Buka file ~/.curlrc
     ```
     sudo vi ~/.curlrc
     ```
   * Tambahkan baris berikut pada bagian akhir baris
     ```
     proxy=http://10.15.3.20:80
     ```
   * Kemudian jalankan perintah berikut
     ```
     source ~/.curlrc
     ```
## Setting proxy untuk WGET

   * Buka file /etc/wgetrc
     ```
     sudo vi /etc/wgetrc
     ```
   * Tambahkan baris berikut pada bagian akhir baris
     ```
     http_proxy = http://10.15.3.20:80
     https_proxy = http://10.15.3.20:80
     ftp_proxy = http://10.15.3.20:80
     ```
   * Kemudian jalankan perintah berikut
     ```
     source /etc/wgetrc
     ```