<!-- Raw research source. Produced 2026-12-13 by a research sub-agent (claude-code/claude-sonnet-5-5) for this project. Analysed: https://github.com/schmelly/rasa_focuser @ 9ac23acb56b76ef5f3f64c8d5a60a8d6ed23505f. Immutable: do not edit; supersede with a new dated report. -->

# rasa_focuser (schmelly) - analysis report

Repo: https://github.com/schmelly/rasa_focuser, single commit visible 9ac23ac (2024-04-06). ~1700 lines C++, PlatformIO/Arduino. No tests, no docs beyond docs/pinout.md (15 lines), no ConformU results, no README. MIT-style LICENSE. Cloned to scratchpad/rasa_focuser (not built/run).
Path refs: src/*.cpp, include/*.h in the clone.

## 1. Hardware and framework
- platformio.ini: board esp32doit-devkit-v1 (classic ESP32), framework arduino, LittleFS partition configured (only `LittleFS.begin()` called, main.cpp:55; nothing stored). -O3 -ffast-math gnu++17. Upload port COM3 hard-coded.
- Libs: ESPAsyncWiFiManager 0.31, ArduinoJson 6.21, ESPAsyncWebServer-esphome 2.1, TMCStepper 0.7.3, plus a third-party stepper motion library.
- Driver: TMC2209 (TMCStepper `TMC2209Stepper`) over UART Serial2 @115200, address 0b00, R_SENSE 0.11 ohm (stepper_control.h:9-10, .cpp:3). Rig: external TMC2209 board (StepStick-style) on a devkit.
- Pins in code (stepper_control.h:11-13): ENABLE=5, STEP=22, DIR=23. docs/pinout.md says STEP=D18, DIR=D19, ENABLE=D5, UART TX=D17 RX=D16 ("??"), i.e. docs and code DISAGREE (and GPIO22 is the I2C SCL in pinout.md encoder section -> conflict).
- "Encoder": pinout.md lists an I2C encoder (SCL D22, SDA D21, DIR to GND; likely AS5600 magnetic encoder) but NO encoder code exists. Planned, unused.
- Motor: 0.9 deg full step (400 steps/rev), microsteps = 4 -> 1600 steps/rev (stepper_control.h:14,21-24). Focus thread pitch 0.75 mm (RASA/Celestron-style focuser; "CFZ 2*2*2.2" critical focus zone macro unused).
- Derived: STEP_SIZE = 0.75*1000/1600 = 0.46875 um (reported as stepsize, in microns); MAX_STEP = 6 revs = 9600 steps; MAX_INCREMENT = 1600 (1 rev); start position = MAX_STEP/2 = 4800 (main.cpp:30).
- No endstops, no homing switch, no temperature sensor, no stall detection (SGTHRS 0; StallGuard unused), no display/buttons. No PD/USB/power management.

## 2. Alpaca implementation (main.cpp:89-186, request_handling.*, request_validation.*)
HTTP server on port 80 (ESPAsyncWebServer). Single device: focuser/0.
### Discovery
- AsyncUDP listen on 32227 (main.cpp:76-87). Replies only if packet.isBroadcast() and `strcmp(data, "alpacadiscovery1")==0` (data not NUL-terminated/length-checked -> fragile; any trailing bytes fail). Reply `{"AlpacaPort":80}`. Reply via packet.printf (unicast to sender presumably).
### Management
- GET /management/apiversions -> Value [1..7] (spec: should be [1] only for v1; listing 1-7 is wrong/misleading).
- GET /management/v1/description -> ServerName "RASA Focuser", Manufacturer "schmelly", ManufacturerVersion "v1.0.0", Location "Paderborn, Germany".
- GET /management/v1/configureddevices -> one device: DeviceName "RASA Focuser", DeviceType "Focuser", DeviceNumber 0, UniqueID "13DCD76F-7771-4E12-8A5C-1AC1F9EA658B" (hard-coded UUID).
- Gap: these three management responses are wrapped with ClientTransactionID/ServerTransactionID and ErrorNumber/ErrorMessage fields, but the management description/configureddevices spec has Value + transaction IDs only (harmless extras). Note apiversions inserts ErrorNumber too (it does NOT, since prepareResponse for apiversions doesn't add them; configureddevices likewise does not add errors; ok).
### Device endpoints (/api/v1/focuser/0/...), all lowercase paths, exact-match routes
Common: connected (GET, PUT), description, driverinfo, driverversion ("1.0"), interfaceversion (returns 7 - IFocuserV4 would be 4; 7 is wrong for focuser-v4 era; modern IFocuserV4=4 in ASCOM 7, so interfaceversion 7 is an inaccuracy), name, supportedactions (empty array).
Focuser: absolute (true), halt (PUT), ismoving, maxstep (9600), maxincrement (1600), move (PUT, Position), position, stepsize (0.46875), tempcomp (GET false; PUT -> returns ErrorNumber 0x400 "not implemented" with HTTP 200), tempcompavailable (false), temperature (GET -> ErrorNumber 0x400 not implemented).
Missing: /action, /commandblind, /commandbool, /commandstring (spec requires them to exist -> should return 0x40C not implemented), `connect`/`disconnect`/`connecting`/`devicestate` (Platform 7 / ICommonV3 additions), `deviceState`. No /setup/v1/focuser/0/setup real page (stub "hello world", main.cpp:167-171).
### Behaviour/gaps vs spec
- Transaction IDs: ClientTransactionID echoed, ServerTransactionID = global counter++ (request_handling.h:77-91, main.cpp:29). BUG: getOrDefaultRequestParam default `post=true` reads only form body params; for GET requests query-string ClientTransactionID is never read -> always echoed as 0. Not thread-safe counter (unsynchronised).
- Parameter case-insensitivity: NOT handled. hasParam/getParam are case-sensitive with exact names "Position", "Connected", "ClientTransactionID". Spec requires case-insensitive parameter names (ConformU tests `position=`). Also PUT params only read from the form body (post=true); query-string PUT not supported.
- Validation errors return HTTP 400 text/plain "Position is missing" (request_handling.h:70-75) instead of Alpaca JSON (spec: HTTP 400 w/ text is acceptable for malformed requests; ok-ish) ; but a missing Position yields bad-request while invalid ints use from_chars (partially-parsed "12abc" accepted, float "100.5" parses as 100). ClientID validated as uint32 but unused.
- Bool parse: "0","1","true","false" case-insensitive in validation; getOrDefault treats anything else as true.
- Error numbers: 0x400 (not implemented) and 0x407 (labelled "not connected"; spec: 0x407 = NotConnected, correct). Not-connected responses lack Client/ServerTransactionID (request_handling.h:82-85). Not-implemented responses (temperature) have HTTP 200 with error in JSON - correct per spec. Missing: InvalidValue 0x401 for Move out of range (instead it silently clamps to [0, MAX_STEP], request_handling.cpp:243-250; spec says out of range -> 0x401 InvalidValue), 0x402 InvalidOperation, 0x4xx catch-all 0x500 UnspecifiedError.
- GETs on device endpoints other than connected/description/etc: NOT guarded by connection state at all (only Move/Halt/Connect go through state machine). Spec says position/ismoving/etc. should throw NotConnected when disconnected. Only MOVE/HALT in NOT_CONNECTED return 0x407.
- BUG: GET connected returns inverted value: `curState == CONNECTED ? false : true` (request_handling.cpp:84) -> reports connected=false when CONNECTED, true when NOT_CONNECTED and also true when MOVING. Clients would see it inverted (not ConformU-clean).
- Connected is a global flag, not per-client (spec allows) but no ref counting.
- ismoving true iff state==MOVING.
- Move while moving: just updates targetPosition. Halt in CONNECTED state: no-op OK.
- Move when beyond MaxIncrement: not enforced (MaxIncrement only reported). Position beyond range clamped.
- DynamicJsonDocument sized 64 B for simple responses; ServerTransactionID/ClientTransactionID/value may overflow doc capacity (64 bytes) silently dropping keys - fragile (ArduinoJson 6 capacity incl. overhead; value + 4 pairs likely exceeds 64 -> drops fields). Potential real bug.
- No CORS, no /setup HTML, no HTTP method 405 handling; unknown -> 404 empty.
- JSON shapes: `{"Value":x,"ErrorNumber":0,"ErrorMessage":"","ClientTransactionID":n,"ServerTransactionID":n}`; PUT: same without Value.
- Names are "RASA Focuser" in name and device list, description "schmelly's diy focuser".

## 3. Focuser logic
- Motion: third-party stepper motion library (step/dir mode), max speed = 1600 steps/s (1 rev/s; comment T_ROTATION "60 RPM"), acceleration 6400 steps/s^2 ("max speed after 0.25 s"; comment says 0.5 s at 1600 steps/rev, inaccurate) (stepper_control.cpp:93-96). Trapezoidal profile. DIR pin inverted (the pin-inversion call inverts the enable pin, not DIR) .
- Enable pin: stepper.setEnablePin(5), outputs disabled when idle (`stepper.disableOutputs()` whenever run() returns false, cpp:125-133) -> motor power off at rest (no holding torque; risky for vertical/hanging loads but saves heat). Note ENABLE_PIN is also manually driven in enableStepper() at init.
- Stepper driven in FreeRTOS task pinned to core 0, priority 1, loop with 1 ms vTaskDelay calling stepper.run() (focuser_control.cpp:17-40). 1 ms polling caps step rate at 1 kHz max (the library's run() emits at most one step per call) -> actual max speed ~1000 steps/s, not 1600; speed will be capped by call rate and profile distorted. Real limitation.
- State machine (state_handling.*): NOT_CONNECTED / CONNECTED / MOVING, events CONNECT, MOVE, HALT via template specialisation `submitEventInternal<State,Event>`. Global mutable curState/targetPosition shared across cores/tasks without locks/atomics.
  - NOT_CONNECTED: CONNECT(1)->CONNECTED; MOVE/HALT -> NOT_CONNECTED error.
  - CONNECTED: MOVE sets target, ->MOVING; HALT no-op; CONNECT(0)->NOT_CONNECTED.
  - MOVING: MOVE retargets; HALT -> CONNECTED (task then calls stepper.stop() which decelerates to a stop, but state already says not moving -> IsMoving false while motor still decelerating, and target position reached check ignored); CONNECT(0) -> NOT_CONNECTED mid-move (task stops stepper).
  - Task: when MOVING and stepper stopped and pos==target -> HALT event (-> CONNECTED); if stopped and pos!=target -> moveTo(target). After halt, stepper.stop() sets a new nearest target, so final position != targetPosition; fine.
- Backlash compensation: none. Homing: none (no endstops). Limits: soft limits only, clamp 0..MAX_STEP (9600 steps = 6 rev = 4.5 mm travel). Position persistence: none; on boot position = 4800 (mid-range) assuming nothing moved; `GET /reset_position` resets to startPosition. Temperature compensation: none. Temperature sensor: none.
- Driver config (cpp:75-98): toff 4, blank_time 24, rms_current 1000 mA, microsteps 4, `en_spreadCycle(true)` (SpreadCycle ON despite comment saying stealthChop), pwm_autoscale/autograd on, pwm_grad 14, pwm_ofs 149 (from a manual calibration run), TCOOLTHRS 0xFFFFF, semin 0 (CoolStep off), SGTHRS 0. 200 ms delay then DRV_STATUS dump. No hold current / IHOLD settings, no interpolation (intpol) set, no ihold_irun -> TMCStepper default. 1 A RMS is high for a lens-focuser motor and relies on disabling outputs at rest.
- Calibration helper: `/calibrate_rms` GET triggers a task that moves 1 rev forward then back while printing DRV_STATUS (cpp:151-183). Used to find pwm_grad/ofs.
- Debug: serialPrintln macro using sprintf into 200-byte stack buffer (debug.h) - overflow risk; DEBUG always 1.

## 4. Configuration / persistence / UI
- WiFi: ESPAsyncWiFiManager captive portal, AP "AutoConnectAP" / password "autoconnectapsecret" (hard-coded), 180 s timeout then ESP.restart (main.cpp:61-71). Credentials persisted by WiFiManager (NVS).
- Utility HTTP endpoints (unauthenticated GET with side effects!): /reset_position, /calibrate_rms, /reset_wifi (wipes and restarts), /reset_esp (restart). Note `/reset_wifi` calls ESP.restart() right after send() before response flushes.
- /setup and /setup/v1/focuser/0/setup return "hello world" - no real settings UI. No persistent settings (no NVS/LittleFS use), all parameters compile-time constants. No OTA, no mDNS, no hostname, no static IP.
- Serial 115200 debug; waits `while(!(Serial && Serial2))`.

## 5. Architecture and weaknesses (Rust redesign opportunities)
Modules: main.cpp (wiring, discovery, routes), request_validation (param parsing templates), request_handling (response templates per endpoint), state_handling (template state machine), focuser_control (FreeRTOS task), stepper_control (TMC + motion library + calibration), request.h (enum of endpoints).
Weaknesses:
1. Global mutable state with no synchronisation across two cores (curState, targetPosition, calibratingRMS, transactionId); data races.
2. State machine mixes "connection" with "motion" in one enum; Halt transitions to CONNECTED before the motor has stopped; IsMoving derived from state not from motor reality. Rust: separate Connection and Motion state; typestate or enum with explicit Decelerating; IsMoving from motion controller.
3. Heavy template specialisation boilerplate per endpoint x method; unimplemented endpoints silently compile to defaults (`processRequest<*,*>` generic returns OK).
4. Connected getter inverted; ClientTransactionID ignored for GET; case-sensitive params; no 0x401 range errors; not-connected only enforced for move/halt; JSON doc capacity too small; apiversions [1..7]; interfaceversion 7.
5. Step generation by polling the motion library at 1 kHz in an RTOS task -> jitter, <=1 kHz step rate. Rust: hardware timer / RMT / MCPWM / LEDC pulse generation or Embassy timer-driven stepper with proper ramp; or TMC2209 UART/VACTUAL.
6. No persistence: position lost across reboot (and power cycle risk since motor off with no holding torque). Need NVS-stored position (written on stop), settings, config.
7. No endstops/homing/backlash/temp-comp/limits config; all constants compile-time; hard-coded secrets and UUID; unauthenticated destructive GETs.
8. Doc/code drift (pins, comments about acceleration/stealthChop); no tests; sprintf debug macro.
9. Pin conflict doc: GPIO22 as STEP vs I2C SCL.
10. Blocking wifi `autoConnect` in setup, restart-loop on failure.

## 6. Other
- No tests, CI, ConformU results, README or screenshots. Only git history: single visible commit "add esp reset api, refine calibration, add pin mapping".
- Network sites: github.com reachable; nothing else needed. ASCOM spec not fetched (knowledge from memory): Alpaca focuser (IFocuserV3 in Platform 6.x; IFocuserV4 added in Platform 7), required members incl. Action/CommandBlind/CommandBool/CommandString/Connected/Description/DriverInfo/DriverVersion/InterfaceVersion/Name/SupportedActions, Focuser: Absolute, IsMoving, MaxIncrement, MaxStep, Position, StepSize, TempComp, TempCompAvailable, Temperature, Halt, Move.
