# Direct 5 V USB-C power

Use a builder-supplied USB-C wall charger with a **5 V output rated for at least 1 A** and a USB-C cable. The M5Stack **A162 Grove Converter** acts as a 5 V sink. It has separate 5.1 kΩ pull-downs on CC1 and CC2 and passes VBUS through a resettable fuse to Grove pin 3. [M5Stack documentation and schematic](https://docs.m5stack.com/en/accessory/Grove_Converter)

![5 V USB-C charger to M5Stack Grove Converter, with Grove pins 3 and 4 feeding the breadboard rails](usb-power.svg)

1. Plug a 4-pin male-jumper lead into the A162's recessed Grove socket. Use **pin 3 (red)** for +5 V and **pin 4 (black)** for ground. Insulate the free male tips for pins 1 and 2 individually. Confirm pin positions before applying power. The A162 has additional exposed Grove plugs. Keep their contacts clear of conductors.
2. Before connecting the circuit, plug in USB-C and measure across the two power leads. Expect approximately **+5 V** with the positive probe on pin 3. Repeat with the cable flipped at the A162 end if verifying a new unit.
3. Unplug USB-C. Insert red and black into the matching rear breadboard rails. Bridge these rails to the front +5 V and ground rails. With power still disconnected, use a meter to check continuity from each power lead to every corresponding rail segment in use, and check for a short between the rails.
4. Verify the supply at the timer and speaker after assembly and while sound and light play together. Investigate supply or grounding problems if the rail droops, the LED triggers spuriously, or the speaker level changes. Secure the power cable so it cannot pull on the breadboard connections.
