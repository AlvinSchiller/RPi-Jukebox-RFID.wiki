# Installing Phoniebox<a name="install"></a>

> [!CAUTION]
> Raspberry Pi OS _Trixie_ is not yet supported. 
> **Using Raspberry Pi OS _Bookworm_ is the current recommendation.** 

> [!IMPORTANT]
> The Phoniebox software V2.x wiki pages have been mostly created for buster or earlier. As this should not be a problem in general, some instructions may not work out of the box on newer Raspberry Pi OS versions.
> If you encounter problems please head to the [issue](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues) or [discussion](https://github.com/MiczFlor/RPi-Jukebox-RFID/discussions) section.

- [Install Raspberry Pi OS (previously Raspbian) on your RPi](#install-raspberry-pi-os-previously-raspbian-on-your-rpi)
- [One line install command](#one-line-install-command)

This project has been tested on Raspberry Pi model 1, 2, 3, 4, and Zero.

> [!NOTE]
> Since v2.9.0 using a model 1 may need some special setup for GPIO usage (see [rpi-lgpio - Differences: Pi Revision](https://rpi-lgpio.readthedocs.io/en/latest/differences.html#pi-revision))

## Install Raspberry Pi OS (previously Raspbian) on your RPi

This instruction uses the official [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

We recommend using the latest [**Legacy Lite**](https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-legacy) release image.
- The Lite-Version uses ssh for configuration. If you need the Desktop UI you may need to fix some audio things (see https://github.com/MiczFlor/RPi-Jukebox-RFID/discussions/2267#discussioncomment-8556789).

### For Raspberry Pi Imager Version >= 2.0.0

1. Connect a Micro SD card to your computer (preferable an SD card with high read throughput)
1. Start the Raspberry Pi Imager
1. Model: select "No filtering"
1. OS: select "Raspberry Pi OS (other)"
    * Select **Raspberry Pi OS (Legacy) Lite** (prefered for Phoniebox)
        * if you need a desktop environment, select the non lite version
1. Storage: Select your Micro SD card (your card will be formatted)
1. Customize: 
    * Hostname: choose hostname for the network (e.g. "phoniebox")
    * Localization: choose acording to your location
    * User: ⚠️ Username MUST be `pi`. Other usernames are not supported. Choose a password
    * Wifi: provide your wifi settings
    * Remote: Enable SSH with "Use password authentication"
1. Click `Write`
1. Confirm the next warning about erasing the SD card with `Yes`
1. Wait for the imaging process to be finished (it'll take a few minutes)
1. Plug the SD into your Pi and optionally connect keyboard, monitor and mouse. And fire it up.

### For Raspberry Pi Imager Version < 2.0.0

1. Connect a Micro SD card to your computer (preferable an SD card with high read throughput)
1. Start the Raspberry Pi Imager
1. Click on "Choose Device" and select "No filtering"
1. Click on "Choose OS" and select "Raspberry Pi OS (other)"
    * Select **Raspberry Pi OS (Legacy) Lite** (prefered for Phoniebox)
        * if you need a desktop environment, select the non lite version
    * if you want to use a preloaded image, go back and choose **Use Custom**
1. Select your Micro SD card (your card will be formatted)
1. After you click `Next`, a prompt will ask you if you like to customize the OS settings
    * Click `Edit Settings` and configure
        * At the `General` tab
            * Provide a hostname.
            * ⚠️ Username MUST be `pi`. Other usernames are not supported.
            * User Password
            * Wifi
            * locale settings
        * At the `Services` tab.
            * Enable SSH with "Use password authentication"
        * At the `Options` tab.
            * Disable "Telemetrie" if you like
        * Click `Save`
    * Click `Yes` to use Settings
1. Click `Write`
1. Confirm the next warning about erasing the SD card with `Yes`
1. Wait for the imaging process to be finished (it'll take a few minutes)
1. Plug the SD into your Pi and optionally connect keyboard, monitor and mouse. And fire it up.

See the  [official RPi guide](https://www.raspberrypi.org/documentation/computers/getting-started.html) for further information.

### Autologin after boot

When you start the Phoniebox, it needs to fire up without stalling at the login screen. This can also be configured using the RPi config tool.

Open a terminal to star the RPi configuration tool.

~~~~
$ sudo raspi-config
~~~~

Select `Boot options` and then `Desktop / CLI`. The option you want to pick is `Console Autologin - Text console, automatically logged in as 'pi' user`.


## One line install command<a name="oneLineInstall"></a>

There is a one line script for Raspberry Pi OS. Copy and paste it into your Pi terminal - if you have your

* [Raspberry Pi OS up and running](#install-raspberry-pi-os-previously-raspbian-on-your-rpi) and
* are connected to the Internet

This script gets your Phoniebox up and running and automatically configures all necessary parts.
Once you finished the installation, read the [manual](MANUAL) to add audio files and RFID cards.

### A. Default install script (recommended)

Uses the latest release from the `master` branch.

~~~
cd; rm install-jukebox.sh; wget https://raw.githubusercontent.com/MiczFlor/RPi-Jukebox-RFID/master/scripts/installscripts/install-jukebox.sh; chmod +x install-jukebox.sh; ./install-jukebox.sh
~~~

Having said this, you might learn a bit more about your Raspberry Pi to walk through the installation process step by step, like this:

The one line install command contains five separate commands linked up by replacing the *end of line* with `;`. The commands do the following:

* `cd` - move to the home directory
* `rm install-jukebox.sh` - remove previously downloaded versions of the install script
* `wget https://raw.githubusercont...` - download the actual install script from github
* `chmod +x install-jukebox.sh` - make the script executable
* `./install-jukebox.sh` - run the script

### B. Developer install script

For latest updates, try the version in the `develop` branch. **Attention:** it’s likely that things on develop are broken or have to be changed by yourself.

~~~
cd; rm install-jukebox.sh; wget https://raw.githubusercontent.com/MiczFlor/RPi-Jukebox-RFID/develop/scripts/installscripts/install-jukebox.sh; chmod +x install-jukebox.sh; GIT_BRANCH=develop bash ./install-jukebox.sh
~~~
