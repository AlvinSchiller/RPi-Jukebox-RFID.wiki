## Intro
Before I found this project I had found another project where PAM8403 was used as amplifier for the speakers.
When I put everything together and in my room it was very quiet I heard a little noise coming from speakers even system was shutdown and in Firmware halt. This is because the 5V PIN has even power while raspberry pi is in halt and in this case the the amplifier will not be switched off.

## Build PAM8403 shutdown (hardware)
![This pictures show how to wire it.](img/PAM8403_Wiring.jpg)

The PAM8403 has 16 pins. It seems that not all PCBs has the same layout but the pins of the chip are the same. See the Pin above the 4 in PAM8403. It is called PIN 12. This pin is connected on the most boards directly to the 5V input of the board to always enable this chip. The connection between 5V and PIN 12 was cut at the red mark shown in the picture. I used a scalpel for cutting and a multimeter for continuity testing (Durchgangsprüfung) between PIN12 and 5V. If there is still a connection between **P12 and 5V you maybe damage your GPIO Port used for enabling/disabling later the amplifier**.

From upper picture you see that you need to connect the PIN12 to ground to pullup the pin and connect the PIN12 to one GPIO Port. I first soldered the resistor to pin 12, then attached before the resistor the Y connection to the GPIO port and soldered the other end of the register to GND. See pciture how I had done this.
My cabling doesn't look good but it just works.

![How I build this](img/PAM8403_shutdownpin.jpg)

I connected the PIN12 of PAM8403 board to GPIO23 (PIN16) of the Raspberry PI. Now the amplifier is active when this GPIO is sending a signal to amplifier. If you want to to use another pin you need to change the script in the next section. Please consult the [pin out](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Hardware-Pinout-Overview) to find available pins for your project. 

## Setting up the software
We need to run [GPIO Zero](https://gpiozero.readthedocs.io/en/stable/), a simple interface to GPIO devices with Raspberry Pi. GPIO Zero is installed by default in Raspbian Jessie. To install see the [installing](https://gpiozero.readthedocs.io/en/stable/installing.html) chapter on their site. Better safe than sorry, so lets install the packages on our machine:
~~~
$ sudo apt-get install python3-gpiozero python-gpiozero
~~~
Copy the service file to the systemd folder:
~~~
sudo cp /home/pi/RPi-Jukebox-RFID/misc/sampleconfigs/phoniebox-activate-amplifier.service.stretch-default.sample /etc/systemd/system/phoniebox-activate-amplifier.service
~~~
Now systemd has to be notified that there are new service files:
~~~
sudo systemctl daemon-reload
~~~
Enable this service:
~~~
sudo systemctl enable phoniebox-activate-amplifier
~~~
Start this service:
~~~
sudo systemctl start phoniebox-activate-amplifier
~~~