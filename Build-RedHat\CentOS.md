## Building

# Requirements
* CMake 3.0:  Make sure you have cmake-3.0.  If not then follow article at https://xinyustudio.wordpress.com/2014/06/18/how-to-install-cmake-3-0-on-centos-6-centos-7/ to get one. 
* gcc 5.0 or above

```
yum groupinstall 'Development Tools'
yum install libuv-devel libmicrohttpd-devel curl-devel

(or any other libcurl)

git clone --recursive https://github.com/Bendr0id/xmrigCC.git

cd xmrigCC
cmake .
make
```

## gcc 7.0

Optionally you can use gcc 7 to small performance increase. Download file: https://ftp.gnu.org/gnu/gcc/gcc-7.2.0/gcc-7.2.0.tar.gz

```
//required libraries:
# yum install libmpc-devel mpfr-devel gmp-devel
# ./configure --with-system-zlib --disable-multilib --enable-languages=c,c++

// be patient.  this will take some time. 
# make -j 
# make install
```

When run cmake manually specify C and C++ compiler:

`cmake . -DCMAKE_C_COMPILER=gcc-7 -DCMAKE_CXX_COMPILER=g++-7`