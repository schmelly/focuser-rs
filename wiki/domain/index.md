# Domain

## Protocol and interface

* [ASCOM Alpaca protocol](ascom-alpaca-protocol.md) - Discovery, management API, URL scheme, parameter conventions, transaction IDs, error numbers and HTTP usage of ASCOM Alpaca, checked against the official sources, plus the protocol checks ConformU runs.
* [ASCOM IFocuserV4 interface](ifocuser-v4.md) - Focuser and common device members of the ASCOM IFocuserV4 interface with their semantics, disconnected behaviour and ConformU checks, taken from the official sources.
* [INDI indi_alpaca_focuser client](indi-alpaca-focuser.md) - How INDI's indi_alpaca_focuser driver connects to, polls and commands an Alpaca focuser, how strictly it parses responses, and which client bugs a server has to live with.

## Optics and mechanics

* [Focuser optics and mechanics (CFZ, Celestron focus, step arithmetic)](focuser-optics-and-mechanics.md) - Critical focus zone values for the two target scopes (RASA 8 and EdgeHD 8), the EdgeHD 8 focal-shift relation, Celestron focusing guidance, knob turns, backlash concept and step-size arithmetic for 1600 steps per revolution.

## Legacy

* [Legacy C++ focuser firmware (lessons learned)](legacy-cpp-firmware.md) - What the owner's previous classic-ESP32 Alpaca focuser firmware did (hardware, endpoints, motion parameters, state machine) and its known bugs, spec gaps and limitations, kept as reference only.

## Hardware

* [Hardware](hardware/index.md) - Board, driver, encoder, motor and USB facts.
