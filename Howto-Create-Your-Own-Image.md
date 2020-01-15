The purpose of this wiki is to document how I created a Raspbian Desktop image that boots in QEMU/Libvirt without the limitations of the versatilepb board (256MB of RAM, for starters).  I am personally running this in a VM with KVM enabled on a Raspberry Pi 4.  This tutorial assumes you are running the image creation process on a Raspberry Pi; this can also probably be done on any computer with qemu-user-static, but I haven't tested it.

Step 1:
Download the Raspbian Image from the Raspberrypi Foundation

[Raspbian Download Page](https://www.raspberrypi.org/downloads/raspbian/)

For this tutorial, I will be using the "Raspbian with Desktop".

`wget https://downloads.raspberrypi.org/raspbian_latest -O raspbian_latest.zip`
