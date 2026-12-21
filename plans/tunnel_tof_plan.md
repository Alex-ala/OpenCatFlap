# Plan: replace the tunnel IR barrier with VL53L5CX ToF sensors

Each tunnel gets one ST **VL53L5CX** multizone time-of-flight sensor on a **Pololu #3417 carrier**, instead of the IR LED + NE555 + TSOP barrier. Both look **down from above the tunnel**:

- **Inside:** the module plugs into **pin sockets on the underside of the main PCB**, above the inner tunnel.
- **Outside:** the same module above the outer tunnel, on a 10–20 cm indoor cable.

The main board gets no optical part and needs no reflow, only a socket and a cable connector.

**How they run:**
- **Resolution and rate:** 8×8 zones at 15 Hz.
- **Mains (default):** **always on**, ranging continuously in autonomous mode.
- **Battery (config option):** kept in the chip's sleep mode while the flap is idle, and woken when a PIR fires.

The tunnel sensors are **only for presence and transit detection**. They never lock or unlock. Locking stays fully under RFID and the timers.

This is a separate board change from the antenna changes in `V4_TUNING.md`. The two can be merged into one order.

Nothing here has been built or measured. Check the values against the VL53L5CX datasheet (DS13754), UM2884 (ULD driver) and Pololu's #3417 documentation before layout.

## Why

The IR barrier needs an aligned LED/receiver pair, the 555 timing and 9 V, and it only gives one bit. A ToF sensor looking down measures an 8×8 grid of distances to the tunnel floor:
- nothing has to line up across the tunnel,
- the decision is a distance threshold that can be tuned in firmware,
- a cat sitting still is still seen,
- the grid shows **where along the tunnel** the cat is, so one sensor can tell direction.

## Why the VL53L5CX on a Pololu #3417

- **Chip.** The L5CX runs entirely from 3.3 V: AVDD and IOVDD both at 3.3 V, no 1.8 V core supply. The VL53L8CX needs 1.8 V plus level shifting. On mains with always-on ranging, the L8CX's lower power does not pay for that. The L5CX chip is about $7–9.
- **Module.** **$24.95** each (22.95 at 5 pcs), and the smallest branded board: **12.7 × 17.8 mm**, 1.02 mm PCB with parts up to 1.6 mm. It has 0.1″ pins, which fit pin sockets directly. Headers come loose and are not soldered. Remove the protective liner from the sensor before use.
- **On the board:**
  - a 3.3 V regulator for the sensor, with a VDD output,
  - **I²C level shifters, so the logic level follows VIN**,
  - LPn and INT pulled up to VDD, I2C_RST pulled down.
- **Fallback.** Pololu's VL53L8CX carrier (#3419, 13 × 23 mm) has the same power and I²C pin arrangement, so the same socket can take it if needed.
- **Possible later step.** A custom L5CX carrier, see 1.4.

## 1. Schematic

### 1.1 Remove (tunnel IR): done

Removed from the v4_untuned schematic on 2026-12-21. The v3 board still has these parts, and the PCB layout still has to be updated.

| Function | Parts |
|---|---|
| Emitter, inside (38 kHz: 555 + LED connector) | U13, R29, R30, R31, C39, C40, P11 |
| Emitter, outside (56 kHz) | U5, R26, R27, R28, C36, C37, P10 |
| Receiver inside, net `Tunnel_IR_IN` | P9, R23, R24, U4 |
| Receiver outside, net `Tunnel_IR_OUT` | P12, R25, R32, U14 |
| Nets | `Tunnel_IR_IN` (P15.14, D11) and `Tunnel_IR_OUT` (P15.15, D12) |

These were 22 parts: 2 × NE555, 2 × BC546, 4 connectors, 10 resistors, 4 capacitors. +9V now only feeds the LMR54410 buck (U3) and the Nano VIN.

### 1.2 Buses and pins

Each sensor gets its own I²C bus on one of the ESP32-S3's two controllers. Both keep the default address 0x29, so no LPn sequencing is needed at boot. A fault on the outside cable cannot block the inside sensor.

This needs 6 of the 7 free Nano pins:

| Signal | Nano pin | ESP32-S3 GPIO | Note |
|---|---|---|---|
| `TOF_IN_SDA` | D11 | 38 | was `Tunnel_IR_IN` |
| `TOF_IN_SCL` | D12 | 47 | was `Tunnel_IR_OUT`. 3.3 V I/O on the Nano ESP32 (it is the Arduino MISO pin, and today's board already uses it as a 3.3 V input) |
| `TOF_IN_INT` | D4 | 7 | open drain, active low |
| `TOF_OUT_SDA` | A0 | 1 | |
| `TOF_OUT_SCL` | A1 | 2 | |
| `TOF_OUT_INT` | A7 | 14 | |
| spare | A3 | 4 | stays free |

D0/D1 (UART0, boot log) and D13 (LED) stay unused. None of the new pins is an ESP32-S3 strapping pin (those are GPIO0, 3, 45 and 46).

### 1.3 Module connections on the main board

**VIN of both modules comes from +3V3, not +5V.**
- Per Pololu, SDA/SCL are level-shifted with "HIGH is VIN", and the ESP32-S3 pins are not 5 V tolerant.
- INT is at the regulated VDD level (3.3 V).
- LPn and I2C_RST are not level-shifted and not 5 V tolerant.
- VIN range is 2.5–5.5 V, so 3.3 V works, with the module's LDO slightly in dropout.

**#3417 pinout, from Pololu's dimension diagram (31 March 2022):**
- Seven holes in one column along a long edge, 2.54 mm pitch, 1.27 mm from that edge, the first hole 1.27 mm from the top edge. Order 1–7 (confirmed by Pololu's carrier schematic): **VDD, VIN, GND, SDA, SCL, LPn, INT**.
- The **eighth hole, I2C_RST**, sits next to pin 7, 2.54 mm further into the board. It is pulled down on the module and is not used here.
- All holes are Ø 1.02 mm.
- **Mounting holes:** 2 × Ø 2.18 mm (#2 / M2), on the edge opposite the header, 2.5 mm from that edge and 2.5 mm from the top and bottom edges (12.7 mm apart).
- **Sensor centre:** 7.6 mm from the header-side edge, 8.8 mm from the bottom edge (the end with the offset pin).

**Inside: P_TOF_IN.** On the PCB **underside**, a **standard 1×7 0.1″ female socket**, about 8.5 mm tall, for pins 1–7. The module gets a standard male header with a 2.5 mm spacer. Leave the I2C_RST hole without a header pin.

**Stack height** (typical values, check the chosen parts):

| Part | Height |
|---|---|
| Socket | ~8.5 mm |
| Spacer | ~2.5 mm |
| Module PCB | 1.02 mm |
| Parts and sensor | 1.6 mm |
| **Total** | **~13.6 mm** |

- The space between the main PCB and the tunnel is 11–13 mm, so the tunnel/housing CAD must give the module about 14 mm. The sensor then sits at or just below the tunnel ceiling, which keeps the aperture small.
- Trim the header pin tips flush on the sensor side after soldering.
- **Orientation.** The header is soldered the normal way, pins out of the module's plain side. The module then plugs in with its component side, and the sensor, facing down into the tunnel.
- **Holding it level.** Two **M2 standoffs, about 11 mm long** (socket + spacer, from the chosen parts), from the main PCB to the module's mounting holes. They keep the far edge level and stop the module from wobbling.
- **Fallback.** Leave room for the 13 × 23 mm #3419. It has the same power and I²C arrangement; check its pin positions before relying on it.

**Outside: P_TOF_OUT.** A JST PH 6-pin (S6B-PH, same family as the board's other connectors) for the cable. Pins: VIN, GND, SDA, SCL, INT, LPn. LPn only goes to a test pad on the main board. At the module end, a 1×7 0.1″ female housing (Dupont) plugs onto module pins 1–7. Pololu includes a 1×7 right-angle header, which may suit the outer mount better. Hold the module with two M2 screws.

| Module pin | Connection |
|---|---|
| VIN | +3V3, 10 µF + 100 nF at each socket/connector. **Conflicts with U2:** the LM1117 needs 0.3–22 Ω ESR at its output (C2 is a tantalum for that reason), so use tantalums here too or switch to a regulator that is stable with ceramics |
| GND | GND |
| SDA, SCL | to the bus pins. 2.2 kΩ pull-ups to +3V3 on the main board, fitted by default (see below) |
| INT | to the INT pin. The module has its pull-up; leave a DNP 47 kΩ footprint |
| LPn | not connected (module pull-up keeps it high). On the inside socket, route it to a test pad |
| I2C_RST | not connected (module pull-down) |
| VDD | not connected |

**Pull-ups.** The module has pull-ups as part of its level shifter; Pololu gives no value.
- 400 kHz I²C allows a 300 ns rise time. A 10 kΩ pull-up with about 50 pF of cable and pins takes about 0.4 µs, too slow.
- The extra 2.2 kΩ on the main board brings that to about 0.1 µs.
- Remove them only if the bench test shows clean edges without them.

PCB:
- **Mounting.** Two M2 standoff holes in the main PCB, matching the module's holes (see above).
- **Clear cone.** Nothing below the module within its 45° cone (63° diagonal). That includes THT leads sticking through the board.
- **Away from the antenna.** Keep the socket away from the EM4095 antenna area.
- **The antennas see the modules.** Both modules and the outside cable sit at the tunnels, close to the 134 kHz antenna coils (about 69 Vrms).
  - Copper near a coil can shift its resonance, so re-read `hz` after fitting the modules and re-tune the jumpers if it moved.
  - Run SDA and SCL in the cable each twisted with a GND wire.
- **Aperture.** The enclosure needs an **open aperture** below each sensor, or an IR-transparent cover window in direct contact with it. Transparent PETG in the path will cause crosstalk. If a window is used, run the ULD crosstalk calibration with the cover fitted.

### 1.4 Later: custom carrier (optional)

Only worth it bundled with a main-board order, or for more than one flap.
- Bare VL53L5CX (LCSC/DigiKey, about $7–9), AVDD and IOVDD at 3.3 V, the reference decoupling, LPn/INT pull-ups, I2C_RST pull-down.
- No regulator and no level shifter needed.
- **Same pin order as the Pololu #3417**, so it drops into the same sockets and the Pololu modules stay as spares.

### 1.5 Power budget

- **Source.** Both modules run from +3V3, which comes from U2 (LM1117, TO-252, from 5 V). That rail only feeds board peripherals; the Nano's 3V3 pin is not connected to it.
- **Load.** Always-on ranging adds roughly 65–130 mA average per sensor. ST's thermal note AN5657 gives 216 mW typical and 430 mW maximum for continuous mode; autonomous mode draws less.
- **Extra heat in U2.** About (5 − 3.3) V × 0.13–0.26 A = 0.2–0.45 W. Check U2's copper area and temperature, together with the PIRs, flap IR and RFID logic.
- **5 V rail.** U2 feeds from +5V, so the ToF load lands on the LMR54410 buck (U3, 1 A; check the datasheet).
  - Also on that rail: the active EM4095 (about 0.18 A of antenna current, one reader at a time) and both servos on P4/P5.
  - Worst case: servo start + RFID + 0.26 A ToF. Measure the 5 V peak during an unlock with both sensors ranging.
- **Module VDD.** With VIN = 3.3 V the module's LDO runs in dropout, so VDD is slightly below 3.3 V. Pololu specifies VIN 3.3–5.5 V (pin table) and 2.5 V minimum (specs). Measure VDD while ranging.
- **Measure** always-on, sleep and wake currents on the bench. ST community reports measure much more than the datasheet's low-power figures, so plan with the measurements.

## 2. Firmware

### 2.1 Library

Use the **SparkFun VL53L5CX Arduino library**. It wraps ST's ULD.
- `begin(address, TwoWire&)` takes `Wire` or `Wire1`.
- It splits I²C writes and reads into chunks no larger than a settable packet size. Call `setWireMaxPacketSize(128)` to match Arduino-ESP32 2.0.17's 128-byte Wire buffer.
- It reports errors through return values and a callback.
- It does not call `Wire.begin()`. Call `Wire.begin(SDA, SCL, 400000)` first. Never call `Wire.begin()` without pins: that defaults to A4/A5, which are the outside servo and flap IR.

Why not `stm32duino/STM32duino VL53L5CX`:
- Its `library.properties` says `architectures=stm32, sam`. PlatformIO's default library compatibility check skips it for espressif32.
- Its `RdMulti` retries forever on an I²C error. An unplugged outside module would hang that sensor's task for good, which defeats the retry below.

Footprint:
- Flash: today's firmware is 1.02 MB in a 3 MB app partition. The library plus its sensor firmware blob (about 86 KB) adds roughly 100–150 KB.
- RAM: about 3 KB of ULD state per sensor, plus one results buffer each.
- Add the library only to `[env:arduino_nano_esp32]`.

### 2.2 Defines (`definitions.h`)

Add (the unused `OCF_TUNNELIR_*` defines are already gone):

```
OCF_TOF_INSIDE_SDA   D11
OCF_TOF_INSIDE_SCL   D12
OCF_TOF_INSIDE_INT   D4
OCF_TOF_OUTSIDE_SDA  A0
OCF_TOF_OUTSIDE_SCL  A1
OCF_TOF_OUTSIDE_INT  A7
OCF_TOF_INSIDE_I2C_HZ   400000  // ESP-IDF: ESP32-S3 master SCL should not exceed 400 kHz
OCF_TOF_OUTSIDE_I2C_HZ  400000
OCF_TOF_RESOLUTION      64      // 8x8, 15 Hz is the maximum at this resolution
OCF_TOF_FREQ_HZ         15
OCF_TOF_INTEGRATION_MS  10
OCF_TOF_MARGIN_MM       40      // closer than baseline by this much = blocked zone
OCF_TOF_MIN_ZONES       3       // blocked zones needed for "occupied"
OCF_TOF_ENTER_FRAMES    2       // ~130 ms at 15 Hz
OCF_TOF_LEAVE_FRAMES    4       // ~270 ms
OCF_TOF_AWAKE_MAX_MS    120000  // battery mode: cap on ranging after both machines went idle
```

Mounting orientation: which sensor axis runs along the tunnel, and which end points towards the flap. One define per sensor, for example `OCF_TOF_INSIDE_ROW_TO_FLAP`, so the direction logic needs no code change if a module is mounted rotated.

### 2.3 New module `OCFTunnel` (driver and task)

One instance per side, owned by `OCFFlapControl`. It does not depend on the state machines. Each instance runs its own FreeRTOS task, about 4 KB of stack. Separate tasks keep a hung or missing sensor from stalling the other one.

- **Boot.** In its own FreeRTOS task, so boot and WiFi are not delayed:
  1. `Wire` / `Wire1` begin with explicit pins and 400 kHz.
  2. `begin()`, which checks the device ID.
  3. Firmware upload inside `begin()`, about 2–3 s at 400 kHz. The two buses upload in parallel.
  4. Set 8×8, `RANGING_MODE_AUTONOMOUS`, 15 Hz and the integration time.
  5. Mains: `start_ranging`. Battery: power mode **SLEEP**.

  A sensor that fails init is marked unavailable, logged, and reported on MQTT once. The flap works without it.
- **Retry.** If frames stop arriving for more than 1 s while ranging, re-init that sensor from step 2, then retry every 10 s. This covers a module plugged back in or a glitch on the cable. Hot-plugging is not a design goal: the module's input capacitors load the 3V3 rail.
- **ESP reset while ranging.** The modules stay powered when the ESP32 reboots (OTA, watchdog, crash), and the firmware cannot power-cycle them because neither VIN nor LPn is switched. The ULD init begins with a software reboot of the sensor, which should recover this. **Verify on the bench.** If it does not, add one P-FET load switch on both modules' VIN, driven from the spare A3.
- **`wake()`** (battery mode): power mode WAKEUP, then `start_ranging`. The first frame should arrive about one frame period (~67 ms) later. Measure this on the bench.
- **`sleep()`** (battery mode): `stop_ranging`, then power mode SLEEP. The firmware stays loaded, so waking needs no new upload.
- **Reading frames.** INT falling edge → `vTaskNotifyGiveFromISR` → `getRangingData` → frame to the detector.
  - With all outputs enabled, an 8×8 frame is about 1.4 KB, about 30–35 ms at 400 kHz, which is half the 67 ms frame period on its own bus. That works.
  - If the library honours the ULD's `VL53L5CX_DISABLE_*` flags (check), keep only distance, target status and number of targets: about 0.3 KB, about 7 ms.
  - Fallback without INT: poll `isDataReady` every 20 ms.
- **Events to the flap loop.** The tunnel tasks only produce events (occupancy edges, position updates) into a FreeRTOS queue. `OCFFlapControl::loop` consumes them under `loop_mutex`, next to `OCFRFID::process()`, and runs the transit detector there. RFID tags and tunnel events then meet in one thread without extra locking.
- **Locking.** Each bus belongs to one task, so there is no contention with the RFID path, which is PCNT/ISR based.

**Run policy.** A flap config flag, `tunnel_always_on`. **Default on**; turn it off for battery operation.
- **Always on:** both sensors range permanently. There is no wake delay, and the tunnels report a cat even when neither PIR fired.
- **Battery mode:**
  - **Wake** both sensors when either state machine leaves IDLE, which means a PIR fired. A cat going in passes both tunnels, so both are needed for transit detection.
  - **Sleep** when both state machines are IDLE **and** both tunnels are FREE. A cat sitting in a tunnel keeps ranging alive, capped by `OCF_TOF_AWAKE_MAX_MS`.

The tunnel state is reported but never fed back into the state machines.

**OTA.** No special handling. `OCFFlapControl::suspend()` already requires both machines to be IDLE. The sensors keep ranging and are re-initialised after the reboot (see "ESP reset while ranging").

### 2.4 Presence detector (pure logic, no hardware)

`OCFTunnelDetector` takes an 8×8 frame and returns its state.

- **Baseline.** The per-zone floor distance of the empty tunnel, a median over N frames.
  - Captured by the existing command API: `POST /api` with `{"command":"tunnelCalibrate"}`, plus an MQTT command. The `status` command's JSON gains a `tunnel` block (state, availability, frame age).
  - Stored in its own file, `/tunnel_baseline.json`: 2 × 64 values, about 0.8 KB, under the 8 KB read limit. `FLAP_CONFIG_FILE` only gets the `tunnel_always_on` flag.
  - Edge zones that see the tunnel walls or an open tunnel end get their own baseline the same way. Zones without a valid return are marked "far".
- **Blocked zone.** Target status valid (5, or 6/9 per UM2884) and distance < baseline − margin. A "far" zone counts as blocked when it gets a valid return below a fixed limit.
- **State.** `OCCUPIED` after ≥ `MIN_ZONES` blocked zones for `ENTER_FRAMES` frames in a row. `FREE` after `LEAVE_FRAMES` frames without that. Requiring several zones keeps a spider, a fly or a drop on the cover from triggering it.
- **Position.** The centroid of the blocked zones along the tunnel axis, normalised as 0 = tunnel end, 1 = flap end. This is reported with every occupied frame.
- **Drift check.** If the median of the free tunnel moves more than X mm from the baseline over a day, send an MQTT warning to recalibrate or clean. In always-on mode this also catches self-heating drift.

### 2.5 Transit detector

`OCFTransitDetector` combines both tunnels. It is also pure logic and testable natively. Inputs: occupancy edges and position tracks from both sides, all with `millis()`. Events:

| Event | Sequence |
|---|---|
| `transit_in` | outside occupied, position moving towards the flap → (outside free and inside occupied within T) → inside position moving away from the flap → inside free |
| `transit_out` | the mirror image |
| `turned_back` | a tunnel occupied and free again on the same end, without the other tunnel being seen |
| `lingering` | occupied longer than X s (sitting in the tunnel) |

- The flap IR, once the firmware reads it, becomes an optional confirmation step between the two tunnels. It is not required.
- RFID reads that happen during a sequence attach the cat's identity to the event.
- MQTT topics:
  - `tunnel/inside` and `tunnel/outside`: occupied/free, on change only,
  - `activity`: "Cat came in: <name>" / "Unknown cat went out" / "<name> turned back",
  - an optional raw-frame debug topic behind a config flag, for tuning thresholds. **It does not fit the current MQTT outbox**, which holds `topic[24]` and `message[64]`; an 8×8 frame as text is about 300–400 bytes. It needs its own publish path with a larger buffer. The activity texts fit: a cat name is at most 29 characters.

### 2.6 Tests

- **Native (`test/native`).**
  - The native env compiles all of `src/` except `main.cpp`. Keep the driver in `OCFTunnel.cpp`, separate from `OCFTunnelDetector` / `OCFTransitDetector`, and add `-<OCFTunnel.cpp>` to the native `build_src_filter`. Otherwise mock the SparkFun library in `test/mocks`.
  - Detector: empty tunnel, cat entering, cat sitting still, single blocked zone, flicker around the margin, "far" zones, calibration, **flap swinging with no cat**: the zone row next to the flap may see it move. Mask that row if needed.
  - Transit detector: full in/out sequences, turned back, two cats overlapping, one sensor unavailable.
  - Frames recorded on the bench serve as fixtures.
- **Embedded (`test/embedded`).**
  - Both sensors respond and deliver a frame within 200 ms of `start_ranging`.
  - In battery mode: sleep → wake → first frame within 200 ms.

### 2.7 Resource use after the change

| Resource | Today | After | Of |
|---|---|---|---|
| Nano header GPIOs wired | 12 (v3: 14, with D11/D12 for the tunnel IR) | 18 | 22 (D0–D13, A0–A7) |
| Free GPIOs | D4, D11, D12, A0, A1, A3, A7 (+ D0/D1/D13) | A3 (+ D0/D1/D13) | |
| I²C controllers | 0 | 2 (`Wire`, `Wire1`) | 2 |
| PCNT units | 2 (RFID clocks) | 2 | 4 |
| LEDC channels | 2 (servos) | 2 | 8 |
| GPIO interrupts | DMOD (one reader active at a time) | + 2 × INT, 15 Hz each | |
| FreeRTOS tasks | 4 (flapcontrol, wifi, webserver, mqtt) | 6 | |
| Flash | 1.02 MB | ≈ 1.15 MB | 3 MB app partition |

## 3. Order of work

1. **Buy 2 (or 3, one spare) Pololu #3417**, $24.95 each, plus a few M2 standoffs.
2. **Bench test** on the ESP32, with the module mounted 20 cm above a floor in a tube:
   - Confirm that I²C runs cleanly at 400 kHz with the extra 2.2 kΩ pull-ups over 20 cm of cable.
   - Reset the ESP32 while the sensors range: does re-init work without power-cycling them?
   - With an EM4095 powered and reading: no I²C errors, and no change in RFID `hz` or read range while the ToF ranges.
   - Measure module VDD while ranging (VIN = 3.3 V), and the 5 V rail during a servo move.
   - Measure always-on, sleep and wake current, and the wake-to-first-frame time.
   - Record frames of a cat (or fur sample) walking through. Those become the test fixtures.
3. **Firmware on the current board.** On the v3 board D11/D12 still carry the tunnel IR, so the free pins are A0, A1, A3, A7 and D4. Run the two buses on A0/A1 and A3/D4, and poll `isDataReady` instead of using INT. With the TSOP receivers unplugged, P9 and P12 pins 1/2 give +3V3/GND for the modules. The pin defines then change once for the new board. Order: detector and tests, driver and task, run policy, transit detector, MQTT.
4. **Schematic and PCB changes**, as their own change, with the socket footprint taken from the measured module. They can share an order with the v4 antenna changes (`V4_TUNING.md`).

## 4. Decisions

- **Chip and module:** VL53L5CX on a Pololu #3417, on both sides. The #3419 (L8CX) fits the same socket as a fallback.
- **Run mode:** always on by default (mains). Sleep mode only as the battery option.
- **Mounting:** both look down. Inside module in pin sockets on the PCB underside, outside module on a 10–20 cm indoor cable.
- **Module supply:** VIN from +3V3, because I²C logic follows VIN.
- **Resolution:** 8×8 at 15 Hz.
- **Role:** presence and transit only. No part in locking or unlocking.
- **Buses:** two I²C buses at 400 kHz. 6 of the 7 free pins are used.
- **Library:** SparkFun VL53L5CX.
- **PIRs stay.** They see approaching cats early enough to start RFID; tunnel occupancy would come too late.
- **RFID labels:** the schematic, PCB net names and silkscreen were fixed to match the firmware on 2026-12-18. On the v3 board they are still swapped.

## 5. Open questions

1. **Exact socket and header part:** pick it, then set the M2 standoff length (about 11 mm) and the CAD clearance (about 14 mm) from its datasheet.
