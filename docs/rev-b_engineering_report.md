# JuanFi XIAO Interface — Rev-B.2 System Power Release

## Result

**PARTIAL / BLOCKED.** The dedicated USB power architecture, XIAO VBUS isolation, revised TPS2116 threshold, status test point, battery requirement, and ERC correction are applied. PCB synchronization remains blocked by the TPS2116 project footprint and the XIAO custom-footprint mismatch.

## XIAO USB Current Path

Official Seeed v1.3 schematic path:

`USB0 VBUS → F1 6V/500mA fuse → USB_FUSED_5V/VUSB → XIAO power circuitry and exposed 5V/VBUS`

The XIAO USB path must not supply the TPS61085 system boost. The [official v1.3 schematic](https://files.seeedstudio.com/wiki/XIAO_WiFi/Resources/XIAO_ESP32C3_v1.3_SCH_260116.pdf) identifies F1 as `6V_500mA_Fuse`, and the Seeed documentation identifies the 5V pin as VBUS input/output. This is a system power architecture blocker if used as the boost source.

## Dedicated System USB Input

Added `J4`, a USB-C power-only sink with footprint `Connector_USB:USB_C_Receptacle_GCT_USB4125-xx-x_6P_TopMnt_Horizontal`.

- `J4 VBUS → SYS_USB_5V`
- CC1 → R13 = 5.1 kΩ → GND
- CC2 → R14 = 5.1 kΩ → GND
- D6: `SYS_USB_5V` to GND USB VBUS TVS/ESD, MPN TBD
- C18 = 10 µF bulk and C19 = 100 nF ceramic
- TP13 = `SYS_USB_5V`
- `SYS_USB_5V → U5 VIN1` directly

`SYS_USB_5V` is assigned to the new `PWR_SYS_USB` class: 1.00 mm track, 0.25 mm clearance, 0.80/0.40 mm via.

## XIAO Power / Charging Interaction

Added D5 as a one-way XIAO VBUS isolation path:

`SYS_USB_5V → D5 anode (pin 2) → D5 cathode (pin 1) → VBUS_USB_5V → U1 5V/VBUS`

This powers the XIAO from system USB while reverse-biasing D5 when a PC is connected to the XIAO USB-C connector. The XIAO battery remains on `VBAT_PROT`; Seeed documents battery operation and an internal protection circuit. Final board-level charging behavior still requires bench validation with both USB connectors populated.

## TPS2116 Threshold

R11 changed to 30.1 kΩ, 1%; R12 remains 10.0 kΩ, 1%.

Using `VSW = VREF × (R11 + R12) / R12`, VREF = 0.92/1.00/1.08 V, and 1% resistor limits:

| Case | Divider factor | VSW |
|---|---:|---:|
| Minimum | (29.799 + 10.100) / 10.100 = 3.9504 | 3.634 V |
| Typical | (30.100 + 10.000) / 10.000 = 4.0100 | 4.010 V |
| Maximum | (30.401 + 9.900) / 9.900 = 4.0708 | 4.396 V |

This provides better practical margin for a 5 V USB input than the prior 4.716 V worst-case threshold.

## TPS2116 Status

TP12 = `PWR_SRC_STATUS`. ST pin 8 is connected to this net and R15 = 10 kΩ pulls it up to +3V3. No XIAO GPIO is used; therefore no boot-sensitive pin is affected.

## TPS2116 Footprint

The TI DRL package is 8-pin SOT-5X3, nominal 2.1 × 1.6 mm, 0.5 mm pitch. The installed KiCad 10 `Package_TO_SOT_SMD:SOT-583-8` library footprint matches the TI package dimensions and pad pitch, including pin-1 marker and courtyard, but Konnect rejected assigning it as an unqualified generic substitute. U5 remains marked with a TBD footprint pending explicit authoritative CAD acceptance/import.

## D1 Footprint

The installed KiCad 10 `Diode_SMD:D_SOD-123F` footprint was resolved and inspected. It has pads 1 and 2, 1.1 × 1.1 mm, 2.8 mm pad pitch, a cathode-side silkscreen marker, and a 4.4 × 2.3 mm courtyard. Project connectivity is correct: D1 pin 1 cathode → `+12V_BOOST`; D1 pin 2 anode → U2 SW.

## XIAO Official Footprint Comparison

The official Seeed archive was downloaded and compared with `JuanFi_Footprints:Seeed_XIAO_ESP32C3_BAT`.

| Property | Project footprint | Official Seeed footprint | Result |
|---|---|---|---|
| Envelope | 17.8 × 21 mm fab geometry | 17.8 × 21 mm | Match |
| Side pads | 14 pads, 2.54 mm pitch | 14 pads, 2.54 mm pitch | Match conceptually |
| Side pad size | 3.15 × 1.0 mm | 2.75 × 2.0 mm | Mismatch |
| Underside pads | 2 BAT pads only | 8 underside pads, including BAT pads | Mismatch |
| BAT pad coordinates | approx. x −3.85 mm | official pads 21/22 approx. x −4.455 mm after centering | Mismatch |
| USB/Pin-1 graphics | Custom approximation | Official silkscreen/Pin-1 geometry | Requires replacement |
| U.FL / antenna | Not mechanically verified | Present in official module resources | Requires mechanical audit |

The custom footprint is not approved for PCB release. The official Seeed KiCad resources, DXF, bottom-pad data, and 3D model are listed by the [Seeed resource page](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/).

## Battery Requirement

Added design requirement:

`BATTERY CELL / BMS PART NUMBER = TBD`

Required before low-battery approval: nominal voltage, full-charge voltage, recommended discharge cutoff, protection cutoff, maximum continuous discharge, and pulse discharge capability.

## ERC

- Errors: **0**.
- Warning 1: U1 D9 bidirectional/power-output interaction — **JUSTIFIED / legacy warning; not suppressed**.
- Warning 2: U5 footprint unresolved — **BLOCKER**.

Report: [`erc_report_rev-b2.json`](erc_report_rev-b2.json).

## PCB status

No PCB synchronization, Edge.Cuts, placement, mounting holes, or routing was performed.

## Sources

- [Seeed XIAO ESP32-C3 v1.3 schematic](https://files.seeedstudio.com/wiki/XIAO_WiFi/Resources/XIAO_ESP32C3_v1.3_SCH_260116.pdf)
- [Seeed XIAO ESP32-C3 resources](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/)
- [TI TPS2116 datasheet](https://www.ti.com/lit/ds/symlink/tps2116.pdf)

## Git

- Branch: `rev-b-power-conditioning`
- Starting commit: `9a15a75`
- Rev-B.2 commit: to be recorded after final verification.
