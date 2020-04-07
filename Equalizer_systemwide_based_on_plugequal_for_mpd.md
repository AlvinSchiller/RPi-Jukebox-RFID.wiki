
# A Systemwide Equalizer based on plugequal for mpd

[See original contribution in the issue thread #862](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/862)

It would be a good thing to be able to do some equalizer Settings for the diversity of Loudspeakers to improve Soundquality

Based on
[https://wiki.debianforum.de/Erweiterte_ALSA-Funktionen](https://wiki.debianforum.de/Erweiterte_ALSA-Funktionen) 

I've changed the /etc/mpd.conf 

```# An example of an ALSA output:
#
audio_output {
        type            "alsa"
        name            "My ALSA Device"
#       device          "hw:1,0"        # optional
        device          "plug:plugequal"
        mixer_type      "software"      # optional
#       mixer_device    "default"       # optional
        mixer_device    "hw:1,0"
        mixer_control   "PCM"           # optional
#       mixer_index     "0"             # optional
}
```

**mixer_type** needs to be set to `software` in the mpd.conf.

and added the /etc/asound.conf

```
ctl.equal {
  type equal;
  controls "/home/pi/.alsaequal.bin"
}
pcm.plugequal {
  type equal;
  slave.pcm "plughw:1,0";
  controls "/home/pi/.alsaequal.bin"
}
  pcm.equal {
  type plug;
  slave.pcm plugequal;
}
```

## Further information that might help

Audio with my attempt is acutally working on Terminal, however I havent figured out to get the general loudness working.
However with my basic attempt the loudness is greyed out in the Website...

Hello everyone, I've got it working! See the following Forum for information.
[https://forum-raspberrypi.de/forum/thread/46718-equalizer-fuer-die-phoniebox/?postID=421069#post421305](https://forum-raspberrypi.de/forum/thread/46718-equalizer-fuer-die-phoniebox/?postID=421069#post421305)



