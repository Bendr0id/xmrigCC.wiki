Welcome to the xmrigCC wiki!

Build - Linux

```
sudo apt-get install git build-essential cmake libuv1-dev libmicrohttpd-dev libcurl4-gnutls-dev

(or any other libcurl)

git clone https://github.com/Bendr0id/xmrigCC.git
cd xmrigCC
mkdir build
cd build
cmake ..
make
```