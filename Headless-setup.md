# Prerequisites to Phoniebox installation when running headless
Setting up your Phoniebox without a monitor or keyboard attached is quite easy.

`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE

network={
    ssid="FRITZ!Box 7560 D&B"
    psk="33954094256147982600"
}`