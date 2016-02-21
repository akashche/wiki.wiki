Goal
----

Setup AArch32 OpenJDK builds and its remote debugging in Netbeans.

Prerequisites
-------------

 - [AArch32 OpenJDK cross-builds in Ubuntu 15.10 container](https://github.com/akashche/wiki/wiki/AArch32CrossCompile)
 - [Ubuntu 15.10 running on Raspberry Pi 2 with SSH access](https://github.com/akashche/wiki/wiki/AArch32RaspberryPi2)

Build from Netbeans
-------------------

Login to Ubuntu 15.10 container that has configured toolchain for cross-compilation:

    ssh -p 2222 alex@127.0.0.1
    > Welcome to Ubuntu 15.10 (GNU/Linux 3.16.0-0.bpo.4-amd64 x86_64)

Download Netbeans ("All" edition) and install it selecting "Base IDE", "Java SE" and "C/C++" componetns:

    curl -LO http://download.netbeans.org/netbeans/8.1/final/bundles/netbeans-8.1-linux.sh
    bash ./netbeans-8.1-linux.sh

Go to `aarch32-jdk8u` source root and configure it for debug builds:

    cd /home/alex/jdk8u
    rm -rf build
    rm -rf nbproject
    bash ./configure \
        --openjdk-target=arm-linux-gnueabihf \
        --disable-zip-debug-info \
        --with-jvm-variants=core \
        --with-num-cores=1 \
        --with-debug-level=slowdebug \
        --with-boot-jdk=/usr/lib/jvm/java-1.7.0-openjdk-amd64

Run Netbeans and perform the following operations:

 - `File` -> `New Project`
 - `C/C++` -> `C/C++ Project with Existing Source` -> `Next`
 - `Browse` -> `/home/alex/jdk8u`
 - `Select Configuration Mode` -> `Custom` -> `Next`
 - uncheck `Pre-Build Step is Required` -> `Next`
 - check `Clean and Build after Finish` -> `Next`
 - `Next` -> `Next` -> `Finish`

Build will be started inside Netbeans, when it finishes - full code assistance for C++ code in `hotspot` and `jdk` modules should work fine.
    
Remote debug
------------

Login to Ubuntu 15.10 that runs on Raspberry Pi 2:

    ssh -p 2222 alex@192.168.1.16
    > Welcome to Ubuntu 15.10 (GNU/Linux 4.1.17-v7+ armv7l)

Transfer the whole `/home/alex/jdk8u` directory (including sources and built artifacts) built in x86_64 container to the same path on Raspberry (you may use `scp`, `rsync`, `git` or other tools to achieve this).

Install debugger on Raspberry and check that it works with cross-compiled hotspot:

    sudo apt-get install gdb gdbserver
    gdb /home/alex/jdk8u/

