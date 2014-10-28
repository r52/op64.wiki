Instructions as of Qt version 5.3.2

## Windows

### Dependencies

[Python](https://www.python.org/download/)

### Building

1. Acquire a copy of the Qt source code from http://qt-project.org/downloads
2. Open up a Visual Studio command prompt (and navigate to the directory of the Qt source code)
3. Configure Qt using the command 
`configure -prefix "<installdir>" -debug-and-release -opensource -confirm-license -c++11 -static -no-compile-examples -nomake examples -nomake tests -skip webkit -no-icu -opengl desktop -mp`
where `<installdir>` is where you want Qt to be installed
4. Build with `nmake`
5. Install with `nmake install`
6. Remember to set the environment variable `QTDIR` to the install directory

**For a super minimal build with only the necessary components to compile op64, try:** `configure -prefix "C:\Qt\Qt5.3.2\5.3\msvc2013_64_opengl_minimal_static" -opensource -confirm-license -debug-and-release -no-openssl -no-icu -no-iconv -no-compile-examples -no-qml-debug -nomake examples -nomake tests -no-angle -opengl desktop -no-rtti -no-dbus -skip webkit -skip multimedia -skip xmlpatterns -skip activeqt -skip declarative -skip location -skip script -skip sensors -skip connectivity -skip quick1 -skip quickcontrols -skip graphicaleffects -skip enginio -skip doc -skip serialport -skip websockets -skip translations -no-sql-db2 -no-sql-ibase -no-sql-mysql -no-sql-oci -no-sql-odbc -no-sql-psql -no-sql-sqlite -no-sql-sqlite2 -no-sql-tds -strip -c++11 -mp -static`

**Did something wrong?** Clean with `nmake clean` and reconfigure