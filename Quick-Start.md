# Quick Start

Follow these steps to get MSRC running in a few minutes.

---

## 1. Flash the firmware

- Download the latest release:
  https://github.com/dgatf/msrc/releases

- Connect the RP2040 while holding the **BOOT** button  
- Copy the file `MSRC-RP2040.uf2` to the device  

---

## 2. Connect hardware

Basic Smartport setup:

- 5V → 5V  
- GND → GND  
- Signal → GPIO 0  

---

## 3. Configure MSRC

- Connect the board to your PC  
- Open **MSRC Link**  
- Select:

  - Receiver protocol → **Smartport**
  - Enable at least one sensor (e.g. ESC or GPS)

- Click **Write Config**  
- Reboot the board  

---

## 4. Setup transmitter

In your transmitter (OpenTX / EdgeTX):

- Go to **Telemetry page**
- Select **Delete all sensors**
- Select **Discover new sensors**

---

## 5. Verify telemetry

You should see sensors such as:

- RPM
- Voltage
- Current
- GPS data (if connected)

---

## 6. Troubleshooting

If no sensors appear:

- Check wiring
- Check protocol selection
- Try rediscovering sensors
- See **Troubleshooting** section

---

 ← [Introduction](Home)  
 → [Getting Started](Getting-Started)  
