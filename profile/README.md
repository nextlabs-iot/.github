# NextIoT device libraries

Open-source libraries that connect devices to a NextIoT server: timestamped
data with an outbox that survives outages, dashboard controls and commands,
device logs, settings from the console and signed updates over the air. Each
one uses only what its platform already has. MIT licensed.

| Library | For | Install |
|---|---|---|
| [nextiot-arduino](https://github.com/nextlabs-iot/nextiot-arduino) | ESP32, ESP8266, Raspberry Pi Pico W, Arduino UNO R4 WiFi | Arduino IDE Library Manager: **NextIoT** |
| [nextiot-esp-idf](https://github.com/nextlabs-iot/nextiot-esp-idf) | Any ESP32, with ESP-IDF 5.1 or newer | ESP-IDF component manager |
| [nextiot-python](https://github.com/nextlabs-iot/nextiot-python) | Linux: Raspberry Pi, gateways, PCs (Python 3.8+) | `pip install "git+https://github.com/nextlabs-iot/nextiot-python"` |
| [nextiot-micropython](https://github.com/nextlabs-iot/nextiot-micropython) | MicroPython boards: ESP32, Pico W | `mpremote mip install github:nextlabs-iot/nextiot-micropython` |

The Arduino library also comes as modules, for a sketch that needs only part
of it: [Core](https://github.com/nextlabs-iot/nextiot-arduino-core),
[Control](https://github.com/nextlabs-iot/nextiot-arduino-control),
[MQTT](https://github.com/nextlabs-iot/nextiot-arduino-mqtt), [OTA](https://github.com/nextlabs-iot/nextiot-arduino-ota),
[Setup](https://github.com/nextlabs-iot/nextiot-arduino-setup) and
[Radio](https://github.com/nextlabs-iot/nextiot-arduino-radio) (NextIoTCore, NextIoTControl, ... in
the Library Manager). Install either the modules or NextIoT, not both.
