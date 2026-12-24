# STI Thermal Switch Redesign

A small two-wire electronic thermal switch for freeze protection. It replaces a mechanical thermal switch, sits in series with a 120 VAC relay coil, and needs no neutral and no separate power supply. The trip temperature is adjustable.

**[View the board in 3D](https://jgh163.github.io/STI-Thermal-Switch-Redesign/)** (drag to rotate, scroll or pinch to zoom)

| Top | Bottom (the temperature sensor is RT1) |
|---|---|
| ![Top of the V3.2 board](images/top.png) | ![Bottom of the V3.2 board](images/bottom.png) |

> **Status: V3.2 is designed, simulated and rule-checked. It has not been built or tested on real hardware yet.**
> Every voltage and current on this page is calculated or simulated, not measured.
>
> **The design that was here before (V1.1) does not work.** Please don't build it. See the [Museum of failed designs](#museum-of-failed-designs).

> [!WARNING]
> This is a mains circuit. Every part of the board is live at 120 V, including the net named GND. It is a control, not a certified safety device.

## What it does

The switch and the relay coil are wired in series across the 120 V line:

```mermaid
flowchart LR
    H[120 V hot] --> F[Fuse] --> S[This switch] --> K[Relay coil] --> N[Neutral]
```

| Sensor | Switch | Relay coil gets | Result |
|---|---|---|---|
| Warms past about 60 °F | closes | about 120 V, 11.7 mA | relay pulls in: normal |
| Cools to about 40 °F | opens | about 3 V, 0.11 mA | relay drops out: **alarm** |

Losing power or breaking a wire also drops the relay out, so those faults raise the alarm. Some faults inside the board can still hold the relay on (see [Limits](#limits)).

Between 40 °F and 60 °F the switch keeps its last state, so it doesn't chatter. After a power cut of about 1.2 seconds or more in that range, it normally restarts open (alarm) and stays open until 60 °F, but that is not guaranteed.

![Simulated plot: the relay coil goes from 120 V to about 3 V when the sensor cools below 40 °F, and back to 120 V above 60 °F](images/simulation-result.png)

K-2 in the plot is the relay this switch controls: a Schneider 782XBXM4L-120A with a 120 VAC, 4430 Ω coil. All coil figures on this page are for that relay. For any other relay, check its release voltage and work out the cold coil voltage again.

## The hard part

A two-wire switch has no neutral, so it can only power itself through the load it is switching. That creates two opposite problems:

- **Switch open:** the current that powers the board also flows through the relay coil. Too much of it and the relay never lets go. The relay used here is only sure to drop out below **18 V**.
- **Switch closed:** there is almost no voltage left across the board to power it.

Every version before V3 got the first one wrong.

## How V3.2 works

```mermaid
flowchart TD
    AC["Two AC wires: J1 and J2"] --> SW["Main switch: Q1 + Q2"]
    AC --> R["D1, D2, R1: rectifier"]
    R --> REG["Q3 + D3: low-current supply"]
    REG --> VDD["C1, C2: stored supply, about 8 to 12.5 V"]
    VDD --> T["U1, first half: is it cold?"]
    RT["RT1 sensor + RV1 trimmer"] --> T
    VDD --> V["U1, second half: is the supply high enough?"]
    REF["U2: 1.25 V reference"] --> V
    T -- "cold: pull gate low, through D5" --> G["Gate of Q1 and Q2"]
    V -- "supply OK: gate high, through R11" --> G
    G --> SW
```

1. **Main switch (Q1, Q2).** Two 600 V MOSFETs back to back, with their sources joined to the board's own ground. When their gate is low they block both halves of the AC wave. No capacitor bridges the switch to feed the coil.
2. **Supply while open (D1, D2, R1, Q3, D3).** Q3 is a 450 V depletion-mode MOSFET (one that is on until its gate is pulled negative). It keeps C1 and C2 at about 12.5 V. It only passes the current the circuit uses, so the coil sees about 0.11 mA.
3. **Supply while closed.** The board runs from C1 and C2. When they fall to about 8 V, the second half of U1 opens the switch for a brief moment inside one AC cycle, the capacitors recharge, and it closes again. In simulation the coil still gets 119.8 to 120.0 V. R8 and R9 set the voltage at which the switch may turn on: about 9.2 V with R8 = 1.3 MΩ, or 8.5 V with 1.2 MΩ.
4. **Temperature sensing (RT1, RV1, U1).** RT1 is an NTC thermistor: its resistance rises as it gets colder. U1 holds two very low power comparators, which switch their output depending on which input is higher. The first compares the thermistor divider with half the supply, so changes in the supply voltage cancel out.
5. **Hysteresis (R5).** This makes the 20 °F gap between opening and closing.
6. **Cold overrides the supply check (D5).** When it is cold, D5 pulls both the gate and the supply check low, so in normal operation the supply circuit can't turn the switch back on. A failed part still can (see [Limits](#limits)).
7. **Protection.** D6 clamps voltage spikes from the relay coil. D7 keeps the supply within U1's limit.

## Specifications

| Item | Value |
|---|---|
| Line | 120 VAC, two wires, in series with the load |
| Load | the relay above (11.7 mA coil), or a resistive load up to 100 mA. Larger coils are not proven. Not for 1 A |
| Opens / closes | about 40 °F / 60 °F, once the trimmer is set |
| Adjustment range (opens at) | about 20 °F to 87 °F. Clockwise is warmer |
| Coil when open (cold) | about 3 V, 0.11 mA at the 40 °F setting. About 6 V with the trimmer fully clockwise. Calculated worst case about 11 V |
| Coil when closed (warm) | about 120 V, 11.7 mA |
| Board | about 30 × 22 mm, 2 layers, parts on both sides |
| Main parts | IPN60R360P7S ×2, DN3545, TLV3702, REF1112, 100 kΩ trimmer |

## Setting the temperature

| Trimmer RV1 | Opens (alarm) | Closes again |
|---|---|---|
| fully clockwise (bench test only) | 87 °F | 95 °F |
| turned back a quarter of its travel from fully clockwise | 61 °F | 75 °F |
| turned back a little past halfway from fully clockwise | 40 °F | 60 °F |
| fully counter-clockwise | 20 °F | 49 °F |

The trimmer has a 20 % tolerance, so every board has to be set by test, not by position. The clockwise end lets you make it trip and reset at room temperature on the bench. The counter-clockwise end can be anywhere from 12 to 29 °F, which is below freezing, so don't leave it there.

To set it, after the board is coated and mounted:

1. Disconnect the mains and the 120 V relay. That relay will not pull in on 24 V.
2. Connect an isolated 24 V DC supply, limited to 0.25 A, in series with a small 24 V relay or lamp.
3. Start with the trimmer fully counter-clockwise and the sensor above 62 °F.
4. Hold the metal at 40 °F for 5 minutes, then turn slowly clockwise until the load switches off.
5. Warm it, cool it again, and check that it repeats.

The trimmer is live at 120 V in use. Turn it only with the power off or on the isolated 24 V supply.

## Museum of failed designs

**[Visit the museum](https://jgh163.github.io/STI-Thermal-Switch-Redesign/museum.html)** for bigger pictures and what each board taught.

The relay needs less than 18 V to be sure of letting go. Every board before V3 powered itself through a capacitor, C2, in series with the relay coil. Its current flowed through the coil whether the switch was open or closed.

![With the switch open, the old boards still fed the relay coil through capacitor C2. V3.2 only passes about 0.11 mA, so the relay lets go.](images/museum/fatal-path.svg)

Three of the parts below need a word of explanation. A photorelay is a solid-state switch turned on by light. A TRIAC is an AC switch that, once triggered, stays on until the current next drops to zero. An optotriac is a TRIAC triggered by light.

The orange marks in the pictures show the exact spot that failed.

### 1. Early drafts: more voltage than the line

25 March 2026. Never finished as a board. **Relay when cold: about 244 V.**

C2 still feeds the relay coil when the photorelay is open. C2 and the coil also resonate, so the coil gets about twice the line voltage.

### 2. V1.0: the big capacitor

<img src="images/museum/v1-0.png" width="420" alt="Top of the V1.0 board with the outline of capacitor C2 marked. It covers about half of the board.">

26 to 27 March 2026. Laid out, never made. **Relay when cold: about 157 V.**

The photorelay opens as it should, but C2 sits across it and carries about 15 mA into the coil. That is more than the relay's normal 11.7 mA. Marked: the outline of C2, the capacitor that kept the relay on.

### 3. V1.1: the transistors with no ground

<img src="images/museum/v1-1.png" width="420" alt="Bottom of the V1.1 board with one pin of Q1 and one pin of Q2 circled.">

27 March to 5 April 2026. Bare boards made. **Relay when cold: about 119 V.**

The source pins of Q1 and Q2 connect only to each other, not to the board's ground. The comparator can't turn them off, so the TRIAC keeps firing and the relay gets almost full power. Marked: the source pins of Q1 and Q2.

### 4. V1.2: the backwards current

<img src="images/museum/v1-2.png" width="420" alt="Bottom of the V1.2 board with transistor Q2 and the gate pin of TRIAC D1 circled.">

5 to 10 April 2026. Laid out, never made. **Relay when cold: about 117 V.**

Current from the C2 supply now flows backwards through Q2 into the gate of the TRIAC, D1, and fires it anyway. Even with that path blocked, C2 and C4 (the capacitor that feeds the TRIAC's gate) would still leave about 91 V. Marked: Q2, and the gate pin of the TRIAC D1.

### 5. V1.3: the two missing connections

<img src="images/museum/v1-3.png" width="420" alt="Top of the V1.3 board with pin 5 of U1 and one pad of R5 circled.">

10 to 11 April 2026. Bare boards made. **Relay when cold: about 67 V, and the same when warm.**

Two pads have no copper connection: the power pin of the comparator U1, and the ground side of R5. The switch never turns on, so warm and cold look the same. With both connected, C2 would still leave about 67 V when cold. Marked: U1 pin 5 (power) and the ground pad of R5.

### 6. Rev 2_1: the weak push

<img src="images/museum/rev-2-1.png" width="420" alt="Bottom of the Rev 2_1 board with resistor R10 and pin 4 of U2 circled.">

28 April 2026. Laid out, never made. **Relay when cold: about 67 V, and the same when warm.**

The MAX6509 temperature switch chip can only pull its output down, so R10 (100 kΩ) has to light the LED inside the optotriac U2. It gives only about 0.04 mA, far too little. One of U2's two switch pins isn't connected either. Marked: R10, and pin 4 of U2.

### 7. V3.1: the near miss

<img src="images/museum/v3-1.png" width="420" alt="Bottom of the V3.1 board with resistor R11 circled.">

December 2026. Caught in review, never made. **Relay when cold: about 3 V with a strong comparator, about 29 V with a typical one if powered up cold, 113 V with a weak one.**

R11 was only 10 kΩ. If the comparator U1 is as weak as its datasheet allows, it can't pull the MOSFET gates low against R11, and the relay stays on. V3.2 fixes this with 150 kΩ. Marked: R11, the one resistor that mattered.

V3.0, the same circuit without the trimmer, had the same R11 fault and was also replaced before it was made. Please don't build any of these.

These results come from tracing the circuits and copper in the design files, and from simulation. The old boards were not measured. Some parts, including Q1 and Q2 on V1.1 and V1.2, are missing from the pictures because their 3D models are no longer available.

## How V3.2 was checked

- **Circuit simulation** in ngspice: cold, warm, temperature sweeps (sped up to about a second), power cuts, starting at different points of the AC wave, and 102 to 132 V line.
- **Worst-case parts:** 209 simulated combinations of part tolerances passed.
- **Worst-case calculation:** 33 conditions the board must meet, such as trip points, supply and part ratings, were checked with parts at their worst. Only 7 rest purely on guaranteed datasheet limits. 22 also use typical data or an assumption, including the one that the relay lets go when cold, and 4 come from simulation. All 33 hold with R8 = 1.2 MΩ. With R8 = 1.3 MΩ, 31 hold: a very unlikely mix of weak parts could leave the relay off when warm, which is the alarm side.
- **Copper check:** the factory files were traced pad by pad. All 16 nets are complete, with no opens or shorts. The same check finds both missing connections in V1.3.
- **KiCad rule checks:** no errors, and the schematic matches the board.

The first V3.2 boards are planned with R8 = 1.3 MΩ. The next version uses 1.2 MΩ.

## Limits

- **Not proven on hardware.** Test it in this order: isolated 24 V supply, connected both ways round; a 500 V DC insulation test to the mounting metal; only then 120 V, fused and through a GFCI; then a cold, damp test. If you aren't trained to work on mains, have someone who is do it. Get the equipment owner's approval first.
- **Judge a real board by current and by the relay letting go.** Expect 0.10 to 0.15 mA when cold. The coil voltage reading can vary a lot between meters.
- **Never connect it straight across the line.** There must always be a load in series.
- **Do not add a snubber across it** (a resistor and capacitor in series). Its leakage could hold the relay in.
- **Wire it on the hot side**, after a fuse. On the neutral side, leakage to the metal could hold the relay on.
- **The sensor must touch the pad.** RT1 is much shorter than D6. If the thermal pad doesn't press on RT1, a 40 °F alarm can come at about 27 °F, or never.
- **Coat it.** Moisture on a bare board can leak enough current to hold the relay on when cold. The board needs conformal coating (a thin protective varnish).
- **Insulate it.** It needs a soft insulating thermal pad and a mains-rated insulating sheet between it and any metal, and that metal must be earthed.
- **Not every fault is safe.** A shorted MOSFET, D1, D2, Q3, D6, D7, comparator or sensor, D7 fitted backwards, or a cracked joint at R4 or RV1 can leave the relay energized. The fuse will not save the board from a shorted relay coil. After any such fault, prove it still opens when cold. Test it cold at least once a year.
- **It may click once at power-up when cold**, while its capacitors charge.

## Files

| File | What it is |
|---|---|
| `index.html` | The web page with the 3D viewer |
| `board.glb` | 3D model of V3.2 (the two wire tabs are not shown) |
| `museum.html` | The museum of failed designs |
| `images/` | Board pictures and the simulation plot |

The real Q1 and Q2 have no centre lead, although the pictures show one.

The schematic, board layout, parts list, factory files and simulation files are not published here. The V1.1 model is still in this repository's history.
