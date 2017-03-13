# Installing Cutelyst #

Cutelyst project has started on October of 2013, but only got an stable API/ABI in November 2016, so there might be no pre-compiled packages available, but compiling it by hand is rather easy and a quick task:

## Dependencies on Debian and derivatives ##

The following packages are needed for Cutelyst to build:

`apt-get install git cmake g++ qtbase5-dev`

* For the uWSGI Engine you will need:

`apt-get install uwsgi`

`apt-get build-dep uwsgi` Make sure you have a proper _deb-src_ line in apt _sources.list_

* For [ClearSilver](http://www.clearsilver.net/) templating engine:

`apt-get install clearsilver-dev`

* For the [Grantlee](http://www.grantlee.org/) templating engine:

At the moment _libgrantlee-dev_ is build for Qt4 which is incompatible with Cutelyst that requires Qt5, so checkout their web site to build and install before attempting to compile Cutelyst so the proper integration plugin can be built.

## Dependencies on Ubuntu ##
* Tested on Ubuntu Desktop  14.04.3 LTS 64-bit.

The following packages are needed for Cutelyst to build:

`sudo apt-get install git cmake g++ qtbase5-dev clearsilver-dev uuid-dev libcap-dev libzmq-dev` 

## Dependencies on Arch Linux and derivatives ##

There is a [PKGBUILD](http://aur.archlinux.org/packages/cutelyst) in the AUR; using it is strongly encouraged. If you want to compile yourself, the following dependencies are needed:

`pacman -S git cmake gcc qt5-base uwsgi`

For the Grantlee templating engine:

`pacman -S grantlee-qt5`

For the Clearsilver templating engine:

`pacman -S clearsilver`

## Dependencies on openSUSE and derivates ##

There are pre-compiled packages available in the [openSUSE Build Service](https://software.opensuse.org/package/cutelyst). If you want to compile yourself, the following dependencies are needed:

_Cutelyst 1.0 depends on Qt 5.6, newer cutelyst releases depend on Qt 5.5. For older openSUSE releases you can get current Qt versions in the [KDE:Qt5 OBS project](http://download.opensuse.org/repositories/KDE:/Qt5/)._

`zypper in libQt5Core-devel libQt5Network-devel libuuid-devel libopenssl-devel pcre-devel libcap-devel uwsgi git cmake gcc-c++`

For the Grantlee templating engine:

_Grantlee5 engine is currently only available in Factory/Tumbleweed base repos. For older openSUSE versions you need to add an [additional repository](https://software.opensuse.org/package/grantlee5-devel)._

`zypper in grantlee5-devel`

For the Clearsilver templating engine:

_This is currently not available as a pre-compiled package for openSUSE._

## Dependencies on Mageia

`urpmi grantlee-devel clearsilver-devel cmake lib64qt5test-devel lib64qt5sql-devel doxygen python-pip`

`pip install uwsgi`


## Compiling ##

Prior compiling get your sources:

`git clone https://github.com/cutelyst/cutelyst.git`

Create a build directory:

`cd cutelyst; mkdir build && cd build`

If you happen to have Qt4 installed it might help to:

`export QT_SELECT=qt5`

Make sure all dependencies were found:

`cmake .. -DCMAKE_INSTALL_PREFIX=/usr`

On openSUSE you have to adjust some paths:

`cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=/usr/lib -DUWSGI_PLUGINS_DIR=/usr/lib/uwsgi -DUWSGI_EXEC_PATH=/usr/sbin/uwsgi`

_According to your architecture you have to use /usr/lib64 paths._

Now build:

`make`

And install (requires root):

`sudo make install`

<br>
**Congratulations! You now are able to build Cutelyst Applications.**