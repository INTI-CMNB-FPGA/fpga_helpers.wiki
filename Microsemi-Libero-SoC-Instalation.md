# Microsemi Libero SoC Installation

## GNU/Linux

### Libero SoC suite
* Download Libero SoC for Linux from Microsemi web (with a name similar to *LiberoSoC_Lin_vXX.Y.tar.gz*).
* Decompress it.
* Run with sudo or as root: `./LiberoSoC_vXX.YLinux.bin`
* Follow the instruction of the installer.

### FlashPro5 support
* Create */etc/udev/rules.d/70-microsemi.rules* with the following content:
```
BUS=="usb",SYSFS{idProduct}=="2008",SYSFS{idVendor}=="1514",MODE="0660",GROUP="plugdev",SYMLINK+="FlashPro5"
BUS=="usb",SYSFS{idProduct}=="6001",SYSFS{idVendor}=="0403",MODE="0660",GROUP="plugdev",SYMLINK+="FTDI232"
```
* **NOTE:** You can change *plugdev* group.