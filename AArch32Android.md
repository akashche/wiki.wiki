Goal
----

Setup Debian instance on Android tablet/phone with SSH access that will allow to
upload and run AArch32 OpenJDK. 

_Note1: Root access to Android device is NOT needed, this method should work on most Android devices_

_Note2: GDB debugging will NOT work_

Prerequisites
-------------

 * ARMv7 Android tablet or phone
 * 2GB space on internal storage (SD card install is not supported)
 * Wi-Fi access

Debian setup
------------

Download and install [full virtual keyboard](https://f-droid.org/repository/browse/?fdid=org.pocketworkstation.pckeyboard) application.

Enable installed keyboard: 

 - `Settings` -> `Language & input` -> `Keyboard & input methods`
 - check `Hacker's Keyboard`
 - `Default` -> choose `Hacker's Keyboard`

Download install and run `Debian-15.10.21.apk` (or newer one) from [libsdl-android project](https://sourceforge.net/projects/libsdl-android/files/ubuntu/) ([source code repository](https://github.com/pelya/debian-noroot)).

This application will setup and run Debian with UI in limited (no-root) chroot. 

SSH access
----------

Terminal access in Debian UI:

 - run `Root Terminal` using virtual mouse
 - swipe from top to bottom on the top of the screen to show default Android controls
 - press `<-` button twice to enable virtual keyboard

Type the following commands:

    apt-get update
    apt-get upgrade -y
    apt-get install dropbear openssh-client unzip -y

Dropbear will fail to start automatically - ignore that error. 

Set up password to `root` user:

    passwd root

Run dropbear using the following command:

    dropbear -F -p 2222 -E

This will start SSH server on port `2222`. Use Ctrl+C to stop it.

On host machine, scan the LAN to find out IP address of Android device:

    nmap -sP 192.168.1.1/24
    > Starting Nmap 6.00 ( http://nmap.org ) at 2016-02-22 23:37 GMT
    > ...
    > Nmap done: 256 IP addresses (3 hosts up) scanned in 3.41 seconds

Connect to the Android device over SSH (`-T` option is required here as TTY won't work):

    ssh -T -p 2222 root@192.168.1.17

This gives you STDIN access to Debian instance, while it not as convenient as TTY, most functions (like new packages installation) should work fine.

Load AArch32 OpenJDK image into Debian instance:

    zip -qyr0 jdk.zip jdk
    scp -P 2222 jdk.zip root@192.168.1.17:.

Connect and run it:

    ssh -T -p 2222 root@192.168.1.17
    > root@192.168.1.17's password: 
    > stdin: is not a tty
    cd /root
    ls
    > Desktop
    > jdk.zip
    > sdcard
    unzip jdk1.8.0_65.zip
    > ...
    ./jdk/bin/java -version
    > openjdk version "1.8.0-internal-debug"
    > OpenJDK Runtime Environment (build 1.8.0-internal-debug-alex_2016_02_22_06_10-b00)
    > OpenJDK  VM (build 25.66-b00-debug, interpreted mode)

`screen` won't work without TTY, you can use `nohup` instead for long-running commands.
