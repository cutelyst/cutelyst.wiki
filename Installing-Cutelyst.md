# Installing Cutelyst #

Cutelyst project has started on October of 2013, but only got an stable API/ABI in November 2016, so there are [pre-compiled packages](Pre-Compiled-Packages) available only for some distributions, but maybe not for the one you like and use. Compiling it by hand is rather easy and a quick task:

## Dependencies on Debian and derivatives ##

The following packages are needed for Cutelyst to build:

`apt install git cmake g++ qtbase5-dev`

* For the uWSGI Engine you will need:

`apt install uwsgi`

`apt build-dep uwsgi` Make sure you have a proper _deb-src_ line in apt _sources.list_

* For [ClearSilver](http://www.clearsilver.net/) templating engine:

`apt install clearsilver-dev`

* For the [Grantlee](http://www.grantlee.org/) templating engine:

`apt install libgrantlee5-dev`

## Dependencies on Ubuntu ##
* Tested on Ubuntu 16.10 older versions do not include Qt 5.6 although it's possible to use some PPA

The following packages are needed for Cutelyst to build:

`sudo apt install git cmake g++ qtbase5-dev clearsilver-dev libgrantlee5-dev uuid-dev libcap-dev libzmq3-dev` 

## Dependencies on Arch Linux and derivatives ##

There is a [PKGBUILD](http://aur.archlinux.org/packages/cutelyst) in the AUR; using it is strongly encouraged. If you want to compile yourself, the following dependencies are needed:

`pacman -S git cmake gcc qt5-base uwsgi`

For the Grantlee templating engine:

`pacman -S grantlee-qt5`

For the Clearsilver templating engine:

`pacman -S clearsilver`

## Dependencies on openSUSE and derivates ##

There are pre-compiled packages available in the [openSUSE Build Service](https://software.opensuse.org/package/cutelyst-devel). If you want to compile yourself, the following dependencies are needed:

_Cutelyst depends on Qt 5.6 or newer. For older openSUSE releases (Leap 42.1 and below) you can get current Qt versions in the [KDE:Qt5 OBS project](http://download.opensuse.org/repositories/KDE:/Qt5/)._

### Basic dependencies ###

`zypper in "cmake(Qt5Core)" "cmake(Qt5Network)" "cmake(Qt5Sql)" "pkgconfig(uuid)" "pkgconfig(openssl)" "pkgconfig(libpcre)" "pkgconfig(libcap)" git cmake gcc-c++`

All other dependencies are optional and will enable further Cutelyst plugins.

### Grantlee templating engine ###

_Grantlee5 engine is available in the main repositories since openSUSE Leap 42.2. For older openSUSE versions you need to add an [additional repository](https://software.opensuse.org/package/grantlee5-devel)._

`zypper in "cmake(Grantlee5)"`

### Clearsilver templating engine ###

_Clearsilver is not available in the main repositories. You can get it from [additional repos](https://software.opensuse.org/package/clearsilver)._

`zypper in clearsilver-devel`

### Email View ###

_[simplemail-qt5](https://github.com/cutelyst/simple-mail) is needed to build the Email View. This is not part of the main repository. You can get it from [additional repos](https://software.opensuse.org/package/libsimplemail-qt5-0)._

`zypper in "pkgconfig(simplemail-qt5)"`

### uWSGI plugin ###

_[uWSGI](http://projects.unbit.it/uwsgi) is needed to build the uWSGI plugin. It is part of the main repository since openSUSE Leap 42.2. For older releases of openSUSE you can find built packages in [additional repositories](https://software.opensuse.org/package/uwsgi)_

`zypper in uwsgi`

### Memcache session store ###
`zypper in "pkgconfig(libmemcached)"`

### jemalloc ###
`zypper in "pkgconfig(jemalloc)"`

### Build API documentation ###
`zypper in doxygen graphviz graphviz-gd libqt5-qtdoc libqt5-qttools gnu-free-fonts`

## Dependencies on Mageia

`urpmi grantlee-devel clearsilver-devel cmake lib64qt5test-devel lib64qt5sql-devel doxygen python-pip`

`pip install uwsgi`

## Get your sources ##

Git clone into a user accessible directory:

`git clone https://github.com/cutelyst/cutelyst.git`

Create a build directory:

`cd cutelyst; mkdir build && cd build`

## Compiling ##

If you happen to have Qt4 installed it might help to:

`export QT_SELECT=qt5`

Make sure all dependencies were found:

`cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DPLUGIN_VIEW_CLEARSILVER=on -DPLUGIN_VIEW_GRANTLEE=on -DPLUGIN_VIEW_EMAIL=on`

Or you can try to build all modules supported by your platform, this only works if the build directory is empty (first cmake run):

`cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_ALL=on`


On __openSUSE__ you have to adjust some paths:

`cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=/usr/lib -DUWSGI_PLUGINS_DIR=/usr/lib/uwsgi -DUWSGI_EXEC_PATH=/usr/sbin/uwsgi`

_According to your architecture you have to use /usr/lib64 paths._

Now build:

`make`

And install (requires root):

`sudo make install`

You can try to run it:

    $ cutelyst2 --version
    cutelyst 2.5.0

If you get an error message like this:

    $ cutelyst2 --version
    cutelyst2: error while loading shared libraries: libCutelyst2Qt5Wsgi.so.2: cannot open shared object file: No such file or directory

That means the `libCutelyst2QtWsgi.so.2` cannot be found by the linker. To make the linker to update its cache:

    $ sudo ldconfig

It should be okay then.

## Dependencies on Windows (64 bit) ##

MS Visual Studio with Visual C++ and Windows SDK.

Qt for Desktop Applications framework.

Download and run a [CMake Windows win64-x64 Installer](https://cmake.org/download/)

### Compiling ###

Configure the build:

Run `CMake GUI`, specify the source and build directories and press `Configure`. Choose the generator for the project. For example, `Visual Studio 15 2017 Win64`.

Mark the `Use default native compilers` radio-button and press `Finish`. Press twice more `Configure` to resolve all the dependencies. Then press `Generate`. Exit `CMake GUI` on completion.

Or configure the build manually with the desired compiler, running:

`cmake .. -G"Visual Studio 15 2017 Win64"`

Make the build with either `Debug` or `Release` config:

`cmake --build . --config Release`

Finally, install Cutelyst:

`cmake --build . --target INSTALL --config Release`

By default, Cutelyst binaries will be installed into the `C:\usr\bin` directory, which should be added to the PATH to make possible starting Cutelyst in any directory.

-----
**Congratulations! You now are able to build Cutelyst Applications.**