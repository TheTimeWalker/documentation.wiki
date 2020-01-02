# Buildroot

The YIO Remote uses a custom Linux OS for the Raspberry Pi Zero board. It is built with [Buildroot](https://www.buildroot.org/) and managed with [Buildroot Submodule](https://github.com/Openwide-Ingenierie/buildroot-submodule). See [remote-os repository](https://github.com/YIO-Remote/remote-os/tree/develop) for details.

At the moment Buildroot is only working on Linux. Our attempts to get it running on macOS have been unsuccessful and on Windows we don't have any expertise. Please contact us if you have a working solution.

The easiest way to use Buildroot on any system is with the provided Docker YIO build image. See [Docker Build Image for YIO-Remote](https://github.com/YIO-Remote/remote-os/tree/develop/docker) for more information.

This documentation is about installing and using Buildroot on Linux.

## Build Environment Variables

The following optional environment variables control where the build output and other artefacts during the build are stored:

| **Variable**             | **Description**  |
|--------------------------|------------------|
| `BUILDROOT_OUTPUT`       | Buildroot output directory. Default: `./rpi0/output`          |
| `BR2_DL_DIR`             | Buildroot download directory. Default: `$HOME/buildroot/dl`   |
| `BR2_CCACHE_DIR`         | Buildroot ccache directory. Default: `$HOME/buildroot/ccache` |

Variables prefixed with `BR2_` are official Buildroot variables. See [environment variables in the Buildroot user manual](https://buildroot.org/downloads/manual/manual.html#env-vars).

## Initial Checkout and Toolchain Build

Since the [YIO remote-os project](https://github.com/YIO-Remote/remote-os) provides the cross compile toolchain and also builds the complete SD card image for the RPi Zero device, we need to set the custom parameter `SKIP_BUILD_IMAGE=y`. This will only build the toolchain and exclude the YIO Remote software (chicken-egg issue).

Notes:

- The most up-to-date version is in the development branch.  
  Frequent releases for the master branch are planned for the near future.
- The `make` command will automatically initialize the buildroot Git submodule (`git submodule init && git submodule update`).

Checkout project (if not yet done) and build full cross compiler toolchain including target system:

    # define root directory for project checkout
    SRC_DIR=~/projects/yio

    mkdir -p $SRC_DIR
    cd $SRC_DIR
    git clone https://github.com/YIO-Remote/remote-os.git
    
    # switch to development branch
    cd remote-os
    git checkout develop
    
    # build full toolchain without YIO remote SD card image
    make SKIP_BUILD_IMAGE=y 

This will take at least an hour or much longer on a slower system.  
A successful build will end with the following messages:

    ln -sf rootfs.ext2 /home/yio/projects/yio/remote-os/rpi0/output/images/rootfs.ext4
    >>>   Executing post-image script /home/yio/projects/yio/remote-os/rpi0/post-image.sh
    WARN: not building SD card image: disabled with SKIP_BUILD_IMAGE
    yio@yio-development:~/projects/yio/remote-os$

## Build SD Card Image

**Attention:** the build is currently enhanced with custom Buildroot packages for the YIO Remote software and integration plugins! This means that the configured YIO modules are automatically being built when building the SD card image. See [GitHub remote-os issue #21](https://github.com/YIO-Remote/remote-os/issues/21) for current status.

At the moment the binaries must be provided manually:

The SD card image build requires at least a YIO remote configuration file in `./rpi0/boot/config.json`. The latest version can be found in the [remote-software](https://github.com/YIO-Remote/remote-software) repository.  
Furthermore all application binaries and resources have to be put in `./overlay/usr/bin/yio-remote/`. These are the remote-software binary, integration plugins, fonts, icons, images and the web-configurator. See [build script in the Docker image](https://github.com/YIO-Remote/remote-os/tree/develop/docker/yio-image/scripts/yio.sh) for a quick and dirty approach until each component will be properly released.

Once all resources are in place the build is a simple command:

    cd $SRC_DIR/remote-os
    make

Hint: redirect the `make` output log into a logfile to easy find an error during building or when using `screen` without scrollback capability:

    make 2>&1 | tee remote-os_build_$(date +"%Y%m%d_%H%M%S").log

The final SD card image will be written to: `${BUILDROOT_OUTPUT}/images/yio-remote-sdcard.img`

## Buildroot Commands

All Buildroot make commands must be executed in the `remote-os` project and *not* within the /buildroot sub-directory!
The main makefile wraps all comands and takes care of configuration handling and output directories.
Most important commands:

| **Command**              | **Description**  |
|--------------------------|------------------|
|  `make`                  | Update configuration from project's defconfig and start build. |
|  `make clean`            | Deletes all of the generated files, including build files and the generated toolchain! |
|  `make menuconfig`       | Shows the configuration menu with the project's defconfig. All changes will be written back to the project configuration.  |
|  `make linux-menuconfig` | Configure Linux kernel options. |
|  `make help`             | Shows all options. |

 The project configuration in `rpi0/defconfig` is automatically loaded and saved back depending on the Buildroot command (see [common.mk](https://github.com/YIO-Remote/remote-os/blob/develop/common.mk)). Manual `make savedefconfig BR2_DEFCONFIG=...` and `make defconfig BR2_DEFCONFIG=...` commands are no longer required and automatically taken care of!

## Write SD Card Image

Use [balenaEtcher](https://www.balena.io/etcher/) - available for Linux, macOS and Windows - or your favorite tool.
