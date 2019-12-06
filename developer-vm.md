# Ubuntu Developer VM

This guide describes the setup of a Ubuntu VM for the complete YIO Remote development.  
The development VM supports:

- Building, running and debugging the YIO Remote software on the Linux desktop.
- Creating the custom Linux image for Raspberry Pi Zero using Buildroot.
- Cross compiling the YIO Remote software for Raspberry Pi Zero.
- Using Qt Creator to cross compile and deploy directly to the device.

Since certain aspects are the same for local development on macOS and Windows, this guide focuses on Linux and cross compilation. Common tasks are documented in dedicated Wiki topics and will be referenced in this documentation.

## Prerequisites

Host system:

- Dual core processor or better.
- 8 GB RAM or more recommended.
- 50 GB of free hard drive space.  
  SSD is highly recommended.
- Internet access.

Software:

A virtualization software is required if the Linux system is not installed on a dedicated PC or as dual boot option.  
Recommendations:

- [Oracle VM VirtualBox](https://www.virtualbox.org/wiki/Downloads)  
  A cross-platform virtualization application and free for personal use.
- VMware Fusion / Player / Workstation  
  A commercial alternative with usually better desktop integration.
- Windows Hyper-V  
  Included in Windows 10 Pro, but can only be used if no other virtualization software is in use!

Other virtualization software will work too of course. We just list what we are using personally.

### Download Ubuntu

The minimal recommended Ubuntu version is 18.04 LTS.  
Versions 19.04 and 19.10 have been tested as well. If you want long term support without the latest features and software versions then choose the LTS version.

#### Windows Hyper-V

At the time of writing this guide the only fully working Ubuntu version with Windows Hyper-V was the provided 18.04.3 LTS version within Hyper-V. The newer 19.04 was not working with the advanced Windows integration features like custom screen resolution with RDP!

In Hyper-V Manager choose "Quick Create" and then select "Ubuntu 18.04.3 LTS":

![Hyper-V Quick Create Ubuntu 18.04.3 LTS](images/vm/Hyper-V_quick-create.png)

#### Other Virtualization Software

Download the desired Ubuntu Desktop ISO image from <https://ubuntu.com/download/desktop>.

This guide will use the 19.10 version with VMware Fusion.

## Create new Virtual Machine

Create a new virtual machine from the downloaded ISO image.

1. In VMware select "Install from disc or image" and the creation wizard starts:

    ![Create a new Virtual Machine](images/vm/Fusion_create1_new-small.png "Create a new Virtual Machine")

1. When using VMWare you can choose "Linux Easy Install" to automatically create a user account during installation.  
  However, for this guide we are not using it. The reason is to show the regular setup process when installing Ubuntu with other virtualization products.

    ![Linux Easy Install](images/vm/Fusion_create2_easy_install-small.png)

1. In the firmware type page use the default "Legacy BIOS" option:

    ![Choose Firmware Type](images/vm/Fusion_create3_firmware-small.png)

1. In the final wizard step click "Customize" and give a better name to the virtual machine like "YIO Development":

    ![Customize VM Name](images/vm/Fusion_create4_finish-small.png)

The creation wizard is now complete.  
Before starting the new VM some settings should be customized though:

- Processor cores: at least 2
- Memory: at least 4 GB

![Create a new Virtual Machine](images/vm/Fusion_create5_cpu-mem-small.png)

- Disk space: at least 50 GB

![Create a new Virtual Machine](images/vm/Fusion_create6_hd-small.png)

The virtual machine can now be started for the Ubuntu OS installation.

## Install Ubuntu

Start the virtual machine to begin the installation process.

1. Choose your preferred language and click 'Install Ubuntu':

    ![Create a new Virtual Machine](images/vm/Ubuntu_install1-small.jpg)

1. Choose your keyboard layout and click 'Continue':

    ![Create a new Virtual Machine](images/vm/Ubuntu_install2-keyboard-small.jpg)

1. Since we like the development as small as possible select minimal installation:

    ![Create a new Virtual Machine](images/vm/Ubuntu_install3-updates-small.jpg)

1. Use the default for installation type (hard drive partitioning):

    ![Create a new Virtual Machine](images/vm/Ubuntu_install4-install_type-small.jpg)

1. Select timezone.  
   With a network connection this is usually pre-selected to the correct location:

    ![Create a new Virtual Machine](images/vm/Ubuntu_install5-timezone-small.jpg)

1. Set the user account information.  
   If you wish you can choose "Log in automatically" if you use the VM solely for YIO development.

    ![Create a new Virtual Machine](images/vm/Ubuntu_install6-user-small.jpg)

1. Finish the installation with 'Restart Now' and press Enter when asked to eject the installation medium. Otherwise the system won't restart!

    ![Create a new Virtual Machine](images/vm/Ubuntu_install7-complete-small.jpg)

1. After system reboot you are greeted by the login screen.  
   Select your account and enter your credentials defined in the setup process.

    ![Create a new Virtual Machine](images/vm/Ubuntu_install8-welcome-small.jpg)

1. At first login a setup wizard is shown.  
   Select desired options or skip through the wizard:

    ![Create a new Virtual Machine](images/vm/Ubuntu_install9-firstrun-small.jpg)

1. Software updates might be available. Install the updates and restart system if asked to.

The installation of the base Linux system is now finished! Next step is to install the required development tools.

## Install Required Software

_This topic is currently being created and worked on!_

1. Common tools  
   For remote access `openssh-server` and `screen` are installed. This is optional.  
   The `nano` editor is a personal preference. Feel free to install your personal choice.

        sudo apt install \
            bzip2 \
            git \
            nano \
            openssh-server \
            rsync \
            screen \
            ssh \
            tar \
            unzip

2. Build dependencies for YIO Remote software

        sudo apt-get install \
            libavahi-client-dev \
            libgl1-mesa-dev

3. Build tools  

        sudo apt install \
            build-essential \
            g++ \
            gettext \
            libncurses5-dev \
            libtool \
            patch \
            python \
            texinfo

4. Optional: Docker

TODO

## Checkout YIO Remote Project Repositories

TODO

See [QT Creator IDE Setup](developer-qt_ide.md).

## Build Cross Compile Toolchain

This step is optional and only required if you want to cross-compile the YIO Remote software for the Raspberry Pi Zero. The crosscompile toolchain is also being used by Qt Creator to build and deploy the YIO Remote software to the RPi Zero device.  
Without the cross compile toolchain you can still build and run the software on the Ubuntu Linux desktop but not on a Raspberry Pi.

Since the [YIO remote-os project](https://github.com/YIO-Remote/remote-os) provides the cross compile toolchain and also builds the complete SD card image for the RPi Zero device, we need to set the custom parameter `SKIP_BUILD_IMAGE=y`. This will only build the toolchain and exclude the YIO Remote software (chicken-egg issue).

Notes:

- The most up-to-date version is in the dev branch.  
  Frequent releases for the master branch are planned for the near future.
- The `make` command will automatically initialize the buildroot Git submodule (`git submodule init && git submodule update`).
- See [Setup Buildroot](developer-buildroot) topic for more information about using Buildroot for YIO Remote.

Start toolchain build:

    cd $YIO_SRC/remote-os
    git checkout dev
    make SKIP_BUILD_IMAGE=y

The build will take at least an hour or much longer on a slower system!  
A successful build will end with the following messages:

    ln -sf rootfs.ext2 /home/yio/projects/yio/remote-os/rpi0/output/images/rootfs.ext4
    >>>   Executing post-image script /home/yio/projects/yio/remote-os/rpi0/post-image.sh
    WARN: not building SD card image: disabled with SKIP_BUILD_IMAGE
    yio@yio-development:~/projects/yio/remote-os$

## Install Qt Runtime and Qt Development Tools

See [QT Creator IDE Setup](developer-qt_ide.md).
