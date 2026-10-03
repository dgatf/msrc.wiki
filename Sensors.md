
MSRC supports multiple sensor types. All sensors are optional: build only what you need, enable them in the configuration, and MSRC will transmit telemetry using the selected receiver protocol.

Configuration is performed using **MSRC Link**.

---

## Overview

Available sensors:

- ESCs with serial telemetry: Hobbywing V3/V4/V5/FlyFun, Kontronik, KISS (APD F, BLHeli32, Summit X), APD HV/UHV, OMP M4, ZTW, OpenYGE  
- ESC with PWM signal, phase sensor, or gas engines with CDI output (pulse/PWM signal for tachometer)
- ESC Castle Link
- GPS (serial): NMEA and UBLOX
- I2C sensors:
  - Barometers (vario): BMP180, BMP280, MS5611
  - Fuel pressure: XGZP68XXD
  - LiPo monitoring: INA3221
- Analog sensors: voltage, temperature, current, airspeed (MPXV7002)
- Digital inputs (GPIOs)

---

## ESC

### Available ESC telemetry

| Model              | RPM | Throttle | Motor PWM | Voltage | Current | Voltage BEC | Current BEC | Temperature 1 | Temperature 2 | Ripple Volt |
|--------------------|:---:|:--------:|:---------:|:-------:|:-------:|:-----------:|:-----------:|:-------------:|:-------------:|:-----------:|
| Hobbywing V3       | ✔ | ✔ (1) | ✔ (1) |  |  |  |  |  |  |  |
| Hobbywing V4/V5 (4)(5) | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ (2) |  |  | ✔ (FET) | ✔ (BEC) |  |
| Castle Link        | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ | ✔ (3) | ✔ (3) | ✔ |  | ✔ |
| Kontronik          | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ | ✔ | ✔ | ✔ (Power amp) | ✔ (BEC) |  |
| APD F              | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ |  |  | ✔ |  |  |
| APD HV/UHV         | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ |  |  | ✔ |  |  |
| Smart ESC & Battery (6) | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ | ✔ (3) | ✔ (3) | ✔ |  |  |
| OMP M4             | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ |  |  | ✔ | ✔ |  |
| ZTW                | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ | ✔ |  | ✔ | ✔ |  |
| OpenYGE            | ✔ | ✔ (1) | ✔ (1) | ✔ | ✔ | ✔ |  | ✔ | ✔ |  |

**Notes**

(1) Available but not forwarded  
(2) For 80A models and higher  
(3) Not available in all models  
(4) Sensors vary depending on model and firmware  
(5) Use a non-VBAR firmware version (VBAR firmware is not compatible)  
(6) See Smart ESC and Battery section  

---

### Battery calculations

If voltage is available, MSRC calculates the average cell voltage for 3S, 4S, 5S, 6S, 7S, 8S, 10S, and 12S batteries.

- Cell count is auto-detected approximately 10 seconds after power-on  
- Average cell voltage should be greater than 3.8V for correct detection  

If current is available, battery consumption is calculated in mAh.

---

### RPM multipliers

Adjust RPM values in **MSRC Link**:

- Set motor pole pairs: *Pair of poles*
- For helicopters also set:
  - *Pinion teeth*
  - *Main teeth*

Alternatively, RPM scaling can be configured in the transmitter.

---

### Hobbywing Platinum V3

- Serial protocol: 19200 baud  
- Telemetry port is the programming port (servo connector)

---

### Hobbywing Platinum V4 / FlyFun

- Serial protocol: 19200 baud  

If the ESC does not arm:

- Enable *ESC Init Delay*, or  
- Connect MSRC after the ESC is armed  

For Hobbywing FlyFun and APD F-series, a PWM signal can optionally be generated from RPM telemetry.

Ensure firmware is not a VBAR version.

Telemetry port is the programming port (servo connector).

It is recommended to use *Auto detect* for ESC configuration. Otherwise, set manually:

- *Voltage Divisor*
- *Current Multiplier*

These depend on the ESC model.

Align BLE ESCs can be used with Hobbywing V4 firmware and are compatible with the MSRC Hobbywing V4 protocol.

---

### Hobbywing Platinum V5

- Serial protocol: 115200 baud  

---

### Kontronik Kosmic / Kolibri / JivePro

- Serial protocol: 115200 baud, even parity  

Supported:

- Kosmic  
- Kolibri  
- JivePro  

Not supported:

- Jive  

---

### KISS telemetry (APD F, BLHeli32, Summit X)

APD F telemetry port: pin **T**

Telemetry types:

- **RPM output (PWM)**
  - Select PWM protocol
  - Connect to PWM input

- **Serial telemetry**
  - Requires beta firmware  
  - Provides RPM, voltage, current, temperature  
  - Select KISS protocol
  - Connect ESC telemetry TX / pin T to MSRC RX pin

---

### APD HV / UHV

Serial telemetry with:

- RPM
- Voltage
- Current
- Temperature

---

### PWM or pulse input

Select PWM protocol for:

- ESCs with PWM output
- Phase sensors (brushless motors)
- Gas engines with CDI pulse output

---

### Castle Link

Telemetry is sent over the ESC signal line.

Castle Link telemetry must be enabled in the ESC configuration.

---

### Smart ESC and Battery

Uses **SRXL2 protocol**.

Connections:

- Smart ESC signal → GPIO 4 & 5  
- Throttle PWM → GPIO 12  
- Reverse PWM → GPIO 13 (optional)  

Smart Battery provides:

- Current  
- Consumption  
- Cell voltages  
- Temperature  

---

### OMP M4

Serial telemetry with:

- RPM
- Voltage
- Current
- ESC temperature
- Motor temperature

---

### ZTW

Serial telemetry with:

- RPM
- Voltage
- Current
- ESC temperature
- Motor temperature
- BEC voltage

---

### OpenYGE

Serial telemetry with:

- RPM
- Voltage
- Current
- ESC temperature
- Motor temperature
- BEC voltage

---

## GPS

Supported protocols: **NMEA** and **UBLOX**

GPS rate, baudrate and dynamic model are configured at boot and saved.

---

### UBLOX

Available telemetry:

- Latitude
- Longitude
- Time
- Date
- Altitude
- Speed
- COG
- HDOP
- Satellites
- Vertical speed
- Fix
- velN / velE / velD
- Speed accuracy
- Track accuracy
- Altitude over ellipsoid
- Horizontal accuracy
- Vertical accuracy
- PDOP

Some values may not be available depending on the receiver protocol.

For ELRS, UBLOX is recommended to get full telemetry support.

---

### NMEA

Available telemetry:

- Latitude
- Longitude
- Time
- Date
- Altitude
- Speed
- COG
- HDOP
- Satellites

---

## Analog sensors

### Voltage divider

Calibrate using *Voltage multiplier*:

Multiplier = (R1 + R2) / R2

Calibration in MSRC improves resolution.

---

### Temperature (NTC)

Use NTC thermistors.

No calibration is required for basic use.

For fine tuning adjust in `ntc.h`:

- NTC_R_REF
- NTC_R1
- NTC_BETA

---

### Current

For Hall sensors, use 3.3V-compatible models (e.g. ACS773, ACS756).

Set sensor type:

- **Hall effect**
  - Multiplier = 1000 / sensitivity (mV/A)
  - Use auto-offset or set zero-current voltage

- **Shunt resistor**
  - Multiplier = 1000 / (amp gain × resistor mΩ)

---

### Airspeed (MPXV7002)

Use differential pressure sensor **MPXV7002**.

- Sensor supply: 5V  
- ADC range: 0–3.3V  
- Max measurable speed: ~131 km/h  

Calibration:

- Measure Vcc and set parameter
- Adjust offset to 2.5V when static

<p align="center">
<img src="images/MPXV7002.png" width="500"><br>
<i>MPXV7002</i>
</p>

If a barometer is installed, air density is calculated using real temperature and pressure. Otherwise default values are used (20°C, 101325 Pa).

---

## Vario

Supported sensors:

- BMP180
- BMP280
- MS5611

Vertical speed is calculated from pressure and temperature.

---

## Fuel flow

Available for:

- XBUS
- SmartPort
- Jeti EX

Set parameter **ml/pulse**.

Calibration:

1. Measure initial weight  
2. Enable sensor  
3. Run engine  
4. Measure final weight  
5. Calculate:

ml/pulse = (ΔWeight × ρ) / pulses


---

## Fuel pressure

Sensor: **XGZP68XXD**

Set parameter **K** according to sensor range.

Available for:

- XBUS
- SRXL
- SRXL2
- Jeti EX

---

## GPIOs

Use GPIO 17–22 for digital inputs.

SmartPort mapping:

- DataId = 0x51nn

Ethos:

- Create DIY sensor
- Physical ID = Sensor ID
- Application ID = 51nn

<p align="center">
<img src="images/ethos_gpio.png" width="500"><br>
<i>Ethos DIY Sensor</i>
</p>

---

## LiPo (INA3221)

Supports up to 6S and current measurement.

- Each INA3221 measures up to 3 cells
- Up to 2 modules supported
- Current is measured on the last active channel of the last INA3221 module

Addresses:

- `0x40` → cells 1–3
- `0x41` → cells 4–6

### Example: cell voltage only:

3S LiPo connection for cell voltage measurement only. Battery balance leads B1, B2 and B3 are connected to Vin- of each channel . The balance negative (B-) is connected to INA3221 GND. No current measurement is performed in this configuration.

<p align="center">
<img src="images/ina3221_volt.png" width="300"><br>
<i></i>
</p>

### Example: cell voltage & battery current:

⚠️ Current measurement — shunt resistor
The standard INA3221 modules usually use R100 (100 mΩ) shunt resistors, which gives a maximum measurable current of approximately 1.64 A per channel.

For higher current measurement, the shunt resistor on the channel used for current measurement must be replaced with a lower value.

| Marking | Shunt resistance | Approx. max current |
|---|---:|---:|
| R100 | 100 mΩ | 1.64 A |
| R050 | 50 mΩ | 3.28 A |
| R020 | 20 mΩ | 8.19 A |
| R010 | 10 mΩ | 16.38 A |
| R005 | 5 mΩ | 32.77 A |
| R002 | 2 mΩ | 81.92 A |
| R001 | 1 mΩ | 163.84 A |

Important: The values above indicate the INA3221 measurement range only. The shunt resistor, PCB traces, solder joints and connectors must also be rated for the expected current and power dissipation.
The configured shunt resistance in MSRC Link must match the resistor actually installed on the INA3221 channel used for current measurement.

3S LiPo connection with current measurement. Battery balance leads B1 and B2 are connected to Vin- of channels 1 and 2. Battery positive lead is connected to CH3 Vin- and load to Vin+, so its shunt measures the total current. The balance negative (B-) is connected to INA3221 GND. The main battery negative power lead remains connected directly from the battery to the load.

<p align="center">
<img src="images/ina3221_curr.png" width="500"><br>
<i></i>
</p>

Notes:

- The connections between the INA3221 module and the RP2040 are not shown in these diagrams. Connect GND, VCC, SDA and SCL between the INA3221 module and the RP2040 as usual.

- B-, B1, B2 and B3 refer to the battery balance leads.
BAT+ and LOAD+ refer to the main positive power cable: BAT+ is the battery side and LOAD+ is the load/ESC side after the shunt.

- The main battery negative power lead must not be routed through the INA3221 GND terminals. Only the balance/sense negative connection is required at INA3221 GND.

---

## Gyro (MPU6050)

Parameters:

- I2C address (default 0x68)
- Accelerometer sensitivity (default 2g)
- Gyro sensitivity (default 250°/s)
- Gyro weight (default 96%)
- Low-pass filter (0–6)

Telemetry:

- Attitude + acceleration: SmartPort, FPort, FBUS, Jeti EX, XBUS, SRXL, SRXL2, IBUS
- Attitude only: ELRS/CRSF

---
  
 ← [Receiver Protocols](Receiver-Protocols)  
 → [Advanced Topics](Advanced-Topics)