# Rev-B Engineering Report

## Result

PARTIAL — Rev-B schematic corrections and project net classes are applied and ERC-clean. PCB layout is intentionally blocked because the downloaded PCB is empty and no verified mechanical constraints are present.

## Changed references

- `D1`: footprint changed from `Diode_SMD:D_SOD-323` to `Diode_SMD:D_SOD-123F`. Schematic pin function remains pin 1 cathode to `+12V_BOOST`, pin 2 anode toward the TPS61085 SW node. The standard footprint library URI was not resolvable in this environment, so final pad/orientation validation remains required in KiCad.
- `D5`: added USB source-OR diode, value `SCHOTTKY USB OR, >=2A pulse, low Vf, MPN TBD`, footprint `Diode_SMD:D_SMA`.
- `D6`: added battery source-OR diode, value `SCHOTTKY BAT OR, >=2A pulse, low Vf, MPN TBD`, footprint `Diode_SMD:D_SMA`.
- `TP11`: added `BOOST_IN` test point using `TestPoint:TestPoint_Pad_D1.5mm`.
- `C13`: moved electrically from U4 supply decoupling to `COIN_OPTO_IN` → GND input filtering.
- `C15`: added `100nF U4 LOCAL DECOUPLING`, footprint `Capacitor_SMD:C_0603_1608Metric`, across U4 `+3V3`/GND.
- `L1`: engineering value updated to `3.3uH, Isat >=3.5A preferred, LOW DCR, MPN TBD`.
- `F1`: engineering value updated to `1.5A PTC, MPN TBD - validate hold/trip curve`.
- `FB1`: engineering value updated to `FERRITE >=0.5A, MPN TBD - verify current rating`.

## Power architecture

`VBUS_USB_5V` → D5 anode; D5 cathode → `BOOST_IN`.

`VBAT_PROT` → D6 anode; D6 cathode → `BOOST_IN`.

`BOOST_IN` feeds U2 VIN, EN, FREQ, C2, and C3. A PWR_FLAG is present on `BOOST_IN` for ERC power-driver justification. The XIAO BAT+ pin remains on `VBAT_PROT`, and XIAO VBUS remains on `VBUS_USB_5V`. USB and battery are not directly paralleled.

Expected handoff behavior: USB present makes D5 the preferred path because USB voltage is higher; with USB removed, D6 supplies the boost input from the protected LiPo. This is a schematic-level expectation and requires oscilloscope validation on TP11/TP3/TP4.

## Coin signal path

`J2` → `COIN_OUT_RAW` → R6 / D3 / D4 protection → R8 → U3 PC817C → `COIN_OPTO_IN` → U4 pin 2 → `COIN_LOGIC_RAW` → R10 → `COIN_LOGIC` → U1 pin 3 (D2/GPIO4).

R9 pin 1 is `+3V3`; R9 pin 2 is `COIN_OPTO_IN`. C13 is `COIN_OPTO_IN` to GND, approximately 1 ms with R9. C14 remains `COIN_LOGIC` to GND. U4 pin mapping is verified from the project connectivity: pin 2 input, pin 4 output, pin 5 VCC, pin 3 GND; pin 1 is NC.

The schematic note now states: `SIGNAL CONDITIONING ONLY — NOT GALVANIC ISOLATION; SYSTEM GROUNDS ARE SHARED.`

## Firmware mappings preserved

| Function | Firmware | XIAO pin | Net |
|---|---|---|---|
| Coin input | GPIO4 | D2 / GPIO4, U1 pin 3 | `COIN_LOGIC` |
| Status LED | GPIO10 | D10 / GPIO10, U1 pin 11 | `STATUS_LED` |

The schematic also warns that GPIO2 / D0 is boot/strapping-sensitive.

## ERC

- Errors: 0
- Warnings: 0
- Report: `docs/erc_report_rev-b.json`

## PCB status

- No schematic-to-PCB synchronization performed.
- PCB has 0 footprints, 0 nets, and no `Edge.Cuts` outline.
- No board dimensions, connector locations, mounting holes, enclosure constraints, or antenna keepout reference were verified.
- Final placement/routing is therefore not authorized.

## Net classes

Created and assigned in the project configuration:

- `LOGIC`: 0.25 mm trace, 0.20 mm clearance, 0.60/0.30 mm via
- `PWR_3V3`: 0.40 mm trace, 0.20 mm clearance, 0.60/0.30 mm via
- `PWR_12V`: 0.60 mm trace, 0.25 mm clearance, 0.70/0.35 mm via
- `PWR_BAT_BOOST`: 1.00 mm trace, 0.25 mm clearance, 0.80/0.40 mm via

## Footprint audit

The custom `JuanFi_Footprints:Seeed_XIAO_ESP32C3_BAT` file exists locally, has 16 pads and a courtyard, and is used by U1. Its project description indicates a 21 x 17.8 mm XIAO geometry with underside battery pads. Pin numbering, castellated geometry, USB orientation, antenna keepout, and mechanical reference still require verification against authoritative Seeed/project documentation before PCB approval. The standard `Diode_SMD` URI was not resolvable in this Konnect environment; validate D1/D5/D6 pads and polarity in KiCad.

## Bench-test plan

Measure TP1 `VBUS_USB_5V`, TP2 `VBAT_PROT`, TP3 `+12V_BOOST`, TP4 `+12V_COIN`, TP5 `+3V3`, TP6 `GND`, TP7 `COIN_OUT_RAW`, TP8 `COIN_OPTO_IN`, TP9 `COIN_LOGIC`, TP10 `STATUS_LED`, and TP11 `BOOST_IN`.

1. USB only: verify TP1 ≈ 5 V, TP11 ≈ USB minus diode drop, TP3/TP4 ≈ 12 V.
2. Battery only: verify TP2 is battery voltage, TP11 ≈ battery minus diode drop, TP3/TP4 ≈ 12 V.
3. USB-to-battery failover: remove USB with battery connected; scope TP11, TP3, and TP4 for minimum voltage, transient, recovery, and XIAO/coin-selector reset behavior.
4. Coin pulse: scope TP7, TP8, and TP9; record idle/pulse polarity, width, amplitude, edge quality, and pulses per coin.

## Git

- Branch: `rev-b-power-conditioning`
- Checkpoint before Rev-B edits: `79d03b8`
- Final commit: current tip of `rev-b-power-conditioning`
