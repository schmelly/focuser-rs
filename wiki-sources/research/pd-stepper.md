<!-- Raw research source. Produced 2026-12-13 by a research sub-agent (claude-code/claude-sonnet-5-5) for this project. Analysed: https://github.com/joshr120/PD-Stepper @ 3c40073a0ec51653f6ea48c70f365bd7f9f3bdcc. Immutable: do not edit; supersede with a new dated report. -->

# PD-Stepper research report (joshr120/PD-Stepper @ 3c40073, 2026-07-04)
Clone: /tmp/claude-1000/-workspace/e132f4dd-65a0-4d6b-ab0e-8d768c58378c/scratchpad/PD-Stepper (shallow). Nothing built/run.
Wiki: none (API has_wiki=false; wiki clone asks for credentials). No other docs sites visited; external links (thingsbyjosh.com, YouTube, ESPConnect, TMC2209 lib, slimcdk ESPHome) not fetched. Schematic PDF could not be text-extracted (no pdftotext/pypdf); facts below come from strings in PCB/Altium Files/PD Stepper V1.SchDoc (parts/notes only, NOT net connectivity) plus firmware. Schematic PDF/PCB not visually inspected -> verify pins against schematic before relying.

## 1. Revisions
- Only one hardware design in repo: "PD Stepper V1.1" (PCB/PD Stepper V1.1 Schematic.pdf, gerbers zip dated 2024-10-11, Altium files named V1, SchDoc Revision=1.1).
- SchDoc REV note: "REV 1.1 Changes: Connected TMC CLK pin to GND (=> internal oscillator); LED colour change; LED series resistor change (dimmed); MPM3612 footprint updated."
- README mentions a separate "CANBUS Stepper" (thingsbyjosh.com link) - different product, not in repo.
- Kit: injection-moulded PC cover, machined aluminium heat spreader (2.5mm) between PCB and motor, adhesive heatsinks. Hardware/ holds STL/STEP only.
- Firmware versions: web server "Software Version 1.0"; all examples use identical pin map (no rev switching).

## 2. MCU / USB / boot
- Module: ESP32-S3-MINI-1-N8 (SchDoc text) = ESP32-S3, 8 MB quad flash, NO PSRAM. Schematic note: "DONT USE MODULES WITH OCTAL PSRAM - due to GPIO clash (GPIO35,36,37)" (the button pins).
- USB-C (TYPE-C-31-M-12) with nets USB_D_N/USB_D_P go straight to ESP32-S3 native USB (GPIO19/20, USB-Serial-JTAG; no UART bridge). Arduino setting "USB CDC on Boot: Enabled", board "ESP32S3 Dev Module" (Software/README.md). ESPHome uses esp32-s3-devkitc-1, flash_mode dio.
- Buttons labelled BOOT and RST on schematic (GPIO0 / EN). Gotcha in every sketch: `delay(500)` before Serial.begin "to ensure bootloader mode entered correctly; otherwise hold BOOT, press RST, release BOOT". (Implication for Rust: if firmware reconfigures GPIO19/20 or disables USB-JTAG early, manual boot needed.)
- Flashing: ESPConnect web tool (Web Serial) with merged 4MB .bin files (Software/PD_Stepper_Web_Server/PD_Stepper_Web_Server.bin, Software/Serial_Control/Serial_Control.bin; both exactly 4,194,304 bytes = full flash images from 0x0). Arduino IDE also supported. Note bin is 4MB although module has 8MB.
- 3V3 from MPM3612-33 buck (MPS). TVS LESD5D5.0CT1G on USB. Note: USB-C is also PD input; programming over a 5V-only host means PG will be "bad".

## 3. Pin map (identical #defines in Basic_Functionality_Test.ino, Simple_Button_Control.ino, Serial_Control.ino, PD_Stepper_Web_Server.ino, ESP-NOW; ESPHome yamls agree)
TMC2209 (TMC2209-LA, VFQFN-28):
- STEP GPIO5, DIR GPIO6, EN GPIO21 (active LOW "Low to enable motor"; code drives HIGH at boot to disable).
- UART: TX GPIO17 (ESP->PDN_UART), RX GPIO18; sketches use Serial2 @115200 (TMCStepper-style janelia lib), ESPHome uses 712000 baud. Single-wire PDN_UART is split TX/RX on board. Address 0 (SERIAL_ADDRESS_0) with MS1=MS2=LOW.
- MS1 GPIO1, MS2 GPIO2 (also set UART address at TMC power-up). Code comment: MS2,MS1: 00=1/8, 01=1/32, 10=1/64, 11=1/16 (TMC2209 step-mode table; note 01/10 labels as in code comment; TMC datasheet: 00=1/8,01=1/32,10=1/64,11=1/16). With UART enabled microsteps set via MRES/CHOPCONF.
- DIAG GPIO16 (stallguard output; input), INDEX GPIO11.
- SPREAD: #define SPREAD 7 in all sketches, but NTC is also 7. Only Basic test does pinMode(SPREAD,OUTPUT) and never writes it. Ambiguous: likely GPIO7 = NTC ADC and SPREAD define is a stale/unused alias; TMC spread mode via UART (GCONF.en_spreadcycle) instead. VERIFY in schematic.
- CLK tied to GND (rev 1.1) -> internal oscillator.
USB PD sink: CH224K (SchDoc text). CFG1 GPIO38, CFG2 GPIO48, CFG3 GPIO47, PG GPIO15 (active LOW = power good; sketches/ESPHome invert).
- CH224K config (from sketch/schematic note "Voltage table, will be 20V if all high-Z"): 5V: CFG1=1; 9V: 0/0/0; 12V: 0/0/1; 15V: 0/1/1; 20V: 0/1/0 (CFG1/2/3). If MCU hasn't driven pins, defaults to 20V (README: use R18 resistor, or set pins quickly at boot, if motor can't take 20V). Note ESPHome Advanced yaml comment says 5V=OFF/ON/OFF (copy/paste error; 5V is CFG1 high). Basic/Button sketches default boot: CFG=0/0/1 (12V).
- Schematic also has "RES (to GND) table for if CFG2, CFG3 are not used & NC".
AS5600 (AS5600-ASOT, I2C addr 0x36): SDA GPIO8, SCL GPIO9, raw angle reg 0x0C (12-bit, 4096/rev). Shared with 4-pin JST SH Qwiic/Stemma I2C header (J?, SM04B-SRSS-TB). AS5600 sensor sits under motor shaft; needs diametric magnet glued to shaft.
Buttons: SW1 GPIO35, SW2 GPIO36, SW3 GPIO37 (EVQ-P7J01P side tact switches; read as INPUT, active LOW; external pullups presumed; ESPHome inverted: true). Plus BOOT/RST. SW3 = "increase", SW1 = "decrease", SW2 = reset/stop in examples.
LEDs: LED1 GPIO10 (blue), LED2 GPIO12; active HIGH (written LOW at boot = off); ESPHome drives via LEDC PWM. Schematic has 4 LED symbols (LED1-4, red/green/blue; extra ones probably power/PG indicators).
ADC: VBUS sense GPIO4 (ADC1_CH3), 20k/2.7k divider: ratio 0.1189427313 (Vbus = Vpin/0.11894 ; ESPHome multiplier 8.47742). Attenuation 11dB (ADC_11db / 12dB). Max measurable ~ 3.1V/0.119 = 26V.
NTC: GPIO7 (ADC1_CH6), 10K NTC (motor temperature; README "Motor temperature measurement"; no example actually reads it - code only pinMode(NTC,INPUT)). Divider resistor value/beta not determinable from firmware (look at schematic; likely 10K pull-up + 10K NTC).
AUX connector (3-pin JST SH, SM03B-SRSS-TB): pin1 GND, pin2 AUX1 = GPIO14, pin3 AUX3 = GPIO13 (AUX2). Free-mux: README says UART, I2C, STEP/DIR in, end stops. Serial_Control: Serial1.begin(115200, SERIAL_8N1, rx=AUX2(13), tx=AUX1(14)).
Motor: JST PH 4P (S4B-PH-SM4-TB), two looms (differing coil order) provided. Do not hot-plug the motor.
Pot: 20K trim (TC33X-2-203E) sets VREF for analog current set when UART current not used.

## 4. Electrical
- PD voltages: 5/9/12/15/20 V via CH224K (not QC). Needs PD source (>=45W preferred), C-to-C cable. "~50W" motor power claim.
- Current: TMC2209 Rsense = 0.1 ohm (SchDoc "100m"; ESPHome rsense: 100 mOhm, vsense: False). Max 1.92 A (README Getting Started: current set as % of 1.92A; = 0.325V/(0.1+0.02)*0.707 = 1.915 A RMS). Web UI percent -> IRUN via lib setRunCurrent(percent). ESPHome example run_current 800 mA. TMC2209 peak ~2.8A.
- Voltage divider for VBUS: 20K/2.7K.
- Thermal: driver IC cooled from rear via aluminium heat spreader + thermal pad; PLA cover may be unsuitable; larger heatsink for long/high current. TMC2209 OT warning/shutdown flags read in web server (status.over_temperature_warning/shutdown). Warning: do not back-drive motor at speed (generator -> can damage board/USB host). Do not run motor when PG says power bad (laptop 5V).
- Back-EMF/hot-plug warnings above.

## 5. Example firmware
- Frameworks: Arduino-ESP32 (ESP32S3 Dev Module) for Basic_Functionality_Test, Simple_Button_Control (bit-banged STEP toggle in loop, delays 2000..30 us half-periods; MS1=HIGH,MS2=LOW), PD_Stepper_Web_Server (ESPAsyncWebServer + AsyncTCP, WiFi AP "PD Stepper" open, 192.168.4.1, Preferences NVS), Serial_Control (UART/USB commands, closed loop from encoder), ESP-NOW sender/receiver. ESPHome (esp-idf framework) with slimcdk/esphome-custom-components tmc2209 + stepper, as5600 component.
- Libraries: janelia-arduino/TMC2209 (no separate motion library), Wire, Preferences, esp_now. AS5600 read by raw I2C (no lib).
- TMC2209 settings (web server/Serial_Control): UART 115200 addr 0; setRunCurrent(%) default 30% (RUN_CURRENT_PERCENT 100 at init then config); enableAutomaticCurrentScaling() (pwm_autoscale/autograd); enableStealthChop() ("needed for stall detect" - author's comment; StallGuard4 only works in stealthChop); setCoolStepDurationThreshold(5000) (TCOOLTHRS; DIAG only when TSTEP < this); setStallGuardThreshold default 10 (SGTHRS); setMicrostepsPerStep via UI; standstill mode NORMAL/FREEWHEELING/BRAKING/STRONG_BRAKING; motion via VACTUAL (moveAtVelocity, microsteps*speed; velocity conversion factor 0.715 in Serial_Control = 2^24/12MHz scaling for internal clock) rather than STEP pulses; DIR pin unused in velocity mode. Stall status read via getStallGuardResult() (SG_RESULT).
- ESPHome Advanced: microsteps 4, interpolation true, tcool_threshold 400, stallguard threshold 20 (blinds) / 60 (position), irun 16 / run_current 800mA, ihold 0, tpowerdown 0, iholddelay 0, standstill freewheeling, max_speed 800 steps/s, accel 1500; UART 712000 baud; rsense 100mOhm, vsense false; diag GPIO16, index GPIO11, enn GPIO21. Simple yaml: A4988 stepper component on STEP/DIR/EN, MS1/MS2 outputs LOW.
- Encoder tracking: wrap detect (>3000 -> <1000) multi-turn counter; 4096 counts/rev; serial control converts with steps_per_rev*256/4096; closed loop = "MOVE_FROM_ENC" corrects using microstep delta.
- Gotchas called out: delay before Serial.begin / manual bootloader; PG must be low before enabling TMC_EN; default 20V if CFG pins not set quickly; AS5600 magnet height/spacers; encoder/motor direction may be inverted (mappingDirection, encoder_invert); stall tuning needed; webserver interrupts cause non-smooth position control; motor loom swap if stutter; ESPAsyncWebServer must be ESP32Async fork. Code quirks: pinMode(MS1) called twice (MS2 omitted) in some sketches; ESPHome 5V comment wrong.
- Mixed stepping: Serial_Control "vel=" uses VACTUAL; position by generated microsteps.

## 6. Rust / esp-hal notes (esp32s3, xtensa toolchain via espup)
- GPIO: EN/PG/CFG/LEDs/buttons plain GPIO. Buttons on GPIO35-37 (fine on N8 non-octal modules; these pins are not usable on octal-PSRAM variants).
- STEP generation: RMT (pulse train, tx), MCPWM or LEDC (constant-freq; pulse counting via PCNT) suit GPIO5; or use TMC2209 VACTUAL over UART (no pulses; ESP-hal UART at 115200..712000 on UART1/2 with GPIO17 TX / GPIO18 RX; single-wire handled by 1k resistor already on board? Not verifiable) - simplest for slow focuser moves; stallguard DIAG GPIO16 can raise GPIO interrupt.
- TMC2209 UART needs CRC8 datagrams (8-bit sync 0x05, addr, reg|0x80, CRC); read reply echoes request bytes because TX/RX are joined; here separate TX/RX so no echo concern if truly separate (verify).
- I2C0 on GPIO8 SDA / GPIO9 SCL for AS5600 @0x36 (also shared with Qwiic header; external pull-ups on board).
- ADC1: VBUS GPIO4 (11dB attenuation, divider 0.11894), NTC GPIO7; ADC1 ok with WiFi. Use calibrated reads.
- USB-Serial-JTAG native (GPIO19/20): esp-hal UsbSerialJtag gives CDC for logging/protocol; default boot via ROM; keep a startup delay or reset-to-download path (BOOT=GPIO0).
- WiFi (Alpaca HTTP + UDP discovery on 32227) via esp-wifi/esp-radio on Xtensa; ESP-NOW/BLE not required.
- Flash 8MB, no PSRAM -> heap only internal SRAM (~320 KB).
- Safety logic to port: keep EN high until PG low (power good) and CFG pins set before PD negotiation completes; initialise CFG pins to desired voltage ASAP (default 20V if floating); keep motor current within Rsense limit (1.92A max).
