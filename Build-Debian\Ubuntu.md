## Build dependencides

:warning: **Latest GCC8.2 seems to be broken. Compile will work but self-test will fail. Downgrade to GCC 7.x**

```
sudo apt-get install git build-essential cmake libuv1-dev libmicrohttpd-dev libssl-dev wget software-properties-common
```

### Optional gcc 7.1 (better performance)

Optionally you can use gcc 7 to small performance increase.

```
sudo add-apt-repository ppa:jonathonf/gcc-7.1
sudo apt-get update
sudo apt-get install gcc-7 g++-7
```

When run cmake manually specify C and C++ compiler:

`cmake . -DCMAKE_C_COMPILER=gcc-7 -DCMAKE_CXX_COMPILER=g++-7`

**And make sure you build boost with the same gcc:**

`./b2 --toolset=gcc-7`


### Boost

```
wget https://dl.bintray.com/boostorg/release/1.67.0/source/boost_1_67_0.tar.bz2
tar xvfj boost_1_67_0.tar.bz2
cd boost_1_67_0
./bootstrap.sh --with-libraries=system
./b2
```

When you plan to use gcc-7 do:

`./b2 --toolset=gcc-7`

### Old Debian/Ubuntu

The build requires CMake 3.0+. If the default cmake of your distribution is older try to install the cmake3 package and use cmake3 command instead.

`sudo apt-get install cmake3`


## Bulding XMRigCC

```
git clone https://github.com/Bendr0id/xmrigCC.git
cd xmrigCC
cmake . -DBOOST_ROOT=~/boost_1_67_0
make
```
Please replace:
- **"BOOST_ROOT"** path with the path where you builded boost.


### Optional: Static build (XMRigMiner and XMRigDaemon only)

1. Make sure you builded boost with static libs:
```
./b2 link=static runtime-link=static install
```

2. To build xmrigDaemon and xmrigMiner in a static way including TLS:

```
cmake . -DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a -DOPENSSL_SSL_LIBRARY=/usr/lib/x86_64-linux-gnu/libssl.a -DOPENSSL_CRYPTO_LIBRARY=/usr/lib/x86_64-linux-gnu/libcrypto.a -DBOOST_ROOT=~/boost_1_67_0 -DWITH_CC_SERVER=OFF -DWITH_HTTPD=OFF
```

Please replace:
- **"UV_LIBRARY"** path with the path to your static "libuv.a".
- **"OPENSSL_SSL_LIBRARY"** path with the path to your static "libssl.a".
- **"OPENSSL_CRYPTO_LIBRARY"** path with the path to your static "libcrypto.a".
- **"BOOST_ROOT"** path with the path where you builded boost.

**Static build of XMRigCCServer is currently not supported.**


## Additional CMake options:

`-DWITH_LIBCPUID=ON/OFF`  to "Use Libcpuid" (default=ON)

`-DWITH_HTTPD=ON/OFF`     for "HTTP REST API" (default=OFF)

`-DWITH_CC_CLIENT=ON/OFF` for building "CC Client" (default=ON)

`-DWITH_CC_SERVER=ON/OFF` for building "CC Server" (default=ON)

`-DWITH_TLS=ON/OFF`       for "TLS support" (default=ON)
