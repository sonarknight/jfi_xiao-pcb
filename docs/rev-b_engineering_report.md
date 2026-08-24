# JuanFi XIAO Interface — Rev-B.1 Pre-layout Release Gate

## Result

**BLOCKED.** The schematic is electrically updated and ERC has 0 errors, but PCB synchronization is not authorized until U5 has an authoritative TPS2116DRLR DRL footprint and the existing D1/XIAO footprints complete their physical audits.

## TPS2116 implementation

`D5` and `D6` were removed. `U5` is the project-local TPS2116 symbol with the TI datasheet pinout:

| Pin | Function | Net |
|---:|---|---|
| 1 | GND | `GND` |
| 2, 7 | VOUT | `BOOST_IN` |
| 3 | VIN1 | `VBUS_USB_5V` |
| 4 | PR1 | `TPS2116_PR1` |
| 5 | MODE | `VBUS_USB_5V` |
| 6 | VIN2 | `VBAT_PROT` |
| 8 | ST | NC |

MODE tied to VIN1 selects automatic priority mode. USB is VIN1, so valid USB remains selected and the battery is the backup VIN2. The TPS2116 reverse-current blocking and break-before-make behavior prevent direct rail paralleling.

### PR1 threshold calculation

R11 = 33.0 kΩ, R12 = 10.0 kΩ, both 1%. R11 is from VIN1 to PR1; R12 is from PR1 to GND. Using `VSW = VREF × (R11 + R12) / R12` and TI VREF = 0.92 V minimum, 1.00 V typical, 1.08 V maximum:

| Case | Divider factor | VSW |
|---|---:|---:|
| Minimum | (32.67 + 10.10) / 10.10 = 4.2347 | 3.896 V |
| Typical | (33.00 + 10.00) / 10.00 = 4.3000 | 4.300 V |
| Maximum | (33.33 + 9.90) / 9.90 = 4.3667 | 4.716 V |

The nominal threshold meets the 4.2–4.4 V target. The wide worst-case range is a design-review item: confirm the valid USB VBUS range and desired switchover behavior before production release.

### Input/output capacitance

C16 = 1 µF from `VBUS_USB_5V` to GND and C17 = 1 µF from `VBAT_PROT` to GND were added at U5 inputs. Existing C2 = 10 µF and C3 = 1 µF remain on `BOOST_IN` for the TPS61085 input network. The mux datasheet recommends local input capacitance and at least 0.1 µF on VOUT; the existing boost input capacitance exceeds the minimum output capacitance recommendation.

## Power-state analysis

- **USB + battery:** VIN1 is valid and prioritized; `BOOST_IN` is USB minus U5 path loss. Battery remains on XIAO BAT+/charger and is not back-fed.
- **USB only:** VIN1 powers VOUT and the TPS61085; the system and coin supply operate from USB.
- **Battery only:** VIN1 is invalid; VIN2 powers `BOOST_IN`, U2, and the coin supply.
- **Neither:** both inputs are absent; U5 output and the system are off. No direct VBUS-to-battery path exists in the schematic.

## Current and low-battery analysis

TPS2116 limits from TI are 1.6–5.5 V input, 2.5 A maximum continuous current, and approximately 40 mΩ typical on-resistance. The board’s final 12 V load is not established. At an illustrative 12 V / 50 mA load, assuming 85% efficiency and 3.0 V battery input, converter input current is about 0.235 A. A true 12 V / 600 mA load would be about 2.82 A at 3.0 V and would exceed the mux limit; therefore no 600 mA board rating is claimed. Startup, transient, thermal, and low-battery current still require measurement/calculation.

TPS61085 minimum VIN is 2.3 V. With the mux, `BOOST_IN ≈ VBAT_PROT − IIN × 0.040 Ω`; the prior Schottky-drop penalty is removed. The protected-cell cutoff voltage remains **TBD** and must be specified before claiming the usable battery operating range.

## TPS61085 and D1

U2 VIN, EN, FREQ, C2, and C3 remain on `BOOST_IN`. FREQ is tied high to `BOOST_IN`, selecting the TPS61085 high-frequency mode (1.2 MHz per the TI datasheet). U2 SW connects to D1 anode; D1 cathode is `+12V_BOOST`. The schematic field is `Diode_SMD:D_SOD-123F`, but the installed standard-library file was not resolvable through the current Konnect environment, so pad/courtyard/cathode-marking verification remains open.

The old “12V/600mA reference” notes were removed. TI example values do not establish this board’s final current rating; board load must be determined separately from efficiency, thermal, inductor saturation, diode current, and PCB layout analysis.

## Coin conditioning

`U3 PC817C` collector → `COIN_OPTO_IN`; R9 = 10 kΩ pulls `COIN_OPTO_IN` to +3V3; C13 = 100 nF filters `COIN_OPTO_IN` to GND; U4 pin 2 is input and pin 4 is output; U4 pin 5 is +3V3 and pin 3 is GND; U4 pin 1 is NC. U4 output is `COIN_LOGIC_RAW`; R10 = 1 kΩ leads to `COIN_LOGIC`; C14 = 1 nF remains from `COIN_LOGIC` to GND; C15 = 100 nF is U4 local supply decoupling. This is signal conditioning, not galvanic isolation; system grounds are shared.

## XIAO footprint and RF audit

The project footprint `JuanFi_Footprints:Seeed_XIAO_ESP32C3_BAT` has 16 pads: 14 castellated pads plus two underside battery pads. The official Seeed documentation confirms the XIAO ESP32-C3 module is 21 × 17.8 mm, uses the D0–D10/3V3/GND/5V pinout, and supports an external antenna. The project footprint’s exact castellated geometry, USB orientation, underside BAT pad coordinates, courtyard, Pin-1 marking, and antenna/U.FL mechanical reference still require comparison against the official DXF/bottom-pad/KiCad resource; no arbitrary antenna keepout is approved.

U.FL requirements: provide connector access and coax bend clearance; keep the external antenna/coax away from U2, L1, D1, and SW copper; do not route high-current boost copper beneath the antenna or impose an unverified keepout dimension.

## Net classes

- `LOGIC`: 0.25 mm track, 0.20 mm clearance, 0.60/0.30 mm via; coin/GPIO logic nets.
- `PWR_3V3`: 0.40 mm track, 0.20 mm clearance, 0.60/0.30 mm via; `+3V3`.
- `PWR_12V`: 0.60 mm track, 0.25 mm clearance, 0.70/0.35 mm via; `+12V_BOOST`, `+12V_COIN`.
- `PWR_BAT_BOOST`: 1.00 mm track, 0.25 mm clearance, 0.80/0.40 mm via; `VBAT_RAW`, `VBAT_PROT`, `BOOST_IN`.

## ERC

- Errors: **0**.
- Warnings: **2** — legacy U1 D9 bidirectional/power-output interaction; U5 footprint field intentionally unresolved. Neither was suppressed.
- Report: [`erc_report_rev-b1.json`](erc_report_rev-b1.json).

## PCB status and blockers

No schematic-to-PCB synchronization, Edge.Cuts, mounting holes, placement, or routing was performed. Mechanical inputs still required: board width/height, enclosure envelope, mounting-hole coordinates, USB access, coin connector position, service-header position, and U.FL/antenna access. A development-board envelope may be defined later only with explicit user approval.

Exact blockers:

1. Import and inspect authoritative TPS2116DRLR SOT-5X3/DRL CAD footprint; U5 currently has a TBD footprint.
2. Resolve and physically audit the KiCad `D_SOD-123F` library footprint for D1.
3. Complete official Seeed DXF/bottom-pad/KiCad comparison for the XIAO footprint and define U.FL mechanical constraints.
4. Establish protected LiPo cutoff voltage and final TPS61085 load/current/thermal limits.

## Bench verification

Measure TP1 `VBUS_USB_5V`, TP2 `VBAT_PROT`, TP3 `+12V_BOOST`, TP4 `+12V_COIN`, TP5 `+3V3`, TP6 GND, TP7 `COIN_OUT_RAW`, TP8 `COIN_OPTO_IN`, TP9 `COIN_LOGIC`, TP10 `STATUS_LED`, and TP11 `BOOST_IN`. Test USB-only, battery-only, USB removal with battery connected (scope minimum voltage/transient/recovery and reset behavior), and coin pulse polarity/width/amplitude/edge quality.

## Sources

- [TI TPS2116 datasheet](https://www.ti.com/lit/ds/symlink/tps2116.pdf)
- [TI TPS2116 product page](https://www.ti.com/product/TPS2116)
- [TI TPS61085 datasheet](https://www.ti.com/lit/ds/symlink/tps61085.pdf)
- [Seeed XIAO ESP32-C3 official documentation](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/)

## Git

- Branch: `rev-b-power-conditioning`
- Starting commit: `8b47f2c`
- Rev-B.1 commit: to be recorded after final verification.
