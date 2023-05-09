> **Attention:** this Howto is outdated and needs to be adapted to the current [GPIO control](https://github.com/MiczFlor/RPi-Jukebox-RFID/tree/develop/components/gpio_control) implementation. See also https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/1221 and https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/1268

You can assign playlists to individual GPIO buttons. In simple words: a function is assigned to a button. And the function calls the script `rfid_trigger_play.sh` with a specific card ID (which is set in the code, i.e. hard coded).

The following example is code added to `gpio-buttons.py` and assigns three playlists to three buttons:

~~~
def def_raab():
    check_call("./scripts/rfid_trigger_play.sh --cardid=0005238085", shell=True)
def def_fsam():
    check_call("./scripts/rfid_trigger_play.sh --cardid=0005222302", shell=True)
def def_bobo():
    check_call("./scripts/rfid_trigger_play.sh --cardid=0005256911", shell=True)

raab = Button(17,pull_up=True)
fsam = Button(27,pull_up=True)
bobo = Button(22,pull_up=True)

raab.when_pressed = def_raab
fsam.when_pressed = def_fsam
bobo.when_pressed = def_bobo
~~~

Please consult the [pin out](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Hardware-Pinout-Overview) to find available pins for your project.