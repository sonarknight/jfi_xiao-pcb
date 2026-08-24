# Firmware / Hardware Mapping Audit

No JuanFi firmware or current codebase was accessible under `E:\KiCAD\projects` during this run. The table therefore distinguishes historical values from verification.

| Function | Firmware pin | XIAO pin | PCB net | Connector / test point | Status |
|---|---|---:|---|---|---|
| Coin input | GPIO/D4, historical `coin_pin = 4` | Pin 5 / GPIO6 / D4 | COIN_LOGIC | J9 / schematic TP6 | HISTORICAL |
| Status LED | GPIO/D10, historical `led_pin = 10` | Pin 11 / GPIO10 / D10 | STATUS_LED | J10 / schematic TP7 | HISTORICAL |
| Spare D0 | Not confirmed | Pin 1 / GPIO2 | GPIO_D0 | J3 pin 1 | UNRESOLVED |
| Spare D1 | Not confirmed | Pin 2 / GPIO3 | GPIO_D1 | J3 pin 2 | UNRESOLVED |
| Spare D2 | Not confirmed | Pin 3 / GPIO4 | GPIO_D2 | J3 pin 3 | UNRESOLVED |
| Spare D3 | Not confirmed | Pin 4 / GPIO5 | GPIO_D3 | J3 pin 4 | UNRESOLVED |
| Service ground | Electrical support | Pin 13 | GND | J3 pin 5 | CONFIRMED by module symbol |
| Service 3V3 | Electrical support | Pin 12 | +3V3 | J3 pin 6 / TP4 | CONFIRMED by module symbol |

The current firmware must be inspected before release. Do not silently change firmware pin assignments.
