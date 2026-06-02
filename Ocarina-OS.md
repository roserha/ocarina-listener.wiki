This is a guide on how to create your own image of Ocarina OS from scratch! In theory, if I did everything correctly, you can just download an image from the releases, buuuut in case _I_ forget how to create them, I made this guide!

# Chapter 1: Initializer Build Server Docker Container
I got most of these steps from [this site](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/2823422188/Building+Yocto+Images+using+a+Docker+Container)!

1. Ensure you have Docker working on your machine.
2. `cd` to `ocarina-os`
3. Run `docker build -t yoctocontainer .` to build the Yocto Builder container
4. Run `sudo sh ./run-container.sh`

At this stage, you should be within `build@buildserver`. Now some of the steps came from [this site](https://medium.com/@boussettaachraf26/set-up-yocto-for-raspberry-pi-31b4a1ec4b10).

5. To be able to build your image, make sure you've cloned the necessary repos by running `set-up-yocto-files.sh`. Check the Dockerfile for the sudo password. It should automatically run `bitbake rpi-test-image` inside of it.
6. After the image builds, copy `~/my-build/tmp/deploy/images/raspberrypi3-64/rpi-test-image-raspberrypi3-64.rootfs.wic.bz2` out of the container and run `bunzip2` on it.
7. From here, you should have an OS image similar to the one listed in the Releases that you can just burn into an RPi's SD card!
