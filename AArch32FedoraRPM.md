Goal
----

Build Fedora RPM from [jdk8u AArch32 OpenJDK forest](http://hg.openjdk.java.net/aarch32-port/jdk8u/) using [Koji build system](https://fedoraproject.org/wiki/Koji).

Prerequisites
-------------

Linux machine that can run Docker.

Fedora 23 in Docker
-------------------

Setup Fedora container:

    curl -LO https://dl.fedoraproject.org/pub/fedora/linux/releases/23/Cloud/x86_64/Images/Fedora-Cloud-Base-23-20151030.x86_64.qcow2
    virt-tar-out -a Fedora-Cloud-Base-23-20151030.x86_64.qcow2 / - | sudo docker import - f23_clean
    sudo docker run -id --name koji f23_clean bash

Login into container and setup SSH server and a user:

    sudo docker exec -it koji bash
    ssh-keygen -t dsa -f /etc/ssh/ssh_host_dsa_key
    ssh-keygen -t rsa -f /etc/ssh/ssh_host_rsa_key
    ssh-keygen -t ecdsa -f /etc/ssh/ssh_host_ecdsa_key
    ssh-keygen -t ed25519 -f /etc/ssh/ssh_host_ed25519_key
    adduser koji
    passwd koji
    usermod -a -G wheel koji
    exit

Restart container with SSH server and X11 enabled:

    sudo docker commit koji f23_koji_0
    sudo docker kill koji
    sudo docker rm koji
    sudo docker run -id --name koji -v /tmp/.X11-unix/:/tmp/.X11-unix/ -p 2222:22 f23_koji_0 /usr/sbin/sshd -D

Login to container, update and install required packages:

    ssh -p 2222 koji@127.0.0.1 
    sudo dnf update -y
    sudo dnf install -y rpmdevtools git mercurial wget fedora-packager

Create SRPM
-----------

Inside the container, checkout repository for RPM:

    cd
    mkdir rpmbuild
    cd rpmbuild
    git clone --branch aarch32 https://github.com/akashche/aarch32-rpm-java-1.8.0-openjdk.git SOURCES
    ln -s SOURCES/ SPECS

Bundle sources for SRPM:

    cd SOURCES/
    PROJECT_NAME=aarch32-port REPO_NAME=jdk8u VERSION=tip ./generate_source_tarball.sh
    rm -rf aarch32-port-jdk8u-tip
    mv aarch32-port-jdk8u-tip.tar.xz aarch32-port-jdk8u-tip-ec.tar.xz  
    curl -LO http://pkgs.fedoraproject.org/lookaside/pkgs/java-1.8.0-openjdk/systemtap-tapset.tar.gz/94ca5a45c3cb3b85c4577d0891166007/systemtap-tapset.tar.gz
    rm sources
    md5sum systemtap-tapset.tar.gz >> sources
    md5sum aarch32-port-jdk8u-tip-ec.tar.xz >> sources 

Build SRPM:

    cd ..
    rm -rf BUILD* *RPMS
    rpmbuild -bs ./SOURCES/java-1.8.0-openjdk.spec 


Build RPM in Koji
-------------

Register for a Fedora account at a [Fedora Account System](https://admin.fedoraproject.org/accounts/), setup client certificates for Koji access:

    fedora-packager-setup 

Run build in Koji (`<DATE_TAG>` is specified in `Release` field in [spec file](https://github.com/akashche/aarch32-rpm-java-1.8.0-openjdk/blob/aarch32/java-1.8.0-openjdk.spec#L740)):

    koji build --scratch --arch-override=armv7hl f23 ./SRPMS/java-1.8.0-openjdk-1.8.0.tip-<DATE_TAG>.tip.fc23.src.rpm 

That command will return `TypeError: 'int' object is not iterable` - ignore this error.

Use koji commands to follow the build:

    koji watch-task <TASK_NUMBER>
    koji watch-logs <SUBTASK_NUMBER> | tee koji.log 
