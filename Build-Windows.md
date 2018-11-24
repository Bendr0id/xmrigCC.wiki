# General Info

You can build either with **Microsoft Visual Studio 2015/2017** or **MSYS2**.

Some infos to help you to choose the right build system:

* 64-bit VS builds seem to be faster then MSYS2 builds
* 32-bit MSYS2 builds have better performance then the VS build, but its much slower then any 64-bit build
* VS builds have dependencies to VC++ Redistributable which has to be installed on any miner
* MSYS2 builds have NO dependency

## Requirements

**Prebuilded dependencies:**

https://github.com/Bendr0id/xmrigCC-deps/releases/download/v3/xmrigCC-deps.zip

**CMake 3.11+ (Needed for MSVC Builds):**

https://cmake.org/download/

**Visual Studio 2017 (Needed for MSVC Builds):**

https://www.visualstudio.com/en/downloads/

**Boost (Needed for MSVC Builds):**

https://dl.bintray.com/boostorg/release/1.67.0/binaries/boost_1_67_0-msvc-14.1-64.exe

**MSYS2 (Needed for GCC Builds):**

https://www.msys2.org/

## 64-bit build with MSYS2 older version (GCC7.3)

:warning: **If you upgraded your MSYS2 recently, it won't compile because of a newer version of GCC8.2 You need to downgrade to GCC7.3 or you to folow the GCC8.2 guide.**

After starting **mingw64.exe** install the following packages:

```
pacman -Sy
pacman -S mingw-w64-x86_64-gcc
pacman -S make
pacman -S mingw-w64-x86_64-cmake
pacman -S mingw-w64-x86_64-pkg-config
pacman -S wget tar bzip2
pacman -Syu
```

Build Boost:

```
wget https://dl.bintray.com/boostorg/release/1.67.0/source/boost_1_67_0.tar.bz2
tar xvfj boost_1_67_0.tar.bz2
cd boost_1_67_0
./bootstrap.sh --with-libraries=system
./b2
```

Go to the XMRigCC source folder and execute:

```
cmake . -G "Unix Makefiles" -DUV_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libuv\x64\include" -DUV_LIBRARY="c:\xmrigCC-deps\gcc\libuv\x64\lib\libuv.a" -DMHD_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libmicrohttpd\x64\include" -DMHD_LIBRARY="c:\xmrigCC-deps\gcc\libmicrohttpd\x64\lib\libmicrohttpd.a" -DOPENSSL_INCLUDE_DIR="c:\xmrigCC-deps\gcc\openssl\x64\include" -DOPENSSL_ROOT_DIR="c:\xmrigCC-deps\gcc\openssl\x64\lib"  -DBOOST_ROOT="c:\msys64\home\user\boost_1_67_0" -DBoost_SYSTEM_LIBRARY="c:\msys64\home\user\boost_1_67_0\stage\lib\libboost_system-mgw73-mt-x64-1_67.a"
make -j
```

Please replace `xmrigCC-deps` with the folder where you extracted the dependencies or with your own library files. Replace the Boost paths with the path where you builded Boost.

## 64-bit build with MSYS2 newer version / current (GCC8.2)

:warning: **Latest GCC 8.2 seems to be broken. Compile will work but self-test will fail. Downgrade to GCC 7.x **

After starting **mingw64.exe** install the following packages:

```
pacman -Sy
pacman -S mingw-w64-x86_64-gcc
pacman -S make
pacman -S mingw-w64-x86_64-cmake
pacman -S mingw-w64-x86_64-pkg-config
pacman -S wget tar bzip2
pacman -S openssl-devel
pacman -Syu
```

**pacman -S openssl-devel** Is added in this case.

Build Boost:

```
wget https://dl.bintray.com/boostorg/release/1.67.0/source/boost_1_67_0.tar.bz2
tar xvfj boost_1_67_0.tar.bz2
cd boost_1_67_0
./bootstrap.sh --with-libraries=system
./b2
```

Go to the XMRigCC source folder and execute:

```
cmake . -G "Unix Makefiles" -DUV_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libuv\x64\include" -DUV_LIBRARY="c:\xmrigCC-deps\gcc\libuv\x64\lib\libuv.a" -DMHD_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libmicrohttpd\x64\include" -DMHD_LIBRARY="c:\xmrigCC-deps\gcc\libmicrohttpd\x64\lib\libmicrohttpd.a" -DBOOST_ROOT="c:\msys64\home\user\boost_1_67_0" -DBoost_SYSTEM_LIBRARY="c:\msys64\home\user\boost_1_67_0\stage\lib\libboost_system-mgw82-mt-x64-1_67.a"
make -j
```

Please replace `xmrigCC-deps` with the folder where you extracted the dependencies or with your own library files. Replace the Boost paths with the path where you builded Boost.

## 32-bit build with MSYS2 older version (GCC7)

:warning: **If you upgraded your MSYS2 recently, it won't compile because of a newer version of GCC8.x You need to downgrade to GCC7.x or you to folow the GCC8 guide.**

After starting **mingw32.exe** install the following packages:

```
pacman -Sy
pacman -S mingw-w64-i686-gcc
pacman -S make
pacman -S mingw-w64-i686-cmake
pacman -S mingw-w64-i686-pkg-config
pacman -S wget tar bzip2
pacman -S openssl-devel
pacman -Syu
```

**pacman -S openssl-devel** Is added in this case.


Build Boost:

```
wget https://dl.bintray.com/boostorg/release/1.67.0/source/boost_1_67_0.tar.bz2
tar xvfj boost_1_67_0.tar.bz2
cd boost_1_67_0
./bootstrap.sh --with-libraries=system
./b2
```


Go to the XMRigCC source folder and execute:

```
cmake . -G "Unix Makefiles" -DUV_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libuv\x86\include" -DUV_LIBRARY="c:\xmrigCC-deps\gcc\libuv\x86\lib\libuv.a" -DMHD_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libmicrohttpd\x86\include" -DMHD_LIBRARY="c:\xmrigCC-deps\gcc\libmicrohttpd\x86\lib\libmicrohttpd.a" -DOPENSSL_INCLUDE_DIR="c:\xmrigCC-deps\gcc\openssl\x86\include" -DOPENSSL_ROOT_DIR="c:\xmrigCC-deps\gcc\openssl\x86\lib" -DBOOST_ROOT="C:\boost_1_67_0" -DBoost_SYSTEM_LIBRARY="C:\boost_1_67_0\stage\lib\libboost_system-mgw73-mt-x32-1_67.a"
make -j
```

Please replace `xmrigCC-deps` with the folder where you extracted the dependencies or with your own library files. Replace the Boost paths with the path where you builded Boost.

## 32-bit build with MSYS2 newer version / current (GCC8.2)

:warning: **Latest GCC 8.2 seems to be broken. Compile will work but self-test will fail. Downgrade to GCC 7.x **

After starting **mingw32.exe** install the following packages:

```
pacman -Sy
pacman -S mingw-w64-i686-gcc
pacman -S make
pacman -S mingw-w64-i686-cmake
pacman -S mingw-w64-i686-pkg-config
pacman -S wget tar bzip2
pacman -S openssl-devel
pacman -Syu
```

Build Boost:

```
wget https://dl.bintray.com/boostorg/release/1.67.0/source/boost_1_67_0.tar.bz2
tar xvfj boost_1_67_0.tar.bz2
cd boost_1_67_0
./bootstrap.sh --with-libraries=system
./b2
```

Go to the XMRigCC source folder and execute:


```
cmake . -G "Unix Makefiles" -DUV_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libuv\x86\include" -DUV_LIBRARY="c:\xmrigCC-deps\gcc\libuv\x86\lib\libuv.a" -DMHD_INCLUDE_DIR="c:\xmrigCC-deps\gcc\libmicrohttpd\x86\include" -DMHD_LIBRARY="c:\xmrigCC-deps\gcc\libmicrohttpd\x86\lib\libmicrohttpd.a" -DBOOST_ROOT="C:\boost_1_67_0" -DBoost_SYSTEM_LIBRARY="C:\boost_1_67_0\stage\lib\libboost_system-mgw82-mt-x32-1_67.a"
make -j
```

Please replace `xmrigCC-deps` with the folder where you extracted the dependencies or with your own library files. Replace the Boost paths with the path where you builded Boost.


## Microsoft Visual Studio 2017

**Make sure you have the latest CMake (3.11+) and a clean builder and make sure you use the latest xmrigCC-deps (v3)**

**If you have compile issues saying that the any of the used libraries is incompatible, either update your Visual Studio or use the xmrigCC-deps (v2) or (v1).**

After starting command prompt execute:

```
call "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\VsMSBuildCmd.bat"
```

Go to the XMRigCC source folder and execute:

```
set CMAKE_PREFIX_PATH=c:\xmrigCC-deps\msvc2017\libuv\x64\;c:\xmrigCC-deps\msvc2017\libmicrohttpd\x64\;c:\xmrigCC-deps\msvc2017\openssl\x64\
cmake -G "Visual Studio 15 2017 Win64" -T v141,host=x64 -DBOOST_ROOT=C:\local\boost_1_67_0 .
msbuild xmrig.sln /p:Configuration=Release
```


Please replace `xmrigCC-deps` with the folder where you extracted the dependencies or with your own library files.  Replace the BOOST_ROOT paths with the path where you installed Boost.

## AMD GPU (OpenCL)

Make sure you install the AMD APP SDK 3.0 before. 

Then follow the guide for [Microsoft Visual Studio 2017](https://github.com/Bendr0id/xmrigCC/wiki/Build-Windows/#microsoft-visual-studio-2017) builds.

## Additional CMake options:

`-DWITH_LIBCPUID=ON/OFF`  to "Use Libcpuid" (default=ON)

`-DWITH_HTTPD=ON/OFF`     for "HTTP REST API" (default=OFF)

`-DWITH_CC_CLIENT=ON/OFF` for building "CC Client" (default=ON)

`-DWITH_CC_SERVER=ON/OFF` for building "CC Server" (default=ON)

`-DWITH_TLS=ON/OFF`       for "TLS support" (default=ON)
