# Ubuntu Developer VM

This guide describes the setup of a Ubuntu VM for YIO Remote development.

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

At the time of writing this guide the only fully working Ubuntu version with Windows Hyper-V was the provided 18.04.3 LTS version within Hyper-V. The newer 19.04 was not working with the advanced features like custom resolution!

_TODO image / description Hyper-V Ubuntu install._

#### Other Virtualization Software

Download the desired Ubuntu Desktop ISO image from <https://ubuntu.com/download/desktop>.

This guide will use the 19.10 version with VMware Fusion.

## Create new Virtual Machine

Create a new virtual machine from the downloaded ISO image.

1. In VMware select "Install from disc or image" and the creation wizard starts:

    ![Create a new Virtual Machine](images/vm/Fusion_create1_new-small.png "Create a new Virtual Machine")

1. When using VMWare you can choose "Linux Easy Install" to automatically create a user account during installation.  
  For this guide we are not using it to show the regular setup process applicable for installations with other virtualization software.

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

1. Set the user account information

    ![Create a new Virtual Machine](images/vm/Ubuntu_install6-user-small.jpg)

1. Finish the installation with 'Restart Now' and press Enter when asked to eject the installation medium.

    ![Create a new Virtual Machine](images/vm/Ubuntu_install7-complete-small.jpg)

1. After system reboot you are greeted by the login screen.  
   Select your account, enter your credentials defined in the setup process.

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

## Build Crosscompile Toolchain

This step is optional and only required if you want to cross-compile the YIO Remote software for the Raspberry Pi Zero.  
The crosscompile toolchain can be used by Qt Creator to directly build the software and deploy the binaries to the device.

    cd $YIO_SRC/remote-os
    git checkout dev
    make SKIP_BUILD_IMAGE=y

## Install Qt Runtime and Qt Development Tools

See [QT Creator IDE Setup](developer-qt_ide.md).
