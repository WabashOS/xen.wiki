# Basic Install - Ubuntu
The default (Xen 4.5 as of March '16) xen is easy to install: "sudo apt-get install xen-hypervisor".
Installing from source is a lesson for another day.


# Basic Install - Centos
[[Helpful Guide|https://wiki.centos.org/HowTos/Xen/Xen4QuickStart]]

I first installed the kernel, then installed Xen. It should in theory work in either order but things are a bit fragile on Centos so YMMV.


## Update Kernel
The good news is that Centos uses Xen 4.6 by default. However, it uses a fairly old linux kernel, so we must go to an external repo ([[elrepo|http://elrepo.org/tiki/tiki-index.php]]) to get an up-to-date kernel:

* rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
* rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm
* yum --enablerepo=elrepo-kernel install kernel-ml


## Install Xen
Centos keeps xen in a different repo that must be manually enabled:

* yum install centos-release-xen
* yum update
* yum install xen

For some inexplicible reason, installing xen brings in a bunch of graphics dependencies including video drivers and X11. It also seems to mess with the graphics boot settings. To make things look better you might want to remove "nouveau.modeset=0 rd.driver.blacklist=nouveau" from /etc/default/grub.

# Configuration
Typically we tweak Xen a bit using boot-time parameters. These can be set in /etc/default/grub under GRUB_CMDLINE_XEN:

* "dom0_vcpus = N":  Number of vcpus assigned to dom0
* "dom0_vcpus_pin": Will pin dom0's vcpus to the first N cores
* "loglvl=all" : Configure Xen's logging verbosity
* "guest_loglvl=all" : Configure Xen's guest logging verbosity


# Networking
Xen used to help you set up networking but one bug too many caused them to give up. They now leave you to fend for yourself. That doesn't stop there being many pages of outdated or inaccurate documentation floating around (often undated and even on the Xen website).

The good news is that libvirt still manages to do automatic network configuration. Simply install libvirt "sudo apt-get install libvirt-bin" to have your network automatically set up. This is a bit of an overkill hack because, so far, I have found libvirt to be more work than it's worth for actual VM management. Oh well, it gets the job done.

By default, libvirt sets up it's own DHCP server and does NAT over the guests. It may be convenient to set up static (or at least consistent) IPs for guests. [[Here is a guide|http://serverfault.com/questions/627238/kvm-libvirt-how-to-configure-static-guest-ip-addresses-on-the-virtualisation-ho]] that will help you do that. I typically use a base MAC address of 00:16:3e:00:00:xx (should be a legal MAC for a Xen guest) where "xx" starts at 02 and increases from there. I then assign IPs as 192.168.122.xx where "xx" starts at 2. You can then control the IP that a guest gets by it's MAC address.

''Relevant Xen Config:'' vif=["bridge=virbr0","mac=00:16:3e:00:00:02"]

''TL;DR:'' "sudo apt-get install libvirt-bin" to set up networking. We don't use libvirt for anything else at this time.


## Centos
libvirt may not start automatically after installing. If your network setup doesn't appear immediately, try running: "systemctl restart libvirtd"


# Xen Modes
## HVM (Hardware Virtual Machine)
HVM is full hardware virtualization. This means virtual BIOS, virtual I/O, etc. This is actually pretty efficient these days with modern hardware support (particularly virtual memory and hypercalls). I/O is still quite bad, but paravirtualized drivers are available (a mode called PV-HVM). There is also some slowness from the virtual BIOS and system hardware. Most importantly, HVM requires a QEMU process on Dom0 in order to function which exposes performance and security issues. HVM mode can run any OS.


## PV (ParaVirtualization)
PV is the original Xen mode. It modifies the guest Kernel somewhat to be Xen-aware. This means that no special hardware support is needed (and no QEMU). Unfortunately, some of the schemes to virtualize (especially virtual memory and system call hacks) are slow and complicated. Only OSs specially constructed for PV can use this mode (mostly just Linux).


## PVH (ParaVirtualization with Hardware support)
The latest mode added to Xen tries to get the best of both worlds. Most of the PV hacks are not needed on modern hardware, but some tricks can still be played in the guest kernel to improve performance. PVH uses hardware support when available (nested page tables, ring -1, etc.) but still modifies the guest kernel when needed. In theory, this should be the highest performance mode. It was added in Xen 4.4 as "experimental" and is now pretty stable. Linux supported it in 3.14. At least Ubuntu 15.10 compiles it into their kernel by default.

We use PVH whenever possible. Linux obviously supports it, but others (like OSv) may have less support.


# Installing a DomU
I found this guide helpful: https://help.ubuntu.com/community/Xen#Manually_Create_a_PV_Guest_VM

Changes/notes to the official guide:

* Create the logical volume on the vmvg group
* Use "vif = [ 'bridge=virbr0' ]"
* Make sure to remove the "extras" line from the "xlexample.pvlinux" template that you clone
* You don't need a full path to pygrub; " bootloader = "pygrub" " will suffice.


## Cloning a VM
* Create a new logical volume and copy the original using dd
* Copy the vm.cfg and change the disk and name lines
* On first boot, make sure to change the domain name in the guest

# Install from Source
The following is based on Xen 4.4 (the version used for the gang scheduler) being built on Ubuntu 16.04.

## Prereqs:
### Ubuntu

This should be enough (but might not be):
```
sudo apt-get install -y zlib-dev python-dev libncurses-dev openssl-dev uuid-dev \
 libyajl-dev libaio-dev libglib2.0-dev libpixman-1-dev gettext markdown bin86 \
 bcc iasl gcc-multilib texinfo`z`
```

### Arch

* Extra Repos: You will need to enable the multilib repo in /etc/pacman.conf before proceeding. It is assumed python was installed with the "base-devel" group.
* Python Version: Xen only supports python2. If you install the default "python" package, it will be version 3 (and ./configure will fail with no explanation). To deal with this you must pass "PYTHON=/usr/bin/python2" to ./configure and make commands.
* GCC Version: Xen doesn't support gcc6 (specifically, ipxe doesn't). You must install gcc 5 "sudo pacman -S gcc5" and tell make to use it "make ... CC=gcc-5"

#### Packages
```
pacman -S dev86 zlib python2 iasl pixman yajl
```

###Juan Recommendation
Juan uses this, I'm still working out the minimal set:
```
sudo apt-get install libglib2.0-dev libyajl-dev libaio1 libaio-dev uuid-dev \
  iasl bcc bin86 python-dev  libncurses-dev  uuid-dev libpixman-1-dev \
  libssl-dev markdown transfig bison flex libghc-zlib-dev ocaml-nox \
  ocaml-findlib checkpolicy bridge-utils libbz2-dev liblzma-dev \
  liblzo2-dev gcc-multilib g++-multilib texinfo gettext
```

## Tweaks
It can never just be easy can it? Xen builds/installs diffently with different Xen/OS version permutations.

### 4.4
There are a few bugs in 4.4 on more recent OSs that prevents building. Summary [[here|https://blog.jeaye.com/2015/06/21/xen-slackware/]]. This worked for me on Centos7 and Ubuntu 15.10. On UB 16.04 it seems to be overwriting the ath9k directories automatically. I have no idea why this is behaving differently now but the bottom line is I haven't gotten it to build on 16.04.

xen/common/symbols.c (see [[here|https://lists.xenproject.org/archives/html/xen-devel/2015-03/msg01687.html]]):

### 4.6/7
4.6+ screws up some paths (at least on Ubuntu 16.04)

* Add "--libdir=/usr/lib" to ./configure
* Alternatively: run ``sudo ldconfig`` after installing
 * only tested when installing on fresh (i.e. Xen has never been installed) Ubuntu.

## Commands
1. ``./configure --enable-stubdom``
1. ``make world``
1. ``sudo make install``