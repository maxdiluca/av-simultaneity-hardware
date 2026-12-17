# Assemble the tester

Use the [parts list](parts.md), [circuit schematic](circuit.svg), [breadboard wiring diagram](assembly.svg) and [physical rendering](physical-render.svg). Orient the board with A–E at the rear, F–J at the front and numbers increasing from the speaker toward the USB-C input. The two banks are separate.

## Mount the modules

1. With the laptop disconnected, dry-fit one Waveshare cavity speaker at the left end, grille up. Put the LED in **I16 and I17** just beside the housing. Leave a visible gap and check from the participant's position that the whole lens is exposed. Tape the speaker housing down with removable insulating foam tape, leaving the grille clear. Preserve the source spacing and orientation across units.
2. Label the two fixed-gain PAM8406 boards **Sound** and **Light**. Dry-fit them flat side by side, with Sound nearer the speaker and the A162 at the right end. Leave the LED strips and rear audio input strips at columns 16–18 exposed. Orient the boards so the two stereo input plugs, both used output blocks and the A162 USB-C plug can be inserted. Lay out the wires before applying tape.
3. Solder one insulated lead to each board's **VCC, GND and MODE** at K3. Confirm pad names on the PCB. Connect both VCC leads to +5 V. Connect each board's GND and MODE to the ground rail to fix Class AB operation. Leave MUTE and SHDN open. Use short separate power and return wires for each board. Secure the boards with insulating foam pads that keep protruding solder joints clear of the breadboard. [Amplifier pinout](https://docs.soldered.com/pam8406/hardware/)
4. Mount the A162 with its USB-C socket accessible. Its Grove pins 3 and 4 feed the same +5 V and ground rail sections used by the amplifier leads. Bridge a split rail if necessary and confirm continuity. Secure the USB-C lead and follow the [5 V power guide](usb-power.md).

## Split the stereo audio

Use three solderless stereo screw-terminal plugs. Identify tip, ring and sleeve with a continuity meter. Label the plugs **USB audio**, **Sound** and **Light**. The USB audio plug goes into the adapter. The Sound and Light plugs go into K1 on their respective boards. Route each signal with its sleeve return and secure the leads near the plugs.

| Rear terminal strip | Cable connections |
| --- | --- |
| A16–E16 | USB audio tip at A16, Sound tip at B16 |
| A17–E17 | USB audio ring at A17, Light tip at B17 |
| A18–E18 | USB audio sleeve at A18, Sound sleeve at B18 and ring at C18, Light sleeve at D18 and ring at E18 |

Each amplifier receives its signal at its left input. Its unused right input goes to audio common. Keep these rear audio strips separate from the front LED strips.

## Connect the loads

1. Use one Waveshare speaker from the prewired pair. With power off, identify that speaker's two wires, remove the shared plug and strip the two selected ends. Clamp them into **Sound K5 L+ and L−**. Leave the spare speaker disconnected and mount each fitted speaker in the same orientation.
2. Build the LED branch using three distinct five-hole strips of the front bank.

| Front terminal strip | Connections |
| --- | --- |
| F12–J12 | **Light K5 L+** to J12, 470 Ω resistor end at G12 |
| F16–J16 | Other resistor end at G16, LED anode at I16, 1N4148 cathode (stripe) at H16 |
| F17–J17 | LED cathode at I17, 1N4148 anode at H17, **Light K5 L−** to J17 |

Stand the diode upright over H16 with its striped end toward H16. Fold the other lead back into H17 and insulate the bend if it could touch nearby leads. The red LED's shorter lead goes in I17. The diode and LED face opposite directions, with the resistor in series on both half-cycles. Keep wiring clear of the lens and grille.

**Both K5 outputs are bridged.** Connect each load across its own floating + and − pair. Keep all four outputs isolated from the supply rails and the other board's outputs. Leave both unused K4 outputs open. With power disconnected, check for shorts and confirm each MODE pin has continuity to ground. Follow the [commissioning guide](commissioning.md) before presenting stimuli.
