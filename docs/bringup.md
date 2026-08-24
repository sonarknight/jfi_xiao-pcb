# Bring-up Procedure

This is a prototype procedure. Use a current-limited bench supply and do not connect an unknown coin acceptor until its output is characterized.

1. Visually inspect polarity marks, terminal orientation, solder bridges, mounting holes, and the XIAO antenna keepout.
2. Measure resistance between VIN_PROT, +5V, +3V3, and GND; investigate any near-short before power.
3. Verify no short exists between the field connector pins.
4. Power from a current-limited bench supply, initially below the expected field current.
5. Verify VIN_RAW at TP1/J4 and VIN_PROT at TP2/J5.
6. Verify the buck output at TP3/J6; the provisional target is 5 V.
7. Verify the XIAO 3V3 rail at TP4/J7; use the module datasheet/actual regulator tolerance for acceptance limits.
8. Connect and program the XIAO only after rails are stable.
9. Verify serial boot and USB access without obstructing the module connector.
10. Verify Wi-Fi startup and watchdog/fail-safe behavior.
11. Inject simulated coin pulses through a current-limited source and observe TP5/TP6.
12. Verify GPIO interrupt detection with the deployed firmware.
13. Verify D10 status LED operation at TP7/J10.
14. Run a long-duration thermal and functional test under the actual enclosure and field wiring conditions.

Expected measurement points: VIN_RAW, VIN_PROT, +5V, +3V3, COIN_RAW, COIN_LOGIC, STATUS_LED, and GND. Exact voltage windows are intentionally not invented until the actual supply, regulator configuration, and XIAO module revision are confirmed.
