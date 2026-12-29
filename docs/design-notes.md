# Design notes

How the rev. 3 board works. Part references are for the left channel (1xx). The right channel is the same with 2xx.

Rev. 3 is built and works, but all figures here are calculated or simulated from the schematic values, not measured.

## Signal path

```
P8 L IN ─ C101 100p ─┬─ C106 10µ ─► U5A (stage 1: 3180/318 µs) ─► R107/R108/C105 (75 µs) ─► U5B (flat ×4.75) ─ R113 100 ─ C107 10µ ─► K1 (mute) ─► P9 L OUT
                     │              bias: R103 47k from VREF_L                     (DC-coupled)
```

### Input

- C101 (100 pF) sets the capacitive load on the cartridge. Cable capacitance adds to it.
- R103 (47 k) biases the op-amp input from `VREF_L`. C34 holds `VREF_L` at AC ground, so R103 is also the 47 kΩ cartridge load. v2 had 23.5 kΩ.
- C106 (10 µF) couples the input. With 47 kΩ the corner is 0.34 Hz.

### Stage 1, U5A (3180 µs and 318 µs)

Non-inverting amplifier. The feedback is R106 + (R105 ∥ C102), with R104 + C103 to ground.

| Parameter | Formula | Value | RIAA target |
|---|---|---|---|
| Pole (bass turnover) | R105 · C102 = 95.3 k · 33 n | 3145 µs | 3180 µs |
| Zero | R105·C102 · (R104+R106)/(R104+R105+R106) | ≈ 315 µs | 318 µs |
| Mid-band gain | 1 + R106/R104 = 1 + 10 k / 590 | ≈ 17.9 (25 dB) | – |
| LF gain (below 50 Hz) | 1 + (R105+R106)/R104 | ≈ 179 (45 dB) | – |
| DC gain | C103 blocks DC | 1 | – |
| LF corner | R104 · C103 = 590 · 220 µ | ≈ 1.2 Hz | – |

v2 used 39 nF for C102, which WIMA doesn't make in its 5 mm film series. Rev. 3 uses 33 nF, with R104, R105 and R106 scaled to keep the same time constants and gain.

### 75 µs network

- R107 (2.37 k) in series, then R108 (54.9 k) and C105 (33 nF) to ground.
- Time constant: (R107 ∥ R108) · C105 = 2.27 k · 33 n = 75.0 µs.
- Flat-band loss: R108 / (R107 + R108) ≈ 0.96.
- Stage 1 has a DC gain of 1, so its output sits at `VREF_L`. That puts this node at about 10 V, which biases stage 2 directly.

v2 had a coupling capacitor (C104) and a 47 k / 47 k bias divider here. The divider loaded the network, giving about 68 µs and 0.7 dB too much treble at 10–20 kHz.

### Stage 2, U5B

- The gain is 1 + R109/R110 = 1 + 7.5 k / 2 k = 4.75 (13.5 dB). To change the gain for another cartridge, change R109 / R209. The RIAA curve is not affected.
- C108 (10 µF) makes the DC gain 1, so the output also sits at about 10 V. C107 blocks this DC from the output.
- R113 (100 Ω) keeps the cable capacitance away from the op-amp and limits the current when the mute relay shorts the output. R109 takes its feedback before R113. Into 47 kΩ, R113 costs 0.02 dB.
- C107 (10 µF ceramic) keeps about half its value at 10 V bias. Into 47 kΩ the corner is still below 1 Hz.

### Overall

- **Gain at 1 kHz:** about 38 dB into 47 kΩ.
- **Output level:** B&O's MMC cartridges give 2.5–3 mV at 5 cm/s, so 200–250 mV out. A 5 mV moving-magnet cartridge gives about 410 mV.
- **Headroom:** the output can swing about 6 V rms, more than 20 dB above these levels.
- **RIAA accuracy:** within ±0.1 dB from 50 Hz to 20 kHz, and 0.6 dB down at 20 Hz because of the coupling capacitors. C102 and C105 are 5 % parts, and their tolerance adds to this.

## Bias reference

Each channel has its own reference at half the supply, about 10.4 V. `VREF_L` comes from R23 / R24 (100 k / 100 k) and C34 (22 µF, about 10 µF at this bias). `VREF_R` uses R25, R26 and C35.

The op-amps amplify anything on the bias node like signal, and stage 1 has 40–45 dB of gain at 50–100 Hz. The reference therefore has to be free of supply ripple. This is the simulated gain from ripple on `24VDC+` to the output:

| | 50 Hz | 100 Hz |
|---|---|---|
| v2, divider straight from the supply | +17 dB | +13.5 dB |
| v2, input open or poor cartridge contact | +45 dB | +41 dB |
| Rev. 3, filtered reference | −32 dB | −42 dB |

## Power supply

- The turntable's 30 V rail is unregulated: a bridge rectifier (1D1–1D4) and a 4000 µF capacitor (0C1). It carries 100 Hz ripple, or 120 Hz on 60 Hz mains, and follows the mains voltage. The 21 V rail is regulated on the main board (1IC1).
- U7 (LM317) regulates the 30 V down to `24VDC+`: 1.25 V · (1 + R19/R20) = 1.25 · (1 + 4700/300) ≈ 20.8 V. The net kept its old name.
- That leaves about 9 V across the LM317, which needs 2–3 V at the bottom of the ripple. v2 made 24.6 V and left only 5.4 V.
- D5 protects the regulator against reverse voltage. D6 discharges C30, the 10 µF capacitor on the adjust pin that improves ripple rejection.
- C1 (10 µF ceramic) is the only output capacitor. v2 had four electrolytics, which kept the LM317 in current limit for longer at power-on, pulling about 1 A from the 30 V rail.
- C27 and C28 (100 nF) sit at pin 8 of U5 and U6. C29 (100 nF) bypasses the regulator input.
- The load is 21–25 mA, and the LM317 dissipates about 0.25 W.

## Capacitors

Rev. 3 uses ceramic capacitors where they work, because they can't be fitted the wrong way round. Most capacitors have about 10 V DC across them, and X5R/X7R ceramics lose much of their capacitance at that voltage. The values allow for this.

Six capacitors are still electrolytic:

| Part | Job | Why not ceramic |
|---|---|---|
| C106 / C206 (10 µF) | Input coupling | Ceramics turn vibration into voltage. Here that would be amplified by up to 45 dB, inside a turntable. A 1 µF film capacitor would also work (3.4 Hz corner, through-hole). |
| C103 / C203 (220 µF) | Stage 1 feedback | No ceramic comes close to 220 µF at 10 V, and the voltage-dependent capacitance would add distortion. |
| C108 / C208 (10 µF) | Stage 2 feedback | The corner is already 8 Hz. A ceramic would keep 4–5 µF and take the response at 20 Hz from −0.6 dB to about −2 dB. |

The + side of each goes to the higher DC voltage. The footprints show the polarity.

## Mute relay

- **Muting:** K1 is an Omron G6K-2F-Y DC24 (DPDT, 24 V coil, 5.22 kΩ). With the coil off, its contacts short L OUT and R OUT to GND. With the coil on, they open and the signal passes.
- **Coil voltage:** the coil runs from the 21 V rail through Q1 and gets about 20 V. The relay's must-operate voltage is at most 80 % of 24 V, which is 19.2 V, so the margin is only about 1 V. If the relay doesn't unmute reliably, check the 21 V rail and the voltage across the coil first.
- **Turn-on delay:** when `RELAY ON` (P8 pins 1–2) goes high, C33 (100 µF, in series with R21) charges through R22 (100 k) and RV1 (1 M). Q1 switches on when its base reaches about 1.2 V. With 17 V on `RELAY ON` the delay is about 1 s with RV1 at 0 and about 8 s at 1 MΩ. A lower `RELAY ON` voltage makes it longer.
- **Turn-off:** when `RELAY ON` goes low, D8 pulls the base low and discharges C33, so the outputs mute immediately. D7 is the flyback diode.
- **Q1 must be a Darlington.** R22 and RV1 deliver only a few µA to a few tens of µA, and the coil needs about 4 mA. B&O's PCB 8 uses an MPSA13 (8IC1), and rev. 3 uses a BCV49 (gain > 4000). v2 used a 2N2222, and above about 300–600 kΩ on RV1 the relay switched late or not at all.

## Grounding

On B&O's PCB 8 the pickup returns went only to the DIN socket's ground pin, separate from the main-board ground. This board gets its power from the main board, so it has to join the two:

- Each pickup return (P8 pins 9/10 and 13/14) is its own net and runs next to its signal trace, which keeps the cartridge loop small.
- Each return joins GND at one point, net tie NT1 (NT2), next to the GND pad of C101 (C201).
- Keyboard, relay and amplifier ground currents therefore don't appear in series with the cartridge. In v2 the returns joined the ground plane at P8, about 60 mm from the op-amps. At 50 Hz, 1 µV between the cartridge return and the input stage's ground gives 0.3 mV of hum at the output.
- P8 pins 3/4 (main-board GND) and 5/6 (cable shields) go to the ground plane.

## BeoGram 4004

B&O made two versions of PCB 8. The 4002 version (8005014) holds only the mute relay. The 4004 version (8005022) adds the remote control circuit for the Beomaster 2400 (8TR1–8TR8, 8IC2) and the P10 connector:

| Original P10 pin | 4004 function | This board |
|---|---|---|
| 1 | START output (8TR7) | open |
| 2 | 30 V (from P8-9) | 30 V |
| 3, 4 | START / STOP sections of the electronic switch (inputs, block the remote during slide travel) | open |
| 5 | Arm rise/lower switch (8IC2, open collector) | open |
| 6 | 21 V (from P8-8), feeds the slide-transport keys | 21 V |
| 7 | GND | GND |
| 8 | STOP contact (8TR3, open collector) | open |
| 9 | Arm-lifted sense | open |

The Beomaster's signals arrive on the 7-pin DIN socket. DIN 6 goes to P9-2 and carries 13 V while the Beomaster is on. DIN 7 goes to P9-4 and carries 13 V while PHONO is selected, with a 34 kHz burst when PHONO is pressed again. The original circuit starts the turntable on PHONO, pauses or resumes on the next press, and stops when another source or standby is selected.

This board leaves the remote pins on P10 and P9 open. The outputs on those P10 pins are open collector, so the turntable's own keys still work. Earlier boards had P9 pins 2 and 4 on ground, which shorts the Beomaster's remote outputs.

## Hum and ground loops

If the board hums:

1. **Listen to the frequency.** Twice the mains frequency (100 / 120 Hz) points to supply ripple. The mains frequency itself (50 / 60 Hz) points to a ground loop or magnetic pickup.
2. **Measure the 30 V rail** on P8 pin 17 while playing. If the bottom of the ripple is below about 23 V, the regulator drops out. Check 0C1 (4000 µF) and the transformer tap.
3. **Unplug P10.** If the hum drops, the loop runs through the keyboard harness. P8 also supplies 30 V, 21 V and GND, but check that the keyboard still works.
4. **Check the pickup returns.** With the board removed, measure from P8 pin 9 (or 13) to pin 3 on the turntable side. If it reads 0 Ω, the turntable already joins the pickup return to ground, for example in the tonearm, the cartridge clip or an earlier repair. Together with NT1 or NT2 that forms a ground loop.
5. **Clean the cartridge contacts.** A poor contact makes the input high-impedance, so it picks up more interference.
