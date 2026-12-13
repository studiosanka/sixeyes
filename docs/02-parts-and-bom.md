# 2. Order the parts

**Status: draft.** The PCB and the electronics are ready to order. The mechanical parts (printed parts, bearings, inserts, screws, filament) are not final and show as `TBD` in the [full bill of materials](#appendix-full-bill-of-materials) at the end of this page.

Three orders: the **PCB** from JLCPCB (step 1), the **electronic parts** from LCSC (step 2), then **all the other parts** (step 3). Prices are not on this page: costs are in the [budget](reference/BUDGET.md), which uses the same quantities.

## Step 1: order the PCB (JLCPCB)

You need **4 boards** (Base, Shoulder L, Shoulder R, Elbow). The same board is built four times. Order **5**, so you have one spare.

1. Go to [JLCPCB](https://jlcpcb.com) and start a new order.
2. Upload [`SXE-PCB-v1.3-FAB.zip`](../hardware/pcb/gerbers/SXE-PCB-v1.3-FAB.zip). Do not unzip it. The order page reads the board size (52 x 60 mm) from the files.
3. Set the options below. Leave everything else at the default.

| Setting | Value |
|---|---|
| Base material | FR-4 |
| Layers | 4 |
| Dimensions | 52 x 60 mm (read from the files) |
| Quantity | 5 |
| Delivery format | Single PCB |
| Thickness | 1.6 mm, default stackup |
| Colour | Green (any colour works) |
| Surface finish | HASL (with lead) |
| Impedance control | none |
| Smallest drill | 0.3 mm |

<img src="images/jlcpcb-order.png" alt="The JLCPCB order screen with the settings above" width="700">

*The JLCPCB order screen with these settings. The detected size is 60 x 52 mm, and the board price is shown on the right.*

4. Check the preview shows the board and the holes, then place the order.

**Expect to pay about US$8 (around S$10 to S$15) for the 5 boards.** **Shipping costs more than the boards:** our quote was about US$25 for UPS Express, so check the cheaper shipping options at checkout. JLCPCB prices change, so the order page is the real quote.

## Step 2: order the electronic parts (LCSC)

Resistors, capacitors, regulators, the CAN chip, the inductor, terminals, headers and the two standoffs. All of it is in one file: [`v1.3_BOM_LCSC.csv`](../hardware/pcb/bom/v1.3_BOM_LCSC.csv). The quantities are for **all four boards** and already include the minimum order quantities, so you will have some spares.

1. Make an account on [LCSC](https://www.lcsc.com).
2. Use the **BOM tool** on LCSC to upload the CSV. It matches the LCSC part numbers (the `C...` codes) and fills the cart.

<img src="images/lcsc-bom-upload.png" alt="The LCSC home page with the Upload a BOM button marked in red" width="700">

*The LCSC home page. Click **Upload a BOM** (the red square), next to the search box, and choose the CSV.*

3. **Check the BOM Mapping page** that opens after the upload (the red squares below):
   - **Row:** select the **first row of parts** (row 2, the `C55881` line), not the heading row above it.
   - **Column 1** is **LCSC Part Number** and **Column 2** is **Quantity**. LCSC fills these in for you, so just check them. The other columns do not matter.
   - Leave **Quantity Multiple** at **1**. The quantities already include the minimum order sizes.
   - Click **Create BOM**.

<img src="images/lcsc-bom-mapping.png" alt="The LCSC BOM Mapping page with the row, the two columns and the Create BOM button marked in red" width="700">

*The BOM Mapping page: row 2 selected, Column 1 = LCSC Part Number, Column 2 = Quantity, then Create BOM.*

4. **Expect to pay about S$65 (US$51)** for all four boards, before shipping. Many small parts are sold in packs, so you get spares.
5. **Remove anything you already have.** Look through the cart and delete the lines for parts you already own (resistors, headers and capacitors are common ones), so you only pay for what you need. The price in the step above drops by what you remove.
6. Check that every line is in stock before you pay. Some parts have run low before (the 6.2 kΩ resistor, the MCP2562).

## Step 3: order all the other parts

The ESP32-C6 Super Mini, the TMC2209 driver modules (**BIGTREETECH V1.2 or MKS V2.0 only**), the AS5600 encoder module, the magnets, the NEMA 17 motors, the MG996R servos, the motor leads, the wire, the fuse holder and the fasteners. The exact specification and quantity of each are in the [full table](#appendix-full-bill-of-materials). Buy them from a marketplace or a local shop.

**Roughly what to expect to pay.** Marketplace prices change daily, so these are rounded estimates from a dated price survey (October 2026), not exact prices. The line-by-line numbers are in the [budget](reference/BUDGET.md).

| Part | Qty | About (S$) |
|---|---|---|
| ESP32-C6 Super Mini | 4 | 4 to 5 each |
| TMC2209 driver module | 4 | 4 to 5 each |
| AS5600 encoder module | 4 | 2 to 5 each |
| Magnets (a pack of 10) | 1 pack | 7 |
| NEMA 17 motor, 40 mm | 4 | 5 to 9 each |
| MG996R servo | 3 | 5 to 6 each |
| Motor lead, XH 4-pin to 6-pin | 4 | 1 each |
| Wire, 22 AWG, 5 m (CAN) | 2 | 3 each |
| Wire, 16 AWG, 5 m (24 V) | 2 | 5 each |
| Inline fuse holder, 7.5 A | 1 | 2 |
| **Total for this step** | | **about 100** |

The mechanical parts (bearings, screws, inserts, filament) are not priced yet.

Next: [Print the mechanics](03-print-the-mechanics.md).

## Appendix: full bill of materials

This is the shopping list for one arm (four joint boards). The same list is in [`hardware/bom/arm_BOM.csv`](../hardware/bom/arm_BOM.csv); the table below is made from it. It has **no prices**: costs are in the [budget](reference/BUDGET.md), which uses these quantities.

| Group | Item | Specification | Qty | Where to buy | In [budget](reference/BUDGET.md) | Notes |
|---|---|---|---|---|---|---|
| PCB | Joint board PCB v1.3 (bare) | 4 layers, 1.6 mm, HASL, 52 x 60 mm, 0.3 mm drills | 4 (order 5) | JLCPCB, files in hardware/pcb/gerbers | yes | One design, built four times: Base, Shoulder L, Shoulder R, Elbow. |
| PCB | LCSC parts for the 4 boards | 26 lines, see hardware/pcb/bom/v1.3_BOM_LCSC.csv (resistors, capacitors, regulators, CAN chip, inductor, terminals, headers, standoffs) | 1 order | LCSC | yes | Quantities in that file are for all four boards and include minimum order quantities. |
| Modules | ESP32-C6 Super Mini | ESP32-C6FH4, 4 MB, USB-C; check the pin layout matches the design | 4 | AliExpress / Shopee / Lazada | yes | Plugs into JMC1 and JMC2 sockets. |
| Modules | TMC2209 stepper driver module | BIGTREETECH V1.2 or MKS V2.0 only, StepStick footprint | 4 | AliExpress / Shopee / Lazada | yes | Other modules are not supported. |
| Modules | AS5600 magnetic encoder module | Bought with its header pins unsoldered: the pins are soldered to the back of the board first and the module is soldered onto them last | 4 | AliExpress / Shopee / Lazada | yes | The module goes on last (after every other part is soldered). |
| Modules | Diametric magnet | 6 mm diameter, about 2 to 3 mm thick, diametrically magnetised (N42 NdFeB) | 4 (sold in packs) | AliExpress / Shopee / Lazada | yes | Glued to the rear shaft end of the motor. Thickness to be settled on the first real motor. |
| Modules | Heatsink for UBK1 (XL4016) | TO-220 heatsink with silicone pad and shoulder washer; insulated, never grounded | 4 | Local electronics store | no | Left out of the budget calculation. |
| Motors and servos | NEMA 17 stepper motor | 40 mm body, 1.5 to 1.7 A, 4-lead, at least about 0.4 N.m, ordinary single-shaft with an accessible rear shaft end | 4 | AliExpress / Shopee / Lazada | yes | The shoulder uses two motors on one gearbox. The rear shaft end must be reachable for the magnet. |
| Motors and servos | MG996R servo | 180 degree, metal gear | 3 | AliExpress / Shopee / Lazada | yes | Elbow board only. Check the variant: MG995, MG996R, 180 or 360 degrees. |
| Motors and servos | Motor lead | JST XH 2.54 mm 4-pin to the motor's 6-pin plug, about 10 cm | 4 | AliExpress | yes | The 4-pin XH end fits JDR3. |
| Wire and power | Wire for 24 V | 16 AWG stranded, red and black, about 5 m of each | 2 rolls | AliExpress / local | yes | Silicone or PVC. One wire per terminal. |
| Wire and power | Wire for CAN | 22 AWG, two colours, about 5 m of each, twisted by hand into a pair | 2 rolls | AliExpress / local | yes | The 120 ohm termination is a resistor on the two end boards (Base and Elbow). |
| Wire and power | Ferrules | For 16 AWG and 22 AWG wire, assorted kit | 1 kit | Local / AliExpress | no | One wire per terminal; the number needed is still to be counted. |
| Wire and power | 24 V supply | Regulated 24 V DC, at least 6.5 A, no higher than about 26 V | 1 | Local | no | Not in the budget. See the power budget. |
| Wire and power | Inline fuse and holder | Mini blade fuse holder with a 7.5 A blade fuse, in the 24 V (red) lead at the supply | 1 | AliExpress / local | yes | Required by the build guide. Blade fuses are fast-acting, rated 32 V DC. For the first bench test use a current-limited supply or a 5 A blade fuse. |
| Wire and power | USB-C cable | For flashing the Super Mini (USB only, no 24 V connected) | 1 | Local | no | Not in the budget. |
| Fasteners (electronics) | Long M3 screws (length TBD; they go through the motor) | Hold the motor on the two standoffs | 8 | Local / AliExpress | no | The M3 x 8 standoffs are on the LCSC list. Screw length is not decided (they pass all the way through the motor). Use 0.5 mm washers under the heads. Not priced yet. |
| Mechanical | 3D-printed parts | Arm, cycloidal drive, misc parts | TBD | Print yourself | TBD | According to print guide |
| Mechanical | PETG filament | 1 kg rolls | 2 (to be confirmed from the slicer) | Local / AliExpress | TBD | Check the real print mass. |
| Mechanical | Outer Bearings | ID60, OD78, H10 | 1 (per drive) | AliExpress / local | TBD | See hardware/mechanical/bearings.csv. |
| Mechanical | Shaft Bearings | ID10, 0D16, H5 | 2 (per drive) | AliExpress / local | TBD | See hardware/mechanical/bearings.csv. |
| Mechanical | Pin Bushings | ID6, OD8, H5 | 4 (per drive) | AliExpress / local | TBD | See hardware/mechanical/bearings.csv. |
| Mechanical | Threaded Dowel Pins | M4x20 (Thread M3) | 4 (per drive) | AliExpress / local | TBD | See hardware/mechanical/bearings.csv. |
| Mechanical | Heat-set inserts | M3, length to be decided | TBD | AliExpress / local | TBD | Needs inserts.csv. |
| Mechanical | Screws, nuts and washers | For the gearboxes and the arm structure | TBD | AliExpress / local | TBD | Needs fasteners.csv. |
| Mechanical | Other | Grease, tape | TBD | Local | TBD |  |

### Notes

- **LCSC parts.** The full list with LCSC part numbers is [`hardware/pcb/bom/v1.3_BOM_LCSC.csv`](../hardware/pcb/bom/v1.3_BOM_LCSC.csv). Quantities in that file are for all four boards. The LCSC cart for all four boards came to about **US$51** (checked 2026-10-21), before shipping. That includes the **minimum order quantities**: many small parts are sold in packs, so you will have spares. See [order quantities and minimums](reference/v1.3_PCB_Design_Reference.md#order-quantities-and-minimums-lcsc-checked-2026-10-21).
- **Parts not on LCSC.** Buy them from a local shop or a marketplace. More detail on each is in the "Not on LCSC" section of the [PCB design reference](reference/v1.3_PCB_Design_Reference.md).
- **Motors.** Ordinary single-shaft 40 mm NEMA17 motors are used; the magnet goes on the open rear shaft end. This is not yet checked on a real motor (see the [design reference §6](reference/v1.3_PCB_Design_Reference.md)).
- **Bearings and pins.** The sizes and counts per gearbox are in [`hardware/mechanical/bearings.csv`](../hardware/mechanical/bearings.csv).
- **Cost.** The cost of the whole arm, line by line, with low, average and high prices from a dated price survey, is in the [budget](reference/BUDGET.md). Power and wire sizing is in the [power budget](reference/POWER_BUDGET.md).
