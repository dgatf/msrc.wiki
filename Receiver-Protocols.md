MSRC supports multiple receiver telemetry protocols.

Each protocol has specific requirements for wiring, configuration, and supported telemetry data.

---

## Supported Protocols

| Protocol | Interface | Speed |
|----------|----------|------|
| FrSky SmartPort | Inverted serial | 57600 |
| FrSky D | Inverted serial | 9600 |
| FrSky FPort | Serial | 115200 |
| FrSky FBUS | Serial | 460800 |
| Spektrum XBUS | I2C | - |
| Spektrum SRXL | Serial | 115200 |
| Spektrum SRXL2 | Serial | 115200 |
| FlySky IBUS | Serial | 115200 |
| Futaba SBUS2 | Inverted serial | 100000 |
| Multiplex Sensor Bus | Serial | 38400 |
| Jeti EX Bus | Serial | 125000 / 250000 |
| Jeti EX Sensor | Serial | - |
| Hitec | I2C | - |
| ELRS / CRSF | Serial | 416666 |
| Sanwa | Serial | 115200 |
| HoTT | Serial | 19200 |
| JR DMSS | Serial | 250000 |

> Note: Only one receiver protocol can be active at a time.

---

## General Notes

- Ensure the correct protocol is selected in configuration  
- Verify wiring matches the selected protocol  
- Some protocols require additional resistors or configuration  

---

## FrSky SmartPort

- Inverted serial (57600 bps)
- Connect MSRC to the SmartPort pin

Note: EdgeTX 2.11.x: sportTelemetryPush() is currently affected by an EdgeTX issue. This only affects the MSRC SmartPort Lua configuration script.

### Averaging Elements

The Averaging elements setting specifies the equivalent number of sensor readings used to calculate the average.

A value of 1 disables averaging. Higher values (up to 16) provide smoother readings and reduce fluctuations, but result in a slower response to changes.

This setting applies to FrSky SmartPort, FPort and FBUS protocols.

### Telemetry (OpenTX / EdgeTX)

After configuring MSRC:

1. Go to the **Telemetry / Sensors** page in the transmitter  
2. Select **Delete all sensors** (recommended)  
3. Select **Discover new sensors**  

All available sensors will be detected automatically.

> Available sensors depend on enabled sensors and configuration.

---

### Available Sensors

#### ESC

- RPM: `Erpm (0x0b60)`
- Voltage: `EscV (0x0b50)`
- Cell average: `Cells (0x0300)`
- Current: `EscA (0x0b50)`
- Consumption: `EscC (0x0b60)`
- Temperature (FET / ESC): `EscT (0x0b70)`
- Temperature (BEC / NTC): `EscT (0x0b71)`
- Ripple voltage: `EscV (0x0b51)`
- BEC voltage: `BecV (0x0e50)`
- BEC current: `BecC (0x0e50)`

#### GPS

- Position: `GPS (0x0800)`
- Altitude: `GAlt (0x0820)`
- Speed: `GSpd (0x0820)`
- Heading: `Hdg (0x0840)`
- Date/Time: `Date (0x0850)`
- Satellites: `0x0860`
- PDOP: `0x5105 (*)`
- Vario: `0x0111 (calculated)`
- Distance to home: `0x0420`

#### Analog

- Voltage: `A3 (0x0900)`
- Temperature: `Tmp1 (0x0400)`
- Current: `Curr (0x020F)`
- Airspeed: `ASpd (0x0A00)`

#### Vario

- Altitude: `Alt (0x0820)`
- Temperature: `T1 (0x0401 / 0x0402)`
- Vertical speed: `0x0110 (calculated)`

#### Gyro

- Pitch: `0x5106 (*)`
- Roll: `0x5107 (*)`
- Yaw: `0x5108 (*)`
- AccX: `0x0700`
- AccY: `0x0710`
- AccZ: `0x0720`
- Acc magnitude: `0x5109 (*)`

> (*) DIY sensors

---

### Sensor Adjustment

Some sensors may require calibration in OpenTX / EdgeTX.

#### RPM (Erpm)

If not adjusted in MSRC:

- Blades/poles = pole pairs × main gear teeth  
- Multiplier = pinion gear teeth  

---

#### Voltage (A3, A4)

It is recommended to calibrate in MSRC using *Voltage multiplier*.

Alternatively:

- Measure battery voltage  
- Adjust *Ratio* in sensor settings  

---

#### Current (Curr)

It is recommended to calibrate in MSRC using *Current multiplier*.

For hall effect sensors:


---

## FrSky D

- Inverted serial (9600 bps)
- Connect MSRC to the telemetry port

---

## FrSky FPort

- Serial (115200 bps)
- Receiver must support FPort (may require firmware update)
- Connect MSRC to the SmartPort pin

---

## FrSky FBUS

- Serial (460800 bps)
- Receiver must support FBUS (may require firmware update)
- Connect MSRC to the SmartPort pin

---

## Spektrum XBUS

- I2C interface
- Auto-discovery of sensors may be used

<p align="center">
<img src="images/xbus_connector.png" width="300"><br>
<i>XBUS port</i>
</p>

### Pull-up Resistors

- Older receivers (e.g. TM1000, TM1100): **pull-ups required**
- Newer receivers (XBUS + SRXL2): **pull-ups not required**

If telemetry does not work, try both configurations.

---

### Boot Timing and Clock Stretch

Some receivers boot faster than MSRC.

If no telemetry is detected:

1. Power the receiver after MSRC starts  
2. Use I2C clock stretching  

Clock stretching options:

- Manual switch (pull SCL low during boot)
- NPN transistor (e.g. PN2222)

If using transistor:

- Enable **XBUS Clock Stretch** in configuration  

<p align="center">
<img src="images/xbus_switch.png" width="300"><br>
<i>Clock stretch with manual switch</i>
</p>

---

## Spektrum SRXL

- Serial (115200 bps)
- Bidirectional telemetry (Spektrum version)

> Other SRXL implementations may be unidirectional.

<p align="center">
<img src="images/spektrum_srxl.jpg" width="300"><br>
<i>Spektrum SRXL</i>
</p>

---

## Spektrum SRXL2

- Serial (115200 bps)

If the receiver enters bind mode or telemetry is missing:

- Add a **10k pull-up resistor** to the signal line

See the official specification:

https://github.com/SpektrumRC/SRXL2/blob/master/Docs/SRXL2%20Specification.pdf

<p align="center">
<img src="images/srxl2_connectors.png" width="500"><br>
<i>SRXL2 connectors</i>
</p>

---

## FlySky IBUS

- Serial (115200 bps)
- Connect to the sensor port

---

## Futaba SBUS2

- Inverted serial (100000 bps)
- Connect to the SBUS2 port
- Use **FASSTest 18CH** or **T-FHSS**

### Sensor Slot Mapping

| Slot | Sensor |
|------|--------|
| 0 | RX voltage (reserved) |
| 1 | Temperature 1 (SBS-01T/TE) |
| 2 | RPM (SBS-01RB/RM/RO) |
| 3–4 | Vario (F1672) |
| 6–7 | Voltage (SBS-01V) |
| 8–15 | GPS (F1675) (SBS-01TAS) |
| 16 | Airspeed (SBS-01TAS) |
| 24–26 | Current 1 (SBS-01C) |
| 27–29 (*) | Current 2 (SBS-01C) |
| 30 | Temperature 2 (SBS-01T/TE) |

 (*) Non default GPS slots.

---

## Multiplex Sensor Bus

- Serial (38400 bps)
- Connect to the sensor port

<p align="center">
<img src="images/multiplex_sensorbus.jpg" width="300"><br>
<i>Sensor bus port</i>
</p>

---

## Jeti EX Bus

Jeti EX Bus uses a serial connection at **125000 / 250000 bps**.

Configure the receiver pin, for example **E1** or **E2**, as **EX Bus**.

### Limitations

Jeti EX Bus supports a maximum of **15 telemetry values** from one MSRC device.

When using more than one MSRC device in the same Jeti setup, configure a different **Jeti device ID** in MSRC Link for each device. This prevents the transmitter from detecting both MSRC boards as the same telemetry device.

Example:

- First MSRC: Jeti device ID `0`
- Second MSRC: Jeti device ID `1`

After changing the Jeti device ID, reset the RP2040 and re-detect the telemetry sensors in the transmitter if necessary.

---

## Jeti EX Sensor

Configure the receiver pin as **EX Sensor**.

Jeti EX Sensor can be useful when you want to use a receiver telemetry port that is not configured as EX Bus, or when you want to connect MSRC through a Jeti-compatible telemetry expander.

If you need more telemetry values or more devices, you can:

- Use a second MSRC device.
- Use **Jeti EX Sensor** on another receiver port.
- Use a Jeti-compatible telemetry expander.

When using multiple MSRC devices, configure a different **Jeti device ID** for each one in MSRC Link.

---

## Hitec

- I2C interface
- Requires **6k pull-up resistors**

If using regulated 5V:

- Pull-ups can be connected to VIN/RAW instead of VCC

<p align="center">
<img src="images/hitec_7.jpg" width="300"><br>
<i>Hitec Optima 7</i>
</p>

<p align="center">
<img src="images/hitec_9.jpg" width="300"><br>
<i>Hitec Optima 9</i>
</p>

---

## ELRS / CRSF

- Serial (416666 bps)

Connection:

- Connect receiver RX → RP2040 GPIO 0  
- No need to connect receiver TX  

Supported telemetry includes:

- Airspeed
- RPM
- Temperature
- Cell voltages
- GPS
- Vario
- Battery data

Requirements:

- ELRS 3.5.5+ (TX module and receiver)

---

## Sanwa

Available telemetry:

- ESC temperature
- Motor temperature (via NTC if enabled)
- RPM
- Voltage

---

## HoTT

- Serial (19200 bps)
- Connect to telemetry port (marked "T")
- Supports configurable HoTT telemetry alarms and warning timeout

Some receivers use:

- Dedicated telemetry port  
- Servo channel  

---

## JR DMSS

- Serial (250000 bps, 2 stop bits)
- Connect to XBUS port

---

## GHST

- Serial
- Connect to receiver serial pin

---

## Serial Monitor

This is not a receiver protocol.

- Enables serial output for debugging
- Uses GPIO 1 or 5

---
  
 ← [Configuration](Configuration)  
 → [Sensors](Sensors)