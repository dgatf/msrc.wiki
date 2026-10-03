[Development](https://github.com/dgatf/msrc)

[v1.10](https://github.com/dgatf/msrc/releases/tag/v1.10)

- Improved HoTT alarms: warning timeouts, configuration persistence and menu scrolling.
- Improved vario/VSpeed resolution and HoTT/XBUS timing.
- Added INA3221 current measurement support.
- Added GPS dynamic model configuration.
- Fixed Castle Link telemetry at 100 Hz.
- Optimized PIO UART TX.
- Updated FrSky/Lua support.

[v1.9.1](https://github.com/dgatf/msrc/releases/tag/v1.9.1)

- Fix Castle Link telemetry
- Improve INA3221 / SmartPort LiPo cell telemetry compatibility

[v1.9](https://github.com/dgatf/msrc/releases/tag/v1.9)

- Add configurable Jeti device ID
- Add NTC temperature offset calibration
- Add selectable SRXL2 sensor ID
- Improve GPS home position detection and averaging
- Add GPS home altitude and improve GPS fix handling
- Allow configurable GPS update rate with NMEA
- Fix GPS latitude/longitude parsing and data types
- Fix GPS distance calculation and home position accuracy
- Fix Futaba SBUS2 timing
- Fix XBUS temperature and alternative packets
- Improve RP2040 PIO resource usage to allow Castle Link with GPS 
- Fix OpenYGE ESC telemetry
- Fix INA3221 configuration, channel selection and filtering
- Fix HoTT GPS/vario altitude handling
- Fix HoTT ESC min/max values
- Fix UART/PIO interrupt and RX queue handling
- Improve MSRC Link Qt 6 / Windows compatibility
- Fix several MSRC Link configuration and UI issues
- Improve restore-default configuration reliability

[v1.8](https://github.com/dgatf/msrc/releases/tag/v1.8)

- Add support for LiPo monitor with INA3221 (1–6S)
- Fix HoTT packet to allow SD logging for GPS, GAM and ESC
- Fix Hitec I2C bus reset
- Fix CRSF voltage sensor
- Fix GPS sensor
- Add GPS flags (home, fix) in supported protocols
- Refactor Spektrum protocols
- Fix distance calculation
- Fix FPort and FBUS

[v1.7](https://github.com/dgatf/msrc/releases/tag/v1.7)

- Autodetect I2C addresses
- Add 3D print case for RP2040 Zero 
- Fix ELRS rpm, temp, and voltage sensors
- Fix Smart ESC hiccups
- Add Jeti Ex Sensor support

[v1.6](https://github.com/dgatf/msrc/releases/tag/v1.6)

- Add Hott alarms support
- Move config flash offset to 768kB to increase maximum program size
- Add support for gyro & accelerometer MPU6050
- Add OpenYGE support (thanks to [BladeScraper-Designs](https://github.com/BladeScraper-Designs))

[v1.5.2](https://github.com/dgatf/msrc/releases/tag/v1.5.2)

- Fix lua script GPIO
- Fix MSRC Link ESC HW4 multipliers

[v1.5.1](https://github.com/dgatf/msrc/releases/tag/v1.5.1)

- Use HW4 signature to set the esc parameters
- Fix lua script

[v1.5](https://github.com/dgatf/msrc/releases/tag/v1.5)

- Add Frsky FPort support
- Increase speed lua script smartport
- Frsky D fix GPS lat, lon, date, time
- Add Frsky FBUS support
- Add GHST support
- MSRC Link. Fix windows growth infinite loop  
- Hott. Fix ESC consumption   

[v1.4.7](https://github.com/dgatf/msrc/releases/tag/v1.4.7)

- Fix airspeed sensor
- Fix GPS baudrate 115200
- MSRC Link upgrade to qt6
- MSRC Link macOS multiarch support (Intel & ARM)

[v1.4.6](https://github.com/dgatf/msrc/releases/tag/v1.4.6)

- Change GPS Rx to GPIO 14 to avoid overlap with SmartESC reverse channel  
- Improve Hott telemetry  
- Remove ADC pull downs to avoid voltage change
- Fix Jeti SmartESC (voltage and temperature) and analog current
- Update MSRC lua script
- Fix compatibility with [sensor_config.lua](https://github.com/dgatf/Sensor_Config_Frsky)

[v1.4.5](https://github.com/dgatf/msrc/releases/tag/v1.4.5)

- Fix UBLOX date
- SBUS2. Option for analog voltage to Battery or Ext_Volt
- Fix capture edge library and Smart ESC

[v1.4.4](https://github.com/dgatf/msrc/releases/tag/v1.4.4)

- Fix Hott protocol

[v1.4.3](https://github.com/dgatf/msrc/releases/tag/v1.4.3)

- Add PDOP to Smartport and Jeti
- SBUS2. Send analog voltage to ExtVolt
- ELRS/CRSF. Fixed baro altitude, gps, cells and circuit image

[v1.4.2](https://github.com/dgatf/msrc/releases/tag/v1.4.2)

- Fix GPS stack

[v1.4.1](https://github.com/dgatf/msrc/releases/tag/v1.4.1)

- Fix GPS set baurdrate
- Fix UBLOX groundspeed

[v1.4](https://github.com/dgatf/msrc/releases/tag/v1.4)

- Added support for ESC OMP M4
- Added support for ESC ZTW
- Added support for ELRS 3.5.5: Airspeed, RPM, temp, cells, GPS time, GPS extended
- Added Serial Monitor GPIO selection (1, 5 or 6)
- Added support for GPS UBLOX protocol. Allows to configure the GPS module with selected baudrate and rate. And provides more data used in ELRS telemetry  
- Added restore default config GPIO 

[v1.3](https://github.com/dgatf/msrc/releases/tag/v1.3)

- Added GPIOs 17 to 22 for input
- Added support for Spektrum Smart ESC & Battery
- Fixed rpm multiplier on some ESCs
- Minor bug fixes and improvements
- Changed name from msrc_gui to MSRC Link

[v1.2.2](https://github.com/dgatf/msrc/releases/tag/v1.2.2)

- Fixed Hitec protocol
- Improved vspeed accuracy
- SRXL2. Ask for re-handshake on reboot

[v1.2.1](https://github.com/dgatf/msrc/releases/tag/v1.2.1)

- Fixed serial half duplex from interrupts
- Fixed SRXL2 for no remote receivers

[v1.2](https://github.com/dgatf/msrc/releases/tag/v1.2)

- Added github actions for continuous deployment
- Added support for macOS
- Added support for fuel tank pressure sensor (XGZP68XXD)
- Added support for fuel flow sensor with pulses output  
- Added support for Hott telemetry  
- Added support for Spektrum SRXL2 telemetry  
- Implemented serial half duplex
- Added support for JR DMSS telemetry. Thanks to *Gorochan* and *gardfiel2412* from RCGroups  
- Added two decimals for current sensitivity and offset  

[v1.1](https://github.com/dgatf/msrc/releases/tag/v1.1)

- Fixed Xbus negative values and improve vspeed accuracy  
- Updated sdk and third party libraries to support new hardware  
- Fixed analog current  
- Added support for ELRS/CRSF protocol  
- Added support for Sanwa protocol   
- Improved airspeed calculation and linked to barometer if installed to get more accurate aurspeed value   
- MSRC Link. Manage different config versions  

[v1.0](https://github.com/dgatf/msrc/releases/tag/v1.0)

- Ported to RP2040

[v0.9](https://github.com/dgatf/msrc/tree/v0.9)

- HW V4/V5. Added throttle threshold and maximum current filters for current sensor. Values for current when throttle is low may not be reliable, depending on model
- Added consumption calculation. Thanks MJ666
- Fixed Jeti Ex bug
- HW V4/V5. Only one HW V4/V5 protocol. Voltage and current sensor parameters to be set manually
- Added RPM multipliers. Motor poles and gears (for helis) 
- Changed serial drivers timeout to microseconds for fast protocols (e.g. Jeti Ex)
- Allow additional Rx protocols & boards to be used with serial ESC and GPS. Use software serial only for Rx protocols, not sensors
- GPS. Added HDOP, sats, vario and distance to home
- IBUS. Fixed S32 type bug (GPS values)
- XBUS. Added analog voltage2/ntc2 sensor
- BMP280 and GPS. Added vertical speed calculation (vario)
- Current analog. Added consumption
- Added ESC support for APD F/HV/UHV
- Added Hitec protocol
- Fixed Futaba SBUS2
- Fixed Pololu compilation in Arduino IDE
- Improved MSRC Link
- Added support for MS5611

[v0.8](https://github.com/dgatf/msrc/tree/v0.8)

- Added specific drivers for hardware serial and software serial
- Added MSRC Link to create config.h (not all options are avaiable from gui)
- Added Rx protocols: Frsky D, Spektrum XBUS, Spektrum SRXL V5, Flysky Ibus, Futaba SBUS2, Multiplex Sensor Bus, Jeti Ex Bus
- Added support for ATmega328PB, ATmega2560, ATmega32U4, ARM Cortex M0+ and ARM Cortex M4
- Improved accuracy for PWM input (rpm) measurement
- Added ESCs support for: Kontronik Kosmic/Kolibri/JivePro
- Improved current calculation for HW V4/V5

[v0.7](https://github.com/dgatf/msrc/tree/v0.7)

- Added analog airspeed sensor (MPXV7002)
- Fixed Castle Link bug
- Removed BMP180
- Fixed flickering in color lcd displays

[v0.6](https://github.com/dgatf/msrc/tree/v0.6)

- Added GPS serial (BN220, BN880, NEO-M8N,...)

[v0.5](https://github.com/dgatf/msrc/tree/v0.5)

- Added Castle Link Live protocol
- Hobbywing V4/V5. Improved transformations for voltage and current depending on the model (thanks to Commodore8888)

[v0.4.1](https://github.com/dgatf/msrc/tree/v0.4.1)

- Fix Horus display

[v0.4](https://github.com/dgatf/msrc/tree/v0.4)

- Changed R3 resistor to 3.3k
- Support for [change_id_frsky](https://github.com/dgatf/change_id_frsky) to change the sensor id
- Support for I2C sensors 
- Improved code quality and performance
- [Smartport_library](https://github.com/dgatf/smartport) improved performance and abstract from the smartport protocol

[v0.3.1](https://github.com/dgatf/msrc/tree/v0.3.1)

- Added cell voltage average (HW V4/V5, VFAS sensor)
- Applied correct transformation for esc voltage, current and temperature (HW V4/V5)
- Changed averaging type from SMA to EMA
- Added esc protocol NONE
- Smartport protocol. Minor improvements

[v0.3](https://github.com/dgatf/msrc/tree/v0.3)

- Esc current sensor (EscA) added (HW V4/V5, 80A or higher)
- Averaging telemetry added
- Voltage2 sensor changed from A3 to A4
- Ntc2 sensor changed from Tmp1 to Tmp2
- Averaging governor added
- Refresh rate and averaging added to lua config script

--=-

 ← [Case](Case)