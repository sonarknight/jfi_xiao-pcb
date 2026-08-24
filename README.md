# JuanFi XIAO Interface — LLM Handoff

This is the KiCad 10 `juanfi_xiao_interface` project. The active engineering branch is `rev-b-power-conditioning`; the current work is the Rev-B.1 pre-layout power-mux gate.

## Current release status

- Schematic: Rev-B.1 power-mux changes applied.
- PCB: intentionally unsynchronized, empty, and not fabrication-ready; no `Edge.Cuts`, placement, or routing.
- ERC: 0 errors; 2 warnings (legacy U1 bidirectional/power-output warning and the intentionally unresolved U5 footprint).
- Release: BLOCKED pending authoritative TPS2116 DRL footprint import, D1 standard-footprint physical audit, and XIAO footprint dimensional/RF verification.

## Functional architecture

1. Protected 1S LiPo: `BT1 → J1 → F1 → Q1 → VBAT_PROT`, with XIAO `BAT+` remaining on the protected rail.
2. USB-primary power mux: `VBUS_USB_5V → U5 VIN1`; `VBAT_PROT → U5 VIN2`; `U5 VOUT → BOOST_IN`.
3. TPS61085 boost: `BOOST_IN → U2 → +12V_BOOST → FB1 → +12V_COIN`.
4. Coin conditioning: Allan selector → protection/bridge → `U3 PC817C` → `COIN_OPTO_IN` → `U4 74LVC1G14` → `R10/C14` → `COIN_LOGIC`.
5. XIAO firmware mapping is preserved: coin input GPIO4 / D2 / `COIN_LOGIC`; status LED GPIO10 / D10 / `STATUS_LED`.

## Rev-B.1 power-mux details

`U5` uses the TI TPS2116 pinout: pin 1 GND, pins 2 and 7 VOUT, pin 3 VIN1, pin 4 PR1, pin 5 MODE, pin 6 VIN2, and pin 8 open-drain ST (NC in this design). MODE is tied to VIN1 for priority mode. R11/R12 are 33 kΩ / 10 kΩ, 1%, setting a nominal 4.30 V USB switchover threshold.

The TPS2116 footprint is deliberately marked TBD until an authoritative DRL CAD footprint is imported and checked. Do not synchronize the PCB while that field is unresolved.

## Working rules

Use KiCad/Konnect operations for `.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_sym`, `.kicad_mod`, and library-table changes. Preserve UUIDs and existing connectivity. Do not start PCB placement or routing without verified mechanical requirements.

See [`docs/rev-b_engineering_report.md`](docs/rev-b_engineering_report.md) for the release-gate evidence, calculations, blockers, and test plan.
