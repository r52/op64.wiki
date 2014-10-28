# Compiling Qt for Static Linking

Instructions as of Qt version 5.3.2

## Windows

### Dependencies

[Python](https://www.python.org/download/)

### Building

1. Acquire a copy of the Qt source code from http://qt-project.org/downloads
2. Open up a Visual Studio command prompt (and navigate to the directory of the Qt source code)
3. Configure Qt using the command `configure -prefix "<installdir>" -debug-and-release -opensource -c++11 -static -nomake examples -nomake tools -nomake tests -skip webkit -no-icu -opengl desktop -mp` where `<installdir>` is where you want Qt to be installed
4. Build with `nmake`
5. Install with `nmake install`
6. Remember to set the environment variable `QTDIR` to the install directory

**Did something wrong?** Clean with `nmake clean` and reconfigure