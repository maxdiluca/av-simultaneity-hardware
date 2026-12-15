# Audiovisual Simultaneity Hardware

A solderless apparatus for presenting a sound and a red flash at programmable offsets. A laptop plays a stereo waveform through its wired 3.5 mm headphone jack. Two separately adjustable LM386 modules drive a passive speaker from the left channel and a red LED from the right. The two channels share the laptop's audio clock.

Choose a **USB-A** build with a 5 V-to-9 V boost cable or a **USB-C** build with a 9 V Power Delivery (PD) board. Both supply the same 9 V rail. The 3.5 mm cable carries the stereo stimulus in either version. [Compare the two USB power versions](docs/usb-power.md)

![Illustrative physical rendering of the assembled tester with the speaker and red LED close together, a breadboard, two LM386 modules and USB power](docs/physical-render.svg)

1. [Parts list](docs/parts.md)
2. [Assembly instructions](docs/assembly.md)
3. [USB-A and USB-C power wiring](docs/usb-power.md)
4. [Commissioning and timing checks](docs/commissioning.md)

## Editable design drawings

- [Electrical schematic](docs/circuit.svg) shows the input and power nets, speaker connection, and LED, reverse-protection diode and series resistor.
- [Solderless wiring diagram](docs/assembly.svg) shows which terminals and breadboard groups to connect.
- [Physical rendering](docs/physical-render.svg) shows the PCBs mounted upright at 90° to the breadboard and illustrates both USB power options. Use the wiring diagram for connections and the actual parts to determine mounting positions.

Set **system output volume to 100%** on Windows or macOS with **both amplifier trims at minimum** and playback stopped. Then play the controlled test stimulus and adjust each output during commissioning. Keep the system volume fixed after calibration.

The right-channel waveform controls when the LED starts to conduct. Its phase, level and envelope affect the light pulse. Measure the optical and acoustic onsets together and check for cross-cues before collecting data. This is a prototype design awaiting bench validation of its timing, output levels and channel isolation.

The use of a common sound card for stimulus generation and physical sensors for calibration follows the approach in [Di Luca, Machulla and Ernst (2009), Figure 3](https://massimilianodiluca.info/publication/di-luca-2009/Di-Luca-2009.pdf#page=4).

## Open hardware

The original assembly design, editable SVG drawings and build documentation are available under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (`CERN-OHL-P-2.0`). The design uses off-the-shelf components supplied under their respective terms. Source and licence notices are recorded in [NOTICE](NOTICE).
