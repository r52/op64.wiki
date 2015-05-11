Instructions as of Boost 1.58.0

## Windows

1. Acquire a copy of the Boost library from http://www.boost.org/
2. Open up a Visual Studio command prompt (and navigate to the directory of the Boost library)
3. Build Boost.Build using `bootstrap.bat`
4. Build Boost with `b2 --stagedir=./stage --with-chrono --with-date_time --with-filesystem --with-system --with-thread --with-log toolset=<compiler> address-model=64 variant=debug,release link=static threading=multi runtime-link=shared define=BOOST_LOG_USE_STD_REGEX stage`
5. Copy the built lib files from `$BOOST_ROOT$/stage/lib` to `op64/Libraries/boost/win_x64/lib`
6. Remember to set the environment variable `BOOST_ROOT` to the Boost directory

## Linux

Tested on Ubuntu 14.04

1. Acquire a copy of the Boost library from http://www.boost.org/
2. Navigate to the directory of the Boost library where you've extracted it
3. Build Boost.Build using `./bootstrap.sh --prefix=/usr/local`
4. Build Boost with `./b2 --with-chrono --with-date_time --with-filesystem --with-system --with-thread --with-log toolset=<compiler> address-model=64 variant=release link=static threading=multi runtime-link=shared define=BOOST_LOG_USE_STD_REGEX install`. Sufficient rights to `/usr/local/` or `sudo` will be required.