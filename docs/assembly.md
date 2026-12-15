# Assemble the device

Use the [parts list](parts.md) and [solderless wiring diagram](assembly.svg). The [electrical schematic](circuit.svg) shows the circuit connections and the [physical rendering](physical-render.svg) shows a possible layout. All connections use screw terminals, push-on jumper leads or the breadboard. Follow the markings on your modules and adapters for the physical pin positions.

## Mount the boards

Mount the 830-point breadboard flat on a nonconductive base. Support a rigid insulating bridge from the base so it overlaps the rear of the breadboard by about **15–20 mm**. Leave the front rows and the speaker and LED end exposed. Start with about **15 mm of clearance below the bridge**, measured from the breadboard surface. Before fastening the bridge, check that the jumpers can reach the holes and that the short speaker leads can reach the Sound amplifier. Adjust the clearance and relative positions to suit the parts.

Mount the two LM386 modules and the USB-C PD board **flat, components facing up**, on the bridge. Use insulating standoffs or adhesive pads under clear areas of the PCBs. Place the modules side by side with their **long axes perpendicular to the breadboard's long edge** and parallel to the five-hole terminal strips. Starting near the speaker and LED end, arrange them **Sound → Light → USB-C power**.

Face both amplifier **output screw terminals toward the exposed rows** and keep access to the input and power headers at the rear. Face the **USB-C receptacle outwards** so the power wires leave the opposite end toward the breadboard rails. Dry-fit the wires and the USB-C plug before fixing the modules. Support the bridge from the base so plugging in a cable places no load on the breadboard.

## 1. Wire the inputs and power

Leave the [USB-C supply](usb-power.md) and the laptop disconnected while wiring. Label the two amplifier boards **Sound** and **Light**. Strip enough insulation for the screw clamps and keep exposed wire inside the terminals.

| From | To |
| --- | --- |
| 3.5 mm plug tip (left) | Sound amplifier audio input |
| 3.5 mm plug ring (right) | Light amplifier audio input |
| 3.5 mm plug sleeve | Common ground |
| USB-C PD board's +9 V output | 9 V input on both amplifiers |
| USB-C PD board's ground | Common ground |
| Ground connection on both amplifiers | Common ground |

Use a breadboard rail for common ground and a separate rail for +9 V. Put the laptop sleeve and the supply negative on the ground rail. Connect each amplifier's input, ground and supply pins with female-to-male leads. Push the female ends onto the amplifier pins and the male ends into the breadboard. If the module has separate labelled signal and power ground pins, connect both to common ground. Keep the tip and ring wires on separate breadboard rows.

Use stripped solid-core wire from the screw terminals to the breadboard. If you need to bridge a split rail or connect two breadboard rows, use a male-to-male jumper or a short length of stripped solid-core wire. Verify continuity across any bridge with power disconnected.

## 2. Mount and connect the speaker

Secure the compact 8 Ω speaker to the unused end of the breadboard with removable double-sided foam tape on its frame or housing. Leave the sound opening and the nearby LED holes clear. The speaker's electrical connection goes directly to the two output screws on the Sound amplifier. If it has a factory plug, remove it and strip the ends with the unit unpowered. Keep the Sound amplifier close enough for the speaker leads to reach without tension. If needed, extend the pair with two insulated wire-to-wire connections.

## 3. Assemble the LED branch

Plug the red LED directly into the **closest exposed pair of breadboard rows beside the speaker housing**. Aim for a gap of a few millimetres between the LED body and the housing. Keep the speaker opening clear and point both sources toward the participant.

Use three electrically separate tie-point groups. For example, if the closest pair is at strips 13 and 14, use **A13–E13** for node **A**, **A14–E14** for node **B** and **A17–E17** for node **C**. Adjust the row numbers to suit the speaker's placement. The adjacent A and B rows take the two LED legs. Confirm the strips with a continuity meter. Use a separate hole for each lead or wire.

| Node | Connections |
| --- | --- |
| **A** | Light amplifier output +, LED anode, 1N4148 cathode (striped end) |
| **B** | LED cathode, 1N4148 anode, one end of the 100 Ω resistor |
| **C** | Other end of the 100 Ω resistor, Light amplifier output − |

Check the LED's polarity against its datasheet. With this wiring the LED conducts on one half-cycle and the 1N4148 conducts on the other. **The 100 Ω resistor stays in series on both half-cycles.** Both load wires return to their respective amplifier's output terminals.

Orient the whole unit so the speaker opening and LED face the participant. Screen the module power indicators from the participant's view.

## 4. Check before powering up

1. With power disconnected, check continuity from each plug contact to its intended input. Check that the two input signal wires are separate and that the +9 V and ground rails have no direct short.
2. Follow the [USB-C power checks](usb-power.md) to verify the PD board's voltage and polarity with a multimeter before connecting the amplifiers. Disconnect USB power while attaching the leads.
3. Confirm the LED and 1N4148 point in opposite directions and the resistor bridges only nodes B and C. Check each terminal with a gentle tug and secure the cables with strain relief.
4. Turn both amplifier trims to minimum. Connect the laptop and follow the [commissioning guide](commissioning.md) to set system volume to **100%** and check the sound and light at controlled levels.
