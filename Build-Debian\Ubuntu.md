## Build dependencides

```
yum install epel-release

yum install libuv-devel libmicrohttpd-devel openssl-devel wget
```

### Optional gcc 7.1

Optionally you can use gcc 7 to small performance increase.

```
sudo add-apt-repository ppa:jonathonf/gcc-7.1
sudo apt-get update
sudo apt-get install gcc-7 g++-7
```

When run cmake manually specify C and C++ compiler:

`cmake . -DCMAKE_C_COMPILER=gcc-7 -DCMAKE_CXX_COMPILER=g++-7`

### Old Debian/Ubuntu

The build requires CMake 3.0+. If the default cmake of your distribution is older try to install the cmake3 package and use cmake3 command instead.

`sudo apt-get install cmake3`


## Bulding XMRigCC

```
sudo apt-get install git build-essential cmake libuv1-dev libmicrohttpd-dev libssl-dev

git clone https://github.com/Bendr0id/xmrigCC.git

cd xmrigCC
cmake .
make
```


### Static build

To build xmrigDaemon and xmrigMiner in a static way including TLS:

```
cmake . -DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a -DOPENSSL_SSL_LIBRARY=/usr/lib/x86_64-linux-gnu/libssl.a -DOPENSSL_CRYPTO_LIBRARY=/usr/lib/x86_64-linux-gnu/libcrypto.a -DWITH_CC_SERVER=OFF -DWITH_HTTPD=OFF
```

Please replace:
- **"UV_LIBRARY"** path with the path to your static "libuv.a".
- **"OPENSSL_SSL_LIBRARY"** path with the path to your static "libssl.a".
- **"OPENSSL_CRYPTO_LIBRARY"** path with the path to your static "libcrypto.a".


**Static build of XMRigCCServer is currently not supported.**


## Additional CMake options:

`-DWITH_LIBCPUID=ON/OFF`  to "Use Libcpuid" (default=ON)

`-DWITH_AEON=ON/OFF`      for "CryptoNight-Lite support" (default=ON)

`-DWITH_HTTPD=ON/OFF`     for "HTTP REST API" (default=OFF)

`-DWITH_CC_CLIENT=ON/OFF` for building "CC Client" (default=ON)

`-DWITH_CC_SERVER=ON/OFF` for building "CC Server" (default=ON)

`-DWITH_TLS=ON/OFF`       for "TLS support" (default=ON)
