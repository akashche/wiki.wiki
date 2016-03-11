Goal
----

Setup Ubuntu 15.10 on Raspberry Pi 2 with SSH access.

We will use Raspbian as a host OS and Ubuntu 15.10 as a "guest userspace" running in Docker.

_Note: Raspberry Pi 2 is used in this guide because it is widely available and easy to setup. It may be better to use some other [ARMv7 board supported by Fedora](https://fedoraproject.org/wiki/Architectures/ARM/F23/Installation#Write_U-Boot_to_Media) instead._

Prerequisites
-------------

 * [Raspberry Pi 2 Model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
 * 16GB micro SD card
 * RJ45 patch cable
 * Wi-Fi router with RJ45 ports
 * Linux host machine

Raspbian host setup
-------------------

Download latest [Raspbian Jessie](https://www.raspberrypi.org/downloads/) image:

    curl -L https://downloads.raspberrypi.org/raspbian_lite_latest -o raspbian_jessie_lite.zip
    >  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
    > 100   389  100   389    0     0   2431      0 --:--:-- --:--:-- --:--:--  4138
    > 100   398  100   398    0     0   2113      0 --:--:-- --:--:-- --:--:--  2113
    > 100  356M  100  356M    0     0  2144k      0  0:02:50  0:02:50 --:--:-- 2141k

Decompress it:

    unzip raspbian_jessie_lite.zip
    > Archive:  raspbian_jessie_lite.zip
    >  inflating: 2016-02-09-raspbian-jessie-lite.img

Connect SD card to host machine (without mounting it), note its name (`sdc` in this case):

    # card not connected
    ls /dev/sd*
    > /dev/sda  /dev/sda1  /dev/sda2  /dev/sda5  /dev/sda6  /dev/sdb  /dev/sdc
    # card connected
    ls /dev/sd*
    > /dev/sda  /dev/sda1  /dev/sda2  /dev/sda5  /dev/sda6  /dev/sdb  /dev/sdc  /dev/sdc1

Write image to the SD card:

    dd if=2016-02-09-raspbian-jessie-lite.img of=/dev/sdc bs=4M
    > 347+1 records in
    > 347+1 records out
    > 1458569216 bytes (1.5 GB) copied, 295.616 s, 4.9 MB/s

Insert SD card into Raspberry, connect it with RJ45 patch cable to Wi-Fi router (don't connect the power yet).

Find out active hosts in LAN:

    nmap -sP 192.168.1.1/24
    > Starting Nmap 6.00 ( http://nmap.org ) at 2016-02-17 09:44 GMT
    > ...
    > Nmap done: 256 IP addresses (2 hosts up) scanned in 4.34 seconds

Connect power to Raspberry, wait for it to boot, repeat hosts scanning, it should return one more host:

    nmap -sP 192.168.1.1/24
    > Starting Nmap 6.00 ( http://nmap.org ) at 2016-02-17 09:47 GMT
    > ...
    > Nmap done: 256 IP addresses (3 hosts up) scanned in 4.22 seconds

Connect to that host with user `pi` and password `raspberry`:

    ssh pi@192.168.1.16
    uname -a
    > Linux raspberrypi 4.1.17-v7+ #838 SMP Tue Feb 9 13:15:09 GMT 2016 armv7l GNU/Linux    

Resize the root partition to use all the space available on the SD card:

    sudo fdisk /dev/mmcblk0
    > Welcome to fdisk (util-linux 2.25.2). 
    > Changes will remain in memory only, until you decide to write them.
    > Be careful before using the write command.
    > Command (m for help): 
    p
    > Disk /dev/mmcblk0: 14.9 GiB, 16007561216 bytes, 31264768 sectors
    > Units: sectors of 1 * 512 = 512 bytes
    > Sector size (logical/physical): 512 bytes / 512 bytes
    > I/O size (minimum/optimal): 512 bytes / 512 bytes
    > Disklabel type: dos
    > Disk identifier: 0x34e4b02c
    > Device         Boot  Start     End Sectors  Size Id Type
    > /dev/mmcblk0p1        8192  131071  122880   60M  c W95 FAT32 (LBA)
    > /dev/mmcblk0p2      131072 2848767 2717696  1.3G 83 Linux
    > Command (m for help): 
    d
    > Partition number (1,2, default 2):
    2
    > Partition 2 has been deleted.
    > Command (m for help): 
    n
    > Partition type
    >   p   primary (1 primary, 0 extended, 3 free)
    >   e   extended (container for logical partitions)
    > Select (default p): 
    p
    > Partition number (2-4, default 2):
    > First sector (2048-31264767, default 2048): 
    131072
    > Last sector, +sectors or +size{K,M,G,T,P} (131072-31264767, default 31264767):
    > Created a new partition 2 of type 'Linux' and of size 14.9 GiB.
    > Command (m for help): 
    w
    > The partition table has been altered.
    > Calling ioctl() to re-read partition table.
    > Re-reading the partition table failed.: Device or resource busy
    > The kernel still uses the old table. The new table will be used at the next reboot or after you run partprobe(8) or kpartx(8).

Reboot Raspberry:

    sudo init 6

Reconnect to it, complete resizing procedure and reboot again:

    sudo resize2fs /dev/mmcblk0p2
    > resize2fs 1.42.12 (29-Aug-2014)
    > Filesystem at /dev/mmcblk0p2 is mounted on /; on-line resizing required
    > old_desc_blocks = 1, new_desc_blocks = 1
    > The filesystem on /dev/mmcblk0p2 is now 3891712 (4k) blocks long.
    sudo init 6

Ubuntu 15.10 guest setup
------------------------

Connect to Raspberry, update packages, install Docker:

    ssh pi@192.168.1.16
    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get install -y docker.io

Download Ubuntu 15.10 image:

    curl -LO http://cloud-images.ubuntu.com/releases/15.10/release/ubuntu-15.10-server-cloudimg-armhf-root.tar.gz
    > % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
    >                                  Dload  Upload   Total   Spent    Left  Speed
    > 100  218M  100  218M    0     0  2910k      0  0:01:16  0:01:16 --:--:-- 1633k

Import it into Docker:

    zcat ubuntu-15.10-server-cloudimg-armhf-root.tar.gz | sudo docker import - u1510_clean
    sudo docker images
    > REPOSITORY          TAG                 IMAGE ID            CREATED         VIRTUAL SIZE
    > u1510_clean         latest              130f4b286aad        5 minutes ago       588.9 MB

Run container using this image and login into it:

    sudo docker run -id --privileged --name u1510 u1510_clean bash
    sudo docker exec -it u1510 bash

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

    sudo docker commit u1510 u1510_sshd
    sudo docker kill u1510
    sudo docker rm u1510
    sudo docker images
    > REPOSITORY          TAG                 IMAGE ID            CREATED          VIRTUAL SIZE
    > u1510_sshd          latest              8549eb63d451        About a minute ago   592.3 MB
    > u1510_clean         latest              130f4b286aad        17 minutes ago       588.9 MB

Run the container with SSH Server enabled on port `2222` and forwarded port `2159` (to use it for remote debug with `gdbserver` later):

    sudo docker run -id --privileged --name u1510 -p 2222:22 -p 2159:2159 u1510_sshd /usr/sbin/sshd -D

Check that Ubuntu 15.10 SSH is now available on port `2222`:

    ssh -p 2222 alex@192.168.1.16
    > Welcome to Ubuntu 15.10 (GNU/Linux 4.1.17-v7+ armv7l)

References
----------

 - [Docker Cheat Sheet](https://github.com/wsargent/docker-cheat-sheet)
 - [How can I resize my / (root) partition?](http://raspberrypi.stackexchange.com/a/501)