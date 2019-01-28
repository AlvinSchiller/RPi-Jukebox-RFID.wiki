
Instead of arcade push buttons, you can install [capacitive touch sensors type ttp223](https://amzn.to/2Vc4ntx).

## Increase and decrease volume

While these work like other buttons, there is one edit you need to do when [using the `gpio-button.py` script to change the volume with touch sensors](https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/456). If you use the script out of the box: after a touch, the volume decreases continuously to 0. If you set the volume to 100 in the web app, this process repeats itself. An ordinary push button makes everything right on the same pin.

The original lines:
~~~
volU = Button(5,pull_up=True,hold_time=0.3,hold_repeat=True)
volD = Button(6,pull_up=True,hold_time=0.3,hold_repeat=True)
~~~

Need to be edited to read:
~~~
volU = Button(5,pull_up=True,hold_time=0.3)
volD = Button(6,pull_up=True,hold_time=0.3)
~~~