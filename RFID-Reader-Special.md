# Special RFID reader connections

The readers which were discussed in the forums are:

* [RFIO-RC522](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/11#issuecomment-378751936)
* [RC522](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/11#issuecomment-411888869)
* [RDM6300](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/11#issuecomment-419928144)
* Many of the discussions are [based on @keinkurt 's work](https://github.com/keinkurt/RPi-Jukebox-RFID/tree/MFRC255/scripts)
* [PCSCD](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/533) With some simple edits PCSCD-compatible Readers can be adressed too. If you have one of them: Test it out and give feedback.

**WARNING: some RFID readers (like the REINER SCT cyberJack RFID) do not work. The USB device must be detected as a HID (i.e. Keyboard). Which is not the case with Reiner SCT readers. [Read this thread for more information](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/488).**

Because the "one py script fits all" resulted in many USB devices NOT to work anymore, I got careful.

If you are using a non-USB card, you need to use the experimental version of `scripts/Reader.py` which is called `scripts/Reader.py.experimental`.
~~~
cp /home/pi/RPi-Jukebox-RFID/scripts/Reader.py.experimental /home/pi/RPi-Jukebox-RFID/scripts/Reader.py
~~~
**NOTE: if you `git pull` this file will be overwritten. You need to execute the above lines after git pull.**

After you copied the `Reader.py.experimental` over `Reader.py` you have to manually register your Non-USB device:

`python /home/pi/RPi-Jukebox-RFID/scripts/RegisterDevice.py`

Because you are using a non USB reader and know how to use a soldering iron, I will keep this doc raw for the time being. Feel free to edit the wiki and add more information.

## CPU utilization. Fixes [#275](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/275). (2018-11-25)

Based on @keinkurt 's integration work and @varac 's comment on the issue the pi-rc522 library was integrated. Docs on prerequisites and hardware setup for this are found here: https://github.com/ondryaso/pi-rc522 and here [hardware pinout](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Hardware-Pinout-Overview#hardware-with-fixed-pin-assignment)
The problem with MFRC522 is that it will constantly poll for new cards in an infinite loop and therefore leaving little CPU time to the actual playback. On a Pi zero and using the already resource-intensive mopidy-spotify extension this was a showstopper for me. Using pi-rc522 the CPU load of daemon-rfid-reader.py was decreased to < 5%. Pi-rc522 uses an extra IRQ pin to make the process block until a new card is actually found.
