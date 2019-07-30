# GNU/Linux

* Example of ISE 14.7 with Debian 9 (64 bits)
* We use `/opt/Xilinx` as root installation path.

## ISE suite

## Xilinx's programmer support
* Copy `<ISE_ROOT>/ISE/bin/lin64/*.hex` to `/usr/share/`.
* Create `/etc/udev/rules.d/xusbdfwu.rules` with:
```
# version 0003
ATTRS{idVendor}=="03fd", ATTRS{idProduct}=="0008", MODE="666"
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="03fd", ATTRS{idProduct}=="0007", RUN+="/sbin/fxload -v -t fx2 -I /usr/share/xusbdfwu.hex -D $tempnode"
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="03fd", ATTRS{idProduct}=="0009", RUN+="/sbin/fxload -v -t fx2 -I /usr/share/xusb_xup.hex -D $tempnode"
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="03fd", ATTRS{idProduct}=="000d", RUN+="/sbin/fxload -v -t fx2 -I /usr/share/xusb_emb.hex -D $tempnode"
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="03fd", ATTRS{idProduct}=="000f", RUN+="/sbin/fxload -v -t fx2 -I /usr/share/xusb_xlp.hex -D $tempnode"
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="03fd", ATTRS{idProduct}=="0013", RUN+="/sbin/fxload -v -t fx2 -I /usr/share/xusb_xp2.hex -D $tempnode"
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="03fd", ATTRS{idProduct}=="0015", RUN+="/sbin/fxload -v -t fx2 -I /usr/share/xusb_xse.hex -D $tempnode"
ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", MODE="664", GROUP="plugdev"
ATTRS{idVendor}=="09fb", ATTRS{idProduct}=="6001", MODE="664", GROUP="plugdev"
```
* Restart udev: `/etc/init.d/udev restart`
* Install the package fxload: `aptitude install fxload`
* **NOTE:** you must be a member of the group *plugdev*.

## Digilent's programmer support

* Install [adept2](https://reference.digilentinc.com/reference/software/adept/start?redirect=1#software_downloads) for Linux (runtime)
* Go to `<ISE_ROOT>/ISE/bin/lin64/digilent/libCseDigilent_2.4.4-x86_64`.
* Run `./install.sh "instpath=<ISE_ROOT>/ISE"`.

## License Setup

## Extra packages

## Run

* `<ISE_ROOT>/settings64.sh`
* `ise`