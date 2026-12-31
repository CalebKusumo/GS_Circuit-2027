# GS_Circuit

LED night-light for GSA activity

## Notes from aftermath of 2026

### Hardware

* Light sensor wired incorrectly:
  <br>Emitter should go to GND
  <br>Collector should go through resistor to VCC
* Light sensor needs to go to an ADC pin.  This is tricky as there are so few pins.
  
Here is the table of ATTiny85 pins:

|            Other | GPIO | # | # | GPIO | Other           |
|-----------------:|------|---|:--|------|-----------------|
| nRST/<b>ADC0</b> | PB5  | 1 | 8 |      | VCC             |
|      <b>ADC3</b> | PB3  | 2 | 7 | PB2  | SCK/<b>ADC1</b> |
|      <b>ADC2</b> | PB4  | 3 | 6 | PB1  | MISO            |
|              GND |      | 4 | 5 | PB0  | MOSI            |
|                  |      |   |   |      |                 |

We need to avoid pins 5, 6, 7 and 1 if we want to use ISP.
<br>That leaves 2, 3 as ADC pins.  Those are used for LEDs to avoid conflict with the ISP.
<br>So no obvious solution, as the LEDs and light sensor cannot share pins with the ISP.

Propose to add 1 or 2 BS170 MOSFETs to drive the LEDs.  Then these
pins can share the ISP pins with no problem.

See below for proposed circuit changes.  One might want a pull-down
on the MOSFET gate(s).

<p>
<img src="Images/mosfet_photo_example.png">

## Version 2 board (2026-12)

This replaces the board built in January 2026 (`GS_NIGHT_LIGHT_V1`).

| Front | Back |
|-------|------|
| <img src="Images/board_v2_front.png" width="400"> | <img src="Images/board_v2_back.png" width="400"> |

### Circuit changes

| | V1 (old) | V2 (new) |
|---|---|---|
| LED drive | Each LED driven directly by its own pin (PB3, PB4) | Both LEDs switched together by one BS170 (Q2) from PB4 |
| LED off at power-up / during ISP | No pull-down | 10K pull-down (R5) on the Q2 gate |
| Light sensor (S1) | On PB1, shared with MISO, not an ADC pin | On PB3 (ADC3), not shared with ISP |
| Sensor wiring | Reversed (see notes above) | Emitter to GND, collector to PB3 and through 10K (R3) to VCC |
| Reset pull-up (R4) | No value given | 10K |
| Button (SW1) | LC1258, same part as the power switch | CT11029.5F100 6 mm tactile switch, still on PB0 |
| Test points | None | TP1 (VCC) and TP2 (GND) |

### Layout changes

| | V1 (old) | V2 (new) |
|---|---|---|
| Outline | 89 x 76 mm rounded rectangle | 90 mm circle |
| Mounting | Four M4 corner holes | No corner holes; the two battery holder screw holes remain |
| LEDs | At the left and right edges | 5 mm LEDs either side of the button, level with the board center |
| Button | Top left | Center of the board |
| ISP header (J1) | Back | Front, in line with the LEDs |
| Resistors | Back | Front |
| Light sensor | Top edge | Top edge, in line with the battery holder screw holes and SW2 |
| Power switch (SW2) | Front, top right | Back, bottom edge |
| Battery track | 0.2 mm | 0.5 mm |
| Copper around screw holes | Not kept clear | Circular fill-free areas |
| Silkscreen | Logo was a reference image, so it did not print | Logo is real silkscreen; `LONG` labels repositioned for D1, D2 and S1 |

3D models were added for the button, the power switch and the Keystone 2464
battery holder.

### Before building

* **The files in `KiCad/GS_Circuit/gerber` are still for V1.**  Export new
  Gerber and drill files before ordering.
* The enclosure files in `Case` were made before this board and have not been
  checked against the new round outline.
* Program through J1 with the batteries out (or SW2 off), and don't press the
  button while programming: it connects MOSI to GND.

### Checks

KiCad 10 DRC: 0 errors, 0 unconnected, 4 silkscreen warnings around SW2.
The schematic and board netlists match.  ERC reports only two "power pin not
driven" errors, because the batteries connect through a switch.

## Schematic

<p>
<img src="Images/GS_Circuit.svg">
