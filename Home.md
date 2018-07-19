Welcome to the Notes wiki!
# Lubuntu Issues
## proxy settings
### Lubuntu 18.04
  学内LANで外部に接続するために 
* /etc/environment
```
http_proxy=http:// myproxy.server.com:8080/ 
https_proxy=http:// myproxy.server.com:8080/
ftp_proxy=http:// myproxy.server.com:8080/
no_proxy="localhost,127.0.0.1,localaddress,.localdomain.com"
```
  apt-get で更新するために 
* /etc/apt/apt.conf.d/01proxy
```
Acquire::http::proxy "http:// myproxy.server.com:8080/";
Acquire::ftp::proxy "ftp:// myproxy.server.com:8080/";
Acquire::https::proxy "https:// myproxy.server.com:8080/";
```
* ※proxy サーバー名やポート番号は実際の物ではありません！
[参考ページ](http://sc1.cc.kochi-u.ac.jp/~murakami/cgi-bin/FSW/fswiki.cgi?page=%28ubuntu%29+Lubuntu%A4%CEproxy%C0%DF%C4%EA)


## Japanese text garbling
### Lubuntu 18.04　＋　Jdownloader2
　fonts-arphic-umingをインストール
    
1.2 日本語フォントを表示する設定
    1.3 ブラウザの再起動

