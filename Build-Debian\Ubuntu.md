## Building

```
sudo apt-get install git build-essential cmake libuv1-dev \
libmicrohttpd-dev libcurl4-gnutls-dev

(or any other libcurl)

git clone --recursive https://github.com/Bendr0id/xmrigCC.git

cd xmrigCC
cmake .
make
```

## gcc 7.1

Optionally you can use gcc 7 to small performance increase.

```
sudo add-apt-repository ppa:jonathonf/gcc-7.1
sudo apt-get update
sudo apt-get install gcc-7 g++-7
```

When run cmake manually specify C and C++ compiler:

`cmake . -DCMAKE_C_COMPILER=gcc-7 -DCMAKE_CXX_COMPILER=g++-7`