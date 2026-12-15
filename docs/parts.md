# Parts list

Quantities are for one solderless unit. Use the common parts with one of the two USB power options below. The links give example UK listings. Check stock and pack sizes before ordering.

## Common parts

| Qty | Part | Specification | Example source |
| ---: | --- | --- | --- |
| 2 | Mono amplifier modules | TechnoFix ModLM386, preassembled, 4–12 V DC, adjustable input level. Fitted input and power pin header and two-way speaker screw terminal. | [TechnoFix ModLM386](https://shop.technofix.uk/lm386-mini-audio-amplifier-module-4-12vdc-500mw) |
| 1 | Laptop audio plug | 3.5 mm stereo TRS male plug with three screw terminals. Tip is left, ring is right, sleeve is common. | [The Pi Hut 103737](https://thepihut.com/products/3-5mm-1-8-stereo-audio-plug-terminal-block) |
| 1 | Passive speaker | 8 Ω, rated at least 0.5 W. The 1 W enclosed example has a factory lead. Cut its plug off and strip the wire ends for the amplifier’s screw terminals. | [SB Components ADA5986](https://shop.sb-components.co.uk/collections/brand-store/products/mono-enclosed-speaker-1w-8-ohm) |
| 1 | Red LED | Kingbright WP7113ID or equivalent diffused through-hole red LED with documented forward-current rating. WP7113ID forward voltage is typically 1.9 V at 10 mA. | [DigiKey WP7113ID](https://www.digikey.co.uk/en/products/detail/kingbright/WP7113ID/1747663) · [Kingbright datasheet](https://www.kingbrightusa.com/images/catalog/SPEC/WP7113ID.pdf) |
| 1 | Reverse-protection diode | Axial 1N4148 in DO-35. The stripe marks the cathode. | [DigiKey 1N4148-TAP](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/1N4148-TAP/3104053) · [Vishay datasheet](https://www.vishay.com/docs/81857/1n4148.pdf) |
| 1 | LED current-limiting resistor | 100 Ω, ¼ W, 1%, axial metal film. An optional 39 Ω, ¼ W, 1% resistor can be fitted after checking current at the operating setting. | [Bitsbox 100 Ω, MR25100R](https://www.bitsboxuk.com/index.php?cPath=83_88&main_page=product_info&products_id=546) · [Bitsbox 39 Ω, MR2539R](https://www.bitsboxuk.com/index.php?cPath=83_88&main_page=product_info&products_id=538) |
| 1 | Solderless breadboard | 400 tie points, with power rails. | [Switch Electronics 308001](https://www.switchelectronics.co.uk/products/400-point-solderless-pcb-breadboard) |
| 1 pack | Female-to-male jumper leads | 2.54 mm. The female end plugs onto an amplifier's male input or power pin. The male end plugs into the breadboard. Allow at least three leads per module. | [The Pi Hut 102872](https://thepihut.com/products/premium-female-male-extension-jumper-wires-20-x-3) |
| Optional, 1 pack | Male-to-male jumper leads | 2.54 mm. Both ends plug into the breadboard, for example to bridge a break in a power rail. Short lengths of the solid-core wire below also work. | [The Pi Hut 104099](https://thepihut.com/products/premium-male-male-jumper-wires-20-x-3-75mm) |
| About 0.5 m | Hook-up wire | Insulated 22 AWG solid-core wire for links between screw terminals and the breadboard. Strip both ends. Use colour or labels to distinguish power, ground and the two signals. | [DigiKey Adafruit 288](https://www.digikey.co.uk/en/products/detail/adafruit-industries-llc/288/6226987) |

## USB-A power

| Qty | Part | Specification | Example source |
| ---: | --- | --- | --- |
| 1 | USB-A boost cable | Adafruit 2777, fixed 5 V input to nominal 9 V DC output. Remove the DC output plug with the cable unplugged. | [SB Components A2777](https://shop.sb-components.co.uk/collections/best-selling-collection/products/usb-to-2-1mm-dc-booster-cable-9v) · [Adafruit specifications](https://www.adafruit.com/product/2777) |
| 1 | USB-A charger or power bank | Use an external USB-A charging port rated for regulated 5 V DC at 2 A or more. | [The Pi Hut ANSMANN 5 V, 2.4 A charger](https://thepihut.com/collections/maker-store/products/dual-usb-charger-uk-plug) |
| 1 two-pole strip | Insulated screw-terminal strip | Two independent wire-to-wire connections, one per conductor, sized for the cable leads and 22 AWG wire. Use solid-core tails from the terminals to the breadboard. Use crimp ferrules if the chosen terminals require them for stranded wire. | [S D Tools 3 A screw-terminal strip](https://sdtools.co.uk/products/3a-connector-block-strip-12-way-terminal-strip-for-electrical-wiring) |

## USB-C power

| Qty | Part | Specification | Example source |
| ---: | --- | --- | --- |
| 1 | USB-C Power Delivery trigger | Adafruit 5991 switchable HUSB238 board with a fitted output screw terminal. With power disconnected, switch only 9 V on. | [SB Components A5991](https://shop.sb-components.co.uk/products/adafruit-usb-type-c-power-delivery-dummy-i2c-switchable-husb238-stemma-qt-qwiic) · [Adafruit pinout](https://learn.adafruit.com/adafruit-usb-type-c-power-delivery-switchable-breakout/pinouts) |
| 1 | USB-C PD charger or power bank | The selected port must explicitly offer a fixed 9 V PD profile at 1 A or more. | [Raspberry Pi 27 W USB-C supply, 9 V at 3 A, with captive cable](https://www.raspberrypi.com/products/27w-power-supply/?variant=27w-power-supply-uk-white) |
| 1 if needed | USB-C to USB-C cable | If the power source has a detachable cable, use a USB-C PD charging cable rated for 9 V or higher. | [Apple 60 W USB-C Charge Cable](https://www.apple.com/uk/shop/product/mw493zm/a/60w-usb-c-charge-cable-1m) |

Follow the [USB power instructions](usb-power.md) to verify output polarity and voltage before connecting either power option to the amplifiers.

## Tools and mounting

Tools for assembly are a small flat-blade screwdriver, wire cutters and strippers, and a multimeter for checking continuity and supply polarity. For commissioning, use an oscilloscope to set peak LED current. Add a photodiode and microphone on a shared recorder to verify optical and acoustic timing.

A nonconductive base or enclosure keeps the modules and breadboard fixed. Use nonconductive PCB edge clips or right-angle mounts sized to hold both LM386 boards and the USB-C PD board upright. The USB-A build needs mounting for the two amplifier boards plus strain relief for the boost cable. Route leads through strain relief and cover the modules’ onboard power LEDs or enclose them so the red stimulus LED is the only visible light at the participant position.

For the optional front-panel layout, add a nonconductive plate, a holder sized for the LED body (5 mm for the specified LED), and a two-position insulated screw terminal to extend both LED leads to the breadboard.
