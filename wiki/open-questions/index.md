# Open questions

## Hardware and measurements

* [Verify PD-Stepper pin map against the schematic](verify-pin-map-vs-schematic.md) - The PD-Stepper V1.1 pin map comes from example firmware and schematic text strings, not net connectivity, and has a GPIO7 SPREAD/NTC ambiguity.
* [MiniPC USB-C port power capability](minipc-usb-c-power.md) - The power the owner's MiniPC USB-C port advertises and delivers is unknown and is to be measured with the owner's USB-C tester.
* [Motor detent torque and shaft type](motor-detent-torque-shaft.md) - The 17HM08-1204S detent torque and whether its 5 mm shaft is round or D-cut were not found.
* [Presence and reachability of BOOT and RST buttons](boot-rst-button-access.md) - It must be confirmed that the BOOT and RST buttons exist and can be reached on the assembled PD-Stepper.
* [Does a software reset restore the USB PHY to USB-Serial-JTAG?](software-reset-usb-phy.md) - It is not verified whether a software reset reverts the RTC usb_conf PHY routing that esp-hal's OTG driver changes.

## Optics and mechanics

* [Travel per knob revolution for RASA 8 and EdgeHD 8](travel-per-knob-revolution.md) - The focus travel in micrometres per knob revolution is unknown for the owner's RASA 8 and EdgeHD 8.
* [Which knob rotation equals ASCOM inward/outward](knob-rotation-vs-ascom-direction.md) - For a motor coupled directly to a Celestron focus knob it is not established which rotation sense corresponds to ASCOM inward or outward motion.

## Protocol, clients and software

* [Points the official ASCOM specification leaves open](verify-alpaca-ifocuserv4-spec.md) - The official ASCOM sources contradict each other or say nothing on some points, so the firmware needs a chosen behaviour for each.
* [indi_alpaca_focuser behaviour on real hardware](indi-alpaca-focuser-requirements.md) - The indi_alpaca_focuser client has been analysed from source, but its behaviour against the firmware and in KStars/Ekos is untested.
* [Alpaca discovery broadcast reception over the NCM link with embassy-net](alpaca-discovery-over-ncm.md) - Receiving Alpaca UDP discovery broadcasts on a point-to-point USB-NCM link with embassy-net is untested.
* [no_std (alloc-only) TOML parser availability](no-std-toml-parser.md) - It is unknown whether a suitable TOML parser exists that works in no_std with only alloc, as needed for the runtime-writable configuration file.
