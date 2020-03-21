### `hifiberry DAC+` soundcard details

Read [Hifiberry info on volume control](https://support.hifiberry.com/hc/en-us/articles/205377202-Adding-software-volume-control) for details.

According to the upper guide you need to configure the _/etc/mpd.conf_ file. And especially the _audio_output_ section needs some updating:
~~~
audio_output {
        enabled         "yes"
        type            "alsa"
        name            "HiFiBerry DAC+ Lite"
        device          "hifiberry"
        auto_resample   "no"
        auto_channels   "no"
        auto_format     "no"
        dop             "no"
}
~~~

What the guide does not say is, that in the audio_output section, there are several deviced preconfigured but commented out.
Amongst others, the first default device is
~~~
audio_output {
        type               "alsa"
        name            "My ALSA Device"
}
~~~
These four lines must not be commented out but active (in addition to the hifiberry entries).

Also there is a conflict between the default GPIO button layout and an the hifiberry. Edit `RPi-Jukebox-RFID/scripts/gpio-buttons.py` and change PIN 19 and 21 to e.g. 23 and 17.

## HiFiBerry with hardware soldering

Taken from [https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/460](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/460)

Using the RC-522 reader or other hardware with a hifiberry board, one has to solder the RC-522 to the hihiberry board (as that one directly covers up all the pins of the raspberry when but together). Here are some tips on how to solder the additional cables to the hifiberry board.

Make a matching "Connector"-pHAT to fit on top of the hifiberry, if you don't want to solder on to the hifiberry.

![matching "Connector"-pHAT to fit on top of the hifiberry](img/hifiberry-rc522-01-02.jpg)
![matching "Connector"-pHAT to fit on top of the hifiberry](img/hifiberry-rc522-03.jpg)
![matching "Connector"-pHAT to fit on top of the hifiberry](img/hifiberry-rc522-04.jpg)
