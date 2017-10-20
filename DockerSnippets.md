Various Docker-related snippets
===============================

Setup
-----

    sudo vim /etc/sysconfig/docker
    OPTIONS='--selinux-enabled -g /path/to/images/dir/docker/ --storage-opt dm.basesize=80G'
    sudo systemctl enable docker
    sudo systemctl start docker    

Import/export
-------------

Import `.qcow2` image:

    virt-tar-out -a image.qcow2 / - | sudo docker import - name1:tag1

Import compressed `.img` iamge:

    tar xzvf image.tar.gz
    mkdir mount_point
    sudo mount -o loop image.img mount_point/
    cd mount_point
    sudo tar --numeric-owner -cvf ../docker.tar .
    cd ..
    sudo umount mount_point
    cat docker.tar | sudo docker import - name1:tag1 

Export container (not an image):

    sudo docker export container1 > image.tar

Import exported container:

    sudo docker import - name1:tag1 < image.tar

Run container
-------------

Running container with SSH server forwarded to host port 2222:

    sudo docker run -p 2223:22 -id name1:tag1 /usr/sbin/sshd -D

Running GUI apps from inside container using host X11 server (SELinux must be disabled on host):

    sudo docker run -id --name container1 -v /tmp/.X11-unix/:/tmp/.X11-unix/ name1:tag1 bash
    sudo docker ps -as
    sudo docker exec -it container1 bash
    dnf install -y xeyes
    export DISPLAY=:0 # :1 for F22+
    xeyes

Create image from Fedora repository
-----------------------------------

Add "rawhide" repository on host (it won't be used on host at all):

    sudo yum install -y fedora-repos-rawhide
    sudo yum install -y yum-utils
    sudo yum-config-manager --disable rawhide
    sudo yum repolist all

Prepare directory for image:

    mkdir rhimg
    cd rhimg
    mkdir -m 755 dev
    sudo mknod -m 600 ./dev/console c 5 1
    sudo mknod -m 600 ./dev/initctl p
    sudo mknod -m 666 ./dev/full c 1 7
    sudo mknod -m 666 ./dev/null c 1 3
    sudo mknod -m 666 ./dev/ptmx c 5 2
    sudo mknod -m 666 ./dev/random c 1 8
    sudo mknod -m 666 ./dev/tty c 5 0
    sudo mknod -m 666 ./dev/tty0 c 4 0
    sudo mknod -m 666 ./dev/urandom c 1 9
    sudo mknod -m 666 ./dev/zero c 1 5

Install rawhide packages into image dir (run from image dir):

    sudo yum --disablerepo=\* --enablerepo=rawhide --installroot="$(pwd)" --releasever=/ --setopt=tsflags=nodocs --setopt=group_package_types=mandatory -y groupinstall Core
    sudo yum --disablerepo=\* --enablerepo=rawhide --installroot="$(pwd)" -y clean all

Write network conf (run from image dir):

    echo NETWORKING=yes | sudo tee --append ./etc/sysconfig/network
    echo HOSTNAME=localhost.localdomain | sudo tee --append ./etc/sysconfig/network

Import prepared image into docker (run from image dir), ensure it is imported into images list:

    sudo tar --numeric-owner -c -C "$(pwd)" . | sudo docker import - fedora:rawhide
    sudo docker images

Troubleshooting

If network became inaccessible in guest:

    sudo systemctl restart firewalld
    sudo systemctl restart docker

If older version of Fedora/CentOS is used and yum returns rpm errors:

    rm -f /var/lib/rpm/__db* # optional  
    rm -f /var/lib/rpm/* # if previous won't work
    rpm -vv --rebuilddb

Import Fedora-Minimal image
---------------------------

    https://dl.fedoraproject.org/pub/fedora/linux/releases/23/Images/armhfp/Fedora-Minimal-armhfp-23-10-sda.raw.xz
    unxz <image>.xz
    fdisk -l <image> | grep raw3
    sudo losetup -r /dev/loop3 <image> -o $((<offset>*512))
    sudo mount /dev/loop3 /mnt
    sudo tar --numeric-owner -C /mnt -cpvf - . | sudo docker import - armv7/armhf-fedora

References
----------

 - [Docker Cheat Sheet](https://github.com/wsargent/docker-cheat-sheet)
 - [Fedora - Docker Documentation](http://docs.docker.com/installation/fedora/)
 - [Docker - FedoraProject](https://fedoraproject.org/wiki/Docker)
 - [Docker in RHEL introduction](http://developerblog.redhat.com/2014/05/15/practical-introduction-to-docker-containers/)
 - [Building Docker Images on Fedora](http://allthingsopen.com/2013/12/19/building-docker-images-on-fedora/)
 - [Docker Image Building - Google Docs](https://docs.google.com/document/d/1f8iflnFSZxAU9FhoLQPEVlSKhVPXbtCaqTVPTTJb9yo/edit)
 - [docker/mkimage-yum.sh at master](https://github.com/docker/docker/blob/master/contrib/mkimage-yum.sh)
 - [Docker - setting the default size of images](http://blog.senthilthecoder.com/post/docker-devicemapper-imagesize/)
 - [docker devmapper options](https://github.com/docker/docker/blob/master/daemon/graphdriver/devmapper/README.md#options)
 - [Listing one repo with yum](http://www.commandlinefu.com/commands/view/5647/listing-only-one-repository-with-yum)
