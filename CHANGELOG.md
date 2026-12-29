# Changelog

## [Unreleased]

### Rev. 3 (2026)

Built and working. Not measured yet, so the figures below are calculated or simulated.

**Sound and hum**

- The op-amp inputs are biased from a filtered half-supply reference per channel (R23–R26, C34, C35) instead of dividers straight from the supply. 100 Hz supply ripple at the output drops from +13 dB to −42 dB. Removed R102, R112, R202 and R212.
- The cartridge load is 47 kΩ (R103 / R203) instead of 23.5 kΩ.
- Stage 2 is DC-coupled to stage 1, so nothing loads the 75 µs network. This removes a +0.7 dB treble error. Removed C104, C204, R111 and R211.
- The pickup returns (P8 pins 9/10 and 13/14) run next to their signal traces and join GND only at the input stage, through net ties NT1 and NT2. The length-tuning meanders on R IN, L OUT and R OUT are gone.
- The gain is 38 dB instead of about 34 dB, to suit B&O's MMC cartridges. R109 / R209 changed from 4.3 k to 7.5 k.
- Added 100 Ω output resistors (R113 / R213) between the op-amps and C107 / C207.

**Power and mute relay**

- The LM317 makes 20.8 V instead of 24.6 V (R19 changed from 5k6 to 4k7), so it has more headroom on a low or rippled 30 V rail.
- One capacitor (C1) at the regulator output instead of four. Removed C2, C3, C31 and C32.
- C27 and C28 moved from the power section to the supply pins of U5 and U6.
- Q1 is a BCV49 Darlington instead of a 2N2222. The B&O board also used a Darlington (MPSA13). With the 2N2222 the relay switched late or not at all at long delays.

**Connectors**

- P9 pins 2 and 4 are not connected. They were ground, which would have shorted the Beomaster 2400 remote lines on a 4004.
- P9 matches the original pin layout: 1 = L, 3 = R, 5 = signal ground, 6 = chassis.
- P10 checked against the 4004 service manual. Its power pins match B&O's 4004 module.

**Parts**

- C102 / C202 are 33 nF, the same part as C105 / C205, because WIMA makes no 39 nF. R104 / R204 (590 Ω), R105 / R205 (95.3 k) and R106 / R206 (10 k) changed to keep the time constants and gain.
- C1, C34 / C35 and C107 / C207 are ceramic instead of electrolytic.
- C103 / C203 are assembled by JLCPCB, and their value is corrected to 220 µF. Only the six film capacitors are soldered by hand.
- R108 / R208 changed to C488896 (1 %), because C870792 is out of stock.
- Every part has `Manufacturer` and `MPN` fields.

**Schematic and board**

- D5–D8 use the plain diode symbol instead of the Zener symbol.
- Merged duplicate net names: GND MB and GND CHASSIS are now GND, and L / R OUT RIAA are now L / R OUT.
- Added a 3D model to the OPA2134 footprint.
- The silkscreen says "Rev. 3, 2026".
- The files are saved with KiCad 10 and don't open in KiCad 9.

### Repository

- CI builds the fabrication files, including BOM and CPL files for JLCPCB and PCBWay, and attaches them to releases.
- CI fails on ERC errors.
- Added `scripts/riaa_response.py`, which simulates the RIAA response and draws the chart in the README.
- Fixed misspelled `LCSC PN` fields on K1 and RV1, which kept them out of the JLCPCB BOM.
- The licence is now CERN-OHL-S v2 for hardware and CC BY-SA 4.0 for documentation.

## Prototype v2 (2026)

- Converted to SMD with JLCPCB assembly. The film capacitors are still through-hole.
- LM317 regulator on the board (30 V to about 24.6 V).
- Mute relay (Omron G6K-2) with adjustable delay.
- Built and working, but hums in some turntables.

## Prototype v1 (2025)

- First through-hole prototype.
