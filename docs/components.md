# Components

Descriptions and specifications below are **as stated in the project report** (they are general component specifications, not measured results of this prototype).

## NodeMCU (ESP8266)
- Wi-Fi enabled development board with built-in micro-USB connector; programmed with the Arduino IDE.
- Report specs: 3.3 V; Wi-Fi Direct (P2P), soft-AP; current consumption 10 uA to 170 mA.
- Role: central controller that receives app commands and drives the motor driver.

## L298N motor driver
- Dual H-bridge driver; controls DC motor direction and speed.
- Report specs: operating voltage 5 to 35 V; 2 A per motor (peak 3 A); logic voltage 4.5 to 7 V; overcurrent and thermal protection.

## DC gear motors
- Report states four gear motors with gearboxes (high torque, low speed).
- Report specs: 3 to 12 V DC; gear ratio varies (examples 1:48, 1:120); typical current 100 to 500 mA.
- The exact motor model is not stated. **(verify)**

## MLX90614 infrared temperature sensor
- Non-contact sensor measuring object and ambient temperature; SMBus (I2C compatible).
- Report specs: object range -70 to 380 °C, ambient -40 to 125 °C; accuracy ±0.5 °C (object), ±1 °C (ambient); resolution 0.02 °C; supply 3 to 5 V.
- These are manufacturer-type figures quoted in the report. They do **not** describe the accuracy of this prototype or of body temperature screening.

## Arduino Uno
- Used with the MLX90614 and the Arduino IDE Serial Monitor, per Section 4.1.5, the block diagram and the screenshot.
- Its exact role in the final rover is unclear. **(verify)**

## Battery
- Power source. Type and voltage not clearly stated. **(verify)**

## Software
- Arduino IDE (2.3.6 shown in the screenshot).
- Mobile Wi-Fi Controller app.

> Component catalogue photos in the report appear to be generic stock images, so they are not included in this repository.
