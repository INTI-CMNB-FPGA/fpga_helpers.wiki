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
* Several times, they says be 64 bits only, but need 32 bits libraries.