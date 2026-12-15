# Audiovisual Simultaneity Hardware

A solderless apparatus for presenting a sound and a red flash at programmable offsets. A laptop plays a stereo waveform through its wired 3.5 mm headphone jack. Two separately adjustable LM386 modules drive a passive speaker from the left channel and a red LED from the right. The two channels share the laptop's audio clock.

Power the unit with a **builder-supplied USB-C Power Delivery charger or power bank that offers fixed 9 V at 1 A or more**. The USB-C board feeds both amplifiers. The 3.5 mm cable carries the stereo stimulus. [USB-C power setup](docs/usb-power.md)

![Physical rendering of the speaker and red LED on the breadboard, with two LM386 modules and the USB-C PD board lying flat on a raised insulating bridge](docs/physical-render.svg)

1. [Parts list](docs/parts.md)
2. [Assembly instructions](docs/assembly.md)
3. [USB-C power wiring](docs/usb-power.md)
4. [Commissioning and timing checks](docs/commissioning.md)

## Editable design drawings

- [Electrical schematic](docs/circuit.svg) shows the input and power nets, speaker connection, and LED, reverse-protection diode and series resistor.
- [Solderless wiring diagram](docs/assembly.svg) shows which terminals and breadboard groups to connect.
- [Physical rendering](docs/physical-render.svg) shows all three PCBs lying flat on a raised insulating bridge over the rear of the breadboard. The two amplifier output terminals face the exposed rows and the USB-C socket faces out. The LED sits immediately beside the speaker at the open end of the breadboard.

Set **system output volume to 100%** on Windows or macOS with **both amplifier trims at minimum** and playback stopped. Then play the controlled test stimulus and adjust each output during commissioning. Keep the system volume fixed after calibration.

The right-channel waveform controls when the LED starts to conduct. Its phase, level and envelope affect the light pulse. Measure the optical and acoustic onsets together and check for cross-cues before collecting data. This is a prototype design awaiting bench validation of its timing, output levels and channel isolation.

The use of a common sound card for stimulus generation and physical sensors for calibration follows the approach in [Di Luca, Machulla and Ernst (2009), Figure 3](https://massimilianodiluca.info/publication/di-luca-2009/Di-Luca-2009.pdf#page=4).

## Open hardware

The original assembly design, editable SVG drawings and build documentation are available under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (`CERN-OHL-P-2.0`). The design uses off-the-shelf components supplied under their respective terms. Source and licence notices are recorded in [NOTICE](NOTICE).
