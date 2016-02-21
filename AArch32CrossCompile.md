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

Update existing packages:

    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get autoremove -y

Setup cross-toolchain
---------------------

Setup QEMU
----------

Build OpenJDK
-------------


