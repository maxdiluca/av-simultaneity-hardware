# Audiovisual Simultaneity Hardware

A breadboard prototype for presenting sound and red light at programmable offsets. The laptop plays a stereo PCM file through a **Vention CDKHB USB-A audio adapter**, which has no physical volume controls. A fixed-gain PAM8406 stereo board in Class AB drives the speaker and LED on separate output pairs. The speaker has a fixed 100 Ω series resistor that limits its load on USB power. The LED branch uses a 470 Ω resistor and a reverse-protection diode.

A second **laptop USB-A port** feeds the 5 V rails through a pigtail. This setup needs a suitable port and a bench check of startup current and the intended stimulus levels. The build uses one amplifier module and three solder joints. [Parts list](docs/parts.md) · [USB-A power](docs/usb-power.md)

![Fixed-gain board on the breadboard, with USB-A audio and power connections and the red LED beside the speaker](docs/physical-render.svg)

1. [Parts and prices](docs/parts.md)
2. [Assembly and mounting](docs/assembly.md)
3. [Commissioning, intensity matching and timing](docs/commissioning.md)

## Editable drawings

- [Circuit schematic](docs/circuit.svg)
- [Breadboard wiring](docs/assembly.svg)
- [Physical rendering](docs/physical-render.svg)
- [5 V USB-A wiring](docs/usb-power.svg)

Select the specified adapter and set system volume to **100%** with playback stopped. Start with low digital stimulus amplitudes. The right-channel burst produces a train of light pulses. Measure both intensities and onsets, and check for cross-cues before collecting data. The output levels and USB-A power behaviour of this revision await bench validation.

The use of a common sound card for stimulus generation and physical sensors for timing calibration follows [Di Luca, Machulla and Ernst (2009), Figure 3](https://massimilianodiluca.info/publication/di-luca-2009/Di-Luca-2009.pdf#page=4).

## Open hardware

The original assembly design, editable SVG drawings and build documentation are available under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (`CERN-OHL-P-2.0`). The design uses off-the-shelf components supplied under their respective terms. Source and licence notices are recorded in [NOTICE](NOTICE).
