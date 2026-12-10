# awelc

Command-line control of the Alienware **AW-ELC** case lighting controller
(USB `187c:0550`) on Linux. Verified on an Aurora R16 (controller firmware
1.1.9, platform `0x0810`, 71 zones) running Debian 13.

Single Python 3 file, standard library only.

## Install

```sh
sudo install -m 0644 70-alienware-elc.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger --action=change /sys/class/hidraw/hidraw*
```

The rule tags the controller `uaccess`, so the user logged in at the desktop
can open it without `sudo`.

## Use

```sh
./awelc info                              # firmware, platform, zone count
./awelc color ff0000                      # all zones red
./awelc color orange --area ring          # names: red green blue yellow cyan
                                          #   magenta white orange purple pink
./awelc color 00ff00 --zone 0 --zone 1    # only zones 0 and 1
./awelc color ff0000 --area ring          # named area: ring, button, fan (repeatable)
./awelc color ff00ff --save               # all zones, and store as power-on default
./awelc brightness 30                     # 0-100, all zones
./awelc brightness 10 --area ring         # one area (repeatable)
./awelc off                               # brightness 0
./awelc off --area fan                    # one area off (repeatable)
./awelc --debug ...                       # log every packet sent and received
```

Colour and brightness are separate settings in the controller, and it cannot
report the current brightness. `color` therefore sets the zones it changes to
100% brightness, so a colour set after `off` is visible. To keep zones dimmed,
run `brightness` again after `color`.

`--save` replaces the controller's stored power-on lighting (the factory
default is blue: `./awelc color 0000ff --save` to go back to it). The
controller acknowledges every save command, but the colour at power-on has
not yet been checked across a reboot.

## Aurora R16 zone map

The controller reports 71 zones (0-70). Found by lighting zones and looking
at the case:

| Area | Zones |
|---|---|
| `ring` (front light ring) | 0-59 |
| `button` (power button, three LEDs behind one diffuser) | 63, 64, 65 |
| `fan` | 68 |
| nothing visible | 60-62, 66, 67, 69, 70 |

The ring's zone order is not one continuous run around the loop. `--area`
is refused on other platforms, since the controller's USB ID is shared
across models.

## Protocol notes

Each command is a 33-byte HID output report (no report ID) starting
`03 <command>`. The tool writes it to `/dev/hidrawN` with a leading `00`
and reads the reply with `HIDIOCGINPUT`.

| Command | Bytes | Used for |
|---|---|---|
| `0x20` report | `03 20 <sub>` | `00` firmware, `02` config (platform, zone count) |
| `0x27` set colour | `03 27 R G B nH nL id...` | live colour (up to 25 zones per packet) |
| `0x26` dim | `03 26 <100-brightness> nH nL id...` | brightness |
| `0x21` / `0x23` / `0x24` | user animation, select zones, add action | `--save` into slot `0x0061` |

On this firmware the live "user animation" sequence used by OpenRGB and
alien-tools (`0x21` new/finish-play on slot `0xFFFF`) is acknowledged but
does not change the lights; `0x27` does. The kernel `alienware-wmi`
`rgb_zones` interface also has no effect on the R16.
