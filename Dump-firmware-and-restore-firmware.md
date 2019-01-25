1. Dump firmware
```
# cat /dev/mtd2 > /tmp/firmware.bin
```
2. Restore firmware
```
# sysupgrade -v /tmp/firmware.bin
```
or
Flash new firmware image on System -> Backup / Flash Firmware menu of Web GUI