# Parts list

Quantities are for one solderless unit. The source links give example UK listings. Check stock and pack sizes before ordering.

| Qty | Part | Specification | Example source |
| ---: | --- | --- | --- |
| 2 | Mono amplifier modules | TechnoFix ModLM386, preassembled, 4–12 V DC, adjustable input level. Fitted input and power pin header and two-way speaker screw terminal. | [TechnoFix ModLM386](https://shop.technofix.uk/lm386-mini-audio-amplifier-module-4-12vdc-500mw) |
| 1 | Laptop audio plug | 3.5 mm stereo TRS male plug with three screw terminals. Tip is left, ring is right, sleeve is common. | [The Pi Hut 103737](https://thepihut.com/products/3-5mm-1-8-stereo-audio-plug-terminal-block) |
| 1 | External power supply | Regulated 9 V DC, 1 A, centre-positive 5.5 mm outer × 2.1 mm inner barrel plug. Choose a mains plug suitable for your location. | [CPC PELL0028, UK plug](https://cpc.farnell.com/pro-elec/pell0028/9v-1a-uk-plug-2-1mm/dp/PW04603) |
| 1 | Power socket | Matching female 5.5 × 2.1 mm barrel socket with two screw terminals. | [Quasar 777.001UK](https://quasarelectronics.co.uk/Item/777001-2-1mm-dc-socket-with-screw-in-terminals) |
| 1 | Passive speaker | 8 Ω, rated at least 0.5 W. The 1 W enclosed example has a factory lead. Cut its plug off and strip the wire ends for the amplifier’s screw terminals. | [SB Components ADA5986](https://shop.sb-components.co.uk/collections/brand-store/products/mono-enclosed-speaker-1w-8-ohm) |
| 1 | Red LED | Kingbright WP7113ID or equivalent diffused through-hole red LED with documented forward-current rating. WP7113ID forward voltage is typically 1.9 V at 10 mA. | [DigiKey WP7113ID](https://www.digikey.co.uk/en/products/detail/kingbright/WP7113ID/1747663) · [Kingbright datasheet](https://www.kingbrightusa.com/images/catalog/SPEC/WP7113ID.pdf) |
| 1 | Reverse-protection diode | Axial 1N4148 in DO-35. The stripe marks the cathode. | [DigiKey 1N4148-TAP](https://www.digikey.co.uk/en/products/detail/vishay-general-semiconductor-diodes-division/1N4148-TAP/3104053) · [Vishay datasheet](https://www.vishay.com/docs/81857/1n4148.pdf) |
| 1 | LED current-limiting resistor | 100 Ω, ¼ W, 1%, axial metal film. An optional 39 Ω, ¼ W, 1% resistor can be fitted after checking current at the operating setting. | [Bitsbox 100 Ω, MR25100R](https://www.bitsboxuk.com/index.php?cPath=83_88&main_page=product_info&products_id=546) · [Bitsbox 39 Ω, MR2539R](https://www.bitsboxuk.com/index.php?cPath=83_88&main_page=product_info&products_id=538) |
| 1 | Solderless breadboard | 400 tie points, with power rails. | [Switch Electronics 308001](https://www.switchelectronics.co.uk/products/400-point-solderless-pcb-breadboard) |
| 1 pack | Female-to-male jumper leads | 2.54 mm. The female end plugs onto an amplifier's male input or power pin. The male end plugs into the breadboard. Allow at least three leads per module. | [The Pi Hut 102872](https://thepihut.com/products/premium-female-male-extension-jumper-wires-20-x-3) |
| Optional, 1 pack | Male-to-male jumper leads | 2.54 mm. Both ends plug into the breadboard, for example to bridge a break in a power rail. Short lengths of the solid-core wire below also work. | [The Pi Hut 104099](https://thepihut.com/products/premium-male-male-jumper-wires-20-x-3-75mm) |
| About 0.5 m | Hook-up wire | Insulated 22 AWG solid-core wire for links between screw terminals and the breadboard. Strip both ends. Use colour or labels to distinguish power, ground and the two signals. | [DigiKey Adafruit 288](https://www.digikey.co.uk/en/products/detail/adafruit-industries-llc/288/6226987) |

Tools for assembly are a small flat-blade screwdriver, wire cutters and strippers, and a multimeter for checking continuity and supply polarity. For commissioning, use an oscilloscope to set peak LED current. Add a photodiode and microphone on a shared recorder to verify optical and acoustic timing.

A nonconductive base or enclosure keeps the modules and breadboard fixed. Route leads through strain relief and cover the modules’ onboard power LEDs or enclose them so the red stimulus LED is the only visible light at the participant position.
