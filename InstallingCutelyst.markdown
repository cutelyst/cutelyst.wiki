#Installing Cutelyst

Cutelyst project has started on October of 2013, and by being such a new project with an unstable API/ABI (at the moment), there are no pre-compiled packages available, but compiling it by hand is rather easy and a quick task:

## Dependencies on Debian and derivatives

The following packages are needed for Cutelyst to build:

`apt-get install git cmake g++ qtbase5-dev`

* For the uWSGI Engine you will need:

`apt-get install uwsgi`

`apt-get build-dep uwsgi` Make sure you have a proper _deb-src_ line in apt _sources.list_

* For [ClearStilver](http://www.clearsilver.net/) templating engine:

`apt-get install clearsilver-dev`

* For the [Grantlee](http://www.grantlee.org/) templating engine:

At the moment _libgrantlee-dev_ is build for Qt4 which is incompatible with Cutelyst that requires Qt5, so checkout their web site to build and install before attempting to compile Cutelyst so the proper integration plugin can be built.

## Dependencies on Arch Linux and derivatives

There is a [PKGBUILD](http://aur.archlinux.org/packages/cutelyst) in the AUR; using it is strongly encouraged. If you want to compile yourself, the following dependencies are needed:

`pacman -S git cmake gcc qt5-base uwsgi`

For the Grantlee templating emgine:

`pacman -S grantlee-qt5`

For the Clearsilver templating engine:

`pacman -S clearsilver`

## Compiling

Prior compiling get your sources:

`git clone git@gitorious.org:cutelyst/cutelyst.git`

Create a build directory:

`cd cutelyst; mkdir build && cd build`

If you happen to have Qt4 installed it might help to:

`export QT_SELECT=qt5`

Make sure all dependencies were found:

`cmake .. -DCMAKE_INSTALL_PREFIX=/usr`

Now build:

`make`

And install (requires root):

`sudo make install`

<br>
**Congratulations! You now are able to build Cutelyst Applications.**