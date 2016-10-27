Goal
----

Setup Debian armel instance on Android tablet/phone with SSH access.

Prerequisites
-------------

 * Android device with root access and `busybox` installed (`/system/xbin` paths below are from busybox)
 * `adb` utility
 * Debian host machine

Prepare image
-------------

Download packages with `debootstrap`:

    sudo debootstrap --arch=armel --variant=buildd --foreign  wheezy  wheezy_armel_buildd http://httpredir.debian.org/debian

Format microSD card as `ext3` and copy image onto it.

Setup chroot
------------

Connect to Android device using `adb`:

    sudo adb start-server
    adb shell
    su

Stop zygote process:

    stop

Mount sdcard:

    /system/xbin/mount -t ext3 /dev/block/mmcblk0p1 /mnt/sdcard

Prepare environment variables and run `chroot`:

    for f in dev dev/pts proc sys ; do /system/xbin/mount -o bind /$f /mnt/sdcard/wheezy_armel_buildd/$f ; done
    /system/xbin/mount --rbind /dev /mnt/sdcard/wheezy_armel_buildd/dev
    export HOME=/root
    export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
    /system/xbin/chroot /mnt/sdcard/wheezy_armel_buildd /bin/bash -l

Complete debootstrap process:

    /debootstrap/debootstrap --second-stage

Setup SSH server
----------------

Setup APT repository:

    echo deb http://httpredir.debian.org/debian wheezy main contrib non-free >> /etc/apt/sources.list
    apt-get update

Install SSH server:

    apt-get install openssh-server


Setup swap
----------

In adb shell:

    free
    /system/xbin/busybox dd if=/dev/zero of=/mnt/sdcard/swap1.swp bs=1M count=1024
    /system/xbin/busybox dd if=/dev/zero of=/mnt/sdcard/swap2.swp bs=1M count=1024
    /system/xbin/busybox mkswap /mnt/sdcard/swap1.swp
    /system/xbin/busybox mkswap /mnt/sdcard/swap2.swp
    /system/xbin/busybox swapon /mnt/sdcard/swap1.swp
    /system/xbin/busybox swapon /mnt/sdcard/swap2.swp
    free