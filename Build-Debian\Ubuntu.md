## Building

```
sudo apt-get install git build-essential cmake libuv1-dev libmicrohttpd-dev libssl-dev

git clone https://github.com/Bendr0id/xmrigCC.git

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

## Static build

**NEEDS updated for TLS -> will be updated soon**

To build xmrigDaemon and xmrigMiner in a static way:

```
cmake . -DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a -DWITH_CC_SERVER=OFF -DWITH_HTTPD=OFF
```

Please replace "UV_LIBRARY" path with the path to your static "libuv.a".

Static build of XMRigCCServer is currently not supported.