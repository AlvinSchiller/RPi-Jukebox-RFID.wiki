# Introduction
Splitti wrote a (german) blog post about synchronising Phonieboxes in a local network. You can find [the blog post here](https://splittscheid.de/phonieboxen-syncen/).

This feature is integrated since version 2.5 via PR https://github.com/MiczFlor/RPi-Jukebox-RFID/pull/1978.
It was inspired by Splitti's post and also is this manual, although the implementation is a little different (e.g. no synchronisation of the  'playlists' folder)


To synchronise one to many Phonieboxes from a host in the local network (like a NAS, Main Phoniebox, etc) the component "synchronisation/sync-shared" can be used.
Please check [sync-shared README](https://github.com/MiczFlor/RPi-Jukebox-RFID/blob/develop/components/synchronisation/sync-shared/README.md) for installation and configuration.


## Accessing the host from the Phoniebox
### Mounted Share
Add a mounted folder of the network share to access files to sync.

Replace _SHARENAME_, _IP_OR_HOSTNAME_, _FILESYSTEM_PATH_ON_HOST_, _USER_ and _PASSWORD_

```
sudo mkdir /mnt/<SHARENAME>
sudo nano /etc/fstab
//<IP_OR_FQDN>/<FILESYSTEM_PATH_ON_HOST> /mnt/<SHARENAME< cifs username=<USER>,password=<PASSWORD>,iocharset=utf8,uid=pi,gid=pi,file_mode=0770,dir_mode=0770,vers=3.1.1,nofail,noauto,x-systemd.automount
```

Make sure the files on remote are accessable for _USER_!

### SSH (key-based authentication)
Create a ssh keypair (confirm prompts if not other settings wanted)
```
ssh-keygen -t rsa
```

Copy the file '~/.ssh/id_rsa.pub' to the host and connect to the host via ssh as _USER_.
Navigate to the file location and add the key
```
cat id_rsa.pub >>~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
```

Now try to connect from the Phoniebox to the host as _USER_ without password (:PORT only needed if not 22)
```
ssh <USER>@<IP_OR_FQDN>:<PORT>
```

Make sure the files on remote are accessable for _USER_!

