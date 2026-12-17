# Assemble the tester

Use the [parts list](parts.md), [circuit schematic](circuit.svg), [breadboard wiring diagram](assembly.svg) and [physical rendering](physical-render.svg). Orient the breadboard with A–E at the rear, F–J at the front and numbers increasing from the speaker toward the amplifier. The two banks are separate.

## Mount and wire the modules

1. With the laptop disconnected, dry-fit one Waveshare cavity speaker at the left end, grille up. The lens of the LED in **I16 and I17** should be fully visible beside the housing from the participant's position. Leave a small gap and tape the speaker to the board with insulating foam tape. Preserve source spacing and orientation across units.
2. Dry-fit the PAM8406 board flat to the right of the load connections. Leave the stereo jack, two output blocks, rear rails and front strips in use accessible. Solder one insulated lead to each of **VCC, GND and MODE** at K3. Connect VCC to the +5 V rail and GND plus MODE to the ground rail. MODE at ground selects Class AB. Leave MUTE and SHDN open. Mount on insulating foam pads with clearance below solder joints. [Amplifier pinout](https://docs.soldered.com/pam8406/hardware/)
3. Connect the Vention USB-A dongle's headphone jack to K1 with the stereo plug-to-plug cable. Use a separate USB-A port for the [5 V pigtail](usb-power.md). Keep both cables clear of the speaker grille and LED lens. Secure them so plugging and unplugging cannot pull on the breadboard connections.

## Wire the speaker and LED

Use one 8 Ω Waveshare speaker from the pair. Identify its wires and remove the shared plug with power off. Use the two wires from that one speaker. Connect its negative lead directly to **K5 L−**. Use one lane of the two-pin wire joint to join the positive lead to a solid-core tail for J21. The 100 Ω resistor connects that strip to K5 L+. Insulate the loose ends of the spare speaker if storing it nearby.

| Front terminal strip | Connections |
| --- | --- |
| F21–J21 | Speaker positive jumper at J21, 100 Ω resistor at G21 |
| F24–J24 | **K5 L+** jumper at J24, other 100 Ω resistor end at G24 |
| F12–J12 | **K4 R+** jumper at J12, 470 Ω resistor end at G12 |
| F16–J16 | Other 470 Ω resistor end at G16, LED anode at I16, 1N4148 stripe to H16 |
| F17–J17 | LED cathode at I17, 1N4148 anode at H17, **K4 R−** jumper at J17 |

Stand the 1N4148 upright over H16 with its striped end toward H16. Fold the other lead back into H17 and insulate the bend if it could touch nearby leads. The LED cathode goes in I17. The diode and LED face opposite directions, with the resistor in series on both half-cycles.

**Both outputs are bridged.** Connect each load across its own + and − terminals. Keep all four outputs isolated from the power rails and the other channel. With power off, confirm MODE is tied to ground and inspect the rails and each separate load group for shorts. Follow the [commissioning guide](commissioning.md) before trials.
