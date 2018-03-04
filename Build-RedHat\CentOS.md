# Requirements

### CMake 3.0+
```
yum install cmake3`
```

**OR**


```
yum install wget

wget http://www.cmake.org/files/v3.0/cmake-3.0.0.tar.gz

tar -zxvf cmake-3.0.0.tar.gz

cd cmake-3.0.0

./bootstrap

gmake

sudo gmake install
```

### gcc 5.0 or above (gcc 7.0 has best performance)

```
yum install libmpc-devel mpfr-devel gmp-devel libz-devel

yum groupinstall 'Development Tools'
```

Optional build GCC 7:

```
yum install wget

wget https://ftp.gnu.org/gnu/gcc/gcc-7.2.0/gcc-7.2.0.tar.gz

tar xvfz gcc-7.2.0.tar.gz

cd gcc-7.2.0

./configure --with-system-zlib --disable-multilib --enable-languages=c,c++

make -j

make install
```

### Install dependencies

```
yum install epel-release

yum install libuv-devel libmicrohttpd-devel openssl-devel
```

# Building XMRigCC
```
git clone https://github.com/Bendr0id/xmrigCC.git

cd xmrigCC

# or any other gcc-* you installed (has to be >= 5.0)
cmake3 . -DCMAKE_C_COMPILER=gcc-7 -DCMAKE_CXX_COMPILER=g++-7

make -j
```

## Static build

**NEEDS updated for TLS -> will be updated soon**

To build xmrigDaemon and xmrigMiner in a static way:

```
yum install libuv-static

cmake3 . -DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a -DWITH_CC_SERVER=OFF -DWITH_HTTPD=OFF
```

Please replace "UV_LIBRARY" path with the path to your static "libuv.a".

Static build of XMRigCCServer is currently not supported.