# 4. Build the PCB

**Status: draft.** The v1.3 layout is finished but **has not been built yet**. The same electronics (the driver, STEP/DIR and the motor) were tested on the bench on an earlier revision of the board, but not yet on a full arm. Check every part name against the **silkscreen on your board**. The silkscreen is always right. The names here match the final design.

| Front | Back |
|:-:|:-:|
| <img src="images/joint-board-top-iso.png" alt="Joint board front on a NEMA 17 motor" width="100%"> | <img src="images/joint-board-bottom-iso.png" alt="Joint board back on a NEMA 17 motor" width="100%"> |

*3D renders of the joint board on a NEMA 17 motor (the motor is drawn transparent). Left: the front. Right: the back, with the AS5600 encoder module and the two standoffs that carry the motor. The Super Mini and TMC2209 modules are not shown in their sockets.*

## Safety first (read this before you touch anything)

- **Wear safety glasses.** Solder can spit.
- **Work with fresh air.** Use a fan or an open window. Don't breathe the smoke from the solder.
- **The iron is very hot.** Never touch the metal tip. Put it back in its stand every time. Unplug it when you finish.
- **Wash your hands** after soldering, and don't eat or drink while you work.
- **Tie back long hair** and keep wires and sleeves away from the iron.
- **Never power the board without an inline fuse** in the 24 V wire. A backwards supply or a short can start a fire without one.
- **Never plug or unplug the motor, or any module, while the power is on.**
- **Capacitors hold charge.** After power off, wait 30 seconds before you touch the board.
- **Never use a breadboard** for 24 V or motor wires. Use screw terminals or soldered joints.
- **Smell, smoke or a very hot part? Switch off at the power supply first**, then look.
- **Ask a mentor to watch your first power-up.**

## What the board looks like

![The bare board, front](images/bare-pcb-top.png)

*Front of the bare board (3D render). The silkscreen marks the power terminals (⊖ and ⊕), the CAN terminals (H and L), the module sockets and every part name.*

![The bare board, back](images/bare-pcb-bottom.png)

*Back of the bare board (3D render). The outlined square is where the AS5600 module goes. The edges are marked +24V, GND, CANH, CANL and the three servo outputs (PWM, 6.5V, GND).*

| | |
|:-:|:-:|
| <img src="images/assembly/bare-pcb-front-photo.jpg" alt="Bare PCB, front, photo" width="100%"><br>**Front** of a real bare board. | <img src="images/assembly/bare-pcb-back-photo.jpg" alt="Bare PCB, back, photo" width="100%"><br>**Back** of a real bare board. |


## What you need

- Soldering iron with a fine tip and a stand, solder, tweezers, flush cutters
- Multimeter, magnifying glass, safety glasses
- Inline fuse holder and a **3 A slow-blow fuse** for the first bench test, and a bench supply with a current limit if you have one
- The board and the parts in the [bill of materials](../hardware/pcb/bom/v1.3_BOM_LCSC.csv). The [schematic](../hardware/pcb/drawings/SXE-PCB-v1.3-SCH.pdf) and the silkscreen on the board show where everything goes
- **One supported driver module: BIGTREETECH TMC2209 V1.2 or MKS TMC2209 V2.0.** Other modules are not supported.

| | |
|:-:|:-:|
| <img src="images/assembly/parts-in-esd-bags.jpg" alt="Components from LCSC in ESD bags" width="100%"><br>Parts as they arrive from LCSC, in ESD bags. Keep each part in its bag until you need it. | <img src="images/assembly/bare-pcb-on-clamp.jpg" alt="Bare PCB held in a clamp" width="100%"><br>A PCB holder or clamp keeps the board steady while you solder. |


## Rules for every part

1. Match the part to the **silkscreen outline**.
2. Check **polarity** (stripe, dot, notch) *before* you solder.
3. Solder **one pin**, check the part sits flat and straight, then solder the rest.
4. A good joint is shiny and shaped like a small cone. Dull or ball-shaped means reheat it.
5. Trim the long legs with flush cutters after soldering.

## Step 1: the inductor (L1 / LBK1)

It is the only surface-mount part, and it needs space, so it goes **first**.

1. Put a little solder on one pad.
2. Hold the inductor with tweezers on the pads and reheat that pad until it settles flat.
3. Solder the other pad. Check both joints have melted solder, not just a blob.

| |
|:-:|
| <img src="images/assembly/s1-solder-inductor.jpg" alt="Soldering the inductor" width="100%"><br>Soldering the inductor (L1 / LBK1). |

## Step 2: the back side, small parts and the encoder's header pins

Turn the board over. Follow the **back silkscreen** exactly.

1. **Resistors first:** **R2 (6.2 kΩ)** and **RSV1, RSV2, RSV3 (1 kΩ)** on the **Elbow only**. Solder from the opposite side, then trim the legs.
2. **The TVS diode DPW1 (P6KE30A).** **The stripe on the part must match the stripe on the silkscreen.** It protects the 24 V input, so a backwards one will not protect anything.
3. **The male header pins for the AS5600 encoder module: the pins only, not the module.** The module is **bought with its header pins unsoldered**. Solder its own 1×3 row and 1×4 row of male header pins into the two slotted hole rows marked on the back silkscreen.
   - **Why the module waits:** the module sits over the solder points of the parts on the front. If it goes on now you cannot reach them. It is soldered on **last** (Step 3, item 6).
   - Keep the pins **straight and square** to the board: solder one pin of each row, check, then do the rest. A tilted row means a tilted module later, and the distance between the sensor chip and the motor magnet depends on it.

| | |
|:-:|:-:|
| <img src="images/assembly/s2-encoder-module.jpg" alt="The AS5600 encoder module with its header pins" width="100%"><br>The AS5600 module comes with a strip of header pins, **not soldered**. | <img src="images/assembly/s2-cut-pins.jpg" alt="Cutting the 7-pin strip into a 3-pin and a 4-pin row" width="100%"><br>Cut the 7-pin strip into a **3-pin** row and a **4-pin** row. |
| <img src="images/assembly/s2-tape-pins.jpg" alt="Taping the 3-pin and 4-pin rows in place" width="100%"><br>Tape the two rows in their slotted holes so they stay straight. | <img src="images/assembly/s2-flip-solder-1.jpg" alt="Flip the board and solder the header pins" width="100%"><br>Flip the board and solder the pins. |
| <img src="images/assembly/s2-flip-solder-2.jpg" alt="Header pins soldered, seen from the front" width="100%"><br>Pins soldered. Check they are straight and square. |

## Step 3: the front side, small to tall

Work in this order. Tick each group when it is done.

1. **Small parts: resistors, diode and small capacitors.**
   - **Resistors:** **R1 (1.5 kΩ)**, **R3 (1 kΩ)**, **R4 (10 kΩ)**. Use the multimeter if you can't read the colours.
   - **RCN1 (120 Ω, the CAN termination): Base and Elbow boards only.** These are the two ends of the bus. On Shoulder L and Shoulder R **leave RCN1 empty**: the silkscreen marks the spot, and a resistor there would load the bus.
   - **Diode D1 (1N5819):** **the stripe on the part must match the stripe on the silkscreen.**
   - **Small capacitors:** 1 µF (C1, C2, CC1), 100 nF (CCN1, CCN2, CIN_LD1) and 33 nF (CF1). They have no polarity.
   - **The CAN chip UCN1 (MCP2562):** the **notch or dot is pin 1**. Match it to the notch on the silkscreen.

| | |
|:-:|:-:|
| <img src="images/assembly/s3-place-passives.jpg" alt="Placing the small passives and diodes" width="100%"><br>Place the small passives and diodes. **Match each one to its label on the PCB.** | <img src="images/assembly/s3-diode-orientation.jpg" alt="Diode orientation matches the PCB label" width="100%"><br>**Diode stripe = stripe on the silkscreen.** |
| <img src="images/assembly/s3-tape-passives.jpg" alt="Taping the passives from the front side" width="100%"><br>Tape the parts to the board from the front so they stay put. | <img src="images/assembly/s3-flip-solder.jpg" alt="Flip the board and solder the legs" width="100%"><br>Flip the board and solder the legs. |
| <img src="images/assembly/s3-cut-excess.jpg" alt="Cutting the excess legs" width="100%"><br>Cut the excess legs with flush cutters. | <img src="images/assembly/s3-passives-done.jpg" alt="All small passives and diodes soldered" width="100%"><br>All small passives and diodes soldered. |
2. **The larger parts: the buck converter, the LDO and the big diode.**
   - **UBK1 (XL4016E1, the buck converter)** and **ULD1 (LM2940, the 5 V regulator):** the **metal tab goes on the side marked on the silkscreen**. UBK1's tab is a live switching node: **never connect its heatsink to ground.**
   - **DBK1 (MBR1060, the big diode):** **the stripe on the part must match the stripe on the silkscreen.** Test first: the lead that **beeps to the metal tab** is the cathode, and it goes in the **square pad**.

| |
|:-:|
| <img src="images/assembly/s4-larger-ics.jpg" alt="Larger parts soldered with the same tape and solder method" width="100%"><br>Same tape-and-solder method for the larger parts (UBK1, ULD1, DBK1). |

3. **Electrolytic capacitors (COUT_LD1, CDR1, COUT1, CIN1):** the **stripe is the minus side**. Match it to the marked side on the silkscreen. A backwards capacitor can burst.
   - **CDR1 is the 100 µF 50 V capacitor.** It sits **beside the driver module**, not under it. Keep it upright and flat to the board so the module clears it.

| |
|:-:|
| <img src="images/assembly/s5-electrolytics.jpg" alt="Soldering an electrolytic capacitor, following the orientation" width="100%"><br>Same method for the electrolytic capacitors. **Follow the stripe orientation.** |

4. **Headers and sockets:**
   - JMC1, JMC2 (the Super Mini) and JDR1, JDR2 (the driver module). **Tip:** plug the sockets onto the module first and solder them with the module in place, so they stay parallel.
   - J1 to J3 (servo headers) on the **Elbow only**.

| | |
|:-:|:-:|
| <img src="images/assembly/s6-cut-servo-header.jpg" alt="Cutting the servo header to 3 pins" width="100%"><br>Servo header (J1 to J3): cut to **3 pins**. | <img src="images/assembly/s6-cut-esp32-header.jpg" alt="Cutting the ESP32 socket header to 10 pins" width="100%"><br>ESP32 sockets (JMC1, JMC2): cut to **10 pins**. Cut at the gap, so you give up one pin of the strip. |
| <img src="images/assembly/s6-cut-driver-header.jpg" alt="Cutting the driver socket header to 8 pins" width="100%"><br>Driver sockets (JDR1, JDR2): cut to **8 pins**. Cut at the gap, so you give up one pin of the strip. | <img src="images/assembly/s6-headers-cut.jpg" alt="The four socket headers cut to length" width="100%"><br>The four socket headers, cut and ready. |

5. **Terminals:** the screw terminals JPW1, JPW2, JCN1, JCN2 with the wire openings facing the board edge. The JST motor connector JDR3 with its opening facing the edge. The silkscreen labels each terminal: ⊖ and ⊕ on JPW1/JPW2, H and L (also CANH, CANL) on JCN1/JCN2, +24V and GND at the board edge. Check them before wiring.
6. **Last of all: the AS5600 encoder module (U1).** Turn the board over and solder the module onto the header pins you fitted in Step 2.
   - Match the module to the silkscreen outline, with its pads on the right pins and the right way round.
   - Keep it **flat and square** to the board while you solder one pin, then check, then do the rest. Don't bend the module after it is soldered.
   - The pins stick out toward the motor, so keep that area clear.

| |
|:-:|
| <img src="images/assembly/elbow-board-finished.jpg" alt="A finished Elbow board" width="100%"><br>A finished **Elbow** board: RCN1 (120 Ω) fitted, and only one input connector pair. |

## Step 4: double-check everything

Do this before any power. Use the magnifying glass.

- [ ] Every electrolytic capacitor stripe matches the silkscreen
- [ ] Every diode stripe matches the silkscreen (D1, DBK1 on the front, DPW1 on the back)
- [ ] The UCN1 notch matches pin 1 on the silkscreen
- [ ] The encoder header pins are straight, and the AS5600 module is flat, square, and soldered on every pin (back side)
- [ ] CDR1 is the 100 µF 50 V part, stripe on the marked side, sitting upright beside the driver module
- [ ] The metal tab of ULD1 and UBK1 is on the marked side
- [ ] JDR3 and the screw terminals face the board edge
- [ ] Every joint is shiny and no two pins touch
- [ ] **Short test with the multimeter set to beep, power off, no modules in:** there must be **no beep** between 24 V and GND (JPW1), and none between the 5 V pad and GND (JMC2 pins 1 and 2). If it beeps, find the short before going on.

## Step 5: prepare the driver module

**The firmware refuses to enable the driver until the driver answers**, so the checks below matter.

Use a fine tip and very little solder, and check every change with the multimeter (beep test).

**BIGTREETECH TMC2209 V1.2**

Turn the module over. Near the **PDN** and **SPRE** labels there are two groups of three small pads (T1 and T2). **Each already has a tiny 0 Ω resistor** joining two of the three pads. Look at them before you change anything.

| | What to do |
|---|---|
| **T1** (PDN, three pads) | Usually **nothing to do**. The factory resistor already joins the middle pad to one header pin (pin 4). Test: meter on beep, touch header pin 4 and the middle pad. A beep means the link is good. If not, try pin 5 |
| **T2** (SPREAD, three pads) | **Leave as it is.** The mode (quiet or strong) is chosen in software |

**MKS TMC2209 V2.0**

| | What to do |
|---|---|
| **R9** (empty pad, 5 V pull-up) | **Leave empty** |
| Everything else | Nothing to do |


You will confirm the driver when you flash the firmware (Step 8): the Super Mini must print **"TMC2209 on UART: ok"**. If it says it is not answering, the firmware **will not enable the driver**: switch off, re-check the T1 test above, and ask for help.

## Step 6: plug in the modules (check the EN marker)

1. **Super Mini:** the silkscreen outline is labelled **SuperMini ESP32-C6**. The USB-C end goes to the end marked on the silkscreen, and it must sit flat in both sockets.
2. **Driver module:** the outline is labelled **TMC2209**. Find the **EN pin** on the module. It must be at the **EN marker** on the board, and the VM pin must be at the same end. **A module the wrong way round is destroyed when you power it.** Look at both rows.
3. **CDR1 sits beside the driver module.** With the module seated, check that the module and its pins do not touch the capacitor.
4. Do **not** connect the motor yet.

## Step 7: first power-up and checks

1. **Fit the inline fuse** in the 24 V wire. Set your bench supply to 24 V and a current limit of **0.5 A**, or ask your mentor for help.
2. Check the polarity of the supply wires, then connect them to JPW1. Switch on.
3. **Measure with the multimeter** (red probe on the point, black on GND). Switch off if anything is far off.
   - 24 V at JPW1 (the supply voltage)
   - about 6.4 V at the buck output (near COUT1)
   - about 5 V on the Super Mini's 5 V pad (JMC2 pin 1)
   - 3.3 V on JMC2 pin 3 once the Super Mini is plugged in
4. **Switch off** and wait 30 seconds.

## Step 8: next

[Flash the firmware](05-flash-the-firmware.md) and check the boot message says **"TMC2209 on UART: ok"**, then [assemble and test](06-assemble-and-test.md).

**What is on the board:** the circuit and pin details are in the [PCB design reference](reference/v1.3_PCB_Design_Reference.md). The module schematics are in [TMC2209 module schematics](reference/tmc2209-module-schematics.md).
