# 4. Build the PCB

**Status: draft.** The v1.3 layout is finished but **has not been built yet**. The same electronics (the driver, STEP/DIR and the motor) were tested on the bench on an earlier revision of the board, but not yet on a full arm. Check every part name against the **silkscreen on your board**. The silkscreen is always right. The names here match the final design.

Every step starts with a table of the parts it needs, and each photo has its instructions beside it. Renders of the board and photos of the bare board are in the [board pictures](images/README.md).

## Safety first (read this before you touch anything)

- **Wear safety glasses.** Solder can spit.
- **Work with fresh air.** Use a fan or an open window. Don't breathe the smoke from the solder.
- **The iron is very hot.** Never touch the metal tip. Put it back in its stand every time. Unplug it when you finish.
- **Wash your hands** after soldering, and don't eat or drink while you work.
- **Tie back long hair** and keep wires and sleeves away from the iron.
- **Never power the board without a current limit or a fuse.** On the bench, use a supply with the **current limit set to 1 A** (set it before you connect the board). If your supply has no current limit, put an inline **3 A slow-blow fuse** in the 24 V wire instead. A backwards supply or a short can start a fire without one of these. The arm's own power supply has no current limit, so it always needs an inline fuse.
- **Never plug or unplug the motor, or any module, while the power is on.**
- **Capacitors hold charge.** After power off, wait 30 seconds before you touch the board.
- **Never use a breadboard** for 24 V or motor wires. Use screw terminals or soldered joints.
- **Smell, smoke or a very hot part? Switch off at the power supply first**, then look.
- **Ask a mentor to watch your first power-up.**

| Photo | What it shows |
|:-:|---|
| <img src="images/assembly/workspace.jpg" alt="A soldering bench with a fume extractor, soldering station and parts in ESD bags" width="320"> | **A typical bench:** a fume extractor pointed at the work, a temperature-controlled soldering station with a tip cleaner, solder, and the parts kept in their ESD bags. |

## What you need

| Tool or part | What for |
|---|---|
| Soldering iron with a fine tip and a stand, solder | Every joint |
| Tweezers, flush cutters | Holding small parts, trimming legs |
| Multimeter, magnifying glass, safety glasses | Checks and safety |
| Bench supply with a current limit, set to **24 V and 1 A** | First power-up. **No current limit on your supply?** Use an inline fuse holder and a **3 A slow-blow fuse** in the 24 V wire instead |
| The board and the parts in the [bill of materials](../hardware/pcb/bom/v1.3_BOM_LCSC.csv) | The [schematic](../hardware/pcb/drawings/SXE-PCB-v1.3-SCH.pdf) and the silkscreen show where everything goes |
| **One supported driver module: BIGTREETECH TMC2209 V1.2 or MKS TMC2209 V2.0** | Other modules are not supported |

| Photo | What to do |
|:-:|---|
| <img src="images/assembly/parts-in-esd-bags.jpg" alt="Components from LCSC in ESD bags" width="260"> | **Parts arrive in ESD bags** from LCSC. Keep each part in its bag until you need it. |
| <img src="images/assembly/bare-pcb-on-clamp.jpg" alt="Bare PCB held in a clamp" width="260"> | **Hold the board steady.** A PCB holder or clamp keeps it still while you solder. |

## Rules for every part

1. Match the part to the **silkscreen outline**.
2. Check **polarity** (stripe, dot, notch) *before* you solder.
3. Solder **one pin**, check the part sits flat and straight, then solder the rest.
4. A good joint is shiny and shaped like a small cone. Dull or ball-shaped means reheat it.
5. Trim the long legs with flush cutters after soldering.
6. **Iron temperature: start at 300 °C** for every part except the inductor. If the solder does not melt properly, raise it in steps up to **350 °C**. Don't go higher than you need: heat can damage the ICs and capacitors. (The inductor in Step 1 is the exception: it starts at 350 °C, up to 400 °C.)

## Step 1: the inductor (L1 / LBK1)

It is the only surface-mount part, and it needs space, so it goes **first**.

| Ref | Part | Value | Qty | Done |
|---|---|---|:-:|:-:|
| L1 / LBK1 | Inductor, surface mount (SMD) | 22 µH | 1 | ☐ |

| Photo | What to do |
|:-:|---|
| <img src="images/assembly/s1-solder-inductor.jpg" alt="Soldering the inductor on the table, held with pliers" width="260"> | **Solder the inductor (L1 / LBK1) with the board flat on the table.** A clamp is not needed here.<br>1. **Set the iron to 350 °C** to start. If the solder does not melt properly, go up to **400 °C**. This is the first part on the board, so there are no ICs around it to heat up. The higher setting is safe here.<br>2. Put a little solder on one pad.<br>3. **Hold the inductor down with pliers or tweezers**, as in the photo. It gets hot, so don't hold it with your fingers. Reheat the pad until the inductor settles flat.<br>4. Solder the other pad. Check both joints have melted solder, not just a blob. |

## Step 2: the encoder's header pins (the only thing on the back)

**Every part on this board goes on the front side. The back side only carries the AS5600 encoder module.** You never have to flip the board back and forth to fit parts: the only back-side work is these header pins now and the module itself at the end of Step 3.

Turn the board over. Follow the **back silkscreen** exactly.

| Ref | Part | Value | Qty | Watch out | Done |
|---|---|---|:-:|---|:-:|
| (encoder pins) | Male header pins for the AS5600 module | 1×3 row and 1×4 row | 1 + 1 | Pins only, not the module. **Long end through the board** | ☐ |

**The male header pins for the AS5600 encoder module: the pins only, not the module.** Follow the photos below.

**Why the module waits:** the module sits over the solder points of the parts on the front. If it goes on now you cannot reach them. It is soldered on **last** (Step 3, item 6).

| Photo | What to do |
|:-:|---|
| <img src="images/assembly/s2-encoder-module.jpg" alt="The AS5600 encoder module with its header pins" width="260"> | **Find the pins.** The AS5600 module comes with a strip of header pins, **not soldered**. |
| <img src="images/assembly/s2-cut-pins.jpg" alt="Cutting the 7-pin strip into a 3-pin and a 4-pin row" width="260"> | **Cut the strip.** Cut the 7-pin strip into a **3-pin** row and a **4-pin** row. These go into the two slotted hole rows marked on the back silkscreen. |
| <img src="images/assembly/s2-tape-pins.jpg" alt="Taping the 3-pin and 4-pin rows in place" width="260"> | **Tape the rows** in their slotted holes so they stay straight.<br>**Which way round:** each pin has a **long end and a short end**. Push the pins in from the **back**, so the **long end goes through the board and comes out on the front**, and the **short end stays on the back**. The module goes on the short ends later. This way the soldered pins do not stick out past the module, where they could touch the motor and short. |
| <img src="images/assembly/s2-flip-solder-1.jpg" alt="Flip the board and solder the header pins" width="260"> | **Flip the board and solder the pins** from the front, on the **long ends**. Solder one pin of each row, check, then do the rest. |
| <img src="images/assembly/s2-flip-solder-2.jpg" alt="Header pins soldered, seen from the front" width="260"> | **Pins soldered.** Check they are **straight and square** to the board. A tilted row means a tilted module later, and the distance between the sensor chip and the motor magnet depends on it. |

## Step 3: the front side, small to tall

**Everything in this step goes on the front side.** Work in this order. **Tick the box in the Done column** of each table when the part is soldered.

### Item 1: small parts (resistors, diodes, small capacitors, CAN chip)

| Ref | Part | Value | Qty | Watch out | Done |
|---|---|---|:-:|---|:-:|
| R1 | Resistor | 1.5 kΩ | 1 | | ☐ |
| R2 | Resistor | 6.2 kΩ | 1 | | ☐ |
| R3 | Resistor | 1 kΩ | 1 | | ☐ |
| R4 | Resistor | 10 kΩ | 1 | | ☐ |
| RSV1, RSV2, RSV3 | Resistor | 1 kΩ | 3 | **Elbow only** | ☐ |
| RCN1 | Resistor (CAN termination) | 120 Ω | 1 | **Base and Elbow only** | ☐ |
| D1 | Diode (1N5819) | | 1 | **Stripe matches the silkscreen** | ☐ |
| DPW1 | TVS diode (P6KE30A) | | 1 | **Stripe matches the silkscreen** | ☐ |
| C1, C2, CC1 | Capacitor | 1 µF | 3 | No polarity | ☐ |
| CCN1, CCN2, CIN_LD1 | Capacitor | 100 nF | 3 | No polarity | ☐ |
| CF1 | Capacitor | 33 nF | 1 | No polarity | ☐ |
| UCN1 | CAN chip (MCP2562) | | 1 | **Notch or dot is pin 1** | ☐ |

- **Resistors:** use the multimeter if you can't read the colours. RSV1 to RSV3 (the servo signal resistors) are fitted on the **Elbow only**.
- **The TVS diode DPW1 (P6KE30A):** **the stripe on the part must match the stripe on the silkscreen.** It protects the 24 V input, so a backwards one will not protect anything.
- **RCN1 (120 Ω, the CAN termination): Base and Elbow boards only.** These are the two ends of the bus. On Shoulder L and Shoulder R **leave RCN1 empty**: the silkscreen marks the spot, and a resistor there would load the bus.
- **The CAN chip UCN1 (MCP2562):** the **notch or dot is pin 1**. Match it to the notch on the silkscreen.

| Photo | What to do |
|:-:|---|
| <img src="images/assembly/s3-place-passives.jpg" alt="Placing the small passives and diodes" width="260"> | **Place the small parts.** **Match each one to its label on the PCB.** Resistors, small capacitors and the diode go in the same way. |
| <img src="images/assembly/s3-diode-orientation.jpg" alt="Diode orientation matches the PCB label" width="260"> | **Diode D1: stripe = stripe on the silkscreen.** |
| <img src="images/assembly/s3-tape-passives.jpg" alt="Taping the passives from the front side" width="260"> | **Tape the parts** to the board from the front so they stay put. |
| <img src="images/assembly/s3-flip-solder.jpg" alt="Flip the board and solder the legs" width="260"> | **Flip the board and solder the legs.** One pin first, check, then the rest. |
| <img src="images/assembly/s3-cut-excess.jpg" alt="Cutting the excess legs" width="260"> | **Cut the excess legs** with flush cutters. |
| <img src="images/assembly/s3-passives-done.jpg" alt="All small passives and diodes soldered" width="260"> | **All small parts soldered.** |

### Item 2: the larger parts (buck converter, LDO, big diode)

| Ref | Part | Value | Qty | Watch out | Done |
|---|---|---|:-:|---|:-:|
| UBK1 | Buck converter (XL4016E1) | | 1 | **Tab on the marked side.** The tab is a live switching node: **never connect its heatsink to ground** | ☐ |
| ULD1 | 5 V regulator (LM2940) | | 1 | **Tab on the marked side** | ☐ |
| DBK1 | Big diode (MBR1060) | | 1 | **Stripe matches the silkscreen** | ☐ |

| Photo | What to do |
|:-:|---|
| <img src="images/assembly/s4-larger-ics.jpg" alt="Larger parts soldered with the same tape and solder method" width="260"> | **Same tape-and-solder method** for UBK1, ULD1 and DBK1.<br>- **UBK1 and ULD1:** the **metal tab goes on the side marked on the silkscreen**.<br>- **DBK1:** **the stripe on the part must match the stripe on the silkscreen.** Test first: the lead that **beeps to the metal tab** is the cathode, and it goes in the **square pad**. |

### Item 3: electrolytic capacitors

| Ref | Value | Qty | Watch out | Done |
|---|---|:-:|---|:-:|
| COUT_LD1 | 47 µF 25 V | 1 | **Stripe = minus side** | ☐ |
| CDR1 | 100 µF 50 V | 1 | **Stripe = minus side.** Sits **beside the driver module**, not under it | ☐ |
| COUT1 | 1000 µF 16 V | 1 | **Stripe = minus side** | ☐ |
| CIN1 | 470 µF 50 V | 1 | **Stripe = minus side** | ☐ |

| Photo | What to do |
|:-:|---|
| <img src="images/assembly/s5-electrolytics.jpg" alt="Soldering an electrolytic capacitor, following the orientation" width="260"> | **Same method for the electrolytic capacitors. Follow the stripe orientation.** The **stripe is the minus side**: match it to the marked side on the silkscreen. A backwards capacitor can burst.<br>**CDR1** sits **beside the driver module**, not under it. Keep it upright and flat to the board so the module clears it. |

### Item 4: headers and sockets

| Ref | Part | Cut to | Qty | Watch out | Done |
|---|---|---|:-:|---|:-:|
| JMC1, JMC2 | Female header (the Super Mini sockets) | 10 pins | 2 | | ☐ |
| JDR1, JDR2 | Female header (the driver module sockets) | 8 pins | 2 | | ☐ |
| J1, J2, J3 | Male header (servo) | 3 pins | 3 | **Elbow only** | ☐ |

**Tip:** plug the sockets onto the module first and solder them with the module in place, so they stay parallel.

| Photo | What to do |
|:-:|---|
| <img src="images/assembly/s6-cut-servo-header.jpg" alt="Cutting the servo header to 3 pins" width="260"> | **Servo header (J1 to J3):** cut to **3 pins**. Elbow only. |
| <img src="images/assembly/s6-cut-esp32-header.jpg" alt="Cutting the ESP32 socket header to 10 pins" width="260"> | **ESP32 sockets (JMC1, JMC2):** cut to **10 pins**. Cut at the gap, so you give up one pin of the strip. |
| <img src="images/assembly/s6-cut-driver-header.jpg" alt="Cutting the driver socket header to 8 pins" width="260"> | **Driver sockets (JDR1, JDR2):** cut to **8 pins**. Cut at the gap, so you give up one pin of the strip. |
| <img src="images/assembly/s6-headers-cut.jpg" alt="The four socket headers cut to length" width="260"> | **The four socket headers, cut and ready** to solder. |

### Item 5: terminals

| Ref | Part | Qty | Watch out | Done |
|---|---|:-:|---|:-:|
| JPW1, JPW2 | Screw terminal, power (⊖ and ⊕) | 2 | Wire openings face the board edge | ☐ |
| JCN1, JCN2 | Screw terminal, CAN (H and L, also CANH, CANL) | 2 | Wire openings face the board edge | ☐ |
| JDR3 | JST motor connector | 1 | Opening faces the edge | ☐ |

The silkscreen labels each terminal: ⊖ and ⊕ on JPW1/JPW2, H and L (also CANH, CANL) on JCN1/JCN2, +24V and GND at the board edge. Check them before wiring.

### Item 6: last of all, the AS5600 encoder module

| Ref | Part | Qty | Watch out | Done |
|---|---|:-:|---|:-:|
| U1 | AS5600 encoder module (soldered onto the pins from Step 2) | 1 | Flat, square, right way round | ☐ |

Turn the board over and solder the module onto the header pins you fitted in Step 2.

- Match the module to the silkscreen outline, with its pads on the right pins and the right way round.
- Keep it **flat and square** to the board while you solder one pin, then check, then do the rest. Don't bend the module after it is soldered.
- The module goes on the **short ends** of the pins. Solder them so **nothing sticks out past the module** toward the motor: a pin that pokes out can touch the motor and short.

| Photo | What it should look like |
|:-:|---|
| <img src="images/assembly/s3-encoder-soldered.jpg" alt="The AS5600 module soldered onto the back of the board" width="260"> | **The AS5600 module soldered on**, seen from the back. It sits **flat and square** inside the outlined square on the silkscreen, with its pads on every pin. |
| <img src="images/assembly/elbow-board-finished.jpg" alt="A finished Elbow board" width="260"> | **A finished Elbow board:** RCN1 (120 Ω) fitted, and only one input connector pair. |

## Step 4: double-check everything

Do this before any power. Use the magnifying glass.

| You need | |
|---|---|
| Magnifying glass | To check joints and polarity |
| Multimeter (beep setting) | For the short test |

- [ ] Every electrolytic capacitor stripe matches the silkscreen
- [ ] Every diode stripe matches the silkscreen (D1, DBK1, DPW1)
- [ ] The UCN1 notch matches pin 1 on the silkscreen
- [ ] The encoder header pins are straight, the long ends came through to the front, and the AS5600 module is flat, square, and soldered on every pin (back side)
- [ ] CDR1 is the 100 µF 50 V part, stripe on the marked side, sitting upright beside the driver module
- [ ] The metal tab of ULD1 and UBK1 is on the marked side
- [ ] JDR3 and the screw terminals face the board edge
- [ ] Every joint is shiny and no two pins touch
- [ ] **Short test with the multimeter set to beep, power off, no modules in:** there must be **no beep** between 24 V and GND (JPW1), and none between the 5 V pad and GND (JMC2 pins 1 and 2). If it beeps, find the short before going on.

## Step 5: plug in the modules (check the EN marker)

**The driver module needs no changes:** no pads to solder and no jumpers to set. Plug it in as it comes. The firmware **will not enable the driver until the driver answers over UART**, which you check when you flash it.

| You need | Silkscreen label |
|---|---|
| Super Mini ESP32-C6 | SuperMini ESP32-C6 |
| Driver module (BIGTREETECH TMC2209 V1.2 or MKS TMC2209 V2.0) | TMC2209 |

1. **Super Mini:** the silkscreen outline is labelled **SuperMini ESP32-C6**. The USB-C end goes to the end marked on the silkscreen, and it must sit flat in both sockets.
2. **Driver module:** the outline is labelled **TMC2209**. Find the **EN pin** on the module. It must be at the **EN marker** on the board, and the VM pin must be at the same end. **A module the wrong way round is destroyed when you power it.** Look at both rows.
3. **CDR1 sits beside the driver module.** With the module seated, check that the module and its pins do not touch the capacitor.
4. Do **not** connect the motor yet.

| Photo | What it should look like |
|:-:|---|
| <img src="images/assembly/s5-modules-installed.jpg" alt="Super Mini and driver module installed on the board" width="260"> | **Both modules seated.** The driver module (with its heatsink) and the Super Mini sit flat in their sockets, with the USB-C end toward the board edge, and the driver clear of CDR1. |

## Step 6: first power-up and checks

| You need | |
|---|---|
| Bench supply with a current limit, set to 24 V and 1 A | Or ask your mentor for help |
| Inline fuse holder and a 3 A slow-blow fuse | Only if your supply has no current limit |
| Multimeter | Voltage checks |

| Photo | What it should look like |
|:-:|---|
| <img src="images/assembly/s6-power-supply-settings.jpg" alt="Bench supply set to 24.00 V and 1.000 A with the output off" width="200"> | **Supply settings before you switch on:** the voltage reads **24.00 V** and the current limit **1.000 A**, with the output **OFF**. Set both with the output off, then connect the board. |

1. **Set the supply before you connect the board:** 24 V and a current limit of **1 A**, or ask your mentor for help. (If your supply has no current limit, fit the inline 3 A slow-blow fuse in the 24 V wire instead.)
2. Check the polarity of the supply wires, then connect them to JPW1. Switch on. **If the supply goes into current limit** (it shows CC, or the voltage drops), switch off and look for the fault.
3. **Measure with the multimeter** (red probe on the point, black on GND). Switch off if anything is far off.
   - 24 V at JPW1 (the supply voltage)
   - about 6.4 V at the buck output (near COUT1)
   - about 5 V on the Super Mini's 5 V pad (JMC2 pin 1)
   - 3.3 V on JMC2 pin 3 once the Super Mini is plugged in
4. **Switch off** and wait 30 seconds.

## Step 7: next

[Flash the firmware](05-flash-the-firmware.md) and check the boot message says **"TMC2209 on UART: ok"**, then [assemble and test](06-assemble-and-test.md).

**What is on the board:** the circuit and pin details are in the [PCB design reference](reference/v1.3_PCB_Design_Reference.md). The module schematics are in [TMC2209 module schematics](reference/tmc2209-module-schematics.md).
