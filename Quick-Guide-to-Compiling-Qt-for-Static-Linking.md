Instructions as of Qt version 5.4.1

## Windows

### Dependencies

[Python](https://www.python.org/download/)

### Building

1. Acquire a copy of the Qt source code from http://www.qt.io/download-open-source/
2. Open up a Visual Studio command prompt (and navigate to the directory of the Qt source code)
3. Configure Qt using the command 
`configure -prefix "<installdir>" -debug-and-release -opensource -confirm-license -c++11 -static -no-compile-examples -nomake examples -nomake tests -skip webkit -no-icu -opengl desktop -mp`
replacing `<installdir>` with where you want Qt to be installed
4. Build with `nmake`
5. Install with `nmake install`
6. Remember to set the environment variable `QTDIR` to the install directory

_For a super minimal build with only the necessary components to compile op64, try:_ `configure -prefix "<installdir>" -opensource -confirm-license -debug-and-release -no-openssl -no-icu -no-iconv -no-compile-examples -no-qml-debug -nomake examples -nomake tests -no-accessibility -no-angle -opengl desktop -no-dbus -skip webkit -skip multimedia -skip pim -skip qa -skip repotools -skip xmlpatterns -skip activeqt -skip declarative -skip location -skip script -skip sensors -skip connectivity -skip quick1 -skip quickcontrols -skip graphicaleffects -skip enginio -skip feedback -skip imageformats -skip svg -skip systems -skip doc -skip serialport -skip websockets -skip translations -skip wayland -skip webchannel -skip webengine -skip webkit-examples -skip macextras -skip x11extras -skip winextras -no-sql-db2 -no-sql-ibase -no-sql-mysql -no-sql-oci -no-sql-odbc -no-sql-psql -no-sql-sqlite -no-sql-sqlite2 -no-sql-tds -strip -c++11 -mp -static`
* _**NOTE** the source package installed with the online Qt installer is separated into 2 portions: Essentials and Addons. The Essentials package does not include the modules `activeqt location sensors connectivity graphicaleffects enginio serialport websockets translations`, therefore the corresponding `-skip` options must be removed._
  * Leaves you with `configure -prefix "<installdir>" -opensource -confirm-license -debug-and-release -no-openssl -no-icu -no-iconv -no-compile-examples -no-qml-debug -nomake examples -nomake tests -no-accessibility -no-angle -opengl desktop -no-dbus -skip webkit -skip multimedia -skip xmlpatterns -skip declarative -skip script -skip quick1 -skip quickcontrols -skip doc -no-sql-db2 -no-sql-ibase -no-sql-mysql -no-sql-oci -no-sql-odbc -no-sql-psql -no-sql-sqlite -no-sql-sqlite2 -no-sql-tds -strip -c++11 -mp -static`

**Did something wrong?** Clean with `nmake clean` and reconfigure