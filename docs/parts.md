# Parts list

Order from **Switch Electronics** and **SB Components**. The stock column records what the UK retailer listings showed when checked on **15 December 2026**. Quantities are for one tester. Confirm availability before ordering, especially for low-stock items.

## Switch Electronics

| Qty | Part | Supplier | Specification | Retailer stock when checked |
| ---: | --- | --- | --- | --- |
| 2 | [LM386 amplifier module](https://www.switchelectronics.co.uk/products/lm386-audio-amplifier-board-200-gain-amplifier-module-power) | Switch Electronics | SKU 483177. Preassembled, 4–12 V DC, with an input trim, input/power header and a speaker output screw terminal. | In stock |
| 1 | [830-point solderless breadboard](https://www.switchelectronics.co.uk/products/830-point-solderless-pcb-breadboard) | Switch Electronics | SKU 308002. Approximately 165 × 55 mm. The longer board leaves room for the speaker and LED beside the raised bridge. | In stock |
| 1 | [5 mm diffused red LED](https://www.switchelectronics.co.uk/products/red-5mm-led-diffused-lens-350mcd-60) | Switch Electronics | Through-hole, 60° lens. Keep the same LED type across builds. | In stock |
| 1 | [1N4148 protection diode](https://www.switchelectronics.co.uk/products/1n4148-signal-diode-100v) | Switch Electronics | Through-hole DO-35. The stripe marks the cathode. [Vishay electrical ratings](https://www.vishay.com/docs/81857/1n4148.pdf) | In stock |
| 1 | [100 Ω resistor](https://www.switchelectronics.co.uk/products/100r-0-25w-carbon-film-resistor-5-pack-of-100) | Switch Electronics | Axial, ¼ W, 5%. Sold in a pack. Measure the fitted resistance when setting LED current. | In stock |
| 1 pack | [Female-to-male jumper leads](https://www.switchelectronics.co.uk/products/40pcs-dupont-male-to-female-10cm-jumper-wire-connectors) | Switch Electronics | 2.54 mm, 10 cm. Use the female ends on the amplifier headers and the male ends in the breadboard. | In stock |
| 1 pack | [Pre-stripped solid jumper wires](https://www.switchelectronics.co.uk/products/140pc-jumper-wire-kit) | Switch Electronics | 22 AWG. Use suitable lengths for screw-terminal-to-breadboard connections and any rail bridges. Existing 22 AWG solid-core hook-up wire also works. | In stock |

## SB Components

| Qty | Part | Supplier | Specification | Retailer stock when checked |
| ---: | --- | --- | --- | --- |
| 1 | [USB-C PD board](https://shop.sb-components.co.uk/products/adafruit-usb-type-c-power-delivery-dummy-i2c-switchable-husb238-stemma-qt-qwiic) | SB Components | Adafruit 5991. Fitted screw terminals and selectors. With power disconnected, turn on **only the 9 V switch**. | In stock |
| 1 | [3.5 mm stereo screw-terminal plug](https://shop.sb-components.co.uk/products/3-5mm-1-8-stereo-audio-plug-terminal-block) | SB Components | Three contacts for left, right and ground. | In stock |
| 1 | [Compact prewired speaker](https://shop.sb-components.co.uk/products/mini-oval-speaker-8-ohm-1-watt) | SB Components | Adafruit 3923, **8 Ω, 1 W**, 30 × 20 × 5 mm. Leave room at one breadboard end. Remove its connector to clamp the two wires into the Sound module. [Manufacturer specifications](https://www.adafruit.com/product/3923) | Low stock |

## Supply and mounting

Supply a USB-C PD charger or power bank that lists fixed **9 V at 1 A or more**. If it has a detachable lead, supply a USB-C-to-USB-C PD cable rated for 9 V or higher. The [Raspberry Pi 27 W USB-C supply](https://www.raspberrypi.com/products/27w-power-supply/?variant=27w-power-supply-uk-white) is an example with a captive cable and a documented 9 V profile. [USB-C setup](usb-power.md)

Use a nonconductive base and a rigid insulating strip supported from the base to form the raised bridge. Use insulating PCB standoffs or adhesive pads to secure the modules, and a small piece of removable double-sided foam tape to secure the speaker. Bring a small screwdriver, wire cutters, wire strippers and a multimeter. The [commissioning guide](commissioning.md) lists the equipment for electrical and timing measurements.
