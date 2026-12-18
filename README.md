# Audiovisual Simultaneity Hardware

A direct-wired prototype for presenting sound and red light at programmable offsets. A **Vention CDKHB USB-A audio adapter** with no physical volume controls plays stereo PCM. Its left channel drives an 8 Ω speaker through a fixed 100 Ω series resistor. Its right channel drives a red LED through a fixed 470 Ω resistor, with a 1N4148 protecting the LED on negative half-cycles. One fixed-gain PAM8406 stereo module in Class AB drives both loads on separate output pairs.

A second **laptop USB-A port** supplies 5 V through a passive Adafruit 4448 pigtail whose red and black sockets plug directly onto a two-pin header at K3. Mount the amplifier, speaker and unobstructed LED individually on the test surface. The two insulated load assemblies plug into the amplifier's screw terminals. [USB-A power](docs/usb-power.md)

![Direct-wired tester with individually mounted parts, the red LED beside the speaker, and two laptop USB-A connections](docs/physical-render.svg)

1. [Parts, suppliers and prices](docs/parts.md)
2. [Assembly and mounting](docs/assembly.md)
3. [Commissioning, intensity matching and timing](docs/commissioning.md)

## Editable drawings

- [Circuit schematic](docs/circuit.svg)
- [Assembly wiring and mounting](docs/assembly.svg)
- [Physical rendering](docs/physical-render.svg)
- [5 V USB-A wiring](docs/usb-power.svg)

With playback stopped, select the USB audio adapter in Windows or macOS and set system volume to **100%** where the system exposes a control. Start with low digital stimulus amplitudes. The right-channel burst produces a train of light pulses. Measure sound level, optical output, physical onsets and any unintended cues before collecting data. This revision awaits electrical and stimulus verification on the intended laptop.

The use of a common sound card for stimulus generation and physical sensors for timing calibration follows [Di Luca, Machulla and Ernst (2009), Figure 3](https://massimilianodiluca.info/publication/di-luca-2009/Di-Luca-2009.pdf#page=4).

## Open hardware

The original assembly design, editable SVG drawings and build documentation are available under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (`CERN-OHL-P-2.0`). The design uses off-the-shelf components supplied under their respective terms. Source and licence notices are recorded in [NOTICE](NOTICE).
