Goal
----

Setup AArch32 OpenJDK build and remote debugging for it in Netbeans.

Prerequisites
-------------

 - [AArch32 OpenJDK cross-builds in Ubuntu 15.10 container](https://github.com/akashche/wiki/wiki/AArch32CrossCompile)
 - [Ubuntu 15.10 running on Raspberry Pi 2 with SSH access](https://github.com/akashche/wiki/wiki/AArch32RaspberryPi2)

Build from Netbeans
-------------------

Login to Ubuntu 15.10 container that has configured toolchain for cross-compilation:

    ssh -p 2222 alex@127.0.0.1
    > Welcome to Ubuntu 15.10 (GNU/Linux 3.16.0-0.bpo.4-amd64 x86_64)

Download Netbeans ("All" edition) and install it selecting "Base IDE", "Java SE" and "C/C++" components:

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

Transfer the whole `/home/alex/jdk8u` directory (including sources and built artifacts) built in x86_64 container to the same `/home/alex/jdk8u` path on Raspberry (you may use `scp`, `rsync`, `git` or other tools to achieve this).

Install debugger on Raspberry and check that it works with cross-compiled hotspot:

    sudo apt-get install gdb gdbserver
    gdb /home/alex/jdk8u/build/linux-aarch32-normal-core-slowdebug/jdk/bin/java
    handle SIGSEGV nostop noprint pass
    > Signal        Stop      Print   Pass to program Description
    > SIGSEGV       No        No      Yes             Segmentation fault
    break create_initial_thread
    > ...
    > Breakpoint 1 (create_initial_thread) pending.
    r
    > ...
    > Breakpoint 1, create_initial_thread (thread_group=..., thread=0x74f08c00, 
    > __the_thread__=0x74f08c00) at /home/alex/jdk8u/hotspot/src/share/vm/runtime/thread.cpp:1031
    q

Start `gdbserver` on port `2159` (this port should be exposed during container creation):

    gdbserver :2159 /home/alex/jdk8u/build/linux-aarch32-normal-core-slowdebug/jdk/bin/java
    > Process /home/alex/jdk8u/build/linux-aarch32-normal-core-slowdebug/jdk/bin/java created; pid = 942
    > Listening on port 2159

Inside Ubuntu 15.10 x86_64 container install `gdb` client:

    sudo apt-get install gdb:armhf

In Netbeans perform the following operations:

 - `Tools` -> `Options` -> `C/C++` -> `Build Tools`
 - `Debugger Command` -> choose `/usr/bin/gdb`
 - `Debugging Options` -> uncheck `Auto Start Process After Program Was Loaded` -> `OK`
 - `Debug` -> `Debug Project (jdk8u)`
 - choose `/home/alex/jdk8u/build/linux-aarch32-normal-core-slowdebug/jdk/bin/java` -> `OK`
 - `Window` -> `Debugging` -> `Debugger Console`
 - copy `/tmp/gdb-cmds789517431066935845.log` path from `Debugger Console` using Ctrl+Shift+C
 - `Window` -> `IDE Tools` -> `Terminal`
 - in `Terminal` -> `tail -f /tmp/gdb-cmds789517431066935845.log` using Ctrl+Shift+V
 - in `Debugger Console` -> `target remote 192.168.1.16:2159`
 - check that `Remote debugging from host 192.168.1.7` is printed on Raspberry where `gdbserver` is running
 - in `Debugger Console` -> `handle SIGSEGV nostop noprint pass`
 - in `Debugger Console` -> `set sysroot /`
 - in project tree open file `/home/alex/jdk8u/hotspot/src/share/vm/runtime/thread.cpp`
 - put breakpoint on the first line of `create_initial_thread` function
 - choose `Continue` in top debug panel

JVM will be started on Raspberry and will reach the specified breakpoint on `create_initial_thread` function and will wait on it. After that full debugging functionality will be available in Netbeans UI.

UI debugging commands should be issued one by one monitoring the completion of the previous command in `Terminal`.

To debug assembly code use `Window` -> `Debugging` -> `Disassembly` window and `stepi`/`nexti` commands in `Debugger Console`.
