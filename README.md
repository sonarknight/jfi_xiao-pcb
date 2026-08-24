# JuanFi XIAO Interface — LLM Handoff

KiCad 10 project: `juanfi_xiao_interface`. Active branch: `rev-b-power-conditioning`.

## Rev-B.2 status

The schematic now uses a dedicated USB-C system power input:

`J4 SYS_USB_5V → U5 TPS2116 VIN1 → BOOST_IN → U2 TPS61085`

The XIAO USB path is not used as the boost source because Seeed’s v1.3 schematic includes a `6V_500mA_Fuse`. System USB powers the XIAO through D5, which blocks reverse current from the XIAO programming connector. CC sink resistors, VBUS TVS, input capacitors, TP13, and TP12 power-source status were added.

ERC: 0 errors. PCB synchronization remains blocked by the unresolved TPS2116 footprint and the demonstrated mismatch between the custom XIAO footprint and the official Seeed footprint.

## Important nets

- `SYS_USB_5V`: dedicated carrier USB-C source and TPS2116 VIN1.
- `VBUS_USB_5V`: isolated XIAO 5V/VBUS rail.
- `VBAT_PROT`: protected battery and XIAO BAT+.
- `BOOST_IN`: TPS2116 output and TPS61085 input.
- `PWR_SRC_STATUS`: TPS2116 ST with R15 pull-up and TP12.

## Firmware mappings

- Coin input: GPIO4 / XIAO D2 / `COIN_LOGIC`.
- Status LED: GPIO10 / XIAO D10 / `STATUS_LED`.
- GPIO2 / D0 remains boot-sensitive.

## Release blockers

1. Import/accept an authoritative TPS2116DRLR SOT-5X3/DRL footprint.
2. Replace or formally approve the custom XIAO footprint against Seeed’s official 22-pad footprint and bottom-pad data.
3. Select the actual battery cell/BMS part and record cutoff/current ratings.
4. Define board mechanical constraints before Edge.Cuts or layout.

See [`docs/rev-b_engineering_report.md`](docs/rev-b_engineering_report.md) for evidence, calculations, footprint comparison, ERC classification, and sources.
