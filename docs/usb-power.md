# USB power versions

Both versions feed **+9 V and ground** to the same two LM386 modules. The laptop's 3.5 mm jack supplies the left and right stimulus signals. Use one power version per build, or disconnect one before trying the other.

![Two power options feeding the same 9 V and ground rails. The USB-A version uses a fixed-output boost cable and the USB-C version uses a 9 V Power Delivery board.](usb-power.svg)

| Version | Power source | Hardware on the box |
| --- | --- | --- |
| **USB-A** | 5 V USB-A charging output rated at least 2 A, such as a wall charger or power bank | Captive USB-A cable with a fixed 5 V-to-9 V boost converter |
| **USB-C** | USB-C PD charger or power bank that explicitly offers a fixed 9 V output rated at least 1 A | USB-C receptacle on a 9 V PD board |

Use the listed charging supply as the reference for each build. A typical laptop USB-A data port has no guarantee of the current required by the power-only boost cable. For the USB-C version, check whether the proposed port can **source 9 V PD**. A USB-C connector can supply 5 V without offering a 9 V profile. [USB power and PD](https://developerhelp.microchip.com/xwiki/bin/view/applications/usb/power-delivery/) · [Boost-cable input current measurements](https://www.adafruit.com/product/2777)

## USB-A with the fixed 9 V boost cable

1. Use the **9 V Adafruit 2777**. Unplug it and remove only the low-voltage DC barrel plug at its **output** end. Leave the USB-A plug and converter housing intact.
2. Strip and separate the two output conductors. Clamp them in separate insulated terminals. Use short solid-core leads from those terminals to the breadboard. Make sure any braided return strands are secured and insulated.
3. With the amplifiers disconnected, plug the converter into the 5 V charging source. Measure between the output terminals to identify +9 V and ground. Mark the wires based on the measurement.
4. Unplug USB power. Connect the marked +9 V wire to the 9 V rail and the other wire to common ground. Secure the captive cable with strain relief. [2777 specifications](https://www.adafruit.com/product/2777)

## USB-C with the 9 V PD board

1. Use the **Adafruit 5991 switchable HUSB238 board** with its fitted output screw terminals. With USB unplugged, set **only the 9 V switch to ON**. Recheck the switch labels. With all switches off, this board can request the charger's highest voltage, up to 20 V.
2. With the amplifiers disconnected, connect the board to the compatible PD charger using its captive USB-C lead or a PD-rated USB-C-to-USB-C cable. Measure across the board's `+` and `−` screw terminals and confirm approximately +9 V with the positive probe on `+`. Check the charger's supported profiles if the reading differs.
3. Unplug USB power. Connect the board's `+` screw terminal to the 9 V rail and its `−` screw terminal to common ground. Secure the board and keep the 9 V switch setting fixed. [5991 switch settings and output terminals](https://learn.adafruit.com/adafruit-usb-type-c-power-delivery-switchable-breakout/pinouts)

## Check under load

With both outputs connected, verify the rail with the largest intended sound and light bursts playing together. If the supply voltage drops substantially or resets, check the source rating and wiring before proceeding. Check for audible noise or a visible cue on the inactive output in the one-channel tests. Recheck levels and physical timing after changing the charger, converter or power bank. [Commissioning procedure](commissioning.md)
