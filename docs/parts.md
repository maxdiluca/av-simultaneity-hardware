# Parts, suppliers and USB audio adapter

UK listing prices include VAT and the full packs shown. Select one USB audio adapter model for the whole study. Confirm stock before ordering, especially for low-stock parts.

## USB audio adapter

| Adapter | Supplier | Cost | Status when checked |
| --- | --- | ---: | --- |
| [USB Audio Adapter 102791](https://thepihut.com/products/usb-audio-adapter-works-with-raspberry-pi) | The Pi Hut | £4.30 | Sold out. Listed as PCM2902, USB-A, with 3.5 mm headphone output. |
| [Newlink USB021KB](https://cpc.farnell.com/newlink/usb021kb/audio-adapter-usb-3d-stereo/dp/CS33806) | CPC | £5.02 | Budget USB-A alternative. The retailer lists stereo playback and Windows/macOS support. Set the endpoint volume after connecting it. |
| [StarTech USBCAUDIO2](https://cpc.farnell.com/startech/usbcaudio2/usb-c-to-3-5mm-jack-audio-adapter/dp/CS38021) | CPC | £11.14 | In stock when checked. USB-C, stereo headphone output, Realtek ALC4030U and vendor-documented Windows/macOS support. Reference adapter for this revision. |

Use the same model and record the USB device identity and revision on each build. Recalibrate after changing the adapter. The USB audio adapter carries stereo audio. Both amplifiers share the 5 V rails, fed through the A162 from a second laptop USB-C port. [StarTech specifications](https://www.startech.com/en-gb/products/usbcaudio2)

## The Pi Hut hardware

| Buy | Part | Selection | Cost | Stock when checked |
| ---: | --- | --- | ---: | --- |
| 2 | [Soldered PAM8406 stereo amplifier](https://thepihut.com/products/soldered-5w-audio-amplifier-pam8406-board) | SOL-333269. Fitted stereo jack and output terminals. Use one channel per board. Solder the three power/mode leads on each. | £12.00 | Three listed |
| 1 pair | [20 × 30 mm cavity speakers](https://thepihut.com/products/20-x-30-cavity-speakers-with-ph1-25-connector-8-2w) | Waveshare WAV-27745, 8 Ω, 2 W each. Use one and strip the ends of its leads. | £2.70 | Low stock |
| 3 | [3.5 mm stereo screw-terminal plugs](https://thepihut.com/products/3-5mm-1-8-stereo-audio-plug-terminal-block) | Use one at the USB audio adapter and one at each amplifier. | £6.60 | Six listed |
| 1 | [M5Stack USB-C Grove Converter](https://thepihut.com/products/grove-2-to-1-converter-with-usb-c) | A162. Required for USB-C power. | £3.40 | In stock |
| 1 | [4-pin Grove-compatible male jumper lead](https://thepihut.com/products/jst-ph-4-pin-to-male-header-cable-i2c-stemma-cable-200mm) | 104250. Check seating in the A162. Required with A162. | £1.30 | In stock |
| 1 pack | [470 Ω resistors](https://thepihut.com/products/through-hole-resistors-470-ohm-5-1-4w-pack-of-25) | Use one. Measure the fitted value for the LED current calculation. | £0.80 | In stock |
| 1 pack | [5 mm diffused red LEDs](https://thepihut.com/products/diffused-red-5mm-led-25-pack) | ADA299. Use one. For a batch of builds, use LEDs from the same pack. | £4.00 | Low stock |
| 1 | [Full-size solderless breadboard](https://thepihut.com/products/full-sized-breadboard) | 830 points. | £5.00 | In stock |
| 1 | [22 AWG solid-core wire](https://thepihut.com/products/wire-22awg-brown) | Cut and strip for power and output jumpers. | £1.50 | In stock |
| | **The Pi Hut subtotal** | | **£37.30** | |

## LED protection diode

Use one through-hole **1N4148**. CPC lists Vishay SC17843 at **£0.30 including VAT for five**. The Pi Hut's separate 10-pack was sold out when checked. Its [DFRobot diode assortment](https://thepihut.com/products/diode-pack-100-pcs) includes through-hole 1N4148s if you source the Pi Hut adapter later and want one retailer for new parts. [CPC diode](https://cpc.farnell.com/vishay/1n4148-tap/diode-small-signal-100v-do204/dp/SC17843) · [Pi Hut 10-pack](https://thepihut.com/products/1n4148-signal-diode-10-pack)

The reference build with the StarTech adapter totals **£48.74 before delivery**. The Newlink configuration totals **£42.62 before delivery**. Supply a USB-C cable for laptop power, insulating foam tape and a soldering iron for the six power and mode connections. If you already have an accessible regulated 5 V supply, omit the A162 and its lead (£4.70). [The Pi Hut delivery](https://thepihut.com/pages/delivery) · [CPC delivery](https://cpc.farnell.com/help/delivery-information)
