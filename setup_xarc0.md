# xarc0 Physical System
This guide is based on the xarc0 physical system. It has the following hardware:

* 14 physical (28 hyperthread) cores x2 sockets
* 64GB Memory
* 2 500GB SATA disk
* UEFI or BIOS emulation
* Intel AMT remote management interface (serial over lan, remote power cycling etc...)


## Special Keys
* F12 - Boot Menu (can get to BIOS setup from here)

# Serial Ports
To get serial ports working you must add the following to grub:

## Server-Side Config
For activating serial ports for output (e.g. from xarc0 to laptop)

* Manual (e.g. our multi-boot grub file), add the following to grub.cfg (find the PORTNUM below in "serial port info")
```
serial --speed=115200 --port={PORTNUM}
terminal_output serial
terminal_input serial
```
* Automatic (e.g. normal OS mechanisms), add the following to /etc/default/grub:
 * For GRUB itself:
```
GRUB_TERMINAL="serial"
GRUB_SERIAL_COMMAND="serial --speed=115200 --port={PORTNUM}"
```
 * For Linux serial console access add ``console=tty0 console=ttyS1,115200n8`` to "GRUB_CMDLINE_LINUX"
 * For Xen add ``com1=115200,8n1,{PORTNUM},0 console=com1,tty`` to "GRUB_CMDLINE_XEN_DEFAULT"
* To Test:
 * Serial outputs use a hex port number to identify themselves. Normal ports have expected values (you can often just write COM1 or ttyS0 or such), but AMT uses a different port for SOL. On xarc0 this is 0x7080 but this isn't standardized. To figure out the port you can try:
  * ``dmesg | grep ttyS*`` to get all serial ports. Chances are it's the last ttyS that you see (it's ttyS1 on xarc0).
  * Run "sudo systemctl start getty@ttyS''X''.service" - replace ''X'' and try to connect using amtterm. If successful you'll get a login screen.
  * This process can be used to setup a local port instead of SOL. Grub might be able to understand --unit=0 instead of --port for physical serial ports but I haven't tried.

## Client-Side Config
For connecting to the observed machine (e.g. from laptop to xarc0)

* SOL (serial-over-lan using Intel AMT)
 * Install "amtterm" (available in most linux distros and on brew for OSX)
 * ``export AMT_PASSWORD=password`` - optional but convenient (remember to use your password instead of "password" :) )
 * ``export AMT_HOST=xarc0.eecs.berkeley.edu`` - optional but convenient.
 * ``amtterm $AMT_HOST`` to connect
* Physical (via USB adapter, assuming OSX)
 * Install USB driver (TODO)
 * ``screen /dev/tty.usbserial``

## Serial Port Info
* xarc0
 * SOL: ttyS1 IRQ=17, Port= 0x7080, Speed=115200
 * Phy:  ttyS0 I/O 0x3f8 (irq = 4, base_baud = 115200)
* xarc1
 * Phy: ttyS0 I/O 0x3f8 (irq = 4, base_baud = 115200)
 * Phy: ttyS4 I/O 0x30e0 (irq = 17, base_baud = 115200)

## Notes
* SOL is a bit touchy. Sometimes I don't get output correctly (it seems to buffer wrong or else forget that it's supposed to output), just spam return or up/down and maybe reboot. It should work eventually.
* The TL;DR disables GRUB output to the physical monitor. This is because enabling both tends to lead to odd and unreliable behavior. To enable (use at your own risk), add:
 * ``GRUB_TERMINAL="serial console"`` and ``GRUB_TERMINAL_OUTPUT="serial console"`` to /etc/default/grub (for the base OS)
 * ``terminal_output serial console; terminal_input serial console`` to grub.cfg (for multi-boot grub)
* Note, some online guides recommend adding lines like "--word=8 --parity=no --stop=1" to commands. This seems to break things on xarc0. I have no idea what these do.

# Remote Management
xarc0 (and most new machines with Xeons in them) have Intel's remote management system called AMT. This allows you to remote powercycle and get a serial over lan (SOL).

## AMT
The AMT settings shouldn't change but just in case: To enable AMT you have to enable it in the BIOS (F2) and then reboot and configure it (CTRL-P). Most important is setting a password (lots of annoying restrictions that aren't clearly written down anywhere). Then set up the network (hostname=xarc0, enable DHCP).

* The simplest way to manage is through the web interface at http://xarc0.eecs.berkeley.edu:16992
* There are also command line tools (see this guide using [[wsmancli|http://iranzo.github.io/blog/2015/05/01/intel-amt-on-linux-for-remote-control-slash-fencing/]]), but as of 05/05/16 they don't install on OSX (some bug in homebrew which should get fixed eventually).
* In theory AMT has a VNC server (they call it KVM for some reason, no relation to the hypervisor). I can't find the setting in any menus though. Perhaps once I get wsmancli to work I can try to manually set it up. This would obviate much of the SOL configuration described below.