## Build dependencides

:warning: **Latest GCC8.2 seems to be broken. Compile will work but self-test will fail. Downgrade to GCC 7.x**


```
yum install libmpc-devel mpfr-devel gmp-devel libz-devel wget zlib-devel
yum groupinstall 'Development Tools'
yum install epel-release
yum install libuv-devel libmicrohttpd-devel
```

### CMake 3.0+
```
yum install cmake3
```

**OR**

```
wget http://www.cmake.org/files/v3.0/cmake-3.0.0.tar.gz
tar -zxvf cmake-3.0.0.tar.gz
cd cmake-3.0.0
./bootstrap
gmake
sudo gmake install
```

### OpenSSL

```
wget https://github.com/openssl/openssl/archive/OpenSSL_1_0_2n.tar.gz
tar xvfz OpenSSL_1_0_2n.tar.gz 
cd openssl-OpenSSL_1_0_2n/
./config --prefix=/usr/local/openssl --openssldir=/usr/local/openssl
make -j
make install
```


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

### Optional GCC 7 (better performance)

```
wget https://ftp.gnu.org/gnu/gcc/gcc-7.2.0/gcc-7.2.0.tar.gz
tar xvfz gcc-7.2.0.tar.gz
cd gcc-7.2.0
./configure --with-system-zlib --disable-multilib --enable-languages=c,c++
make -j
make install
```

When run cmake manually specify C and C++ compiler:

`cmake3 . -DCMAKE_C_COMPILER=gcc-7 -DCMAKE_CXX_COMPILER=g++-7`

**And make sure you build boost with the same gcc:**

`./b2 --toolset=gcc-7`


## Building XMRigCC

```
git clone https://github.com/Bendr0id/xmrigCC.git
cd xmrigCC
cmake3 . -DBOOST_ROOT=~/boost_1_67_0
make -j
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
yum install glibc-static libuv-static

cmake3 . -DCMAKE_C_COMPILER=/usr/local/bin/gcc -DCMAKE_CXX_COMPILER=/usr/local/bin/g++ -DUV_LIBRARY=/root/libuv/.libs/libuv.a -DOPENSSL_ROOT_DIR=/usr/local/openssl/ -DBOOST_ROOT=~/boost_1_67_0 -DWITH_CC_SERVER=OFF -DWITH_HTTPD=OFF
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
