# Assemble the device

Use the [parts list](parts.md) and [solderless wiring diagram](assembly.svg). The [electrical schematic](circuit.svg) shows the circuit connections and the [physical rendering](physical-render.svg) shows a possible layout. All connections use screw terminals, push-on jumper leads or the breadboard. Follow the markings on your modules and adapters for the physical pin positions.

## Mount the boards

Lay the breadboard flat and mount both LM386 boards and, for the USB-C build, the PD board **upright at 90° to the breadboard**. Use nonconductive edge clips or right-angle mounts on clear areas of each PCB. Leave room to reach the amplifier trims and screw terminals and to insert and remove the USB-C plug. In the USB-A build, secure the boost cable and its terminal strip to the base.

## 1. Wire the inputs and power

Choose one [USB power version](usb-power.md). Leave it and the laptop disconnected while wiring. Label the two amplifier boards **Sound** and **Light**. Strip enough insulation for the screw clamps and keep exposed wire inside the terminals.

| From | To |
| --- | --- |
| 3.5 mm plug tip (left) | Sound amplifier audio input |
| 3.5 mm plug ring (right) | Light amplifier audio input |
| 3.5 mm plug sleeve | Common ground |
| Selected USB power circuit's +9 V output | 9 V input on both amplifiers |
| Selected USB power circuit's ground | Common ground |
| Ground connection on both amplifiers | Common ground |

Use a breadboard rail for common ground and a separate rail for +9 V. Put the laptop sleeve and the supply negative on the ground rail. Connect each amplifier's input, ground and supply pins with female-to-male leads. Push the female ends onto the amplifier pins and the male ends into the breadboard. If the module has separate labelled signal and power ground pins, connect both to common ground. Keep the tip and ring wires on separate breadboard rows.

Use stripped solid-core wire from the screw terminals to the breadboard. If you need to bridge a split rail or connect two breadboard rows, use a male-to-male jumper or a short length of stripped solid-core wire. Verify continuity across any bridge with power disconnected.

## 2. Connect the speaker

Clamp the passive 8 Ω speaker's two leads into the two output screws on the Sound amplifier. If the speaker comes with a plug, cut off the plug and strip the two ends. Attach the speaker and red LED close together on a nonconductive support, and screen the modules' power indicators from the participant.

## 3. Assemble the LED branch

Choose three electrically separate tie-point groups on the breadboard. For example, on a board with standard five-hole strips use **A10–E10** for node **A**, **A13–E13** for node **B** and **A16–E16** for node **C**. Confirm the strips with a continuity meter. Use a separate hole for each lead or wire.

| Node | Connections |
| --- | --- |
| **A** | Light amplifier output +, LED anode, 1N4148 cathode (striped end) |
| **B** | LED cathode, 1N4148 anode, one end of the 100 Ω resistor |
| **C** | Other end of the 100 Ω resistor, Light amplifier output − |

Check the LED's polarity against its datasheet. With this wiring the LED conducts on one half-cycle and the 1N4148 conducts on the other. **The 100 Ω resistor stays in series on both half-cycles.** Both load wires return to their respective amplifier's output terminals.

For the front-panel layout shown in the rendering, mount the LED beside the speaker on a nonconductive panel. Use two insulated wires to extend its anode and cathode to nodes A and B respectively, using separate insulated screw terminals for the LED leads. The resistor and 1N4148 stay on the breadboard. The LED can also sit directly on the breadboard if it faces the participant and can be placed close to the speaker.

## 4. Check before powering up

1. With power disconnected, check continuity from each plug contact to its intended input. Check that the two input signal wires are separate and that the +9 V and ground rails have no direct short.
2. Follow the [USB power checks](usb-power.md) to verify the selected circuit's voltage and polarity with a multimeter before connecting it to the amplifiers. Disconnect USB power while attaching the leads.
3. Confirm the LED and 1N4148 point in opposite directions and the resistor bridges only nodes B and C. Check each terminal with a gentle tug and secure the cables with strain relief.
4. Turn both amplifier trims to minimum. Connect the laptop and follow the [commissioning guide](commissioning.md) to set system volume to **100%** and check the sound and light at controlled levels.
