# Manufacturing files (Gerbers)

This folder is for the **files you send to a PCB manufacturer**: the Gerber zip and the drill files.

**Status:** the v1.3 files are `SXE-PCB-v1.3-FAB.zip`. Upload the zip as it is.

The zip holds 12 files: 9 Gerber layers (F.Cu, In1.Cu, In2.Cu, B.Cu, both masks, both silkscreens, Edge.Cuts), the job file, and two drill files (`PTH` plated, `NPTH` unplated: the two 3.2 mm standoff holes).

SHA-256 of the zip: `26b77490902d95a8357373d000786170337b6ee32889206fae4ad3538fa81453`

![The bare board, front](../../../docs/images/bare-pcb-top.png)

*3D render of the bare board, front. The back is in the [build guide](../../../docs/04-build-the-pcb.md).*

Order settings (JLCPCB):

| Setting | Value |
|---|---|
| Layers | 4 |
| Thickness | 1.6 mm, default stackup (7628, 0.5 oz inner copper) |
| Surface finish | HASL |
| Impedance control | none |
| Smallest drill | 0.3 mm |
| Board size | 52 x 60 mm (the order page reads it from the files) |

See [Build the PCB](../../../docs/04-build-the-pcb.md) for what to do with the board once it arrives.
