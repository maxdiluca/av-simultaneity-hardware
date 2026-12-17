# Audiovisual Simultaneity Hardware

A breadboard apparatus for presenting sound and red light at programmable offsets. A laptop plays a stereo PCM waveform through a specified USB audio adapter. Two separate fixed-gain PAM8406 modules in Class AB drive an 8 Ω speaker from the left channel and a red LED from the right. The LED branch uses a 470 Ω resistor and a reverse-protection diode. The two stimuli share the audio adapter's sample clock.

Power both amplifiers from **5 V** on a second laptop USB-C port through the A162, after checking the port capacity. The build uses six solder joints at the two amplifiers’ power and mode pads. The remaining wiring uses fitted connectors, screw terminals and the breadboard. Sound and light levels are set digitally and checked at fixed measurement positions. [Parts list](docs/parts.md) · [Power wiring](docs/usb-power.md)

![Fixed-gain breadboard layout with the red LED beside the speaker and a USB audio adapter feeding the two amplifier boards](docs/physical-render.svg)

1. [Parts, prices and USB audio adapters](docs/parts.md)
2. [Assembly and mounting](docs/assembly.md)
3. [Commissioning, intensity matching and timing](docs/commissioning.md)

## Editable drawings

- [Circuit schematic](docs/circuit.svg)
- [Breadboard wiring](docs/assembly.svg)
- [Physical rendering](docs/physical-render.svg)
- [5 V power wiring](docs/usb-power.svg)

Set the selected USB audio output to **100%** on Windows or macOS with playback stopped, then start with low digital stimulus amplitudes. The right-channel burst produces a train of light pulses. Measure the light and sound intensities and onsets, and check for cross-cues before collecting data. This revision awaits bench validation.

The use of a common sound card for stimulus generation and physical sensors for timing calibration follows [Di Luca, Machulla and Ernst (2009), Figure 3](https://massimilianodiluca.info/publication/di-luca-2009/Di-Luca-2009.pdf#page=4).

## Open hardware

The original assembly design, editable SVG drawings and build documentation are available under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (`CERN-OHL-P-2.0`). The design uses off-the-shelf components supplied under their respective terms. Source and licence notices are recorded in [NOTICE](NOTICE).
