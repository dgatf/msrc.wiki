Welcome to the msrc wiki!
# MSRC - Multi Sensor for RC - RP2040 - Smartport, Frsky D, XBUS, SRXL, IBUS, SBUS2, Multiplex Sensor Bus, Jeti Ex Bus, Hitec, ELRS/CRSF, Sanwa, Hott, SRXL2, JR DMSS

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/donate/?business=9GKNBVGHKXFGW&no_recurring=0&currency_code=USD)

This is a DIY project to send sensors telemetry for a fraction of the weight and cost of the stock sensors. It adds support for several ESC telemetry protocols.

Compatible RX protocols:

- Frsky Smartport
- FrSky D
- Spektrum XBUS
- Spektrum SRXL
- Spektrum SRXL2
- Flysky IBUS
- Futaba SBUS2
- Multiplex Sensor Bus (MSB)
- Jeti Ex Bus
- Hitec
- ELRS/CRSF
- Sanwa
- Hott
- JR DMSS

Compatible ESCs: Hobbywing V3/V4/V5/Flyfun, Kontronik Kosmic/Kolibri/JivePro, Castle Link, APD F/HV/UHV, phase sensor/PWM signal, ESC OMP M4, ESC ZTW.

Note it is feasible to use Align BLE ESCs with Howbbywing firmare (v4). In this case is complatible with MSRC ESC Hobbywin v4 protocol.        

Compatible MCUs: RP2040. Any model is compatible. Recommended [RP2040 Zero](https://www.mischianti.org/wp-content/uploads/2022/09/Waveshare-rp2040-zero-Raspberry-Pi-Pico-alternative-pinout.jpg), for size and GPIO selection. Uunless you require GPIOs, then it is recommended to use RP2040 as this has pins 17 to 22 with a hole.   

Implemented sensors:

- ESC
  - ESCs with serial telemetry: Hobbywing V3/V4/V5/FlyFun<sup>(1)</sup>, Kontronik<sup>(2)</sup>, Kiss (APD F, blheli32, Summit X), APD HV/UHV, OMP M4, ZTW
  - ESC with PWM signal or phase sensor
  - ESC Castle Link
  - Specktrum Smart ESC & Battery  
- GPS serial (NMEA, UBLOX)
- Vario (I2C sensors): BMP180, BMP280, MS5611
- Analog sensors: voltage, temperature, current, air speed (MPXV7002)  
- Fuel meter (PWM pulses)
- Fuel tank pressure (I2C sensor): XGZP68XXD
- 6 switches (gpio high or low)
- Lipo (4S). ADS7830. I2C sensor  

All sensors are optional. Make the circuit with the desired sensors and enable them in the configuration. It can be configured from the PC with MSRC Link.

(1) If ESC doesn't arm, enable _ESC Init Delay_ or connect MSRC after the ESC is armed  
(2) Supported: Kosmic, Kolibri, JivePro. Not supported: Jive.