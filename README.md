# JuanFi XIAO Interface — LLM Handoff

This repository contains the current online `main` branch of the JuanFi XIAO interface KiCad project. Use this file as the first orientation point when continuing work with an LLM or another engineer.

## Project status

- KiCad project: `juanfi_xiao_interface`
- Current branch: `main`
- Downloaded commit: `5c46cac`
- Schematic: populated, 81 components and 16 named nets
- PCB: present but currently only a minimal/empty board file; not fabrication-ready
- Latest observed PCB check: invalid outline / no `Edge.Cuts` edges found
- ERC artifact: `docs/erc_report.json`

Do not assume the PCB is synchronized with the schematic. Before layout or fabrication work, inspect the schematic, verify footprints, update the PCB from the schematic, create the board outline, place components, route, and run DRC/ERC again.

## Functional design summary

The schematic appears to implement a battery-powered coin-interface controller built around a Seeed XIAO ESP32-C3:

1. **LiPo input and protection** — `BT1` (1S LiPo), `J1`, `F1` (1.5 A PTC), and `Q1` (AO3401A reverse-polarity PMOS). Protected net: `VBAT_PROT`.
2. **12 V boost supply** — `U2` TPS61085, `L1` 3.3 uH, `D1` PMEG2010AEH, and feedback `R2=158k` / `R3=18.2k`. Output: `+12V_BOOST`.
3. **Coin acceptor interface** — `J2` for an ALLAN 1238A/1239, `R6`, TVS `D3`, bridge `D4`, optocoupler `U3` PC817C, and Schmitt trigger `U4` 74LVC1G14. Logic path: `COIN_OUT_RAW` → `COIN_SIG` → `COIN_OPTO_IN` → `COIN_LOGIC_RAW` → `COIN_LOGIC`.
4. **XIAO controller and service header** — `U1` Seeed XIAO ESP32-C3, green status LED `D2`/`R5`, and `J3` exposing `GPIO_D0`, `GPIO_D1`, `COIN_LOGIC`, `GPIO_D3`, `+3V3`, and `GND`.
5. **Test points** — `TP1` through `TP10` expose USB 5 V, battery, boost, coin power, 3.3 V, ground, coin signal stages, and status LED.

## Important named nets

`VBAT_RAW`, `VBAT_PROT`, `VBUS_USB_5V`, `+3V3`, `+12V_BOOST`, `+12V_COIN`, `GND`, `COIN_OUT_RAW`, `COIN_SIG`, `COIN_OPTO_IN`, `COIN_LOGIC_RAW`, `COIN_LOGIC`, `STATUS_LED`, `GPIO_D0`, `GPIO_D1`, and `GPIO_D3`.

## Repository layout

- `juanfi_xiao_interface.kicad_sch` — root schematic
- `juanfi_xiao_interface.kicad_pcb` — PCB layout; currently not laid out
- `juanfi_xiao_interface.kicad_pro` — KiCad project configuration
- `juanfi.pretty/` — project footprint library for the XIAO modules
- `libraries/JuanFi_XIAO.kicad_sym` — project symbol library
- `fp-lib-table` / `sym-lib-table` — project library registration
- `docs/` — schematic PDF/SVG, ERC report, review images, and reference material

## Working rules for future LLM sessions

1. Read this README and inspect the actual KiCad files before making design decisions.
2. Treat `.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_sym`, and `.kicad_mod` as structured KiCad source files; do not patch them with text replacement.
3. Preserve UUIDs, references, footprints, and library-table relationships.
4. Use KiCad/Konnect tools for schematic and PCB changes.
5. Before changing power or isolation circuitry, trace the complete net and check ratings, clearances, creepage, and return paths.
6. After schematic changes, synchronize the PCB deliberately; do not silently overwrite placement or routing.
7. Run ERC and DRC after meaningful changes and document unresolved violations in `docs/` or here.

## Branch context

- `main` is the online reference branch downloaded for continued work.
- `existing-project` is the separate branch containing the previously existing local project state. Keep these histories separate unless an intentional comparison or merge is requested.

## Safe next steps

1. Review schematic connectivity and unresolved ERC findings.
2. Confirm board dimensions, connector locations, mounting holes, and isolation boundary.
3. Verify all footprints, including the custom XIAO footprints.
4. Create the PCB outline and synchronize the schematic into the PCB.
5. Place and route the power, boost, coin-isolation, and ESP32 sections with appropriate current and voltage clearances.
6. Run ERC/DRC and update this handoff document with the verified status.

## Rev-B engineering revision

The active working branch `rev-b-power-conditioning` contains the Rev-B schematic correction work. See [`docs/rev-b_engineering_report.md`](docs/rev-b_engineering_report.md) for the exact power-source OR stage, filtering changes, ERC result, PCB blockers, net classes, footprint caveats, and bench-test plan.
