Cross-compile IcedTea 7 for ARMHF
=================================

Container setup
---------------

Create and run Docker container with Ubuntu 15.04:

    # http://cloud-images.ubuntu.com/releases/15.04/release/
    virt-tar-out -a ubuntu-15.04-server-cloudimg-amd64-disk1.img / - | sudo docker import - name1:tag1
    sudo docker run -id --privileged --name container1 -v /tmp/.X11-unix:/tmp/.X11-unix/ name1:tag1 bash
    sudo docker exec -it container1 bash
    export TERM=xterm

Change `/etc/apt/sources.list`:

    deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ vivid main restricted universe multiverse
    deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ vivid-updates main restricted universe multiverse
    deb [arch=amd64] http://security.ubuntu.com/ubuntu/ vivid-security main restricted universe multiverse

Append to `/etc/apt/apt.conf.d/01-vendor-ubuntu`

    APT::Get::Install-Recommends "false";
    APT::Get::Install-Suggests "false";

Install QEMU user mode emulation:

    apt-get update
    apt-get upgrade
    apt-get install qemu binfmt-support qemu-user-static

Install cross-compiler

    apt-get install g++-arm-linux-gnueabihf pkg-config-arm-linux-gnueabihf
    apt-get purge gcc
    apt-get autoremove

Append to `/etc/apt/sources.list`:

    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports vivid main restricted universe multiverse
    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports vivid-updates main restricted universe multiverse
    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports vivid-security main restricted universe multiverse

Enable armhf arch and install OpenJDK build dependencies:

    dpkg --add-architecture armhf
    apt-get update
    apt-get install libstdc++-4.9-dev:armhf libcups2-dev:armhf libasound2-dev:armhf libfreetype6-dev:armhf libfontconfig1-dev:armhf libgif-dev:armhf libjpeg-dev:armhf libkrb5-dev:armhf liblcms2-dev:armhf libpng12-dev:armhf libsctp-dev:armhf libx11-dev:armhf libxau-dev:armhf libxcb1-dev:armhf libxcomposite-dev:armhf libxcursor-dev:armhf libxdamage-dev:armhf libxdmcp-dev:armhf libxext-dev:armhf libxfixes-dev:armhf libxi-dev:armhf libxinerama-dev:armhf libxkbfile-dev:armhf libxrandr-dev:armhf libxrender-dev:armhf libxt-dev:armhf libxtst-dev:armhf systemtap-sdt-dev:armhf zlib1g-dev:armhf libpcsclite-dev:armhf libffi-dev:armhf libatk1.0-0:armhf libcairo2:armhf libgdk-pixbuf2.0-0:armhf libgtk2.0-0:armhf libpango1.0-0:armhf libattr1-dev:armhf

Symlink cross-compiler as a default compiler:

    cd /usr/bin
    ln -s arm-linux-gnueabihf-g++ g++
    ln -s arm-linux-gnueabihf-gcc gcc
    mv ar ar.native && ln -s arm-linux-gnueabihf-ar ar
    mv as as.native && ln -s arm-linux-gnueabihf-as as
    mv cpp cpp.native && ln -s arm-linux-gnueabihf-cpp cpp
    mv ld ld.native && ln -s arm-linux-gnueabihf-ld ld
    mv objcopy objcopy.native && ln -s arm-linux-gnueabihf-objcopy objcopy
    mv objdump objdump.native && ln -s arm-linux-gnueabihf-objdump objdump
    mv ranlib ranlib.native && ln -s arm-linux-gnueabihf-ranlib ranlib
    mv readelf readelf.native && ln -s arm-linux-gnueabihf-readelf readelf
    mv size size.native && ln -s arm-linux-gnueabihf-size size
    mv strings strings.native && ln -s arm-linux-gnueabihf-strings strings
    mv strip strip.native && ln -s arm-linux-gnueabihf-strip strip

Create `/usr/bin/arm-linux-gnueabihf-ldd` with the following contents:

    #!/bin/bash
    arm-linux-gnueabihf-readelf -a $1 | grep "Shared library:"

Symlink it as a default ldd:

    chmod 755 arm-linux-gnueabihf-ldd
    mv ldd ldd.native && ln -s arm-linux-gnueabihf-ldd ldd

Install mercurial, zip and some libs required for boot jdk:

    apt-get install mercurial:amd64 zip:amd64 unzip:amd64 libxi6:amd64 libxrender1:amd64 libxtst6:amd64

Build IcedTea 7
---------------

Import and run container image (prepared using the steps above):

    xzcat icedtea7_armhf_docker.tar.xz | sudo docker import - name1:tag1
    sudo docker run -id --privileged --name container1 -v /tmp/.X11-unix:/tmp/.X11-unix/ name1:tag1 bash
    sudo docker exec -it container1 bash

Ensure that QEMU user mode emulation works:

    export TERM=xterm
    # should display "(enabled)"
    update-binfmts --display | grep arm
    # if not enabled, run this
    dpkg-reconfigure qemu binfmt-support qemu-user-static
    # if it won't help, run the following on host and repeat
    echo -1 > /proc/sys/fs/binfmt_misc/status

Install dev dependencies manually to build with system GTK/GIO/GSettings:

    mkdir gtkdevdeps
    cd gtkdevdeps
    apt-get download libatk1.0-dev:armhf libpango1.0-dev:armhf libcairo2-dev:armhf libpcre3-dev:armhf libgdk-pixbuf2.0-dev:armhf libpixman-1-dev:armhf libglib2.0-dev:armhf libxcb-render0-dev:armhf libgtk2.0-dev:armhf libxcb-shm0-dev:armhf libharfbuzz-dev:armhf
    dpkg -i --force-depends *.deb
    # to remove manually installed deps run:
    dpkg -r --force-depends libatk1.0-dev:armhf libpango1.0-dev:armhf libcairo2-dev:armhf libpcre3-dev:armhf libgdk-pixbuf2.0-dev:armhf libpixman-1-dev:armhf libglib2.0-dev:armhf libxcb-render0-dev:armhf libgtk2.0-dev:armhf libxcb-shm0-dev:armhf libharfbuzz-dev:armhf

Create user:

    adduser armhf
    su - armhf
    export TERM=xterm

Get build environment bundle:

    git clone https://github.com/akashche/icedtea7-armhf-bundle.git bundle

Get and build IcedTea realease:

    curl -LO http://icedtea.classpath.org/download/source/icedtea-2.6.1.tar.xz
    tar xJf icedtea-2.6.1.tar.xz
    cd icedtea-2.6.1
    export PATH=$PATH:~/bundle/ant/bin:~/bundle/jdk7/bin
    export CC=arm-linux-gnueabihf-gcc
    export CXX=arm-linux-gnueabihf-g++
    ~/bundle/scripts/conf-it7.sh
    make | tee make.log
    export DISPLAY=:1
    ./openjdk.build/j2sdk-image/bin/jconsole

Get and build IcedTea forest:

    hg clone http://icedtea.classpath.org/hg/icedtea7-forest/
    cd icedtea7-forest
    bash ./get_source.sh
    . ~/bundle/scripts/env-it7-forest.sh
    cp ~/bundle/nss/nss.cfg ./jdk/src/share/lib/security/
    make | tee make.log
    export DISPLAY=:1
    ./build/linux-arm/j2sdk-image/bin/jconsole

Links
-----

 - [QemuUserEmulation](https://wiki.debian.org/QemuUserEmulation)
 - [UsingMultiArch](https://wiki.linaro.org/Platform/DevPlatform/CrossCompile/UsingMultiArch)
 - [ArmCrossCompiling](https://wiki.ubuntu.com/Oxide/ArmCrossCompiling)
