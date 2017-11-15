## Building

# Requirements

### CMake 3.0
* Download http://www.cmake.org/files/v3.0/cmake-3.0.0.tar.gz

```
tar -zxvf cmake-3.0.0.tar.gz

cd cmake-3.0.0

./bootstrap

gmake

sudo gmake install
```

### gcc 5.0 or above (gcc 7.0 has best performance)
* Download file: https://ftp.gnu.org/gnu/gcc/gcc-7.2.0/gcc-7.2.0.tar.gz

```
yum install libmpc-devel mpfr-devel gmp-devel

tar xvfz gcc-7.2.0.tar.gz

cd gcc-7.2.0

./configure --with-system-zlib --disable-multilib --enable-languages=c,c++

make -j 4

make install
```

### Install dependencies

```
yum groupinstall 'Development Tools'

yum install epel-release

yum install libuv-devel libmicrohttpd-devel
```

# Building XMRigCC
```
git clone https://github.com/Bendr0id/xmrigCC.git

cd xmrigCC

# or any other gcc-* you installed (has to be >= 5.0)
cmake . -DCMAKE_C_COMPILER=gcc-7 -DCMAKE_CXX_COMPILER=g++-7

make -j 4
```

