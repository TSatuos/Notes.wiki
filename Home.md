Welcome to the Notes wiki!
# Lubuntu Issues
## proxy settings [reference](http://sc1.cc.kochi-u.ac.jp/~murakami/cgi-bin/FSW/fswiki.cgi?page=%28ubuntu%29+Lubuntu%A4%CEproxy%C0%DF%C4%EA)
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
* fill in proxy server & port as you want
> myproxy.server.com:8080

## Japanese text garbling [reference](http://viva-linux.jp/linux-japanese-garbled-square-232#fonts-arphic-uming)
### Lubuntu 18.04　＋　Jdownloader2
　install fonts-arphic-uming
```
sudo apt install fonts-arphic-uming
```

  日本語フォントを表示する設定
```
mkdir ~/.config/fontconfig
mkdir ~/.config/fontconfig/conf.d
cp -p /etc/fonts/conf.d/64-arphic-uming.conf ~/.config/fontconfig/conf.d/
sed -i 's|</fontconfig>||' ~/.config/fontconfig/conf.d/64-arphic-uming.conf
PREPEND=`cat <<"EOS"
\t<match target="pattern">
\t\t<test qual="any" name="family">
\t\t\t<string>AR PL UMing CN</string>
\t\t</test>
 
\t\t<edit name="family" mode="prepend" binding="strong">
\t\t\t<string>Takao Pゴシック</string>
\t\t</edit>
\t\t</match>
 
</fontconfig>
EOS
`
echo -e "$PREPEND" >> ~/.config/fontconfig/conf.d/64-arphic-uming.conf  
```

  restart Jdowloader2