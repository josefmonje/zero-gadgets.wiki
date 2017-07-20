Follow the [Raspberry Pi Setup](https://github.com/josefmonje/zero-gadgets/wiki/Raspberry-Pi-Setup) guide with the following differences:

`/boot/cmdline.txt`
In the same line. This file must not have new lines.
  - `modules-load=dwc2,libcomposite` after `rootwait`

`/boot/config.txt`
In a new line:
  - `dtoverlay=dwc2`

`/etc/modules`
Add new lines:
  - `dwc2`
  - `libcomposite`

`/etc/rc.local`
Before `exit 0`
  - `path/to/zero-gadgets/usb`
