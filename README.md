# JuanFi XIAO Interface

Project: JuanFi XIAO Interface  
Purpose: Hardened carrier/interface board for the JuanFi XIAO ESP32-C3 controller.  
Controller: Seeed Studio XIAO ESP32-C3 DIP module  
Primary functions: protected field power, protected coin pulse interface, status indication, service/test connectivity, and future GPIO access.  
KiCad version: 10.0.5  
Revision: RevA

## Current classification

ENGINEERING PROTOTYPE — validation is incomplete. The schematic is ERC-clean, but KiCad 10.0.5 rejected Konnect's `GetOpenDocuments` IPC request during schematic-to-PCB synchronization. The PCB is therefore a placed-footprint shell with zero PCB nets and is not approved for manufacture.

## Architecture

- Assumed field supply: 9–36 V DC, protected by PTC, series Schottky reverse-polarity protection, TVS, and input filtering.
- Regulation: LM2596S-ADJ buck stage provisionally configured for 5 V, with 3.3 V supplied by the XIAO module.
- Coin input: 9–36 V field pulse assumption, TVS plus 4.7 kΩ field-current limiter, PC817 optocoupler, and 74LVC1G14 Schmitt inverter to restore active-high edge behavior.
- Status: firmware historical GPIO/D10 drives a 1 kΩ resistor and green LED.
- Service: D0–D3, 3V3, and GND are exposed on J3; additional test headers are provided.

## Unresolved assumptions

- No JuanFi firmware or current hardware source was accessible in the workspace. D4/GPIO6 and D10/GPIO10 are historical mappings, not current-source verified.
- The actual coin acceptor output voltage, polarity, pulse current, and connector behavior are unknown. Do not connect a field unit until this is confirmed and the input resistor/TVS ratings are checked.
- The installation supply voltage is unknown. The 9–36 V design envelope is provisional and must be confirmed against the actual JuanFi installation.
- The PC817 output is conditioned through a Schmitt inverter, but pulse polarity/timing must be tested against the deployed firmware.

See `docs/` for the audit, validation records, test plans, and bring-up procedure.
