# Requirements / Prerequisites:

* OSX 10.10 or higher
* Command Line Tools for Xcode (required by Homebrew)
* Homebrew ([https://brew.sh](https://brew.sh))

***

## Install Homebrew and dependencies:  
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```  
* **gcc**, **CMake**, **libuv** and **boost** are mandatory, OpenSSL and libmicrohttpd are optional (for TLS and API support)

`brew install gcc cmake libuv openssl libmicrohttpd boost`

## Building XMRigCC:  
```
git clone https://github.com/Bendr0id/xmrigCC.git    
cd xmrigCC && mkdir build && cd build    
cmake ..    
make
```

### Optional: Static build
```
cmake .. -DUV_LIBRARY=/usr/local/lib/libuv.a -DOPENSSL_SSL_LIBRARY=/usr/local/opt/openssl/lib/libssl.a -DOPENSSL_CRYPTO_LIBRARY=/usr/local/opt/openssl/lib/libcrypto.a -DBOOST_ROOT=/usr/local/lib -DWITH_CC_SERVER=ON -DWITH_HTTPD=OFF
```

Please replace:

* "UV_LIBRARY" path with the path to your static "libuv.a". (default location is above)
* "OPENSSL_SSL_LIBRARY" path with the path to your static "libssl.a". (default location is above)
* "OPENSSL_CRYPTO_LIBRARY" path with the path to your static "libcrypto.a". (default location is above)  
* "BOOST_ROOT" path with the path to directory with BOOST libraries (symlinks pointing to latest installed version are inside /usr/local/lib)

*Static build of XMRigCCServer is currently not supported.*

## Additional CMake options:
`-DWITH_LIBCPUID=ON/OFF` to "Use Libcpuid" (default=ON)

`-DWITH_AEON=ON/OFF` for "CryptoNight-Lite support" (default=ON)

`-DWITH_HTTPD=ON/OFF` for "HTTP REST API" (default=OFF)

`-DWITH_CC_CLIENT=ON/OFF` for building "CC Client" (default=ON)

`-DWITH_CC_SERVER=ON/OFF` for building "CC Server" (default=ON)

`-DWITH_TLS=ON/OFF` for "TLS support" (default=ON)