# JuanFi XIAO Interface Architecture

## Block flow

```text
POWER IN 9–36 V (provisional)
        ↓
PTC + reverse-polarity Schottky + TVS + filter
        ↓
LM2596S-ADJ buck, 5 V provisional
        ↓
XIAO ESP32-C3 VBUS / onboard 3.3 V regulator

COIN INPUT (field voltage unresolved; 9–36 V provisional)
        ↓
TVS + current-limiting resistor
        ↓
PC817 optical isolation
        ↓
74LVC1G14 Schmitt conditioning/inversion
        ↓
XIAO D4 / GPIO6 historical firmware input

XIAO D10 / GPIO10 historical firmware output
        ↓
1 kΩ resistor + green status LED
```

## Requirement classification

| Input | Classification | Evidence / consequence |
|---|---|---|
| XIAO ESP32-C3 controller | CONFIRMED | User-provided project context and Seeed symbol/library audit |
| D4 = GPIO6 coin input | HISTORICAL | User-provided mapping; firmware source unavailable |
| D10 = GPIO10 status LED | HISTORICAL | User-provided mapping; firmware source unavailable |
| Field supply voltage | UNRESOLVED | 9–36 V provisional design envelope |
| Coin pulse voltage/polarity | UNRESOLVED | Field device datasheet unavailable |
| 2-layer carrier | CONFIRMED | User requirement |
| Service GPIO breakout | CONFIRMED | User requirement |
| Four mounting holes | INFERRED | Requested where practical; included in shell |

## Critical parts

| Ref | Function | Manufacturer / MPN | Package / rating | Status |
|---|---|---|---|---|
| U1 | XIAO controller module | Seeed Studio XIAO ESP32-C3 | DIP carrier, 14 pins | Library footprint/model present; pin audit completed |
| U2 | 5 V buck regulator | Texas Instruments LM2596S-ADJ | TO-263-5, 40 V class input; 3 A class regulator | Provisional; verify thermal/layout against datasheet |
| U3 | Coin isolation | Sharp/compatible PC817 family | DIP-4, 35 V VCE class | Provisional CTR/pulse-current review required |
| U4 | Coin conditioning | Texas Instruments 74LVC1G14 | SOT-23-5, 1.65–5.5 V logic | Selected for Schmitt hysteresis and inversion |
| D2/D5 | Field transient clamp | SMBJ36CA family | SMA TVS, bidirectional | Provisional; confirm standoff against actual field supply |
| J1/J2 | Field connectors | Generic 5.00 mm terminal block footprint | 2-position through-hole | Confirm actual connector vendor and current rating |

The regulator and TVS choices are provisional because the installation supply has not been confirmed.
