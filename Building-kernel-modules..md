Notes on building a module against a linux version - bulded with yocto.

Example:

`bk@ubuntu:~/rpi/mod_build/tmp/work/raspberrypi-poky-linux-gnueabi/linux-raspberrypi/3.6.11+git63b69a8806ce1890711ff55280c90673ea415933-r7/git$ make ARCH=arm CROSS_COMPILE="/home/bk/rpi/mod_build/tmp/sysroots/x86_64-linux/usr/bin/armv6-vfp-poky-linux-gnueabi/arm-poky-linux-gnueabi-" M=/home/bk/rpi/stepperFs modules`
 
Note - you still need to have a Makefile in the driver-source-code-folder