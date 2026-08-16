# Jenkins Building

To make my life WAY easier, I automated all the below steps in Jenkins! To do this, however, you need to do the following for the Jenkins user:

```
sudo usermod -aG docker disk jenkins
echo "jenkins ALL=(ALL) NOPASSWD: /usr/bin/bmaptool, /usr/bin/umount, /usr/bin/docker, /usr/bin/chmod, /usr/bin/chown" | sudo tee /etc/sudoers.d/jenkins
sudo ln -s ~/.cargo/bin/* /usr/local/bin/
chmod o+x /home/$USER
sudo systemctl restart jenkins
sudo usermod -aG jenkins $USER
```

Using this and the Jenkinsfile in the repository should be enough to run automatic builds after setting it up with the current repository! :) All the Docker things got abstracted away in it too!

I'm also using the AnsiColor and Build Name and Description Setter plugins besides the regular default ones!

# Manual Building

This is a guide on how to create your own image of Ocarina OS from scratch! In theory, if I did everything correctly, you can just download an image from the releases, buuuut in case _I_ forget how to create them, I made this guide!

## Chapter 1: Initializer Build Server Docker Container
I got most of these steps from [this site](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/2823422188/Building+Yocto+Images+using+a+Docker+Container)!

1. Ensure you have Docker working on your machine.
2. `cd` to `ocarina-os`
3. Run `docker build -t yoctocontainer .` to build the Yocto Builder container
4. Run `sudo sh ./run-container.sh`

At this stage, you should be within `build@buildserver`. Now some of the steps came from [this site](https://medium.com/@boussettaachraf26/set-up-yocto-for-raspberry-pi-31b4a1ec4b10).

## Chapter 2: Prepare BitBake and Poky Servers

1. To be able to build your image, make sure you've cloned the necessary repos by running `set-up-yocto-repos.sh` inside of `work`. Check the Dockerfile for the sudo password.
2. To set up the correct source, run `source ~/work/poky/oe-init-build-env ~/my-build`.
3. After that, run `sh ~/work/set-up-yocto-files.sh` to copy the appropriate `local.conf` and `bblayers.conf` to your build directory.
4. When everything is done, run `bitbake core-image-base`. (If running again, don't forget to `bitbake core-image-base -c cleanall`!)

> If for some reason some steps are broken, check the Jenkinsfile and `ci-build.sh` for all the steps that the CI pipeline uses to build the OS! :)

## Chapter 3: Burning into SD Card

After the image is generated (might take a VERY long time), do the following:

1. Run `sh ~/work/export-image.sh` to copy the built images to your host machine (they'll show up on `~/work`, which is mapped to `ocarina-listener/ocarina-os` here in the repo structure.
2. Flash them to your RPi SD Card using `bmaptool copy core-image-base-raspberrypi0-2w-64.rootfs-*.wic.bz2 /dev/sdX` (for your desired sd* device and timestamp). In theory other tools could work but bmaptool was the one that worked best for me.

And in theory your RPi should boot into OcarinaOS as soon as you plug your SD Card in!!
