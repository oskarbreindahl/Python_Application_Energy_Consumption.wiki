# Preparing operating systems
## SD cards
You will need at least one micro SD card with at least 8GB storage space. However, due to the large amount of time required to prepare a given OS, it is recommended that you have an SD card for each OS, so you can go back and redo experiments if needed. In order to install the OSs on the cards, you will need to plug the card into a computer in some way. Some computers have a SD card slot, but if yours does not, micro SD to USB adapters are relatively cheap and widely available. 
## Raspberry Pi imager
To install, or flash, the OSs onto the micro SD cards, we have used the official Raspberry Pi imager, found [here](https://www.raspberrypi.com/software/). There are other options available, such as running disk duplication from the command line or [balenaEtcher](https://etcher.balena.io/), however this guide will assume that you are using the Raspberry Pi imager.

## Flashing OS images
### Alpine
In the Raspberry Pi imager:
1. Choose the appropriate device (Raspberry Pi 3B+ or Raspberry Pi 4B), and storage (your SD card).
2. Under OS, select "Other general-purpose OS" then select Alpine Linux, then select the only option provided.
3. When asked whether you would like to apply custom OS settings, choose "No".
4. Click "Yes" on the warning. If prompted, enter your PC password.

### FreeBSD
Download [FreeBSD-14.2-RELEASE-arm64-aarch64-RPI.img.xz](https://download.freebsd.org/releases/arm64/aarch64/ISO-IMAGES/14.2/FreeBSD-14.2-RELEASE-arm64-aarch64-RPI.img.xz).

In the Raspberry Pi imager:
1. Choose the appropriate device (Raspberry Pi 3B+ or Raspberry Pi 4B), and storage (your SD card).
2. Under OS, select "Use Custom" at the bottom, and select the downloaded image from the file explorer.
3. When asked whether you would like to apply custom OS settings, choose "No".
4. Click "Yes" on the warning. If prompted, enter your PC password.

### Manjaro
Download [Manjaro-ARM-minimal-rpi4-23.02.img.xz](https://github.com/manjaro-arm/rpi4-images/releases/download/23.02/Manjaro-ARM-minimal-rpi4-23.02.img.xz).

In the Raspberry Pi imager:
1. Choose the appropriate device (Raspberry Pi 3B+ or Raspberry Pi 4B), and storage (your SD card).
2. Under OS, select "Use Custom" at the bottom, and select the downloaded image from the file explorer.
3. When asked whether you would like to apply custom OS settings, choose "No".
4. Click "Yes" on the warning. If prompted, enter your PC password.

### Ubuntu
In the Raspberry Pi imager:
1. Choose the appropriate device (Raspberry Pi 3B+ or Raspberry Pi 4B), and storage (your SD card).
2. Under OS, select "Other general-purpose OS" then select Ubuntu, then select the newest version of Ubuntu Server 64-bit provided.
3. When asked whether you would like to apply custom OS settings, choose "No".
4. Click "Yes" on the warning. If prompted, enter your PC password.