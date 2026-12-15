# Hardware Connections & Pin Configuration

## Integrated Safety & Fishing Advisory System

This document describes the hardware interfacing and ESP32 pin connections used in the project.

## 1. GPS Module – NEO-6M (HW-248)

| GPS Pin | ESP32 Connection |
|---|---|
| VCC | 5V (VIN) |
| GND | GND |
| TX | GPIO 16 (RX2) |
| RX | GPIO 17 (TX2) |

**Important Notes:**
- Keep the ceramic patch flat tan side facing UP.
- GPS TX connects to ESP32 RX2.
- GPS RX connects to ESP32 TX2.

## 2. OLED Display – SH1106 (128×64)

| OLED Pin | ESP32 Connection |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

**Configuration:**
- Communication: I2C
- I2C Address: `0x3C`
- Operating voltage: 3.3V

## 3. GSM Module – SIMCom SIM800L

| SIM800L Pin | ESP32 Connection |
|---|---|
| VCC | External 3.7V–4.2V supply (2A capable) |
| GND | Common GND |
| TXD | GPIO 26 |
| RXD | GPIO 27 |
| RST | GPIO 25 |

**Important Notes:**
- Do NOT power the SIM800L from the ESP32 3.3V pin.
- Use a dedicated power supply capable of handling 2A peak current.
- Connect the SIM800L GND and ESP32 GND together.
- Use a voltage divider (1kΩ / 2.2kΩ) on the RXD line as indicated in the wiring diagram.

## 4. Ultrasonic Sensor – HC-SR04

| HC-SR04 Pin | ESP32 Connection |
|---|---|
| VCC | 5V (VIN) |
| GND | GND |
| TRIG | GPIO 5 |
| ECHO | GPIO 18 |

**Important Notes:**
- The sensor requires 5V supply.
- Use a voltage divider on the ECHO output to reduce the 5V signal to approximately 3.3V.
- Recommended voltage divider: 1kΩ + 2kΩ.
- Never connect the 5V ECHO signal directly to the ESP32 GPIO.

## 5. Temperature and Humidity Sensor – DHT11

| DHT11 Pin | ESP32 Connection |
|---|---|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO 4 |

**Important Notes:**
- For a bare 4-pin DHT11 sensor, use a 10kΩ pull-up resistor between DATA and 3.3V.
- A 3-pin module may already include the required pull-up resistor.

## 6. Piezo Buzzer

| Buzzer Pin | ESP32 Connection |
|---|---|
| Positive (+) | GPIO 13 |
| Negative (-) | GND |

**Function:**
The buzzer provides audible alerts for:
- Caution conditions.
- Maritime boundary alerts.
- Obstacle detection.
- SOS emergency notifications.

## 7. SOS Switch – KCD1-104

| Switch Pin | ESP32 Connection |
|---|---|
| Pin 1 | GPIO 33 |
| Pin 2 | GND |

**Working:**
- Switch ON: Activates SOS and initiates SMS communication.
- Switch OFF: Clears the SOS condition.
- Use one side pair of switch terminals for the connection.
- Keep the illumination terminals unconnected for dry-contact operation.
- ESP32 BOOT GPIO 0 can also serve as an SOS input, as indicated in the circuit notes.

---

## 8. Complete ESP32 Pin Mapping

| Component | ESP32 GPIO / Pin |
|---|---|
| GPS RX2 | GPIO 16 |
| GPS TX2 | GPIO 17 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| SIM800L TXD | GPIO 26 |
| SIM800L RXD | GPIO 27 |
| SIM800L RST | GPIO 25 |
| Ultrasonic TRIG | GPIO 5 |
| Ultrasonic ECHO | GPIO 18 |
| DHT11 DATA | GPIO 4 |
| Piezo Buzzer | GPIO 13 |
| SOS Switch | GPIO 33 |

## 9. Power Supply and Safety Considerations

- Ensure all modules share a common ground with the ESP32.
- Supply the SIM800L using a separate regulated 3.7V–4.2V power source capable of handling its peak current.
- Use appropriate voltage-level protection for ESP32 input pins.
- Do not apply 5V signals directly to ESP32 GPIO pins.
- Verify all power connections before switching on the circuit.

**Note:** These connections document the proposed hardware wiring. Verify the actual module specifications, ESP32 board pin labels and power requirements before applying power.
