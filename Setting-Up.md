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

# Installing Python versions
When you have successfully flashed the OSs onto SD cards, plug them into the Raspberry Pi and power it on. You should be met with a command line interface, with varying degrees of setup needed to finish the OS installation (Refer to OS documentation for more details: [Alpine](https://wiki.alpinelinux.org/wiki/Installation), [FreeBSD](https://docs.freebsd.org/en/books/handbook/bsdinstall/), [Manjaro](https://wiki.manjaro.org/index.php/Installation_Guides), [Ubuntu](https://ubuntu.com/tutorials/install-ubuntu-server#1-overview)).
When the setup is complete, make sure you are able to use the `git` and `bash` commands.

Then in your home directory, run:
```bash
git clone https://github.com/oskarbreindahl/Python_Application_Energy_Consumption.git
```
Navigate to the _scripts/experiment_ directory:
```bash
cd Python_Application_Energy_Consumption/scripts/experiment
```
Run the appropriate install script (`alpine` for Alpine, `freebsd` for FreeBSD, `arch` for Manjaro and `debian` for Ubuntu) as follows:
```bash
bash install_python_alpine.sh
```
The install script should now automatically install all the versions of Python used in the thesis experiment (`3.9.22`, `3.10.17`, `3.11.12`, `3.12.10` `3.13.3`). The installation process may take several hours.

# Setting up devices

![Experiment design](https://github.com/user-attachments/assets/5005500c-552e-4887-bad4-d42b8a7ceaeb)

With all Python versions installed, we are ready to set up the experiment as seen above. Firstly, we need to setup and SSH connection from the controller PC to the Raspberry Pi, preferably with `root` access. For instructions for doing this, see the following guides: [Alpine](https://wiki.alpinelinux.org/wiki/Setting_up_a_SSH_server), [FreeBSD](https://man.freebsd.org/cgi/man.cgi?ssh), [Manjaro (Arch)](https://wiki.archlinux.org/title/OpenSSH), [Ubuntu](https://documentation.ubuntu.com/server/how-to/security/openssh-server/index.html). We then need to connect the devices: The power outlet from the Otii Ace Pro should be plugged into the Raspberry Pis power port, the Otii Ace should be connected to the controller PC via USB and the Controller PC and Raspberry Pi should be connected via ethernet cable to the same local network for a stable SSH connection between them. Make sure the [Otii 3 software](https://www.qoitech.com/software/) is installed on the controller computer. You are now ready to run the experiment.