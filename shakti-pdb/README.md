[← all boards](../README.md)

# Shakti V1 — PDB_2027

**Team Vyadh** | SHAKTI_V1 / PDB_2027

The rover's 24 V power distribution board, with six isolated current-sense channels. Each channel uses a Hall-effect sensor that the motor wire passes through, so nothing sits in series with the motor current: no shunt, no voltage drop and no extra heat in the power path. The sensors run from their own regulated 5 V supply, kept away from motor switching noise.

The board has been fabricated and assembled, and on the bench it powers six Cytron MD20A 20 A motor drivers.

## Fabricated board

<p align="center">
  <img src="images/assembled.jpg" width="600"/>
  <br><em>Assembled: XT60s, WCS1700 sensors, L7805 regulators and output headers fitted</em>
</p>

<p align="center">
  <img src="images/test-setup.jpg" width="600"/>
  <br><em>Bench test powering six Cytron MD20A motor drivers</em>
</p>

<p align="center">
  <img src="images/fabricated-top.jpg" width="380"/>
  <img src="images/fabricated-bottom.jpg" width="380"/>
  <br><em>Bare board, top and bottom</em>
</p>

---

## Layout (rendered from the Gerbers)

<p align="center">
  <img src="images/render-top.png" width="600"/>
</p>

<p align="center">
  <img src="images/render-bottom.png" width="600"/>
  <br><em>Bottom, seen from below</em>
</p>

---

## What it does

- **Main bus:** 12 XT60 connectors in six rows for the battery inputs and power outputs. The +24 V rail runs down the middle and the ground rail down both sides, poured on both layers and stitched together with vias. The bus has no solder mask, so it can be built up with solder for extra current capacity.
- **Six current-sense channels:** six more XT60s around the edge, one for each channel. Each one's wire passes through a WCS1700 Hall sensor, so every channel's current can be read without touching the power path.
- **Clean sensor supply:** three L7805 regulators step 24 V down to 5 V, and each powers two sensors.
- **ADC outputs:** each sensor's 0–5 V output is scaled to 0–3.3 V and filtered, then brought out on its own 2-pin header for the MCU's ADC.

---

## What's on the board

| Part | Role |
|------|------|
| XT60 (×18) | 12 on the main bus, 6 on the sense channels |
| Winson WCS1700 (×6) | Hall-effect current sensor, ±70 A DC, 36 mV/A typical at 5 V, 9 mm through-hole for the conductor |
| ST L7805CDT-TR (×3) | 5 V / 1.5 A linear regulator, TO-252, 10–35 V input. Powers the sensors (U1–U3) |
| Nichicon UCD1V101MNL1GS (×3) | 100 µF 35 V SMD electrolytic between the 24 V bus and each regulator input, absorbing switching spikes from the motors (C9, C10, C13) |
| Ceramic capacitors | Regulator input and output decoupling (C11, C12, C14–C17) |
| Resistor divider + capacitor (×6) | Scales each sensor's 0–5 V output to 0–3.3 V and filters it (R1–R12, C1–C6) |
| 2-pin 2.5 mm header (×6) | One sensor output per channel to the MCU |

---

## Current sensing

<p align="center">
  <img src="images/sense-channel.png" width="480"/>
</p>

Each channel's power lead runs from its XT60 through the 9 mm hole in a WCS1700. The Hall IC inside measures the conductor's magnetic field, so the sensor leads are electrically isolated from the 24 V power path. The sensor's two large pins are mechanical mounts only. Its three 1.27 mm-pitch signal pins (VDD, GND, VOUT) connect to the conditioning circuit.

- **Output:** ratiometric. With a 5 V supply it sits at 2.5 V for zero current and moves 36 mV/A typical, covering ±70 A across 0–5 V.
- **Scaling:** a resistor divider brings 0–5 V down to 0–3.3 V for a 3.3 V MCU, and a capacitor filters it before the header.
- **Resolution:** at the ADC that is about 24 mV/A, which works out to roughly 34 mA per step on a 12-bit, 3.3 V ADC (from the datasheet's typical sensitivity).

---

## Sensor power

<p align="center">
  <img src="images/regulator.png" width="480"/>
</p>

The WCS1700 is sensitive, and because its output is ratiometric, any noise on its supply shows up directly in the current reading. The sensors therefore run from dedicated 5 V supplies instead of anything shared with the motors:

- Each L7805 is fed from the 24 V bus through a 100 µF bulk electrolytic that absorbs spikes from motor switching.
- Ceramic capacitors decouple each regulator's input and output.
- Each regulator powers only two sensors, so its load is a few milliamps. Dropping 24 V to 5 V at that load is about 0.1 W per regulator.
- The tab pads have thermal vias to the bottom layer.

---

## PCB

- 2 layers, 97 × 112 mm, rounded corners, designed in Altium Designer 26
- The main bus is poured on both layers and left without solder mask for solder build-up
- About 260 vias, most of them stitching the bus pours together
- Each sense-channel XT60 pin lands on its own via-stitched copper pad for soldering the wire
- Signal traces: 0.5–1.0 mm. Regulator feed traces from the bus: 1.78 mm
- Silkscreen: Team Vyadh logo, SHAKTI_V1 / PDB_2027 on top, and the motto "शक्ति अनंत, सीमा शून्य" on the bottom

---

*Team Vyadh, Mars rover | ECE, VIT Vellore — Altium Designer*
