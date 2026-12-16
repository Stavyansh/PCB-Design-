[← all boards](../README.md)

# Sirius — Power Distribution Board

**Team Vyadh** | PDB rev 2

The rover's 24 V power distribution board. It takes the battery in through XT60 inputs with reverse-polarity protection, spreads it over a wide copper bus, and feeds eight XT60 outputs. Each output has **high-side current sensing** through a **0.1 mΩ shunt resistor**, so the current drawn by every subsystem can be measured.

The rev 2 silkscreen reads *PDB_rev_2 (imperial units) (fixed rev prot) (added exposed-cu)*: this revision fixed the reverse-protection circuit and opened the solder mask over the high-current paths.

This folder holds photos of the fabricated boards; the schematic and layout files are not in this repo.

## Fabricated boards

<p align="center">
  <img src="images/fabricated-1.jpg" width="600"/>
  <br><em>Assembled: XT60 inputs at the top, reverse-protection MOSFETs beside them, a 0.1 mΩ shunt next to each output</em>
</p>

<p align="center">
  <img src="images/fabricated-2.jpg" width="600"/>
  <br><em>Bottom side: the exposed copper bus built up with solder for extra current capacity</em>
</p>

<p align="center">
  <img src="images/fabricated-3.jpg" width="600"/>
  <br><em>Back from fab: Sirius rev 2 (green) with another Team Vyadh board</em>
</p>

---

## What it does

- **Input and reverse protection:** the battery comes in through XT60 connectors at the top edge. Four MOSFETs next to them protect the board if the battery is plugged in the wrong way round. This is the circuit rev 2 fixed.
- **Main bus:** the +24 V and ground rails are wide copper pours with rows of stitching vias between layers. In rev 2 the solder mask is removed over these paths so they can be loaded with solder, which lowers resistance and heating at high current.
- **Eight sensed outputs:** every output XT60 has its own 0.1 mΩ shunt in the +24 V line (high side), so each motor driver or subsystem's current can be read separately.
- **Sense outputs:** the voltage across each shunt is brought out to headers on the board edge for an external amplifier and the MCU's ADC. There is no amplifier on the board itself.

---

## Current sensing

Each output's current flows through a 0.1 mΩ (100 µΩ) shunt placed on the **high side**, between the +24 V bus and the output connector.

**Why high side:** the ground return stays unbroken, so every load shares one solid ground with the rest of the rover. A low-side shunt would lift each load's ground by its own drop and could hide a short from the +24 V line to chassis. High-side sensing sees that fault.

**Why 0.1 mΩ:** the shunt is so small that it barely touches the power path.

| Current | Shunt voltage | Power in shunt |
|---|---|---|
| 1 A | 0.1 mV | 0.1 mW |
| 10 A | 1 mV | 10 mW |
| 20 A | 2 mV | 40 mW |
| 50 A | 5 mV | 250 mW |

(V = I × 0.1 mΩ, P = I² × 0.1 mΩ.)

Even at 20 A, a motor driver loses only 2 mV and the shunt warms by a fraction of a watt, so it needs no heatsinking and costs the drivers nothing in voltage.

**What the reading needs:** the trade-off is a very small signal sitting on top of 24 V.

- Both shunt terminals are at about 24 V, so the signal cannot go straight into a 3.3 V ADC. It needs a **high-side current-sense amplifier** (or a differential amplifier) that rejects the 24 V common-mode voltage.
- 2 mV at 20 A is small, so the amplifier needs a high gain. With a gain of 200, for example, 20 A gives 0.4 V, and the 3.3 V ADC range covers about 165 A.
- At these levels the amplifier's offset voltage matters. A 10 µV offset is already 0.1 A of error, so a low-offset, zero-drift part suits these shunts best.
- Motor drivers switch fast, so the sense lines benefit from a small RC filter before the ADC.

---

## Revision history

| Rev | Changes |
|---|---|
| 1 | First fabricated version |
| 2 | Fixed the reverse-protection circuit; removed the solder mask over the high-current paths (exposed copper) |

---

## Related boards

- [Shakti V1](../shakti-pdb/): the next rover PDB, which senses current with isolated Hall-effect sensors (WCS1700) instead of shunts, so nothing sits in series with the motor current.
- [PDB splitter (Tritium / Trident)](../pdb-splitter/): 3-in / 6-out splitter with a 1 mΩ shunt per channel.
