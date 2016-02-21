Goal
----

Setup cross-compilation environment for [AArch32 OpenJDK](http://openjdk.java.net/projects/aarch32-port/).

We will use Ubuntu 15.10 running inside a Docker container.

Prerequisites
-------------

Linux machine that can run Docker.

Install Ubuntu
--------------

Download Ubuntu image:

    curl -LO http://cloud-images.ubuntu.com/releases/15.10/release/ubuntu-15.10-server-cloudimg-amd64-root.tar.xz
    >  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
    > 100  153M  100  153M    0     0  2383k      0  0:01:06  0:01:06 --:--:-- 2340k

Import image into Docker:

    xzcat ubuntu-15.10-server-cloudimg-amd64-root.tar.xz | sudo docker import - ubuntu1510_cross_clean
    sudo docker images
    > REPOSITORY               TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
    > ubuntu1510_cross_clean   latest              aebb55bf0c22        4 minutes ago       689.7 MB

Run container and login into it:

    sudo docker run -id --name u1510_cross ubuntu1510_cross_clean bash
    sudo docker exec -it u1510_cross bash

Setup SSH Server and a user inside the container:

    mkdir /var/run/sshd
    dpkg-reconfigure openssh-server
    adduser alex
    usermod -a -G sudo alex
    su - alex
    mkdir .ssh
    echo [your_public_key] > .ssh/authorized_keys
    exit
    exit

Commit and remove the container:

    sudo docker commit u1510_cross ubuntu1510_cross_sshd
    sudo docker kill u1510_cross
    sudo docker rm u1510_cross
    sudo docker images
    > REPOSITORY               TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
    > ubuntu1510_cross_sshd    latest              1d33fc939593        59 seconds ago      693.4 MB
    > ubuntu1510_cross_clean   latest              aebb55bf0c22        10 minutes ago      689.7 MB

Run the container with SSH Server enabled on port `2222` and mounting host X11 server access:

    sudo docker run -id --privileged --name u1510_cross -p 2222:22 -v /tmp/.X11-unix/:/tmp/.X11-unix/ ubuntu1510_cross_sshd /usr/sbin/sshd -D

Login to container over SSH:

    ssh -p 2222 alex@127.0.0.1
    > Welcome to Ubuntu 15.10 (GNU/Linux 3.16.0-0.bpo.4-amd64 x86_64)

Check that X11 access works (it should work directly on mounted X11 without SSH X forwarding):

    sudo apt-get install x11-apps
    export DISPLAY=:0 # it may be :1 depending on host config
    xeyes

XEyes windows should appear.

Setup cross-toolchain
---------------------

Update existing packages:

    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get autoremove

Install cross-compiler:

    sudo apt-get install g++-arm-linux-gnueabihf pkg-config-arm-linux-gnueabihf

Remove native compiler:

    sudo apt-get purge gcc
    sudo apt-get autoremove

Symlink cross-compiler as a default compiler:

    cd /usr/bin
    sudo -s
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
    exit

Create `/usr/bin/arm-linux-gnueabihf-ldd` with the following contents:

    #!/bin/bash
    arm-linux-gnueabihf-readelf -a $1 | grep "Shared library:"

Symlink it as a default ldd:

    cd /usr/bin
    sudo chmod 755 arm-linux-gnueabihf-ldd
    sudo mv ldd ldd.native && sudo ln -s arm-linux-gnueabihf-ldd ldd

Check that cross-toolchain works:

    echo "#include <iostream>" >> test.cpp
    echo "int main() {" >> test.cpp
    echo "std::cout << \"hi\" << std::endl;" >> test.cpp
    echo "return 0; }" >> test.cpp
    g++ test.cpp
    file a.out
    > a.out: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 2.6.32, BuildID[sha1]=44f406ad094c7718c7fdbcfb26becb79165b5c47, not stripped
    ldd a.out
    > 0x00000001 (NEEDED)                     Shared library: [libstdc++.so.6]
    > 0x00000001 (NEEDED)                     Shared library: [libgcc_s.so.1]
    > 0x00000001 (NEEDED)                     Shared library: [libc.so.6]

Setup multiarch
---------------

Enable `armhf` architecture:

    sudo dpkg --add-architecture armhf

Change `/etc/apt/sources.list`:

    deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ wily main restricted universe multiverse
    deb [arch=amd64] http://archive.ubuntu.com/ubuntu/ wily-updates main restricted universe multiverse
    deb [arch=amd64] http://security.ubuntu.com/ubuntu/ wily-security main restricted universe multiverse
    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports/ wily main restricted universe multiverse
    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports/ wily-updates main restricted universe multiverse
    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports/ wily-security main restricted universe multiverse

Update packages index:

    sudo apt-get update

Setup QEMU
----------

Install QEMU user mode emulation:

    sudo apt-get install qemu binfmt-support qemu-user-static

Ensure that QEMU user mode emulation works:

    # should display "(enabled)"
    sudo update-binfmts --display | grep arm
    # if not enabled, run this
    sudo dpkg-reconfigure qemu binfmt-support qemu-user-static
    # if it won't help, run the following on host and repeat
    echo -1 > /proc/sys/fs/binfmt_misc/status

Check that QEMU can run our test program:

    ./a.out
    > /lib/ld-linux-armhf.so.3: No such file or directory

Install missed C and C++ amrhf stdlibs:

    sudo apt-get install libc6:armhf
    sudo apt-get install libstdc++6:armhf
    ./a.out
    > hi

Build OpenJDK
-------------

Install OpenJDK build dependencies:

    sudo apt-get install libstdc++-4.9-dev:armhf libcups2-dev:armhf libasound2-dev:armhf libfreetype6-dev:armhf libfontconfig1-dev:armhf libgif-dev:armhf libjpeg-dev:armhf libkrb5-dev:armhf liblcms2-dev:armhf libpng12-dev:armhf libsctp-dev:armhf libx11-dev:armhf libxau-dev:armhf libxcb1-dev:armhf libxcomposite-dev:armhf libxcursor-dev:armhf libxdamage-dev:armhf libxdmcp-dev:armhf libxext-dev:armhf libxfixes-dev:armhf libxi-dev:armhf libxinerama-dev:armhf libxkbfile-dev:armhf libxrandr-dev:armhf libxrender-dev:armhf libxt-dev:armhf libxtst-dev:armhf systemtap-sdt-dev:armhf zlib1g-dev:armhf libpcsclite-dev:armhf libffi-dev:armhf libatk1.0-0:armhf libcairo2:armhf libgdk-pixbuf2.0-0:armhf libgtk2.0-0:armhf libpango1.0-0:armhf libattr1-dev:armhf

Install x86_64 OpenJDK 7 to use as a boot JDK:

    sudo apt-get install openjdk-7-jdk

Install mercurial and some utilities and fetch AArch32 OpenJDK sources:

    sudo apt-get install mercurial zip unzip
    hg clone http://hg.openjdk.java.net/aarch32-port/jdk8u/
    cd jdk8u
    bash ./get_source.sh

Configure and make OpenJDK:

    bash ./configure \
        --openjdk-target=arm-linux-gnueabihf \
        --with-jvm-variants=core \
        --with-boot-jdk=/usr/lib/jvm/java-1.7.0-openjdk-amd64
    make all
    > ...
    > Finished building OpenJDK for target 'all'

Check that it works under QEMU:

    ./build/linux-aarch32-normal-core-release/images/j2sdk-image/bin/java -version
    > Unable to provide atomic doubleword load.
    > Unable to provide atomic doubleword store.
    > openjdk version "1.8.0-internal"
    > OpenJDK Runtime Environment (build 1.8.0-internal-alex_2016_02_21_18_40-b00)
    > OpenJDK  VM (build 25.66-b00, interpreted mode)    
