# hexapod-cradle

A 3D-printed cradle that holds [Olli's hexapod](https://github.com/olli-io/hexapod-build). It bolts to a cheese plate with standard 1/4"-20 and 3/8"-16 threads, so the robot can go on a tripod, magic arm or suction cup.

<img src="images/PXL_20261230_101433941.jpg" width="500" alt="Hexapod mounted in the cradle on a magic arm and suction cup">

The hexapod can be held in either of two ways:

- **Velcro straps** through the slots in the wings.
- **Bolts** straight through the cradle wings and bottom cover into the robot's main frame.

![Renders of the cradle from above and below](images/Cradle.jpg)

## Hardware

To mount the cradle to the plate:

- 4x M6x12mm DIN 912 bolts
- 4x M6 nuts
- 1x [SmallRig Mounting Cheese Plate 1598](https://www.smallrig.com/au/smallrig-mounting-cheese-plate-1598.html)

To hold the robot, use one of:

- 4x M3x25mm DIN 912 bolts
- 2x 200mm Velcro hook-and-loop straps

Mounting gear shown in the photos:

- [iFootage Spider Crab Magic Arm MA5-6](https://www.ifootagegear.com/products/spider-crabs-magic-arms?variant=41213601284139)
- [iFootage Spider Crab Vehicle Suction Cup](https://www.ifootagegear.com/products/ifootage-spider-crab-vehicle-suction-cup?variant=40030588665899)

## Printing

Files:

- [`hexapod-cradle-1681-adjustable-x1.3mf`](hexapod-cradle-1681-adjustable-x1.3mf)
- [`hexapod-cradle-1681-adjustable-x1.step`](hexapod-cradle-1681-adjustable-x1.step)

PrusaSlicer settings for the stock high-flow 0.4 nozzle:

| Setting  | Value |
|----------|-------|
| Printer  | Original Prusa MK4S, HF0.4 nozzle |
| Print    | 0.20mm STRUCTURAL @MK4S 0.4 |
| Filament | Prusament PETG (or your brand's PETG) |

Change from the preset:

| Setting    | Value      | Preset   |
|------------|------------|----------|
| Perimeters | 4          | 2        |
| Infill     | 35% gyroid | 15% grid |
| Supports   | Yes        |          |
| Brim       | None       |          |

- Orientation: as loaded, flat side down
- Sheet: textured

## Assembly

The M6 bolts go up through the four end slots of the plate into nuts in the cradle. The slots allow about 7mm of adjustment each way left/right and 12mm front/back.

![How the cradle, plate and M6 hardware stack up](images/assembly-view.png)

### Bolting the hexapod to the cradle

The M3x25 screws go in from below, through the cradle wings and the existing bottom cover holes, into the brass M3 inserts in the main frame.

<img src="images/bolt-throw-assembly-option.png" width="500" alt="Bolt-through assembly option">

## Photos

| | | |
|---|---|---|
| <img src="images/PXL_20261222_090256121.jpg" width="260" alt="Build photo"> | <img src="images/PXL_20261222_090301543.jpg" width="260" alt="Build photo"> | <img src="images/PXL_20261224_045841769.jpg" width="260" alt="Build photo"> |
| <img src="images/PXL_20261224_045845791.jpg" width="260" alt="Build photo"> | <img src="images/PXL_20261230_015859722.jpg" width="260" alt="Build photo"> | <img src="images/PXL_20261230_015909216.jpg" width="260" alt="Build photo"> |
| <img src="images/PXL_20261230_101429429.jpg" width="260" alt="Build photo"> | <img src="images/PXL_20261230_101433941.jpg" width="260" alt="Build photo"> |
