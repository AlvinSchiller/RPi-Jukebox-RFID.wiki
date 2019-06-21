

[see original thread in the forum](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/549)

I tried my luck with a WM8960 Hi-Fi Sound Card. Unfortunately the sound doesn't work anymore after installing RPi-Jukebox.

When the raspi is booting up, it does work like a charm, but not when the Website is online. There is no Sound on the speaker.

* User Manual: https://www.waveshare.com/wiki/WM8960_Audio_HAT
* Install Driver / Test Sound (working)
* Sound not working (startup sound works, so MPD settings must be wrong?)

More: http://www.raspberrypirobotics.com/setting-up-the-seeed-studio-respeaker-2-mics-pi-hat/

My solutions so far, I changed the following lines on “gpio-buttons.py”

sudo nano /home/pi/RPi-Jukebox-RFID/scripts/gpio-buttons.py

~~~
#shut = Button(3, hold_time=2)
#vol0 = Button(13,pull_up=True)
#volU = Button(16,pull_up=True,hold_time=0.3,hold_repeat=True)
#volD = Button(19,pull_up=True,hold_time=0.3,hold_repeat=True)
#next = Button(26,pull_up=True)
#prev = Button(20,pull_up=True)
#halt = Button(21,pull_up=True)
#reco = Button(6, pull_up=True) # Choose GPIO to fit your hardware
#play = Button(12,pull_up=True) # Choose GPIO to fit your hardware
~~~

On the installation, I used AUDIOiFace="playback".

Now it is playing and hear the music as well.
