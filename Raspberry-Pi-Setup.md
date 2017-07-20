# Raspberry Pi Setup

_Three ways: Traditional, Headless and Gadget Mode_

Requirements:

- [OS image](https://www.raspberrypi.org/downloads/)
- [SD Formatter](https://www.sdcard.org/downloads/formatter_4/)
- [Image burner](https://etcher.io/)
- Micro SD card adapter


## Traditional

_A typical computer_

Monitor + keyboard/mouse _*AND adapters*_ required

### Steps

1. Format micro SD card
2. Burn the OS image

Turn on your new computer


## Headless

_Monitor + keyboard/mouse _*NOT*_ required_

### Additional steps

3. /boot/ssh
    - create to enable ssh
4. /boot/wpa_supplicant.conf
    - create and it gets copied to /etc/wpa_supplicant/[wpa_supplicant.conf](https://linux.die.net/man/5/wpa_supplicant.conf)

SSH into the Pi from another computer in the network


## Gadget Mode

_ONLY a USB to OTG power+**data** cable is required, Pi Zero (W) ONLY_

### More additional steps

5. /boot/cmdline.txt
    - add `modules-load=dwc2,g_ether` after `rootwait`
6. /boot/config.txt
    - add a line for `dtoverlay=dwc2`

SSH into the Pi from the host computer

Host can [share* internet](http://www.wikihow.com/Share-an-Internet-Connection) with gadget

  * Linux and Mac just work
  * instructions for [Windows](http://www.circuitbasics.com/raspberry-pi-zero-ethernet-gadget/)


![Raspberry Pi Family Picture](http://raspi.tv/wp-content/uploads/2017/03/Pi-Family-Photo-Master-Feb2017_700.jpg)

_[Raspberry Pi Family Picture from RasPi.tv](http://raspi.tv/2017/new-raspberry-pi-family-photo-28-feb-2017)_

# Congratulations! 🥇

_now what?_

`sudo apt-get update -y && sudo apt-get upgrade -y`

`sudo raspi-config`

`sudo reboot`

`sudo apt-get install git`

`sudo shutdown -h now`

Learn basic linux commands!

***

Written for my [Devcon code camp](http://devcon.ph/events/raspberry-pi-code-camp)

©️ @JosefMonje

🐦 :octocat: 
