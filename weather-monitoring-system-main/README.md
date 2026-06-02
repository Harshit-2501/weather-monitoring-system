# Weather Monitoring System

An Arduino-based weather monitoring system that reads temperature and humidity using a DHT11 sensor and displays the live values on a 16x2 I2C LCD. The same readings are also printed to the Arduino Serial Monitor.

## Features

- Measures temperature in Celsius.
- Measures relative humidity percentage.
- Displays live readings on a 16x2 I2C LCD.
- Sends readings to the Serial Monitor at 9600 baud.
- Uses simple wiring with the LCD connected over I2C.

## Components Required

| Component | Quantity |
|-----------|----------|
| Arduino Uno | 1 |
| DHT11 temperature and humidity sensor | 1 |
| 16x2 LCD with I2C module | 1 |
| Jumper wires | As needed |
| Breadboard | 1 |
| USB cable for Arduino | 1 |

## Circuit Connections

| Component | Pin | Arduino Uno |
|-----------|-----|-------------|
| I2C LCD | GND | GND |
| I2C LCD | VCC | 5V |
| I2C LCD | SDA | A4 |
| I2C LCD | SCL | A5 |
| DHT11 | VCC | 3.3V |
| DHT11 | DATA | A3 |
| DHT11 | GND | GND |

Circuit reference:

![Weather Monitoring System Connections](connections.jpg)

## Required Libraries

Install these libraries from the Arduino IDE Library Manager:

- `DHT sensor library`
- `Adafruit Unified Sensor`
- `LiquidCrystal I2C`

## Arduino Sketch

The main Arduino code is available in [code.ino](code.ino).

Important configuration used in the sketch:

```cpp
#define DHTPIN A3
#define DHTTYPE DHT11
LiquidCrystal_I2C lcd(0x27, 16, 2);
```

If your LCD does not display text, scan or check the I2C address. Common addresses are `0x27` and `0x3F`.

## How to Run

1. Connect the components as shown in the connection table.
2. Open `code.ino` in the Arduino IDE.
3. Select the correct board:
   - `Tools > Board > Arduino Uno`
4. Select the correct port:
   - `Tools > Port`
5. Install the required libraries if they are not already installed.
6. Upload the sketch to the Arduino Uno.
7. Open the Serial Monitor and set the baud rate to `9600`.

## Output

The LCD shows the temperature and humidity readings:

```text
Simple Circuits
T:25C      H:60%
```

The Serial Monitor prints readings in this format:

```text
Humidity: 60 %, Temp: 25 ° Celsius
```

## Troubleshooting

| Problem | Possible Fix |
|---------|--------------|
| LCD backlight is on but no text appears | Adjust the contrast screw on the I2C module. |
| LCD still shows nothing | Check the I2C address, SDA/SCL wiring, and library installation. |
| Temperature or humidity shows invalid values | Check DHT11 VCC, GND, and DATA connections. |
| Serial Monitor shows unreadable text | Set the baud rate to `9600`. |
| Upload fails | Check that the correct board and port are selected. |

## Project Files

| File | Description |
|------|-------------|
| `code.ino` | Arduino sketch for reading the DHT11 sensor and displaying values on the LCD. |
| `connections.jpg` | Circuit connection image. |
| `Weather-Monitoring-System Vinayak.pptx` | Project presentation. |
| `weather monitoring paper.docx` | Project report/documentation. |
