Instructions as of Qt version 5.4.1

Git instructions as of Qt5 branch 5.5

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

_For a super minimal build with only the necessary components to compile op64, try:_ `configure -prefix "<installdir>" -opensource -confirm-license -debug-and-release -no-accessibility -no-angle -no-compile-examples -no-dbus -no-iconv -no-icu -no-openssl -no-qml-debug -no-sql-db2 -no-sql-ibase -no-sql-mysql -no-sql-oci -no-sql-odbc -no-sql-psql -no-sql-sqlite -no-sql-sqlite2 -no-sql-tds -nomake examples -nomake tests -opengl desktop -skip 3d -skip activeqt -skip connectivity -skip declarative -skip doc -skip enginio -skip feedback -skip graphicaleffects -skip imageformats -skip location -skip multimedia -skip pim -skip qa -skip quick1 -skip quickcontrols -skip repotools -skip script -skip sensors -skip svg -skip systems -skip serialport -skip tools -skip translations -skip wayland -skip webchannel -skip webengine -skip webkit -skip webkit-examples -skip websockets -skip xmlpatterns -skip macextras -skip x11extras -skip winextras -strip -c++11 -mp -static`
* _**NOTE** All the `-skip <module>` options correspond to each of the `qt<module>` folders in the root source directory. Any folder that isn't present in the root source directory requires the corresponding `-skip` option to be removed. Basically, you want to skip everything except `qtbase`._
* Don't skip `qttools` if you intend on using Qt Designer to edit the UI form files

**Did something wrong?** Clean the build with `nmake clean` and configuration with `nmake distclean`, then reconfigure

### Building from Git

If building from the [Qt Git repository](http://code.qt.io/cgit/), [Perl](https://www.perl.org/get.html) is also required.

1. Clone the Qt Git repository `git clone git://code.qt.io/qt/qt5.git`
2. Initialize the repository using `perl init-repository --no-webkit --module-subset=qtbase` or `./init-repository` on cygwin with the same arguments. (Add --force to update)
3. Continue using the instructions above.