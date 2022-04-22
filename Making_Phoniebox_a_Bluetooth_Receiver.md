# Making Phoniebox a Bluetooth Receiver
*Related issue: [Wireless Audio Receiver #179](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/179)*

Read this page **carefully before** you start.   
Backup your Phoniebox before you start (Otherwise make sure you can effort a reinstallation)

# Functional overview

This setup adds the functionality to your Phoniebox to play audio or music from a bluetooth device like a smartphone without interactions on the Phoniebox for pairing.

The Phoniebox will play the audio or music from the smartphone and the volume can be controlled from the smartphone.   

# Setup overview

Use the installer from the separate repository [Raspberry Pi Audio Receiver](https://github.com/nicokaiser/rpi-audio-receiver) and install the bluetooth receiver only.

# Issues using [Raspberry Pi Audio Receiver](https://github.com/nicokaiser/rpi-audio-receiver) together with Phoniebox

*Generally pose your issues at [the used repository](https://github.com/nicokaiser/rpi-audio-receiver/issues) if they are not related to Phoniebox together with [Raspberry Pi Audio Receiver](https://github.com/nicokaiser/rpi-audio-receiver).*

## Security

This makes your Phoniebox available over bluetooth without authentication. This can be something you don't want, because it can lead to misuse.

## GPG error during installation


*Note: [This is already fixed in newer Phoniebox versions](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/179#issuecomment-1106786363)*

## Volume control

The volume controls on the Phoniebox are still active and act additionally to the smartphones volume control. This is not a problem the volume on the Phoniebox just has to be set at a desired level.