**IMPORTANT NOTE: This section needs rework. Documentation is inconsistent with [gpio_control](https://github.com/MiczFlor/RPi-Jukebox-RFID/tree/develop/components/gpio_control).**

# Phoniebox status (on or off) is indicated by an led
_Note Before we start_: Let's remember a Phoniebox rule: Just plug and play using USB, no soldering iron needed.
One might take soldering or GPIO work into account to have the power status of the Phoniebox shown by an led.

The status LED is supported out of the box, but it has to be configured and connected to the Raspberry Pi in order to work. The configuration and connection is explained below.
Before starting, please read the functionality that this LED will provide:

# Status led features and behavior
* Lighting up when the Phoniebox is fully bootet and ready to respond to card requests
* LED switches off after complete shutdown when the shutdown is initiated by GPIO shutdown. The Phoniebox is then ready to be switched off by the main switch or can be disconnected from power supply which turns it off more gracefully.

# Configuring status LED

Follow the [gpio control configuration](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Using-GPIO-hardware-buttons#use-gpio-in-phoniebox) and add the `[StatusLED]` section of the [sample LED configuration file](https://github.com/MiczFlor/RPi-Jukebox-RFID/blob/develop/components/gpio_control/example_configs/gpio_settings_status_led.ini) to your GPIO configuration file.
Change the GPIO number if needed.

# Connecting the Status led
As mentioned in the [flexible hardware layout](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Hardware-Pinout-Overview#flexible-pinout) the status LED has to be connected to GPIO 12 (which is pin 32). Pin numbering and positions on the Raspberry Pi can be found in the [description of the GPIO hardware buttons](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Using-GPIO-hardware-buttons#pin-numbering-on-the-rpi).

This pin is already configured as output by the configuration of the status LED. As documented at the [Raspberry Pi GPIO documentation](https://www.raspberrypi.org/documentation/usage/gpio/) this pin outputs 3.3 Volt. So you should pick an  led based on that together with a matching resistor and cables.

If you don't know how to chose this hardware below is a working combination listed:   
[Example led and power button combination](https://www.reichelt.de/drucktaster-0-2a-60vdc-1x-ein-beleuchtet-gn-t-9146-gn-p44434.html?)   
[Example resistor (matched the mentioned led and button combination on the RPi GPIO)](https://www.reichelt.de/duennschichtwiderstand-axial-0-6-w-75-ohm-1-vi-mbb02070c7509-p233774.html?)   
[Example cable](https://www.reichelt.de/entwicklerboards-steckbrueckenkabel-20-pole-m-m-f-f-f-m-25-debo-kabelset-p161046.html?)

The following illustration shows the full connection:   
`GPIO 12 (pin 32) => cable => resistor => led+ connector => led itself => led- connector => cable => ground pin (any free ground pin)`

The example cables can be connected without soldering. This connection is not bullet proof but does the job. The resistor can be soldered to the led+ connector and a cable can be plugged on the resistor and directly. (Soldering is possible but is not necessary)

Status led development (pull request): https://github.com/MiczFlor/RPi-Jukebox-RFID/pull/387
