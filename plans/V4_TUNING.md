# From v4_untuned to v4

The schematic in `cad/opencatflap` is **v4_untuned**: its antenna values are calculated for a 0.64 mH coil that doesn't exist yet. This page describes what to measure once the new coils are built, and what to change so the board becomes **v4**.

- **Steps 1 and 2 need no board.** They are enough to settle all values safely.
- **Step 3 needs the v3 board** (commit b72d1a2). It answers one question the bench can't: does the idle coil steal energy from the active one? It also shows whether a stronger receive signal is safe.

## What v4_untuned contains

Both readers are identical.

| Function | Outside (U11) | Inside (U12) | v3 | v4_untuned |
|---|---|---|---|---|
| R_SER | R21 | R22 | 27 Ω | **24 Ω** |
| CRES, fixed | C11 + C12 | C31 + C32 | 1 nF + 390 pF | 1 nF + **820 pF** |
| CDV1 | C13 | C29 | 27 pF | 27 pF |
| CDV2 | C15 | C28 | 2.2 nF | 2.2 nF |
| Coil connector | P7 | P8 | JST PH, 100 V | **JST VH, 250 V** |
| Tuning jumpers | P13 | P14 | 20 / 39 / 68 / 120 / 220 / 470 pF | same |

The PCB layout still has the v3 parts.

## Step 1: Wind the coils

**Per coil you need** about 30 m of 0.5 mm enamelled copper wire, a non-metallic former or the tunnel itself with a 20 mm wide winding channel, Kapton or polyester tape, sleeving, and epoxy or potting compound.

1. **Prepare the former.** Round sharp corners so they can't cut the enamel. Keep screws and other metal away from the winding.
2. **Layer 1:** leave a 15 cm lead, sleeve it, then wind **21 turns** across the 20 mm width at about 1 mm pitch.
3. **Insulate:** one wrap of tape over layer 1. The coil's start and end differ by the full coil voltage.
4. **Layer 2:** wind another **21 turns** back across the width in the **same rotational direction**. Reversing it would cancel the field.
5. **Leave at least 1 m of tail** for trimming and hold the winding with tape for now.
6. **Scrape and tin the ends.** The DC resistance should be about 2.5 Ω. Much more points to a bad joint.
7. **Solder a short stranded pigtail** (AWG 22–18, insulation 1.7–3.0 mm) to each end, because the VH contacts can't hold the coil wire. Plug parts: JST VHR-2N housing, SVH-21T-P1.1 contacts. For step 3, also make an adapter to a JST PH plug, because v3 has the old connector.
8. **Build the second coil the same way.**

After trimming in step 2, cut the tail, sleeve both leads and keep them apart. The lead to connector pin 1 carries over 100 V. Fix the winding with epoxy, then measure again: potting shifts the frequency slightly.

## Step 2: Measure on the bench, without a board

Mount **both** coils in their final position in the flap, with all nearby metal in place. Don't connect them to anything.

### 2a. Quick check with the L meter

For each coil, note the inductance and the DC resistance (expect about 2.5 Ω). Treat the inductance as approximate: earlier readings of one coil ranged from 0.63 to 0.87 mH. Use 2b for the real value.

### 2b. Ring test with the oscilloscope

This measures the coil at its working frequency.

**You need:** a 2.2 nF capacitor (C0G/NP0 or polypropylene, 1–2 %), a 1 kΩ resistor, a 1.5 V battery and clip leads.

1. Clip the capacitor across the coil.
2. Connect the probe, set to **×10 on both probe and scope**, across the same two points.
3. Set the scope to single shot, 20 µs/div, 200 mV/div, trigger at about −0.3 V falling. If it doesn't trigger, swap the battery.
4. Touch the battery through the 1 kΩ resistor across the coil, then pull it away. The coil rings for a few hundred µs, starting near 0.8 V.
5. Measure the time for **20 full cycles**: `f = 20 / time`.
6. Measure how long the ringing takes to fall to half its height: `t_half`.

```text
L      = 1 / ((2π · f)² · 2215 pF)      (2.2 nF + 15 pF for the probe)
R_coil = 1.39 · L / t_half              (expect roughly 5 Ω, t_half about 180 µs)
```

An R_coil well above 8 Ω points to a shorted turn, a bad joint or metal too close to the coil.

| Ring frequency | L |
|---:|---:|
| 138.1 kHz | 0.60 mH |
| 135.8 kHz | 0.62 mH |
| **133.7 kHz** | **0.64 mH** |
| 131.6 kHz | 0.66 mH |
| 129.7 kHz | 0.68 mH |
| 127.8 kHz | 0.70 mH |

### 2c. Trim

**Target: 131.6–135.8 kHz in the ring test (0.62–0.66 mH), for both coils.**

- Too low: remove turns. `N_new = N_now · f / 133700`. One turn is about 3 kHz.
- Too high: add turns.
- Fix the winding, then repeat 2b. The two coils may need different turn counts.

### 2d. Coupling between the coils

Repeat the ring test on one coil and put the second probe across the other, open coil. Divide the second amplitude by the first.

| Ratio | Possible loss of antenna current |
|---:|---:|
| 1 % | 3 % |
| 2 % | 12 % |
| 3 % | 24 % |
| 5 % | 47 % |

This loss only happens if a sleeping EM4095 holds its outputs at fixed levels, which the datasheet doesn't say. **At 1 % or less, skip the idle coil test in 3c.**

## Step 3: Measure on the v3 board

**On v3 the RFIN and RFOUT labels are swapped.** Go by this table:

| v3 silkscreen | Connector | Jumpers | Chip | Name in the firmware |
|---|---|---|---|---|
| RFOUT | P8 | P14 | U12 | `rfid.inside` |
| RFIN | P7 | P13 | U11 | `rfid.outside` |

**Never run v3 without jumpers.** A 0.64 mH coil would sit near 167 kHz, above the EM4095's 150 kHz limit. Switch the power off before moving a jumper.

### 3a. Tune

Set the start jumpers for the coil, trigger the PIR on that side and read `hz`:

```
curl -H "Content-Type: application/json" http://<flap>/api -d '{"command":"status"}'
```

| L | v3 jumper pins | Expected |
|---:|---|---:|
| 0.62 mH | 3–4, 7–8, 9–10, 11–12 | 133.99 kHz |
| **0.64 mH** | **1–2, 5–6, 9–10, 11–12** | **133.99 kHz** |
| 0.66 mH | 1–2, 9–10, 11–12 | 134.02 kHz |

Adjust to 134.2 kHz ±0.5 kHz. Reading too high: add about 33 pF per kHz. Too low: remove it.

### 3b. Signal level

With no chip nearby and the reader on, measure DEMOD_IN: probe ×10 on **pin 8** of the EM4095, probe ground on board GND. Never clip the probe ground to the coil. Expect about **2.6 Vpp**. Note the higher value of the two readers.

### 3c. Idle coil

Keep one reader on and measure its DEMOD_IN twice: with the other coil unplugged, then plugged in. Do this for both readers.

### 3d. Range

Hold a bare chip on the tunnel centre line, pointing along the tunnel, for 10 s per position. The old coil gave 147 valid reads at 1 cm from the coil plane, 3 at 4 cm and none at 6 cm. Then let a cat pass 10–20 times and count the unlocks. This doesn't change any v4 value. It is the baseline to compare v4 with: v4 should give about 10 % more field than v3 with the same coil.

## Step 4: Decide

| Result | Change to the schematic |
|---|---|
| Both coils 0.62–0.66 mH, no v3 test done | **None.** The values are safe even in the worst case (247 mA, DEMOD_IN 3.5 Vpp) |
| A coil stays at 0.66–0.72 mH and you don't want to trim it | R21/R22 back to **27 Ω**, C13/C29 stay at 27 pF |
| DEMOD_IN on v3 is 2.8 Vpp or less | C13/C29 to **30 pF**: 11 % more signal at the chip. Keep 24 Ω |
| DEMOD_IN on v3 is above 2.8 Vpp | R21/R22 back to **27 Ω**, C13/C29 stay at 27 pF |
| Idle coil lowers DEMOD_IN by more than 10 % | Add a fix, see below |

If two rows disagree, use 27 Ω and 27 pF. The limits behind this are 250 mA antenna current and 4 Vpp at DEMOD_IN.

**Parts** (JLC stock checked 2026-12-21):

| Value | Part | LCSC |
|---|---|---|
| 27 Ω 1 % 1 W 2512 | YAGEO RC2512FK-0727RL | C877905 |
| 30 pF C0G 5 % 1 kV 1206 | CCTC TCC1206COG300J102DT | C7393971 |

**Idle coil fix.** The simplest option is to move the MOD pin from GND to the reader's own sleep net: U11 pin 12 to `RFID-Outside-SHDN`, U12 pin 12 to `RFID-Inside-SHDN`. A high MOD switches the antenna drivers off. **This is untested:** the datasheet only describes it for a running chip. The certain fix is a switch in series with each coil.

## Step 5: Turn it into v4

- [ ] Apply the changes from step 4 to both readers: value, description, manufacturer, part number and LCSC fields.
- [ ] Set the start jumpers in the schematic note from the table below.
- [ ] Run ERC. 12 errors are expected; they come from symbol pin types and missing power flags.
- [ ] Update the PCB from the schematic. P7/P8 get a larger footprint, the 22 tunnel IR parts go, and C2 becomes a tantalum: its marked side (+) goes to +3V3. Keep the `IN_NODE` and `OUT_NODE` traces short and well away from other copper; they carry over 100 V.
- [x] Align the Arduino sockets: done on 2026-12-21. The rows are now 15.24 mm apart (v3: 15.00 mm, and P16 0.2 mm too high). If P15 moves, move P16 with it: P15 is at (147.5, 99.68), P16 at (162.74, 135.24), rotated 180°.
- [ ] Decide whether the tunnel sensors (`tunnel_tof_plan.md`) go into the same order.
- [ ] Fill in the results below and change **v4_untuned** to **v4** here, in `README.md` and in `CHANGELOG.md`.

| L | v4 jumper pins | Expected |
|---:|---|---:|
| 0.60 mH | 1–2, 11–12 | 134.13 kHz |
| 0.62 mH | 5–6, 7–8, 9–10 | 134.31 kHz |
| **0.64 mH** | **7–8, 9–10** | **134.23 kHz** |
| 0.66 mH | 1–2, 3–4, 9–10 | 134.05 kHz |
| 0.68 mH | 1–2, 5–6, 7–8 | 134.32 kHz |
| 0.70 mH | 3–4, 7–8 | 133.99 kHz |

Once the v4 board is built, tune it with `hz` as in 3a, then check for both readers:

- [ ] `hz` stays within 134.2 kHz ±0.5 kHz with the flap assembled, the door open and closed, and the other coil plugged in.
- [ ] DEMOD_IN stays below 4 Vpp.
- [ ] R21/R22 and the EM4095 don't get unexpectedly hot after several minutes of reading.
- [ ] Each cat's real tag reads from the centre of the opening, along and across the tunnel. If only crosswise reads fail, extra coils in the side walls help more than extra current.

## Results

| | Inside coil | Outside coil |
|---|---|---|
| Turns | | |
| DC resistance | | |
| Ring frequency / L | | |
| t_half / R_coil | | |
| Coupling ratio | | |
| v3: jumpers / `hz` | | |
| v3: DEMOD_IN, other coil unplugged / plugged | | |
| v3: reads in 10 s at 1 / 4 / 6 cm | | |

## What v3 showed (November 2026)

Measured on one reader with a coil of about 0.70 mH:

- **The drive works as designed.** DEMOD_IN 2.9 Vpp, so about 83 Vrms and 200 mA at the coil, and Q about 18.5. That means only about 5 Ω of coil and driver losses in total, less than the datasheet's typical value.
- **Reception limits the range.** There is no noise without a chip, but at a distance the EM4095 drops whole short pulses (about 27 % of the intervals). The decoder now repairs most of them.
- **Range is about ±4 cm from the coil plane, with a sharp edge.** 17 % less field cut the reads from 147 to 3, so 20–30 % more signal should move that edge noticeably.
- **Why 24 Ω and 0.64 mH.** Q stays where it already works (about 18.7), with 221 mA and about 6 % more field than the old coil gave on v3. With 24 Ω on a 0.70 mH coil, Q would go above 20 and could blur the short pulses further.
- **Why not 33 pF for CDV1.** DEMOD_IN could reach its 4 Vpp limit.

## Formulas

```text
C0       = CRES + CDV1·CDV2/(CDV1+CDV2) + 10 pF stray
f        = 1 / (2π · √(L · C0))
X        = 2π · f · L
R_total  = R_SER + R_loss                    (R_loss = coil + drivers, about 5 Ω measured on v3)
I        = (4/π) · VDD / R_total             (limit 250 mA)
Q        = X / R_total
V_coil   = I · X                             (peak)
DEMOD_IN = 2 · V_coil · CDV1/(CDV1+CDV2)     (Vpp, limit 4)
Field    ~ √L · I
```

A needed change in capacitance is `ΔC ≈ C0 · ((f / 134.2 kHz)² − 1)`.

- The usual target for Q is 12–16, because FDX-B data runs at 4.2 kbit/s. v3 read tags at about 18.5.
- The EM4095 follows the coil only between 100 and 150 kHz.
- Thicker wire or Litz gains nothing: R_SER would have to rise by the same amount to stay below 250 mA.

## Board versions

| Version | CAD files | Antenna circuit | Tunes (with ±5 % parts) |
|---|---|---|---|
| v1 | commit 9d2cbea | 2 × 1 nF X7R + 12–60 pF trimmer, 27 Ω 0603 | ±0.8 kHz, too little |
| v2 | not in git | 2 × 1 nF NP0, jumpers 10–220 pF, CDV1 33 pF, 27 Ω 2512 | 0.58–0.66 mH |
| v3, on hand | commit b72d1a2 | 1 nF + 390 pF, jumpers 20–470 pF, CDV1 27 pF, 27 Ω | 0.61–0.94 mH |
| **v4_untuned** | current schematic | 1 nF + 820 pF, jumpers 20–470 pF, CDV1 27 pF, 24 Ω | 0.52–0.72 mH |

## Why these parts

- **Antenna capacitors are NP0, 1 kV, 1206.** They carry over 100 V. The X7R 50 V parts on v1 lost capacitance under that voltage.
- **Jumper bank instead of a trimmer.** Tolerances alone shift the frequency by ±3.2 kHz.
- **R21/R22 are 2512, 1 W.** They dissipate up to about 0.6 W; the 0603 parts on v1 were overloaded.
- **Two 100 nF per EM4095** (C16/C47, C27/C54), one each at pins 4 and 7, within 2 mm.
- **C20/C23 are 6.8 nF**, as the datasheet asks. v1 had 10 nF.
- **PIR U10 is a Senba SB312.** The Panasonic AMN33111 costs about $10 and had no JLC stock. Same pin order. Keep it out of direct sunlight.
- **C2 is a tantalum (TAJA106K016RNJ, 3 Ω ESR).** The LM1117 (U2) needs 0.3–22 Ω ESR at its output to stay stable; the ceramic used up to v3 is far below that. Don't add large ceramics to +3V3 without checking this.
- **No tunnel light barriers.** The current firmware doesn't use them. D11 and D12 are free; `tunnel_tof_plan.md` describes a possible replacement.
- **L1 is a 12 µH FNR6045S120MT.** It doesn't saturate up to the current limit of U3 (1.9 A).
- **The Arduino sits in two sockets, P15 and P16.** Their orientation on the PCB is correct since v3 (commit b72d1a2): D1 is opposite VIN, and the 4th pin on the left, GND, is opposite VBUS. The row spacing was corrected for v4, see step 5.
- **EM4095 (C17203964) had no JLC stock** in October 2026. Order it through JLC global sourcing.

Every part has an `LCSC` field. To export the BOM for JLC:

```
kicad-cli sch export bom --fields 'Reference,Value,Footprint,LCSC,${QUANTITY}' --labels 'Designator,Comment,Footprint,LCSC,Qty' --group-by 'Value,Footprint,LCSC' --ref-range-delimiter '' -o bom.csv cad/opencatflap/opencatflap.kicad_sch
```

Datasheet: [EM4095](https://www.emmicroelectronic.com/sites/default/files/products/datasheets/4095-fs.pdf). The application note AN404 (layout, component calculation) hasn't been read yet.

## Open ideas

- **Two cats in range, one allowed and one blocked:** the flap toggles between locked and unlocked with every read. Preferred fix: a blocked tag stops allowed tags from unlocking for about 3 s. Alternative: require 2–3 allowed reads in a row.
- **9 V solenoids instead of servos:** each needs a low-side MOSFET, a flyback diode and a 2-pin connector on +9V, and `OCFLock` has to switch on/off instead of setting angles. Two 13 W solenoids draw about 3 A with the rest of the board, more than P1 (JST PH, 2 A per pin) allows.
- **Keep decoder votes longer**, so weak repeats of a frame add up. Cheap, but probably a small gain for a moving cat.
