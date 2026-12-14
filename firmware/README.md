# Firmware

**The original firmware source code was not included in the supplied project report**, so no source files are provided here. No substitute code has been written, to avoid presenting it as the original project firmware.

## What the report shows

- Development was done in the Arduino IDE.
- A screenshot (`../images/serial-monitor-output.jpg`) shows part of a sketch named `finalcode.ino` for an Arduino Uno, reading an MLX90614 and printing object and ambient temperature to the Serial Monitor (9600 baud). Only a few lines are visible, not the full program.
- The NodeMCU firmware (Wi-Fi handling, app commands, motor control) is not shown.

## Adding the code later

1. Place the original `.ino` files in this folder (for example `rover-controller/` and `serial-temperature/`).
2. Remove Wi-Fi names and passwords from the code before committing; use a `secrets.h` file (already ignored by `.gitignore`).
3. List the libraries and board packages used here (the report suggests the Adafruit MLX90614 library but does not confirm it).
