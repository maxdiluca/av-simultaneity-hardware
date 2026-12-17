# Assemble the direct-wired tester

Use the [parts list](parts.md), [circuit schematic](circuit.svg), [wiring and mounting diagram](assembly.svg) and [physical rendering](physical-render.svg). The speaker and LED each have their own two-wire connection to the amplifier. Use a soldering iron, wire strippers, small screwdriver and heat-shrink tubing. Assemble with both USB plugs unplugged.

## Mount the components

1. Use a rigid insulating plate about **110 × 60 mm** or the larger acrylic plate in the parts list. Dry-fit the 38 × 38 mm amplifier at one end and the speaker with its grille facing the participant at the other. Leave the audio jack, K3 pads and output screw terminals accessible.
2. Put the red LED beside the speaker, with its lens fully visible from the participant position. Use a small insulating support to hold the lens upright and attach the support to the plate with insulating foam tape. Choose a fixed LED position and record its distance from the speaker centre for repeat builds.
3. Mount the amplifier on insulating foam pads with clearance under solder joints and the speaker on foam tape with its grille and vents clear. Secure both incoming cable jackets to the plate with cable ties or strong adhesive tape for strain relief.

## Wire K3 power and the stereo input

1. Prepare short insulated leads ending in one male pin each. Cut matching-colour male-to-male jumpers in half if needed. Solder the red lead to **K3 VCC** and the black lead to **K3 GND**. Solder a short insulated strap from **K3 MODE** to **K3 GND** for Class AB. Leave MUTE and SHDN open. [Amplifier pinout](https://docs.soldered.com/pam8406/hardware/)
2. Connect the pigtail's red and black female sockets to the corresponding male leads. Insulate each connection individually. Cap the white and green data sockets separately. Follow the polarity and startup checks in the [USB-A power guide](usb-power.md).
3. Connect the Vention adapter's headphone socket to **K1** with a stereo 3.5 mm plug-to-plug cable.

## Assemble the two loads

Slide heat-shrink tubing onto the leads before soldering. Insulate individual joints and exposed component leads, including the LED legs near the mounting plate. Use short 22 AWG solid-core insulated tails at the amplifier's screw terminals. Strip only enough wire to enter the clamp. Use one lead per terminal and check each connection with a light tug.

| Output | Connections |
| --- | --- |
| **K5 left · speaker** | `L+` → fixed **100 Ω, ¼ W** resistor → **8 Ω speaker** → `L−` |
| **K4 right · LED** | `R+` → fixed **470 Ω** resistor → **LED anode**. LED cathode → `R−`. Fit **1N4148** directly across the LED, with its **striped end at the LED anode** and its unstriped end at the LED cathode. |

Use one speaker from the Waveshare pair. Identify its two wires before cutting off the shared plug. Solder its positive wire to the 100 Ω resistor and attach an insulated lead from the other end of the resistor to L+. Solder its negative wire to a short insulated tail for L−. Keep the spare speaker leads individually insulated if you store it with the tester.

For the LED assembly, keep both diode junctions close to the LED. Solder the resistor and the striped diode lead at the LED anode. Solder the diode's unstriped lead and the R− return wire at the LED cathode. Solder an insulated R+ lead to the free resistor end. Keep the two insulated LED joints mechanically secure with no load on the LED legs.

**Both outputs are bridged.** Keep all four output terminals separate from USB ground and from the other channel. With USB unplugged, inspect the joints, check VCC–GND for a short, and confirm MODE is connected to GND. Follow the [commissioning procedure](commissioning.md) before trials.
