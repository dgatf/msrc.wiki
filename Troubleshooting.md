# Troubleshooting

This section helps to identify and solve common issues.

---

## No telemetry

If no telemetry is shown in the transmitter:

- Check wiring connections
- Check selected receiver protocol
- Check baudrate configuration
- Check that the receiver supports telemetry
- Verify correct power supply

### Smartport / FPort / FBUS

- Ensure signal inversion is correct
- Try different UART pins if needed
- Delete sensors and rediscover them in the transmitter

### XBUS

- Try enabling/disabling pull-ups
- Check boot timing (receiver may poll too early)
- Use clock stretch if required

### SRXL2

- Add a 10k pull-up resistor to the signal line

### ELRS / CRSF

- Ensure compatible versions:
  - EdgeTX ≥ 2.11
  - ELRS ≥ 3.5.5
- Some sensors are only available with newer versions

---

## ESC not working

- Enable **ESC Init Delay**
- Connect MSRC after ESC is armed
- Verify correct ESC protocol selected
- Check wiring to correct GPIO

### Hobbywing / APD

- Ensure correct firmware (non-VBAR for Hobbywing)
- Try auto-detect in MSRC Link

---

## GPS not working

- Check baudrate configuration
- Try lower baudrate (9600 / 38400)
- Ensure GPS TX/RX wiring is correct
- UBLOX:
  - Requires RX connection (GPIO14)
  - Needs compatible baudrate

- Wait for GPS fix (no data without fix)

---

## Wrong values (voltage, current, RPM)

- Adjust multipliers in MSRC Link:
  - Voltage multiplier
  - Current multiplier
  - RPM parameters

- Alternatively adjust in transmitter (not recommended)

---

## XBUS specific issues

- If no telemetry:
  - MSRC may boot too slow
  - Use one of the following:

1. Power receiver after MSRC
2. Use clock stretch (manual or transistor)
3. Enable *XBUS Clock Stretch*

---

## Sensor conflicts

Only one of the following can be used at a time:

- ESC with PWM input (RPM)
- Smart ESC
- Castle Link
- Fuel meter

---

## Known limitations

- Hitec protocol is currently not working

---

## Debug

- Enable debug mode in MSRC Link
- Check logs for communication issues

---

## Support

If you have issues, use GitHub:

- https://github.com/dgatf/msrc/issues

For questions, use forums:

- https://www.rcgroups.com/forums/showthread.php?4088405-DIY-MSRC-Multi-sensor-telemetry-for-several-Rx-protocols#post48830585
- https://www.helifreak.com/showthread.php?t=908371
- https://www.openrcforums.com/forum/viewtopic.php?f=84&t=11911

---

## Contributing

If you want to add support for a new receiver protocol or sensor, open an issue or request it.

---
  
 ← [Advanced Topics](Advanced-Topics)  
 → [Known Issues](Known-Issues)