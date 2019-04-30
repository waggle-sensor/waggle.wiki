# Customizing and Testing AoT Modem Configuration

In this guide, we assume that you're running an Ubuntu based Linux system. We use [wvdial](https://github.com/wlach/wvdial) to manage our modem connection.

## Installing wvdial

```sh
sudo apt-get update
sudo apt-get install wvdial
```

## Template Config

This is a template of the configuration we use on our AoT Chicago nodes. This file
is located at `/etc/wvdial.conf`.

```txt
[Dialer Defaults]
Init1 = ATZ
Init2 = ??? Need config for your ???                        <- Please fill out
Init3 = ??? local network ???                               <- Please fill out
Check Def Route = yes
Phone = *99#
Idle Seconds = 0
Modem Type = Analog Modem
Stupid Mode = no
Baud = 57600
New PPPD = yes
Dial Attempts = 2
Abort on Busy = on
Modem = *** provide modem device (ex. /dev/ttyACM1) ***     <- Please fill out
ISDN = 0
Username = ???                                              <- Please fill out
Password = ???                                              <- Please fill out
Carrier Check = yes
Auto Reconnect = yes
```

## Testing the Configuration

After saving the configuration to `/etc/wvdial.conf`, please run:

```sh
wvdial
```

It will take a moment, but should indicate that it has received an IP address.
