This is a guide on how to create your own image of Ocarina OS from scratch! In theory, if I did everything correctly, you can just download an image from the releases, buuuut in case _I_ forget how to create them, I made this guide!

# Chapter 1: Initializer Build Server Docker Container
I got most of these steps from [this site](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/2823422188/Building+Yocto+Images+using+a+Docker+Container)!

1. Ensure you have Docker working on your machine.
2. `cd` to `ocarina-os`
3. Run `docker build -t yoctocontainer .` to build the Yocto Builder container
4. Run `sudo sh ./run-container.sh`

At this stage, you should be within `build@buildserver`. Now some of the steps came from [this site](https://medium.com/@boussettaachraf26/set-up-yocto-for-raspberry-pi-31b4a1ec4b10).

# Chapter 2: Prepare BitBake and Poky Servers

1. To be able to build your image, make sure you've cloned the necessary repos by running `set-up-yocto-files.sh` inside of `work`. Check the Dockerfile for the sudo password.
2. To set up the correct source, run `source poky/oe-init-build-env ~/my-build`.
3. Copy the following to `~/my-build/conf/local.conf`:

```
# This should be written on ocarinaos.local.conf. Mentioning here for redundancy.
MACHINE = "raspberrypi0-2w-64"
LICENSE_FLAGS_ACCEPTED = "synaptics-killswitch"
EXTRA_IMAGE_FEATURES = "ssh-server-dropbear allow-empty-password empty-root-password allow-root-login"
IMAGE_INSTALL += " net-tools"

DL_DIR ?= "/home/build/data/downloads"
SSTATE_DIR ?= "/home/build/data/sstate-cache"
INIT_MANAGER = "sysvinit"
IMAGE_INSTALL:append = " sysvinit sysvinit-inittab sysvinit-pidof busybox base-files dhcpcd alsa-lib alsa-utils i2c-tools ocarina-listener"
ENABLE_UART = "1"
RPI_EXTRA_CONFIG:append = "\ndtoverlay=disable-bt\ndtparam=i2s=on\ndtparam=audio=off\ndtoverlay=googlevoicehat-soundcard\ndtparam=i2c_arm=on"
CMDLINE:append = " console=serial0,115200 rw"
IMAGE_FEATURES:remove = "splash"
SERIAL_CONSOLES = "115200;ttyAMA0"
MACHINE_FEATURES:append = " i2c"
hostname:pn-base-files = "ocarinaos"
RPI_KERNEL_DEVICETREE_OVERLAYS:append = " overlays/googlevoicehat-soundcard.dtbo"
```

This says that we are building the image for the Raspberry Pi, accepts required licenses, allows for SSH with an empty root password, and adds `net-tools` to it. In addition, this adds cached data to the persistent volume for the container.

4. Copy the following to `~/my-build/conf/bblayers.conf`:

```
# This should be written on ocarinaos.bblayers.conf. Mentioning here for redundancy.
BBLAYERS ?= " \
  /home/build/work/poky/meta \
  /home/build/work/poky/meta-poky \
  /home/build/work/poky/meta-yocto-bsp \
  /home/build/work/meta-raspberrypi \
  /home/build/work/meta-openembedded/meta-oe \
  /home/build/work/meta-openembedded/meta-python \
  /home/build/work/meta-ocarina \
"
```

This just adds the layers to `BBLAYERS` for BitBake.

5. When everything is done, run `bitbake core-image-base`. (If running again, don't forget to `bitbake core-image-base -c cleanall`!)

# Chapter 3: Burning into SD Card

After the image is generated (might take a VERY long time), do the following:

1. Copy the `core-image-base-raspberrypi3-64.rootfs.wic.bmap` and `core-image-base-raspberrypi3-64.rootfs.wic.bz2` files on `~/my-build/tmp/deploy/images/raspberrypi3-64` to your host machine
2. Flash them to your RPi SD Card using `bmaptool copy core-image-base-raspberrypi3-64.rootfs-*.wic.bz2 /dev/sdX` (for your desired sd* device and timestamp)

And in theory your RPi should boot into OcarinaOS!
