# Installing Phoniebox<a name="install"></a>

> **:warning: Attention: The Phoniebox software V2.x works with the Raspberry Pi OS *Buster* or *Bullseye*. *Bullseye* sometimes still causes issues for users.**

- [One line install command](#one-line-install-command)
- [Install Raspberry Pi OS (previously Raspbian) on your RPi](#install-raspberry-pi-os-previously-raspbian-on-your-rpi)

Once you finished the installation, read the [manual](MANUAL) to add audio files and RFID cards.

This project has been tested on Raspberry Pi model 1, 2, 3, 4, and Zero.

## One line install command<a name="oneLineInstall"></a>

There is a one line script. Copy and paste it into your Pi terminal - if you have your

* [Raspberry Pi OS up and running](#install-raspberry-pi-os-previously-raspbian-on-your-rpi) and 
* are connected to the Internet

This script gets your Phoniebox up and running and automatically configures all necessary parts.

### Raspberry Pi OS (previously Raspbian) Buster/Bullseye

#### A. Default install script (recommended)

:warning: 
Spotify has [disabled access to libspotify on May 16, 2022](https://developer.spotify.com/community/news/2022/04/12/libspotify-sunset/).
This means currently Phoniebox and many other services can not communicate with Spotify via libspotify (and mopidy-spotify) anymore.
The problem is not our code but the cut off by Spotify. 
For more information, read the [Spotify-FAQ](Spotify-FAQ).

~~~
cd; rm buster-install-*; wget https://raw.githubusercontent.com/MiczFlor/RPi-Jukebox-RFID/master/scripts/installscripts/buster-install-default.sh; chmod +x buster-install-default.sh; ./buster-install-default.sh
~~~

Having said this, you might learn a bit more about your Raspberry Pi to walk through the installation process step by step, like this:

The one line install command contains five separate commands linked up by replacing the *end of line* with `;`. The commands do the following:

* `cd` - move to the home directory
* `rm buster-install-*` - remove previously downloaded versions of the install script
* `wget https://raw.githubusercont...` - download the actual install script from github
* `chmod +x buster-install-default.sh` - make the script executable
* `./buster-install-default.sh` - run the script

#### B. Developer install script

For latest updates, try the version in the `develop` branch. **Attention:** it’s likely that things on develop are broken or have to be changed by yourself.

~~~
cd; rm buster-install-*; wget https://raw.githubusercontent.com/MiczFlor/RPi-Jukebox-RFID/develop/scripts/installscripts/buster-install-default.sh; chmod +x buster-install-default.sh; GIT_BRANCH=develop bash ./buster-install-default.sh
~~~

## Install Raspberry Pi OS (previously Raspbian) on your RPi

There are a number of operating systems to chose from on the [official RPi download page](https://www.raspberrypi.org/software/operating-systems/).

Currently we recommend to use the latest [**Buster**](https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-legacy) release image.
- The **32-bit** Version is essential. 64-bit is not supported.
- Use the 'lite'-Version if you want to have a headless installation and configuration via ssh.

Installation steps:
1. Connect your Micro SD card (through a card reader) to your computer
1. [Download](https://www.raspberrypi.org/software/) the [Raspberry Pi Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) and open it
1. Select **Raspberry Pi OS** to use the latest release in the desktop version
    - if you want to use another release or version, choose **Raspberry Pi OS (other)**
    - if you want to use a preloaded image, choose **Use Custom**
1. Select your Micro SD card (your card will be formatted)
1. Open Settings and ...
    - make sure to use the username 'pi' (other usernames are currently not supported)
    - enable and configure Wifi
    - enable and configure SSH access
    - configure locale settings
1. Click `Write`
1. Wait for the imaging process to be finished (it'll take a few minutes)

Plug the SD into your Pi and optionally connect keyboard, monitor and mouse. And fire it up.

See the  [official RPi guide](https://www.raspberrypi.org/documentation/computers/getting-started.html) for further information.

### Autologin after boot

When you start the Phoniebox, it needs to fire up without stalling at the login screen. This can also be configured using the RPi config tool.

Open a terminal to star the RPi configuration tool.

~~~~
$ sudo raspi-config
~~~~

Select `Boot options` and then `Desktop / CLI`. The option you want to pick is `Console Autologin - Text console, automatically logged in as 'pi' user`.
