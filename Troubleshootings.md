# Troubleshootings

* FPGA vendor's tools are not normal Linux programs.
* If you run a binary **which exists** and saw a message like:
```
Error: cannot find "BINARY_PATH"
```
Do:
```
$ ldd "BINARY_PATH"
```
To see if something is missing.
* Several times, they says be 64 bits only, but need 32 bits libraries. If you see something like:
```
error while loading shared libraries: libXft.so.2: wrong ELF class: ELFCLASS64
```
Try installing 32 bits versions of the library (arch i386).