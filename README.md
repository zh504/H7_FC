# ZFC3 — H7 Flight Controller

Custom **STM32H743VITx** flight controller — KiCad 10 project, schematic in progress,
PCB footprints placed but **nothing routed yet**.

| | |
|---|---|
| Project | `H7_FC.kicad_pro` — "Advanced Flight computer", ZHStudio, rev 1.0 |
| MCU | STM32H743VITx, LQFP100 — LCSC **C114409** |
| Sheets | Root · MCU · IMUs · Storage · CAN BUS · Power · Video |
| PCB | 2 layers, outline + 4× M3 mounting holes, **0 tracks / 0 vias / 0 zones** |
| Firmware | Betaflight / ArduPilot (Betaflight "STM32H743" unified target + CLI remap is easiest) |

Everything below was taken from the schematic itself — connectivity from
`kicad-cli sch export netlist`, issues from `kicad-cli sch erc` and `kicad-cli pcb drc`
(commands in §8). Re-run them after big edits; the numbers change quickly.

---

## 1. What's on the board

| Block | Part (ref) | Notes |
|---|---|---|
| MCU | STM32H743VITx (**U6**) | 25 MHz HSE Y1 + 14 pF, 2.2 µF × 2 VCAP, 100 nF × 8 decoupling, ferro-bead split for +3.3VA |
| IMU 1 | BMI270 (**U3**) | SPI + INT1/INT2 → `/imu1_*` |
| IMU 2 | BMI270 (**U4**) | SPI + INT1/INT2 → `/imu2_*` |
| Barometer | BMP581 (**U11**) | SPI, labels `/IMUs/bar_*` (not linked to the MCU yet) |
| Magnetometer | MMC5983MA (**U1**) | SPI, labels `/IMUs/mag_*` (not linked to the MCU yet) |
| microSD | TF-028-H265 (**U13**) | names `SDIOCK/CMD/D0..D3`, 10 k pull-ups (not linked to the MCU yet) |
| CAN | TJA1051TK/3/1J (**U9**) | **completely unwired** |
| Analog OSD | AT7456E (**U7**) + 27 MHz crystal (Y3) | video in/out via 75 Ω; SPI + supplies unconnected |
| 5 V buck | TI LMR43620R5 (**U8**) + 2.2 µH XGL4020 (U12) | +BATT → +5V |
| 9 V buck | TI LMR604303 (**U10**) + 2.2 µH XGL4020 (U14) | +BATT → +9V, EN from `/Power/9V_EN` |
| 3.3 V LDO ×2 | AP7361C-33 (**U5**, **U15**) | +5V_SYS → +3.3_MCU / +3.3_SENS |
| USB-C | TYPE-C-31-M-12 (**USBC1**) + USBLC6-2P6 (U16) | 5.1 k CC resistors |
| SWD | ZX-SH1.0-4P (**U2**) | swdio / swclk / +3.3_MCU / GND |
| LEDs | WS2812B-2020 (**D4**), SK6812-EC20 (**LED2**), WS2812B-2020-V6 (**LED1**) | drawn as islands, **not connected** |
| Protection | SMAJ30CA TVS (**D1**), 1N5819 (**D2**, **D3**) | |

---

## 2. Pin assignments actually recorded in the schematic

Status comes from the netlist: **✔** = part of a named/real net, **–** = KiCad reports the pin
unconnected. (44 of the MCU's 100 pins are currently unconnected.)

### 2.1 MCU core, debug, USB, power

| Function | Pin | Num | Net |
|---|---|---|---|
| HSE crystal 25 MHz | PH0 / PH1 | 12 / 13 | `/MCU/osc_in` / `/MCU/osc_out` (Y1, C14/C15 14 pF, R1/R2 0 Ω) ✔ |
| SWDIO | PA13 | 72 | `/MCU/swdio` → U2.1, 100 k pull-down R20 ✔ |
| SWCLK | PA14 | 76 | `/MCU/swclk` → U2.2 ✔ |
| USB D− | PA11 | 70 | `/MCU/D-` → USBLC6 U16 → `USB_D-` → USBC1 A7/B7 ✔ |
| USB D+ | PA12 | 71 | `/MCU/D+` → USBLC6 U16 → `USB_D+` → USBC1 A6/B6 ✔ |
| VCAP | 48 / 73 | | C2 2.2 µF / C1 2.2 µF ✔ |
| VDD, VSS, VSSA | 10, 11, 19, 26, 27, 49, 50, 74, 75, 99, 100 | | GND / +3.3_MCU ✔ |
| VDDA | 21 | | +3.3VA (via FB1 from +3.3_MCU) ✔ |
| VREF+ | 20 | | **– floating** |
| NRST | 14 | | **– nothing** (no button, no cap) |
| BOOT0 | 94 | | **– nothing** (no pull-down / button) |
| LSE 32.768 kHz | PC14 / PC15 | 8 / 9 | **– free** (RTC crystal would go here) |
| CC1 / CC2 | USBC1 A5 / B5 | | 5.1 k R12/R11 → GND ✔ |

### 2.2 IMU 1 — BMI270 (U3)

| Signal | BMI270 pin | MCU pin | Num |
|---|---|---|---|
| CS | 12 | **PA4** | 28 ✔ |
| SCK | 13 | **PA5** | 29 ✔ |
| SDO / MISO | 1 | **PA6** | 30 ✔ |
| SDX / MOSI | 14 | **PA7** | 31 ✔ |
| INT1 | 4 | **PC4** | 32 ✔ |
| INT2 | 9 | **PC5** | 33 ✔ |

### 2.3 IMU 2 — BMI270 (U4)

| Signal | BMI270 pin | MCU pin | Num |
|---|---|---|---|
| CS | 12 | **PB12** | 51 ✔ |
| SCK | 13 | **PB13** | 52 ✔ |
| SDO / MISO | 1 | **PB14** | 53 ✔ |
| SDX / MOSI | 14 | **PB15** | 54 ✔ |
| INT1 | 4 | **PD8** | 55 ✔ |
| INT2 | 9 | **PD9** | 56 ✔ |

> Both IMUs use true hardware-SPI pin groups (PA4–PA7 = SPI1, PB12–PB15 = SPI2).

### 2.4 Barometer (BMP581 U11) and magnetometer (MMC5983MA U1)

They are wired to **named labels only** — there is no matching sheet pin in the root sheet and no
MCU pin, so they are not connected to anything today.

| BMP581 | label |
|---|---|
| CS (6) | `/IMUs/bar_cs` |
| SCK (2) | `/IMUs/bar_sck` |
| SDI (4) | `/IMUs/bar_mosi` |
| SDO (5) | `/IMUs/bar_miso` |
| INT (7) | `/IMUs/bar_int` |

| MMC5983MA | label |
|---|---|
| CS (4) | `/IMUs/mag_cs` |
| SCK (1) | `/IMUs/mag_sck` |
| SDI (16) | `/IMUs/mag_mosi` |
| SDO (5) | `/IMUs/mag_miso` |
| INT (15) | `/IMUs/mag_int` |
| CAP (10) | 10 µF C40 → GND |

### 2.5 microSD (TF-028-H265, U13) — labels only, not on the MCU

| SD signal | U13 pin | Pull-up | Label |
|---|---|---|---|
| D2 | 1 | R5 10 k | `/SDIOD2` |
| CD/DAT3 | 2 | R6 10 k | `/SDIOD3` |
| CMD | 3 | R7 10 k | `/SDIOCMD` |
| CLK | 5 | – | `/SDIOCK` |
| D0 | 7 | R9 10 k | `/SDIOD0` |
| D1 | 8 | R10 10 k | `/SDIOD1` |

(The SD card socket is powered from `+3.3_MCU`; C16/C17 100 n/1 µ on it.)

### 2.6 Analog OSD (AT7456E, U7)

| AT7456E | Connected to |
|---|---|
| VOUT (16) | C46 22 µ → R22 75 Ω → `/Video/video_out` ✔ |
| VIN (13) | C50 100 n → `/Video/video_in` ✔ |
| SAG (15) | C47 22 µ ✔ |
| DVDD (2), AVDD (12), PVDD (14) | C48/C49/C51 100 n ✔ |
| CLKIN / XFB (3/4) | Y3 27 MHz ✔ |
| DGND/AGND/PGND/EP ×5 (1,10,11,17,18) | GND ✔ |
| **SPI: CS# 5, SDIN 6, SCLK 7, SDOUT 8, RESET# 9** | **– open** (needs MCU pins) |

### 2.7 USB-C / SWD header

| Item | Pins | Net |
|---|---|---|
| VBUS | USBC1 A4B9/B4A9 | → Schottky D3 → +5V_SYS ✔ |
| Shield / GND | USBC1 1–4, A1B12, B1A12 | GND ✔ |
| SBU1 / SBU2 | A8 / B8 | – open (fine for a flyer) |
| SWD header U2 | 1 swdio, 2 swclk, 3 GND, 4 +3.3_MCU | ✔ |

### 2.8 Free / unconnected MCU pins (44)

```
PE2 PE3 PE4 PE5 PE6   PE0 PE1 PE7..PE15   PA0..PA3 PA8..PA10 PA15   PB0..PB2 PB3..PB11
PC0..PC3 PC6..PC13    PD0..PD7 PD10..PD15 PC14 PC15   VREF+ NRST BOOT0
```

**Notable consequences:** no motor outputs, no receiver input, no GPS / telemetry / VTX UARTs,
no buzzer, no RGB data line, no SD, no CAN, no VBAT/current ADC, no OSD control.

### 2.9 Suggested next assignments (checked against the STM32H743 pin mux in the MCU symbol)

| Function | Pin | Peripheral |
|---|---|---|
| Motor 1–4 / DShot | PE9 / PE11 / PE13 / PE14 | TIM1_CH1–CH4 |
| Buzzer | PB0 | TIM3_CH3 |
| RGB LED / WS2812 | PB1 | TIM3_CH4 + DMA |
| Receiver (CRSF/ELRS/SBUS) | PD5 TX / PD6 RX | USART2 |
| GPS | PC6 TX / PC7 RX | USART6 |
| Telemetry (MSP / MAVLink) | PA9 TX / PA10 RX | USART1 |
| Digital VTX (MSP DisplayPort) | PA2 TX / PA3 RX | USART2 |
| ESC telemetry | PE0 RX / PE1 TX | UART8 |
| microSD (SDMMC1) | PC8 D0, PC9 D1, PC10 D2, PC11 D3, PC12 CK, PD2 CMD | SDMMC1 |
| FDCAN1 → TJA1051 | PD0 RX / PD1 TX | FDCAN1 (alt: PB8/PB9) |
| VBAT ADC | PC0 (or PC2_C for the cleaner ADC input) | ADC3 |
| Current ADC | PC1 (or PC3_C) | ADC3 |
| Barometer | PB3/PB4/PB5/PB6/PB7 (SPI1 or SPI3) | — |
| Magnetometer | PD10..PD13 (or share barometer bus with a 2nd CS) | — |
| OSD control | PE7..PE11 or PB8/PB9 | bit-bangable SPI |
| CAN STB/EN | PE12 (free) | GPIO |
| BOOT0 button / NRST button | BOOT0 / NRST | — |

---

## 3. Power tree (as drawn)

```
+BATT ── TVS SMAJ30CA (D1) ─┬─ U8  LMR43620R5 (3 A, fixed 5 V) ─ L 2.2µ (U12) ─► +5V
                            └─ U10 LMR604303  (3 A, adjustable)  ─ L 2.2µ (U14) ─► +9V
+5V ── D2 (1N5819) ─► +5V_SYS ─┬─ U5  AP7361C-33 ─► +3.3_MCU   (MCU, USB, SD)
VBUS (USB-C) ── D3 ────────────┘└─ U15 AP7361C-33 ─► +3.3_SENS  (IMUs, baro, mag)
+3.3_MCU ── C10/C11 1 µ + FB1 ─► +3.3VA   (U6 VDDA)
VBAT sense: +BATT ─ R18 10k ─/Power/ADC_VBAT ─ R19 1k ─ GND  (+ C35 100 n) ≈ 11:1
U10: EN ← /Power/9V_EN + R15 10 k, FB = R4 100 k / R13 12.4 k, MODE = R14 16.5 k, PG → R3 100 k → +9V
U8 : EN/UVLO ← +BATT, MODE ← R14 16.5 k, PGOOD open, VOUT/FB direct from the output (fixed 5 V part)
```

Schematic note lists divider presets: `VBAT1 10k/1k (11:1)`, `VBAT2 20k/1k (21:1)`,
`AIRS 10k/10k (2:1)`.

---

## 4. Current status

| Check | Result |
|---|---|
| ERC | **143 errors**: 103 "pin not connected", 12 dangling labels, 12 hierarchical labels without a parent sheet pin, 12 power pins not driven, 4 × pins not driven |
| PCB DRC | **27 violations** (8 clearance, 4 board-edge, 4 footprint, 2 annular width, 2 padstack…) + **201 unconnected items** |
| Routing | none |

---

## 5. What to improve

### 5.1 Schematic — must fix before routing

1. **The `Video` sheet has no hierarchical sheet pins.** There is a "Video" sheet symbol in the root,
   but `video_osd.kicad_sch` exposes no pins — `video_in`/`video_out` (and the OSD's SPI, once you
   wire it) can never reach the MCU or the camera pads.
2. **Barometer and magnetometer labels (`/IMUs/bar_*`, `/IMUs/mag_*`) have no parent sheet pin** and
   no MCU pin — connect them (e.g. PB3..PB7 for the baro, PD10..PD13 for the mag).
3. **SDIO labels (`SDIOCK`, `SDIOCMD`, `SDIOD0..3`) match no MCU pins** — connect them to SDMMC1
   (PC8..PC12 + PD2).
4. **OSD control pins open** — CS#, SDIN, SCLK, SDOUT and RESET# (the OSD's supplies, AVDD/PVDD and
   the 3.3 V core are already decoupled). Route those five from a free GPIO block.
6. **VREF+ floating** → add 100 nF to GND (and/or use VREFBUF).
7. **NRST / BOOT0 floating** → add 100 nF + reset button, and 10 k pull-down + boot button.
8. **CAN sheet is just the transceiver** — wire TXD/RXD to FDCAN1 (PD0/PD1), VCC to +5V, VIO to
   +3.3_MCU, S to GND, and add a 120 Ω termination and connector.
9. **Three LEDs are dead islands** (D4, LED1, LED2 + their caps) — wire data to a pin and power to
   the correct rail, or remove until you have a data pin.
10. **PB0, PB1, PB2, PC13** have only a 100 k/100 n to somewhere — either give them a purpose
    (buzzer, LED strip, IMU2 INT) or delete the parts.
11. **Unused / duplicate schematic files:** `untitled.kicad_sch` is a copy of the GPS sheet,
    `usb_c.kicad_sch` is empty, and `gps.kicad_sch` (MAX-M10S + SMA, both marked **DNP**) isn't in the
    root hierarchy. Decide whether GPS is in scope, then delete the rest — otherwise ERC output and
    the netlist are confusing.
12. **Magic number checks:** the 9 V feedback divider is R4 100 k / R13 12.4 k — that is 9.06 V with
    a 1.0 V reference (LMR60430) but only 7.25 V with 0.8 V. Confirm the datasheet reference
    before ordering; the 5 V part (LMR43620R5, fixed) needs no divider. The VBAT divider
    R18 10 k / R19 1 k is 11:1 → 3.3 V at 36 V, which fits 6S–8S.
    Also double-check R14 16.5 k on U10's MODE/SYNC against the datasheet's switching-frequency table.
13. **The three SPI buses have no series resistors** and nothing else filtering — fine for short
    runs, but add 22–33 Ω series resistors on SCK/MOSI between the MCU and the IMUs, baro, mag and
    OSD if you expect noisy motor currents nearby.
14. **Naming:** `SDIOCK`/`SDIOCMD` read like two words; `SDMMC1_CK`, `SDMMC1_CMD`, `SDMMC1_D0`
    makes intent obvious in the netlist (see §5.4).

### 5.2 Power design

* **U8 EN/UVLO is tied straight to +BATT** — no enable or UVLO divider means the 5 V rail always
  starts (OK) but you can't sequence rails and there's no UVLO threshold. Add a resistor divider if
  you want a proper UVLO (e.g. 100 k/33 k for ~7 V). U10's EN has the same problem in reverse: it is
  driven only through R15 from `/Power/9V_EN`, so add a 100 k pull-down so the 9 V rail can't start
  when that signal floats.
* **U10 feedback divider** R4 100 k / R13 12.4 k → 9.06 V only if the converter's reference is 1.0 V;
  re-check with the LMR604303 datasheet before ordering (see §5.1 item 12).
* **D2/D3 (1N5819, 1 A) sit in series with the whole 5 V rail.** In a five-inch build the receiver,
  VTX and digital gear alone can pull 1–2 A, which is at or above the diode rating (≈0.4 V drop at
  1 A → 0.4 W). Fit a 2–3 A Schottky or an ideal-diode/P-FET OR, and power the VTX from the 9 V rail.
* **Both LDOs (U5, U15) run from 5 V**, ~0.6 W each at full load — give the DFN exposed pad a good
  copper pour and several vias, and check the 5 V input cap adjacency.
* **Add TVS/ESD on the USB VBUS and D±** (USBLC6 is on D± only; VBUS is unprotected) and a
  reverse-polarity protection on +BATT beyond the single TVS.
* **VBAT divider must reach an ADC pin** — currently it ends at the hierarchical label only.
* Consider a current-sense amplifier (INA181/INA240) for the battery current; nothing is designed yet.

### 5.3 PCB

* **Zero routing** — start with net classes (power ≥ 0.6 mm, signal 0.2 mm, USB diff pair 90 Ω),
  a ground plane on B.Cu, and route in this order: power → USB → IMU SPI → the rest.
* **DRC already flags real layout problems:**
  * USB-C shield through-hole pads have **0 annular ring** (PTH hole leaves no copper) — pick a
    different Type-C footprint or update its pads.
  * **USBC1 VBUS pads are 0.10–0.15 mm from GND/CC pads** (rule 0.2 mm) — connector pad pattern
    is too tight for a default 0.2 mm clearance; reduce clearance for that footprint or change part.
  * **Board edge runs 0.05 mm from USBC1 GND pad** — move the connector or the outline.
  * **U8/U10 pads 5/6/7/2 are ~0.15–0.18 mm apart** — need a local clearance rule for those
    packages (0.15 mm is manufacturable at JLCPCB/OSHPark but not with the default rule).
  * BMI270 footprint library `BMI270` is **not in the project's fp-lib-table** — copy it into
    `libs/` like the LCSC footprints so the project is self-contained.
  * Mounting-hole footprints don't match the library copy — one "Update footprints" pass fixes it.
  * Two silk overlaps and small reference text — run "Fix silkscreen" before fab.
* **Missing footprints**: nearly all parts in `storage.kicad_sch` (R5–R10, C16, C17) and
  `video_osd.kicad_sch` (C46–C51, R21–R23, Y3) have an **empty Footprint field**, so they will not
  appear on the PCB. Note also that the PCB contains a stray `X3` footprint that no longer exists in
  the schematic.
* Pick **one** LED type (WS2812B-2020 vs WS2812B-2020-V6 vs SK6812-EC20) and one footprint set.
* Add **test points** for +BATT, +5V, +5V_SYS, +9V, +3.3_MCU, +3.3_SENS, VBAT-ADC and GND.
* Use 4 layers if you can afford it — 2 layers with SDIO + two SPI IMUs + USB FS + two switching
  regulators is doable but tight; at minimum keep the ground plane unbroken under the IMUs and the
  SD lines.

### 5.4 Naming / consistency

* Only IMU1/IMU2 use the hierarchical path style (`/imu1_cs`, `/imu2_cs`); everything else is either
  a local label or a power symbol. Picking one convention (global labels for all buses) makes the
  root sheet and the netlist much easier to read.
* `SDIOCK`/`SDIOCMD` (similarly `SDIOD0`) read like two words; `SDMMC1_CK`, `SDMMC1_CMD`, `SDMMC1_D0`
  makes intent obvious in the netlist.

### 5.5 Housekeeping

* Remove `_restore_backup_2026-10-14T20-18-42-858/`, and if the design is final trim the LRU cache
  `libs/lcsc` (it still holds 3D models/footprints for parts you dropped: `C2840393`, `C3178303`,
  `C5149201`, `C51889390`, the Tokmas `MP9943` clone, and a placeholder `C52917434.wrl`).
* `.history/` is KiCad's local autosave vault; if you keep it, initialise a real git repo in the
  project root instead (ignore `*.lck`, `_restore_backup_*`) so you have named checkpoints.
* Bump the title block revision once the pin map is frozen, and give the project a real name
  ("Advanced Flight computer" → "ZFC3 H7 FC").
* Some annotations are in Arabic (Power, GPS sheets) — keep them but add English duplicates if the
  design will be shared.

---

## 6. Suggested order of work

1. **Freeze the pin map** (§2.9) for motors, RC, GPS, telemetry, VTX, SD, CAN, OSD, ADC.
2. Wire those functions into the MCU sheet, add the missing hierarchical sheet pins (Video, baro,
   mag, SD), and delete the stale sheets.
3. Add **VREF+, NRST, BOOT0**; wire **CAN**, **OSD**, **SD**, **baro**, **mag**.
4. Get **ERC to zero errors** (use no-connect flags for intentionally unused pins).
5. Update PCB from schematic, assign every footprint, set up net classes and route
   (power → USB → IMUs → rest), full ground plane.
6. Run **DRC**, fix clearances/edges, then 3D-check before ordering.

---

## 7. Handy facts

* STM32H743 in LQFP100 has **no PF/PG ports**, so SPI5/SPI6 are unusable; usable buses are
  SPI1–SPI4 (plus I2S). PA13/PA14 are SWD; **PA15 / PB3 / PB4 are JTAG pins** but free as GPIO/SPI
  once you debug over SWD only (they are free in this design).
* SWO is PB3 — currently free, so it's available for tracing (or as a normal GPIO/SPI pin).
* The BMI270 needs 100 nF on VDD and VDDIO; both are fitted (C36–C39, C43/C44).
* MMC5983MA needs a 1 µF–10 µF cap on CAP (C40 10 µF fitted) — good.

---

## 8. Regenerating these checks (KiCad 10)

```bash
# Windows: "C:\Users\<you>\AppData\Local\Programs\KiCad\10.0\bin\kicad-cli.exe"
kicad-cli sch export netlist --format kicadsexpr -o H7_FC.net H7_FC.kicad_sch
kicad-cli sch erc --severity-error -o erc.txt H7_FC.kicad_sch
kicad-cli pcb drc -o drc.txt H7_FC.kicad_pcb
kicad-cli sch export pdf -o H7_FC.pdf H7_FC.kicad_sch     # visual review of every sheet
```
