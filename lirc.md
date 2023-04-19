# lirc - sending IR codes

To send IR codes, you need to have lirc installed and give lirc the remote
config.

Install lirc:

```shell
sudo apt install lirc
```

Copy the remote config to lirc, from the repo root:

```shell
sudo cp ./dist/ac-remote.lircd.conf /etc/lirc/lircd.conf.d/
```

Next you need to configure the raspberry pi to enable sending IR codes. Open
up `/boot/config.txt` in your favorite editor and find the following lines:

```text
# Uncomment this to enable infrared communication.
#dtoverlay=gpio-ir,gpio_pin=17
#dtoverlay=gpio-ir-tx,gpio_pin=18
```

Uncomment the `tx` line (we don't need to receive) and make sure the correct
GPIO pin is configured. According to my [schematic][schematic], that's GPIO 
pin 17 for me.

[schematic]:https://github.com/prplecake/remote-ac-controller/wiki/Schematic

**Note:** The GPIO pin number is not the pin location on the Pi.

Next, we need to update lirc's config. Open up `/etc/lirc/lirc_options.conf`,
and change the `driver` and `device` keys to the following:

```text
driver          = default
device          = auto
```

Reboot your Pi, and you should be able to send IR codes from
remote-ac-controller!
