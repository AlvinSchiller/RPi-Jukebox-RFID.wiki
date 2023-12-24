Welcome to the Phoniebox V2.x Wiki

Phoniebox is a contactless jukebox for the Raspberry Pi, playing audio files, playlists, podcasts, web streams and spotify triggered by RFID cards. All plug and play via USB, no soldering iron needed. Update: if you must, it now also features a howto for adding GPIO buttons controls.

**On the right you see the list of available documentation.**

This wiki is in the making. I plan to move all the documentation and community contributions for third party solutions (like soundcards, special RFID reader, AirPlay, Bluetooth, etc.) to the wiki.

If you want to help working on the wiki, you are more than welcome to do so :)

All the best, Micz

> [!IMPORTANT] 
> The Phoniebox software V2.x wiki pages have been mostly created for buster or earlier. As this should not be a problem in general, some instructions may not work out of the box on newer Raspberry Pi OS versions.
> If you encounter problems please head to the [issue](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues) or [discussion](https://github.com/MiczFlor/RPi-Jukebox-RFID/discussions) section.

---

## Phoniebox Gallery

Every Phoniebox is an individual! This is one of the most inspiring and gratifying experiences: Phoniebox is about Open Source *AND* Open Design. [Share your design here](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/5) and view the [Phoniebox Gallery here](GALLERY).

|  |  |   |   |   |   |
| --- | --- | --- | --- | --- | --- |
| ![Caption](img/gallery/Steph-20171215_h90-01.jpg "Caption") | ![Caption](img/gallery/Elsa-20171210_h90-01.jpg "Caption") | ![Caption](img/gallery/Geliras-20171228-Jukebox-01-h90.jpg "Caption") | ![Caption](img/gallery/UlliH-20171210_h90-01.jpg "Caption") | ![Caption](img/gallery/KingKahn-20180101-Jukebox-01-h90.jpg "Caption") | ![Caption](img/gallery/hailogugo-20171222-h90-01.jpg "Caption") | 

**See more innovation, upcycling and creativity in the [Phoniebox Gallery](GALLERY) or visit and share the project's homepage at [phoniebox.de](https://phoniebox.de/). There is also an [english Phoniebox page](https://phoniebox.de/index-en.html).**

## Reporting bugs

To make maintenance easier for everyone, please run the following script 
and post the results when reporting a bug.
(Note: the results contain some personal information like IP or SSID.
You might want to erase some of it before sharing with the bug report.)
~~~
/home/pi/RPi-Jukebox-RFID/scripts/helperscripts/Analytics_AfterInstallScript.sh 
~~~
Just copy this line and paste it into your terminal on the pi.
