# Assemble the tester

Use the [parts list](parts.md), [breadboard wiring diagram](assembly.svg) and [electrical schematic](circuit.svg). The layout below uses the numbered five-hole strips on a full-size solderless breadboard. A–E and F–J are separate banks. Orient A–E toward the rear and the column numbers increasing from the speaker toward the USB-C input.

## Mount and connect the modules

1. Set the breadboard on a nonconductive surface. Place the Grove Speaker at the left end with the grille up. Dry-fit the red LED in **I16 and I17**, beside the speaker housing with a few millimetres of clearance. Check from the participant's viewing position that the whole LED lens is visible. Secure the speaker PCB with removable insulating foam tape, leaving the speaker opening, gain trim and LED holes clear.
2. Mount the M5Stack A162 at the right end with its USB-C socket accessible. Use foam tape, keep its exposed plugs clear of conductive surfaces and secure the USB-C cable. Follow the [power checks](usb-power.md) before attaching the circuit.
3. With laptop and USB-C disconnected, connect the 3.5 mm screw-terminal plug to three solid-core leads. Use continuity to identify **tip** (left) to **A22**, **ring** (right) to **J34**, and **sleeve** to ground. Secure the leads so they cannot pull out of the breadboard or put weight on the laptop jack.
4. Use a Grove-compatible male-jumper lead for the speaker. Connect **pin 1 (SIG)** to **B22**, **pin 3 (red)** to +5 V and **pin 4 (black)** to ground. Insulate the unused pin 2 tip. Identify signal by pin position. Signal wire colours vary with the lead. Check that the plug seats securely in each module.

## Fit the timer and LED driver

Place the **ICM7555IPAZ** across the centre gap at columns **27–30**, with its notch toward the speaker. The front pins from left to right are **1–4** in F27–F30. The rear pins from right to left are **5–8** in E30–E27. Keep each lead in its own hole. The following positions correspond to the [wiring diagram](assembly.svg).

| Component | Breadboard positions |
| --- | --- |
| C1, 100 nF input coupling | H34 to H32 |
| R1, 4.7 kΩ input series | H32 to H28 |
| RV1, 100 kΩ linear trigger trim | Outer legs G39 and G43, centre wiper G41 |
| R2, 100 kΩ timing | A29 to A34 |
| R3, 100 kΩ timing | B34 to B38 |
| C2, 100 nF timing | D29 to D24 |
| C3, 100 nF supply bypass | C27 to C25 |
| R4, 4.7 kΩ base | H24 to H20 |
| Q1, 2N3904 | Emitter G19, base G20, collector G21 |
| R5, 1 kΩ LED current limit | H12 to H16 |
| D1, red LED | Anode I16, cathode I17 |

Identify Q1's three leads from the part marking and pinout before insertion. Arrange the legs to match the table. For the specified diffused LED, the short leg and flat side identify the cathode. Fit the LED fully outside the speaker footprint and route wires clear of the lens.

| Jumper purpose | Links |
| --- | --- |
| Timer power and reset | A27 to +5 V, J30 to +5 V, J27 to ground |
| Timing node and supply | C28 to C29, A38 to +5 V, A24 to ground |
| Bypass return | A25 to ground |
| Trigger trim | J39 to +5 V, J43 to ground, I41 to I28 |
| Transistor drive and return | I29 to I24, J19 to ground |
| LED connections | H21 to H17, J12 to +5 V |

Timer pin 5 (E30) is open. Use either power rail pair for short runs after checking the two pairs are connected with the correct polarity. Keep the speaker power and return wires close together. Check each node and power connection with a continuity meter before plugging in the charger. Follow the [commissioning guide](commissioning.md) to set the trigger bias and output level and to measure timing.
