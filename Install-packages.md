Ref.
- https://www.linuxquestions.org/questions/linux-newbie-8/how-to-install-a-package-using-opkg-from-a-piped-search-result-4175580790/

1. Install usb to serial kernel driver modules except dmx_usb
```
# opkg list | grep usb-serial | awk '{print $1}' | xargs opkg install
# opkg remove --autoremove kmod-usb-serial-dmx_usb_module
```
2. Install usb & eth tools
```
# opkg install usbutils
# opkg install ethtool
```