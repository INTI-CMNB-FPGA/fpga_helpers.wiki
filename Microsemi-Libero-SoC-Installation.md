# Microsemi Libero SoC Installation

## GNU/Linux

* Example of Libero SoC v11.8 over Debian 8 (64 bits)
* We use */opt/Microsemi* as root installation path.

### Libero SoC suite
* Download Libero SoC for Linux from Microsemi web (with a name similar to *LiberoSoC_Lin_vXX.Y.tar.gz*).
* Decompress it.
* Run with sudo or as root: `./LiberoSoC_vXX.YLinux.bin`
* Follow the instructions of the installer.

### FlashPro5 support
* Create */etc/udev/rules.d/70-microsemi.rules* with the following content:
```
BUS=="usb",SYSFS{idProduct}=="2008",SYSFS{idVendor}=="1514",MODE="0660",GROUP="plugdev",SYMLINK+="FlashPro5"
BUS=="usb",SYSFS{idProduct}=="6001",SYSFS{idVendor}=="0403",MODE="0660",GROUP="plugdev",SYMLINK+="FTDI232"
```
* **NOTE:** You can change *plugdev* group.

### License Setup
* Request a License in Microsemi web (you need to provide your MAC address).It is emailed to the address you provided. A *License.dat* file is attached to the email.
* Donwload [Linux License Server Daemons](https://www.microsemi.com/products/fpga-soc/design-resources/licensing#downloads) and decompress it. Put the resulting folder in where yo want (ex */opt/Microsemi/Linux_Licensing_Daemon*) and move *License.dat* inside it.
* Change permissions:`chmod 755 Linux_Licensing_Daemon/*`
* Edit *License.dat*. Change:
```
SERVER <put.hostname.here> XXXXXXXXXXXX 1702
DAEMON actlmgrd path_to_actlmgrd/actlmgrd
DAEMON mgcld  path_to_mgcld/mgcld
VENDOR snpslmd  path_to_snpslmd/snpslmd
```
To, depending where you put the daemons, something like:
```
SERVER <localhost> 0025b356bda6 1702
DAEMON actlmgrd /opt/Microsemi/Linux_Licensing_Daemon/actlmgrd
DAEMON mgcld  /opt/Microsemi/Linux_Licensing_Daemon/mgcld
VENDOR snpslmd  /opt/Microsemi/Linux_Licensing_Daemon/snpslmd
```
* LSB Core must be installed to run daemons: `aptitude install lsb-core`

### Extra packages
* Add support to i386 architecture:
```
dpkg --add-architecture i386
aptitude update
aptitude safe-upgrade
```
* Install packages:
```
aptitude install libxm4 libglib2.0-0:i386 libfreetype6:i386 libsm6:i386 libxrender1:i386 libfontconfig1:i386 libxext6:i386
```

### Run
* Export some environment variables:
```
export LM_LICENSE_FILE=1702@localhost:$LM_LICENSE_FILE
export SNPSLMD_LICENSE_FILE=1702@localhost:$SNPSLMD_LICENSE_FILE
export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:/opt/Microsemi/Libero_v11.8/Libero/lib:$LD_LIBRARY_PATH
export DISPLAY=:0
export PATH=/opt/Microsemi/Libero_v11.8/Libero/bin:${PATH}
```
* Run the license daemons:
```
/opt/Microsemi/Linux_Licensing_Daemon/lmgrd -c /opt/Microsemi/Linux_Licensing_Daemon/License.dat -log /tmp/lmgrd.log
```