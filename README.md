# BeoGram 4002 RIAA Preamp

[![KiCad](https://github.com/leicht-io/BeoGram-4002-RIAA/actions/workflows/kicad.yml/badge.svg)](https://github.com/leicht-io/BeoGram-4002-RIAA/actions/workflows/kicad.yml)

An open-source RIAA phono preamplifier for the Bang & Olufsen BeoGram 4002 and 4004. It replaces B&O's muting module (PCB 8), so the turntable can be connected to a line input.

![PCB render](./images/RIAA.png)

| | |
|---|---|
| **Status** | Rev. 3 (SMD), built and working. Not measured yet. |
| **Tool** | KiCad 10 |
| **Board** | 2-layer, 1.6 mm, about 112 × 202 mm |

## How it works

Each channel has two op-amp stages (OPA2134) with a passive network between them:

- **Stage 1** (U5A / U6A) sets the 3180 µs and 318 µs part of the RIAA curve.
- **A passive RC network** sets the 75 µs part.
- **Stage 2** (U5B / U6B) adds a flat gain of 4.75.

The total gain is about 38 dB at 1 kHz. A B&O MMC cartridge gives 2.5–3 mV, so the output is about 200–250 mV. The cartridge load is 47 kΩ.

An LM317 makes 20.8 V for the op-amps from the turntable's unregulated 30 V rail. A relay shorts both outputs to ground until the turntable's `RELAY ON` signal has been present for a while. RV1 sets that delay.

The [design notes](./docs/design-notes.md) explain the circuit and the part choices.

### Simulated response

![Simulated RIAA response: rev. 3 follows the RIAA curve within 0.1 dB from 50 Hz to 20 kHz; v2 rises to +0.7 dB at 10–20 kHz](./images/riaa-response.svg)

Simulated with nominal part values, an ideal source and a 47 kΩ amplifier input.

| Frequency | Rev. 3 deviation | v2 deviation |
|---|---|---|
| 20 Hz | −0.63 dB | −0.85 dB |
| 50 Hz | −0.08 dB | −0.23 dB |
| 100 Hz | +0.03 dB | −0.12 dB |
| 1 kHz | 0 (reference) | 0 (reference) |
| 10 kHz | −0.02 dB | +0.70 dB |
| 20 kHz | −0.03 dB | +0.73 dB |

The coupling capacitors cause the roll-off below 50 Hz. The RIAA film capacitors have a 5 % tolerance, so real boards will vary.

To redraw the chart after a value change, edit the values in `scripts/riaa_response.py` and run `python3 scripts/riaa_response.py images/riaa-response.svg`.

## Connectors

Pin *n* of B&O's 9-pin P8 and P10 is pins 2*n*−1 and 2*n* on this board.

**P8, from main PCB** (2×9, 2.54 mm)

| Pin | Signal |
|---|---|
| 1, 2 | RELAY ON |
| 3, 4 | GND (main board) |
| 5, 6 | Pickup cable shields (GND) |
| 7, 8 | L IN (pickup) |
| 9, 10 | L pickup return (joins GND only at NT1) |
| 11, 12 | R IN (pickup) |
| 13, 14 | R pickup return (joins GND only at NT2) |
| 15, 16 | 21 V (relay supply) |
| 17, 18 | 30 V (preamp supply) |

**P10, from keyboard** (2×9, 2.54 mm). Passes power from P8 to the keyboard. The other pins are not connected.

| Pin | Signal |
|---|---|
| 3, 4 | 30 V |
| 11, 12 | 21 V |
| 13, 14 | GND |

**P9, output** (1×6, 2.54 mm). Same pin layout as the original, so the turntable's output harness fits.

| Pin | Signal |
|---|---|
| 1 | L OUT (DIN pin 3) |
| 3 | R OUT (DIN pin 5) |
| 5 | GND, signal ground (DIN pin 2) |
| 6 | GND, chassis |
| 2, 4 | Not connected |

### BeoGram 4004

The 4004's original module also holds the remote control circuit for the Beomaster 2400. This board does not. The turntable's own keys work, but the Beomaster can't start, pause or stop it. The 4004 harness has two extra wires for this on P9 pins 2 and 4. It can be plugged in as it is.

## Fabrication files

Gerbers, BOMs and pick-and-place files are not in the repository. CI builds them from the KiCad files:

- **Tagged versions:** see [releases](https://github.com/leicht-io/BeoGram-4002-RIAA/releases).
- **Latest `main` or a PR:** open the [KiCad workflow run](https://github.com/leicht-io/BeoGram-4002-RIAA/actions/workflows/kicad.yml) and download the `fabrication` artifact. You need to be logged in to GitHub.
- **Locally:** use *File → Fabrication Outputs* in KiCad, or the commands in [`kicad.yml`](./.github/workflows/kicad.yml).

| File | Contents |
|---|---|
| `RIAA-bom-full.csv` | Every part. The `Assembly` column shows which ones are soldered by hand on a JLCPCB board. |
| `RIAA-bom-jlcpcb.csv`, `RIAA-cpl-jlcpcb.csv` | JLCPCB SMT assembly, without the film capacitors. |
| `RIAA-bom-pcbway.csv`, `RIAA-cpl-pcbway.csv` | PCBWay turnkey assembly. The BOM has every part, the CPL only the surface-mount parts. |

## Building one

1. Order the board with assembly, using the gerber zip and the BOM and CPL files for your fab. Check part rotations and the polarity of diodes and electrolytic capacitors in the fab's preview. If a 0.1 % resistor is out of stock, a 1 % part of the same value is fine.
2. JLCPCB boards only: solder the film capacitors C101, C102, C105, C201, C202 and C205 by hand. C102, C105, C202 and C205 set the RIAA curve, so use matched or tight-tolerance parts if you can.
3. Set the unmute delay with RV1, from about 1 s to 8 s.
4. Install the board in the turntable in place of PCB 8.

This board connects to the turntable's 30 V supply, and a wiring mistake can damage the turntable. You build and install it at your own risk.

If you build one, please post a build report issue. Questions go in [Discussions](https://github.com/leicht-io/BeoGram-4002-RIAA/discussions).

## To do

- [ ] Measure RIAA deviation, noise and THD.
- [ ] Compare hum with v2, which hummed in some turntables. If your board hums, see the [design notes](./docs/design-notes.md#hum-and-ground-loops).
- [ ] Write an installation guide with photos.

## Repository layout

```
RIAA.kicad_*                KiCad project, schematic and board
parts/                      OPA2134 footprint
3d-parts/                   STL files for the 3D-printed board guides
docs/                       Design notes
images/                     Render and response chart
scripts/make_bom.py         Builds the BOM and CPL files
scripts/riaa_response.py    Simulates the RIAA response and draws the chart
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) if you want to help, and [CHANGELOG.md](./CHANGELOG.md) for what changed between revisions.

## License

- Hardware (KiCad, STL): [CERN-OHL-S-2.0](./LICENSE)
- Documentation and images: [CC BY-SA 4.0](./LICENSE-DOCS)
- Scripts: GPL-3.0-or-later

Provided as is, without warranty. Not affiliated with or endorsed by Bang & Olufsen.

Made by Christian Leicht, [leicht.io](https://github.com/leicht-io).
