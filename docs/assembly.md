# Assemble the device

Use the [parts list](parts.md) and [solderless wiring diagram](assembly.svg). The [electrical schematic](circuit.svg) shows the circuit connections and the [physical rendering](physical-render.svg) shows a possible layout. All connections use screw terminals, push-on jumper leads or the breadboard. Follow the markings on your modules and adapters for the physical pin positions.

## Mount the boards

Set the 830-point breadboard flat on a nonconductive surface, with the speaker and LED at one short end. Dry-fit all three modules **flat, components facing up**, in this order from that end.

1. **Sound amplifier.** Place it close enough for the speaker's short leads to reach. Turn the board crosswise, parallel to the five-hole terminal strips. Face its input and power header toward the rear power rails and its output screws toward the front edge and the speaker.
2. **Light amplifier.** Place it beside Sound in the same orientation. Route its output pair along the front edge to the three exposed LED strips beside the speaker.
3. **USB-C PD board.** Place it at the opposite short end with the USB-C socket facing out and the DC screw terminals facing inward. Leave room to plug and unplug the cable and to turn the DC leads toward the rear rails.

Leave one pair of rear power rails and an accessible five-hole strip for each audio input. Check that you can insert the jumpers and reach the screws, trim controls and USB-C selectors before attaching the boards. Keep an open path for the load wires along the front.

Use small pieces of **nonconductive, removable double-sided foam tape** between each PCB and the plastic breadboard. Place the tape on flat underside areas clear of solder joints and choose a thickness that keeps protruding pin ends clear of the breadboard. Keep the holes used for wiring uncovered. Steady the power board by its edges when plugging in or removing USB-C, and secure the cable to the base if you use one.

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

Use the rear red rail for **+9 V** and the rear blue rail for **common ground**. Feed them from the PD board and connect the laptop sleeve to the ground rail. Route tip and ring to **two separate five-hole terminal strips** and connect each strip to its amplifier's IN pin. Use female-to-male jumpers from the amplifier headers to the rails and signal strips. If the module has separate labelled signal and power ground pins, connect both to common ground.

Use stripped solid-core wire from the screw terminals to the breadboard. With power disconnected, check continuity along each rail between the PD feed and both amplifier taps. If a rail splits between those points, bridge its two sections with a male-to-male jumper or a short piece of stripped solid-core wire and check it again.

## 2. Mount and connect the speaker

Dry-fit the compact 8 Ω speaker and LED together at the unused end of the breadboard before applying tape. Check from the participant's viewing position that the whole LED lens is visible beside the speaker. Secure the speaker with removable double-sided foam tape on its frame or housing and keep the sound opening clear. The speaker's electrical connection goes directly to the two output screws on the Sound amplifier. If it has a factory plug, remove it and strip the ends with the unit unpowered. Keep the Sound amplifier close enough for the speaker leads to reach without tension. If needed, extend the pair with two insulated wire-to-wire connections.

## 3. Assemble the LED branch

Plug the red LED directly into an **exposed pair of breadboard strips beside and outside the speaker housing's footprint**. Leave a gap of a few millimetres between the LED body and the housing. Point both sources toward the participant and route jumpers clear of the LED lens and speaker opening.

Use three electrically separate tie-point groups. For example, use **A17–E17** for node **A**, **A18–E18** for node **B** and **A22–E22** for node **C**. Adjust the strip numbers to suit the speaker's placement. The two LED legs go in the adjacent strips for nodes A and B. Confirm the strips with a continuity meter. Use a separate hole for each lead or wire.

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
