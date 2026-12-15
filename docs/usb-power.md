# USB-C power

Supply the unit with a **USB-C Power Delivery (PD) charger or power bank that offers fixed 9 V at 1 A or more**. The charger is supplied by the builder. If it uses a detachable lead, use a USB-C-to-USB-C PD cable rated for at least 9 V. The laptop's 3.5 mm jack carries both stimulus channels.

![USB-C PD charger to Adafruit 5991 power board and the shared 9 V amplifier rails](usb-power.svg)

A USB-C laptop port can serve as the supply if it explicitly supports sourcing the required 9 V PD profile. Many ports offer 5 V as a source. [USB power and PD](https://developerhelp.microchip.com/xwiki/bin/view/applications/usb/power-delivery/)

1. Use the **Adafruit 5991 switchable HUSB238 board** with its fitted output screw terminals. With USB unplugged, set **only the 9 V switch to ON**. With all switches off, this board can request the charger's highest voltage, up to 20 V. [Adafruit switch settings and output terminals](https://learn.adafruit.com/adafruit-usb-type-c-power-delivery-switchable-breakout/pinouts)
2. With the amplifiers disconnected, plug in the charger. Measure across the board's `+` and `−` output screws and check for approximately **+9 V** with the positive probe on `+`. Check the switch setting and charger profile if the reading differs.
3. Unplug USB power. Connect the board's `+` screw terminal to the breadboard's 9 V rail and its `−` screw terminal to common ground. Both rails feed both amplifier modules.
4. During [commissioning](commissioning.md), check the rail while the largest intended sound and light bursts play together. Check supply capacity and wiring if the voltage drops substantially or resets. Recheck output levels, isolation and timing after changing the supply.
