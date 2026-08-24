# Coin Input Test Plan

Measure with respect to the appropriate return: COIN_RAW to COIN_RET on the field side, and COIN_LOGIC to GND on the logic side.

## Cases

- Idle state: confirm the PC817 LED is off and COIN_LOGIC is at its inactive logic level.
- Valid pulse: inject a field-level pulse through a current limiter and check COIN_RAW, optocoupler response, and the Schmitt output.
- Repeated pulses: verify one firmware interrupt per intended pulse.
- Pulse burst: verify no missed or merged pulses at the deployed pulse rate.
- Noise/glitch: apply short low-energy transients and observe that the 1 nF filter and Schmitt input do not create false events.
- Open connector: disconnect J2 and confirm the logic input remains stable.
- Shorted input where safe: only perform with a current-limited test source and confirm no component exceeds its rating.
- Reconnect: connect/disconnect the field cable repeatedly and observe for false pulses.
- Power interruption: remove and restore field power while monitoring logic state.
- MCU reboot: confirm boot does not create a phantom coin count.
- False-trigger observation: log raw and conditioned waveforms with an oscilloscope.

## Measurement locations

- COIN_RAW: TP5/J8, field side after the connector and TVS.
- COIN_LOGIC: TP6/J9, after optocoupler and Schmitt conditioning.
- GPIO: XIAO pin 5 / D4 / GPIO6, the historical firmware input.
- GND: J3 pin 5 or XIAO pin 13.

The field pulse voltage, polarity, source impedance, and required pulse width remain unresolved. Confirm them before final resistor, TVS, and CTR calculations.
