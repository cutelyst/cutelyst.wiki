# Cutelyst on Raspberry Pi

_This tutorial based on Milo Solutions' [Cutelyst on Raspberry Pi](https://www.milosolutions.com/en/blog/qt/cutelyst-on-raspberry-pi/) blog post which was written by Tomasz Siekierda._

There are different ways to deploy Cutelyst applications. Renting a server or using own computer are two of the first ways to consider. In this article we provide a condensed set of instructions on how to run Cutelyst on a [Raspberry Pi](https://www.raspberrypi.org/).

Due to Cutelyst is written in Qt, it is a natural choice for most Qt developers. Additional great benefit is that by having a web app written in C++, gain some serious performance. Among other arguments in favor of Cutelyst are:

- Extremely small deployed package - your whole web site logic can fit in just a few megabytes or compiled, optimised machine code
- Easy integration with existing servers like ngnix and friends
- You can use extremely powerful C++ code checking tools: static code analyzers, address sanitizer, memory sanitizers, thread sanitizer, ubsan, valgrind. And more!

Of course, performance is not everything, usability and convenience also come into the mix - and Python will always have some headstart in that regard. It's often simpler to use, installing dependencies is easier etc. Still, things aren't difficult in C++ world too.

## Why Raspberry Pi?

RPi is a really cute device. If this isn't enough reason for you, consider these:

- RPi requires ~3 Watts to run. Your smartphone charger is more power-hungry than a Pi! If you want to use it as a server, you won't even feel it on your monthly power bill.
- It's cheap and easy to replace. You can experiment, play around with it, and if anything breaks you can usually just format the SD card and install OS again. And if you really, really break something irrecoverably... you've lost only $25 and learned a good lesson!
- RPi is a full-featured PC. It will run just about anything, any programming language, any server, app, cloud, samba whatever you need. It's not very fast, but if you're only playing with it (or your server will not be used by hundreds of people), it is more than enough.

With explanations out of the way, let's get rolling. The whole process will take about 2 hours (of which 1 hour is just waiting for Qt to compile). You can work on Pi directly, or connect through SSH - does not matter.

## Getting Dependencies

We assume you have a working Raspberry Pi (model 2 or 3 is recommended) with Raspbian OS installed. You can get it from [www.raspberrypi.org/downloads/noobs](https://www.raspberrypi.org/downloads/noobs/). If you want to use anothor distribution like CentOS, please refer to following documentation for installation:

- [CentOS Linux on the Raspberry Pi 3](https://wiki.centos.org/SpecialInterestGroup/AltArch/Arm32/RaspberryPi3)
- [Installing CentOS 7 on a Raspberry Pi](https://raspberrypi.stackexchange.com/questions/42257/installing-centos-7-on-a-raspberry-pi)

To install necessary packages on Raspbian OS, run these commands:

```bash
sudo apt-get build-dep qt5-default
sudo apt install git cmake g++ clearsilver-dev uuid-dev libcap-dev libzmq-dev
```

## Compiling Qt

Raspbian (at the time of writing) ships with Qt 5.7.1, which is enough for the framework - Cutelyst requires at least Qt 5.6.0 for now. We highly recommend using something newer, though - Qt has introduced some important performance and security fixes recently, especially in 5.7 and 5.8. We show how to compile the 5.8.0 version here for an example.

You can chose a local prefixed build so that the core OS is not "polluted". Cutelyst does not require anything other than qtbase so to save time and effort you may not compile all modules. Thus, instead of 2 days compilation time, the libs will be ready in just about 60 minutes.

```bash
cd
mkdir qt
cd qt
wget http://master.qt.io/archive/qt/5.8/5.8.0/submodules/qtbase-opensource-src-5.8.0.tar.xz
tar -xaf qtbase-opensource-src-5.8.0.tar.xz
mkdir 5.8.0
cd qtbase-opensource-src-5.8.0
./configure -opensource -confirm-license -nomake tests -nomake examples -release -prefix ../5.8.0
make -j 5
make install # no root required, we make a local build

cd ../5.8.0/bin
export PATH="$PWD:$PATH"
export LD_LIBRARY_PATH=/home/pi/qt/5.8.0/lib
cd ../../
```

We highly recommend adding that PATH export to your .profile as well.

All Qt libs, binaries and includes are stored in "5.8.0" dir, you can safely remove the archive and source dir (qtbase-opensource-src-5.8.0) now.

## Compiling Grantlee

Grantlee is an optional module for Cutelyst, but it's very useful. It allows to use Django template language in web apps. And the compilation takes just a few minutes.

**Important:** cmake will warn you that QtScript has not been found. You can ignore that. QtScript isn't a hard dependency, and it's a deprercated module in Qt, so better not use it if you don't have to.

```bash
git clone https://github.com/steveire/grantlee.git grantlee-src
mkdir grantlee
cd grantlee
cmake -DCMAKE_INSTALL_PREFIX=$prefix ../grantlee-src
cmake --build .
cmake --build . --target install
cd ..
```

## Compiling Cutelyst

Here is our star of the show. Now that we have all dependencies sorted out, the compilation should go swiftly.

```bash
git clone https://github.com/cutelyst/cutelyst.git
mkdir cutelyst/build
cd cutelyst/build
export QT_SELECT=qt5
cmake .. -DCMAKE_INSTALL_PREFIX=/usr
make -j 5
sudo make install # global installation
cd ..
```

## Create a Web Application and Test!

You should now be ready to create your first Cutelyst app on Raspberry Pi and test it.

```bash
cd
mkdir code
cd code
cutelyst --create-app Hello # creates app scaffolding
cd Hello/build
cmake ..
make -j 5 # compiles the web app.
```

Now we are ready to test our app on server!

```bash
~/code/Hello/build $ cutelyst-wsgi --http-socket :3000 -a $PWD/src/libHello.so --chdir ..
Cutelyst WSGI starting
Changing directory to: ..
Listening on: 0.0.0.0:3000
Loading application: /home/pi/code/Hello/build/src/libHello.so
cwsgi: Loaded application: "cutelyst-wsgi"
cutelyst.core: cutelyst-wsgi powered by Cutelyst 1.3.0, Qt 5.8.0.
Threads:0
```

Open up your web browser, and type in localhost:3000 - you should see the welcome page. If you run you browser on another PC, substitute localhost for RPi's IP address.

Congrats! It may not look like much, but it's just a first step, right? For more Cutelyst lessons, check out further reading section - the first link points to the official Cutelyst tutorial.

## Thoughts

For actual web app development, it's better to write and compile the apps on a stronger PC. Raspberry isn't very fast so if you choose to develop on it, you will spend a lot of time waiting for your Cutelyst app to be compiled. So we recommend either setting up cross-compilation or (easier) use your PC as local "test" instance to run and test it directly, then copy and compile the sources when you want to move them to "production" on the Pi.
