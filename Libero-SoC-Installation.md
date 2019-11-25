# GNU/Linux

* Example of Libero SoC v12.1 with Debian 9 (64 bits)
* We use `/opt/Microsemi` as root installation path.

## Libero SoC suite
* Download Libero SoC for Linux from Microsemi web (with a name similar to *LiberoSoC_Lin_vXX.Y.tar.gz*).
* Decompress it.
* Run with sudo or as root: `./LiberoSoC_vXX.YLinux.bin`
* Follow the instructions of the installer.

> Note: if no space is available in your home, you can export IATEMPDIR with a new location (`export IATEMPDIR=/<MY_NEW_TMP>`).

## FlashPro5 support
* Create */etc/udev/rules.d/70-microsemi.rules* with the following content:
```
BUS=="usb",SYSFS{idProduct}=="2008",SYSFS{idVendor}=="1514",MODE="0660",GROUP="plugdev",SYMLINK+="FlashPro5"
BUS=="usb",SYSFS{idProduct}=="6001",SYSFS{idVendor}=="0403",MODE="0660",GROUP="plugdev",SYMLINK+="FTDI232"
```
* **NOTE:** You can change *plugdev* group.

## License Setup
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
SERVER localhost 0025b356bda6 1702
DAEMON actlmgrd /opt/Microsemi/Linux_Licensing_Daemon/actlmgrd
DAEMON mgcld  /opt/Microsemi/Linux_Licensing_Daemon/mgcld
VENDOR snpslmd  /opt/Microsemi/Linux_Licensing_Daemon/snpslmd
```
* LSB Core must be installed to run daemons: `aptitude install lsb-core`

## Extra packages
* Add support to i386 architecture:
```
dpkg --add-architecture i386
aptitude update
aptitude safe-upgrade
```
* Install 32 bits packages:
```
libasound2:i386 libbsd0:i386 libc6:i386 libdbus-1-3:i386 libegl1-glvnd-nvidia:i386 libexpat1:i386 libffi6:i386 libfontconfig1:i386 libfreetype6:i386 libgcc1:i386 libgcrypt20:i386 libglib2.0-0:i386 libgl1-glvnd-nvidia-glx:i386 libgpg-error0:i386 libice6:i386 libjpeg62-turbo:i386 liblz4-1:i386 liblzma5:i386 libnspr4:i386 libnss3:i386 libpcre3:i386 libpng16-16:i386 libpulse0:i386 libsm6:i386 libsqlite3-0:i386 libstdc++6:i386 libsystemd0:i386 libuuid1:i386 libx11-6:i386 libx11-xcb1:i386 libxau6:i386 libxcb-glx0:i386 libxcb1:i386 libxcomposite1:i386 libxcursor1:i386 libxdamage1:i386 libxdmcp6:i386 libxext6:i386 libxfixes3:i386 libxft2:i386 libxi6:i386 libxm4:i386 libxmu6:i386 libxrender1:i386 libxt6:i386 libxtst6:i386
```
* Install 64 bits packages:
```
libasound2 libasyncns0 libbsd0 libc6 libdbus-1-3 libegl1-mesa libexpat1 libffi6 libflac8 libfontconfig1 libfreetype6 libgcrypt20 libglvnd0-nvidia libglib2.0-0 libgl1-mesa-glx libglx0-glvnd-nvidia libgpg-error0 libice6 libjpeg62-turbo liblz4-1 liblzma5 libnspr4 libnss3 libogg0 libpcre3 libpng16-16 libpulse0 libsm6 libsndfile1 libsqlite3-0 libsystemd0 libuuid1 libvorbisenc2 libvorbis0a libwrap0 libx11-6 libx11-xcb1 libxau6 libxcb-glx0 libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxdmcp6 libxext6 libxfixes3 libxi6 libxml2 libxrender1 libxslt1.1 libxtst6 zlib1g
```
* Install fonts packages:
```
libasound2 libasyncns0 libbsd0 libc6 libdbus-1-3 libegl1-mesa libexpat1 libffi6 libflac8 libfontconfig1 libfreetype6 libgcrypt20 libglvnd0-nvidia libgl
```
## Run
* Export some environment variables:
```
export LM_LICENSE_FILE=1702@localhost:$LM_LICENSE_FILE
export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:/opt/Microsemi/Libero_v11.8/Libero/lib:$LD_LIBRARY_PATH
export PATH=/opt/Microsemi/Libero_v11.8/Libero/bin:${PATH}
```
* Run the license daemons:
```
/opt/Microsemi/Linux_Licensing_Daemon/lmgrd -c /opt/Microsemi/Linux_Licensing_Daemon/License.dat -log /tmp/lmgrd.log
```
* Run Libero (GUI):
```
libero
```

## Erros solutions

* At least in Debian 9, I ran in the following problem when tried to run libero:
```
This application failed to start because it could not find or load the Qt platform plugin "xcb"
in "/mnt/fpga/opt/microsemi/Libero_SoC_v12.2/Libero/lib/plugins".

Available platform plugins are: xcb.

Reinstalling the application may fix this problem.
Aborted
```
It can be solved with a symlink to the system libz:
```
$ cd /opt/Microsemi/Libero_SoC_vXX.9/Libero/lib
$ mv libz.so.1 libz.so.1.bkp
$ ln -s /lib/x86_64-linux-gnu/libz.so.1
```