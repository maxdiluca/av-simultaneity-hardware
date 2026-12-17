# Audiovisual Simultaneity Hardware

A solderless apparatus for presenting a sound and a red flash at programmable offsets. A laptop plays a stereo PCM waveform through its wired 3.5 mm headphone output. The left channel drives a Seeed Grove Speaker. A short right-channel trigger starts an ICM7555 timer pulse that switches the red LED. The channels share the laptop's audio clock. The nominal flash lasts 22 ms.

Power the tester from a **standard 5 V USB-C charger** through the M5Stack A162 Grove Converter. The parts for one build are listed at The Pi Hut. [USB-C power setup](docs/usb-power.md) · [Parts list and prices](docs/parts.md)

![Breadboard assembly with the red LED next to the Grove Speaker and a direct 5 V USB-C input](docs/physical-render.svg)

1. [Parts list](docs/parts.md)
2. [Assembly instructions](docs/assembly.md)
3. [USB-C power wiring](docs/usb-power.md)
4. [Commissioning and timing checks](docs/commissioning.md)

## Editable drawings

- [Electrical schematic](docs/circuit.svg) shows the sound path, the timer and LED driver, and the 5 V supply.
- [Solderless wiring diagram](docs/assembly.svg) shows the breadboard connections.
- [Physical rendering](docs/physical-render.svg) shows the placement of the LED, speaker and USB-C input.

Set **system output volume to 100%** on Windows or macOS with **playback stopped and the speaker trim at minimum**. Set the speaker level and LED trigger threshold during commissioning. Measure the optical and acoustic onsets together and check for cross-cues before collecting data. This redesign awaits bench validation.

The use of a common sound card for stimulus generation and physical sensors for calibration follows [Di Luca, Machulla and Ernst (2009), Figure 3](https://massimilianodiluca.info/publication/di-luca-2009/Di-Luca-2009.pdf#page=4).

## Open hardware

The original assembly design, editable SVG drawings and build documentation are available under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (`CERN-OHL-P-2.0`). The design uses off-the-shelf components supplied under their respective terms. Source and licence notices are recorded in [NOTICE](NOTICE).
