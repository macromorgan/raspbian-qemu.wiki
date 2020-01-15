The purpose of this wiki is to document how I created a Raspbian Desktop image that boots in QEMU/Libvirt without the limitations of the versatilepb board (256MB of RAM, for starters).  I am personally running this in a VM with KVM enabled on a Raspberry Pi 4.  This tutorial assumes you are running the image creation process on a Raspberry Pi; this can also probably be done on any computer with qemu-user-static, but I haven't tested it.

Step 1:
Download the Raspbian Image from the Raspberrypi Foundation

[Raspbian Download Page](https://www.raspberrypi.org/downloads/raspbian/)

For this tutorial, I will be using the "Raspbian with Desktop".

`wget https://downloads.raspberrypi.org/raspbian_latest -O raspbian_latest.zip`
`unzip raspbian_latest.zip`

Step 2:
Mount the Raspbian Disk Image and start to prepare it for use by the QEMU virtual machine.

This step creates loop devices out of the image that you can mount as block devices to manipulate just as you would any other disk:

`sudo kpartx -a 2019-09-26-raspbian-buster.img`

Since kpartx created my devices as loop0, I will mount the Raspbian image in /mnt as follows:

`sudo mount /dev/mapper/loop0p2 /mnt`
`sudo mount /dev/mapper/loop0p1 /mnt/boot`

Next, we need to mount some essential filesystems so we can chroot into it successfully.
`mount -t proc proc /mnt/proc/`
`mount --rbind /sys /mnt/sys/`
`mount --rbind /dev /mnt/dev/`