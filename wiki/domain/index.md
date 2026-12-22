# Domain

## Protocol and interface

* [ASCOM Alpaca protocol (as known)](ascom-alpaca-protocol.md) - Discovery, management API, URL scheme, parameter conventions, transaction IDs, error shape and HTTP usage of ASCOM Alpaca, as reported by research; the official specification has not yet been checked.
* [ASCOM IFocuserV4 interface (as known)](ifocuser-v4.md) - Focuser and common device members of the ASCOM focuser interface and their semantics as reported by research, plus the newer Connect/Disconnect/DeviceState members; unverified against the official spec.

## Optics and mechanics

* [Focuser optics and mechanics (CFZ, Celestron focus, step arithmetic)](focuser-optics-and-mechanics.md) - Critical focus zone values for the two target scopes (RASA 8 and EdgeHD 8), the EdgeHD 8 focal-shift relation, Celestron focusing guidance, knob turns, backlash concept and step-size arithmetic for 1600 steps per revolution.

## Legacy

* [Legacy C++ focuser firmware (lessons learned)](legacy-cpp-firmware.md) - What the owner's previous classic-ESP32 Alpaca focuser firmware did (hardware, endpoints, motion parameters, state machine) and its known bugs, spec gaps and limitations, kept as reference only.

## Hardware

* [Hardware](hardware/index.md) - Board, driver, encoder, motor and USB facts.
