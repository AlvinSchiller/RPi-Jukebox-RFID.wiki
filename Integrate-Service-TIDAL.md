
## How to integrate the music streaming platform TIDAL 

(This HOWTO was copied from [a comment](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/1815#issuecomment-1145297487) by [usre rmk-ch](https://github.com/rmk-ch).)

Create a premium account with [TIDAL](https://tidal.com). The look and feel is almost the same as with spotify and works for all of my setups (Sonos integration, android cell phone incl. offline mode and locally on a Windows PC). Moreover, I was able to move my playlists and favorites from Spotify over to Tidal using [this service](https://tidal.com/import-playlist). On the Phoniebox you need to do the following steps:

1. Install [mopidy-tidal](https://github.com/tehkillerbee/mopidy-tidal) according to the Readme. Follow the procedures to for [configuration](https://github.com/tehkillerbee/mopidy-tidal) and [Oauth authentification](https://github.com/tehkillerbee/mopidy-tidal) (see log files for link and authentificate). 
2. In the Phoniebox webinterface go to Iris (by clicking "Spotify" in the top menu)
3. You can search for whatever album/playlist you would like to link to an RFID card. Tidal streams should be coming up then! Copy that URL (something like tidal:album:163359476). (Note the link must come from the Iris webinterface, not from the Tidal app!)
4. Link the card to that URL in the Phoniebox webinterface as you would have done previously with any spotify album/playlist. Create a new folder with a specific name and select "Spotify" as stream type (this is important!).
5. Done. This should work then. Check the log files of mopidy if you experience issues (`journalctl -u mopidy`)
