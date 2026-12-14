# IoT-Based Robotic Temperature Monitoring System

A beginner-level **educational hardware prototype** that combines non-contact infrared temperature sensing, a Wi-Fi controlled four-wheel rover, and a mobile controller app.

> **Original project title:** *IoT Enabled Integrated Robotic Temperature Monitoring for Communicable Disease Prevention* (B.E. Biomedical Engineering STEM project, June 2025).
>
> **Disclaimer:** This is a student prototype. It is **not** a certified medical device and has **not** been clinically validated. It must not be used for diagnosis or medical decisions.

![Rover prototype](images/rover-prototype.jpg)

## Project Overview

The idea is a small remote-controlled rover that can carry a non-contact infrared temperature sensor (MLX90614) to different locations, so temperature screening can be done with less close human contact. A NodeMCU (ESP8266) provides Wi-Fi, receives movement commands from a mobile app, and drives the motors through an L298N motor driver.

## Objectives

- Measure temperature without physical contact using an infrared sensor.
- Move the platform remotely over Wi-Fi from a mobile app.
- Combine sensing, motor control and wireless communication in one simple system.
- Demonstrate how IoT can reduce direct contact in screening scenarios.

## Technologies and Hardware Used

| Item | Role (as described in the report) |
|---|---|
| NodeMCU (ESP8266) | Main microcontroller with built-in Wi-Fi; receives app commands and controls the motor driver |
| MLX90614 | Non-contact infrared temperature sensor (I2C / SMBus) |
| L298N | Dual H-bridge DC motor driver |
| 4 x DC gear motors | Rover movement (four wheels) |
| Battery | Power supply (type needs verification, see below) |
| Arduino Uno | Used with the MLX90614 and the Serial Monitor (role needs verification, see below) |
| Wi-Fi Controller mobile app | Remote rover control |
| Arduino IDE | Firmware development and Serial Monitor |

## System Architecture

![Block diagram](hardware/block-diagram.png)

*Block diagram from the project report.* It shows two branches: a motor branch (Mobile Application -> NodeMCU -> Motor Driver -> 4 Motors) and a sensor branch (Temperature Sensor -> Arduino Board -> Serial Monitor), with a battery as the power source.

## Working Principle

1. The NodeMCU connects to Wi-Fi and communicates with the mobile app.
2. The user presses direction controls in the app (forward, backward, left, right).
3. The NodeMCU interprets the commands and sets the L298N inputs, which drives the motors.
4. The MLX90614 measures object and ambient temperature and sends it over I2C to a microcontroller.
5. The report states the temperature is shown in the app; the only temperature output screenshot supplied is the Arduino Serial Monitor (see the verification list).

More detail: [docs/working-principle.md](docs/working-principle.md)

## Hardware Components

Short descriptions and the specifications quoted in the report are in [docs/components.md](docs/components.md).

## Circuit Diagram

![Circuit diagram](hardware/circuit-diagram.png)

*Circuit diagram from the project report (NodeMCU, L298N, four DC motors, MLX90614, 9 V battery symbol).* GPIO pin numbers are not stated in the report text and are not listed here.

## Project Photographs and Screenshots

| Rover prototype | Mobile controller |
|---|---|
| ![Rover](images/rover-prototype.jpg) | ![Controller](images/mobile-controller.jpg) |

**Arduino Serial Monitor output**

![Serial Monitor](images/serial-monitor-output.jpg)

## Results and Observations

- The prototype hardware was assembled on a four-wheel chassis (photo above).
- The Serial Monitor screenshot shows the MLX90614 returning object and ambient temperature in °C, °F and Kelvin.
- The report contains five sample readings (anonymized here). See [results/sample-results.md](results/sample-results.md).
- No accuracy testing or comparison against a reference thermometer is documented in the report, so **no accuracy claims are made here**.

## Applications

Applications named in the report: contactless screening during disease outbreaks, medical screening, quarantine zones, hazardous environments, smart surveillance, industrial automation, agriculture and environmental monitoring.

## Future Improvements

Taken from the report's future-work chapter and kept relevant to this prototype:

- Add sensors such as heart rate and oxygen level.
- Add alerts when a temperature threshold is crossed.
- Data logging and analysis, possibly with AI/ML.
- Better data security and privacy.
- Longer battery life and more efficient power use.

## Technical Details to Verify

The report is not consistent in a few places. These have **not** been silently resolved:

1. **Arduino Uno role.** The block diagram and Section 4.1.5 show the MLX90614 connected to an Arduino Uno with output on the Serial Monitor (the screenshot confirms "Arduino Uno on COM10"). The circuit diagram and Section 3.4 show the MLX90614 connected to the NodeMCU I2C pins, sending data to the mobile app. Which configuration the final prototype used is unclear.
2. **Number of motors.** Four motors appear in the block diagram, circuit diagram and Section 4.1.3; Chapter 5 mentions "a pair of DC motors". The photo shows four wheels, but how the motors are wired to the L298N is not documented.
3. **Battery.** The circuit diagram shows a 9 V battery; the photo appears to show a single cylindrical cell in a holder. The actual battery type and voltage are not stated.
4. **Pin connections.** GPIO pin numbers for the L298N and I2C wiring are not given in the text.
5. **Temperature in the mobile app.** The report says readings appear in the app, but the supplied app screenshot shows only movement controls (no temperature display).
6. **Wi-Fi mode and app name.** Whether the NodeMCU runs as an access point or joins a local network, and the exact name of the mobile app, are not stated.
7. **Sample readings.** Table 5.1 lists values of about 90.7 to 95.7 °F with no documented measurement distance, body site or conditions.
8. **Unrelated text.** The paragraph under Table 5.1 in the report discusses a "project team monitoring system" and does not describe this project; it was left out.
9. **Vital signs.** The abstract and proposed-system section mention heart rate, blood pressure and oxygen saturation; no hardware for these appears in the prototype, so only temperature sensing is documented here.

## Firmware

The original firmware source code was not included in the supplied report. See [firmware/README.md](firmware/README.md).

## Authors

Team project, B.E. Biomedical Engineering, Dr. N.G.P. Institute of Technology, Coimbatore (Anna University), June 2025:

- Aswin S
- Guru Prasath K
- Muthu Kumar G
- Niranjan A

## License

No license file is included yet. The report contains diagrams and screenshots whose ownership has not been confirmed (some may come from third-party or tool-generated sources), and this is a joint academic project. Until all team members agree and the content is confirmed, all rights are reserved by the authors. A license such as MIT can be added later.
