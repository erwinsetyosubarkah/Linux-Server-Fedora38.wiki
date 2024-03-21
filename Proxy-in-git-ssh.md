* Use the http version of git.gnome.org repo and set http_proxy environment variable
  ```
  http_proxy=http://your.proxy.server:proxy_port
  ```

* you might also need to add the proxy to git config
  ```
  git config --global http.proxy $http_proxy
  ```
  ```
  git clone http://git.gnome.org/browse/tracker
  ```