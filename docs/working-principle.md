# Working Principle

This describes the system as written in the report. Items marked **(verify)** are unclear in the report.

## 1. Control path (mobile app -> rover)

1. The NodeMCU (ESP8266) uses its built-in Wi-Fi to communicate with the mobile "Wi-Fi Controller" app. **(verify: access-point or local-network mode)**
2. The user taps direction controls (forward, backward, left, right).
3. The NodeMCU interprets the command and sets its GPIO outputs.
4. Those outputs go to the input pins of the L298N motor driver, which drives the DC gear motors in the required direction.

## 2. Sensing path (temperature)

1. The MLX90614 measures object temperature (non-contact) and ambient temperature.
2. It communicates over I2C (SDA and SCL) and is powered from 3.3 V (per the NodeMCU description in the report).
3. **Version A (circuit diagram, Section 3.4):** the NodeMCU reads the sensor and sends the value to the mobile app over Wi-Fi.
4. **Version B (block diagram, Section 4.1.5, Serial Monitor screenshot):** an Arduino Uno reads the sensor and prints the values to the Arduino IDE Serial Monitor at 9600 baud.

The report presents both without saying how they relate. See "Technical Details to Verify" in the main README.

## 3. Power

A battery powers the system. The circuit diagram draws a 9 V battery, while the prototype photo appears to show a cylindrical cell in a holder. **(verify)**

## 4. Software

- Arduino IDE for writing and uploading firmware and for the Serial Monitor.
- Mobile Wi-Fi Controller app for remote control.

## Serial Monitor output

The screenshot (`images/serial-monitor-output.jpg`) shows object and ambient temperature printed in °C, °F and Kelvin. The visible code also includes a warning message for object temperatures above 40 °C. Only this partial view of the code is available.
