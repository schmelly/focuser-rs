<!-- Raw research source. Produced 2026-12-23 by a research sub-agent (claude-code/claude-sonnet-5-6) for this project. Analysed: ASCOMInitiative/ConformU @ 639852097af9f7d1cba2ae5b1efc08925fc1c853; ASCOMInitiative/ASCOMLibrary @ 2683738256437e419856a7cd06314239b80c8df5; ascom-standards.org fetched 2026-12-23: Alpaca API Reference v12 (23 Feb 2026), AlpacaDeviceAPI_v1.yaml (Last-Modified 2026-12-09), AlpacaManagementAPI_v1.yaml (Last-Modified 2025-04-11), ASCOM Master Interfaces 1.1.0 (28 Oct 2026; focuser, exceptions, relnotes, async-faq, readall-faq, statevalue). Immutable: do not edit; supersede with a new dated report. -->

# ASCOM Alpaca and IFocuserV4: facts from official sources

Complete. No URL was blocked. (`github.com/ASCOMInitiative/ASCOM-Master-Interface-Docs`, the doc source repo, asked for a login on clone; it was not needed because the published HTML was read.)

## Source keys

| Key | Source |
|---|---|
| API | https://ascom-standards.org/AlpacaDeveloper/ASCOMAlpacaAPIReference.html (section numbers given) |
| DEV | https://ascom-standards.org/api/AlpacaDeviceAPI_v1.yaml |
| MGMT | https://ascom-standards.org/api/AlpacaManagementAPI_v1.yaml |
| FOC | https://ascom-standards.org/newdocs/focuser.html (anchor `#Focuser.<Member>`) |
| EXC | https://ascom-standards.org/newdocs/exceptions.html |
| CU | https://github.com/ASCOMInitiative/ConformU, path relative to `ConformU/` |
| LIB | https://github.com/ASCOMInitiative/ASCOMLibrary |

ConformU is GPL-3.0. It was read only to learn its behaviour.

## 1. Discovery (API 5)

| Topic | Fact | Source |
|---|---|---|
| Port | UDP 32227 by default. It "must be configurable by the astronomer user". | API 5.8.1 |
| Sharing | Devices "must open / configure every discovery socket" with SO_REUSEADDR (plus SO_REUSEPORT on Linux/macOS), so devices on the same host can share the port. | API 5.8.2 |
| Request | Bytes 0..14 ASCII `alpacadiscovery`; byte 15 ASCII version (`1` now; sequence 1..9, A..Z); bytes 16..63 "reserved for future expansion". The v1 message is 16 bytes, `alpacadiscovery1`. | API 5.5 |
| Trailing bytes, later versions | **Open.** The spec only says to "confirm whether it is a valid DISCOVERY MESSAGE" (5.3.2). The reference responder accepts any datagram that *contains* `alpacadiscovery1` ("Uses Contains rather then Equals because of invisible padding garbage"). It therefore tolerates trailing bytes and does not answer a version `2` request. | API 5.3.2; LIB `ASCOM.Alpaca.Device/Discovery/Responder.cs:466` |
| Response | JSON object with the HTTP API port, sent by unicast: `{"AlpacaPort":12345}`. The key name `AlpacaPort` is mandatory (revision 11). The reference responder sends `{"AlpacaPort": <port>}`. | API 5.2, 5.6, 9; `Responder.cs:482` |
| IPv4 | Client sends to "the IPv4 network broadcast address"; device listens for broadcasts. Limited versus subnet-directed broadcast is not specified. | API 5.3 |
| IPv6 | Link-local multicast group `ff12::a1:9aca`; a device that does IPv6 joins the group. | API 5.4 |
| IPv6 mandatory? | No. "All Alpaca devices should support IPv4 ... Devices could also support IPv6 at the discretion of the manufacturer". | API 5.8.3 |

## 2. Management API

| Endpoint | `Value` | Source |
|---|---|---|
| `GET /management/apiversions` (unversioned) | Integer array. "all Alpaca devices should return an integer array, containing the single value 1". The list is the set of Alpaca API versions the device supports at the same time. It is not the ASCOM InterfaceVersion. | API 2.9, 4.2.1; MGMT |
| `GET /management/v1/description` | Object: `ServerName`, `Manufacturer`, `ManufacturerVersion`, `Location` (all strings). | MGMT `DescriptionResponse` |
| `GET /management/v1/configureddevices` | Array of `{DeviceName, DeviceType, DeviceNumber (uint32), UniqueID}`. The `DeviceType` description gives the casing "Telescope, Camera, Focuser etc.". | MGMT `ConfiguredDevicesResponse` |

- The response schemas hold `Value`, `ClientTransactionID`, `ServerTransactionID` only, with no error fields (MGMT). The schemas mark no field as `required`. API 4.2.2 says each device description "must include" name, type, number and unique id.
- Optional query parameters: `ClientID`, `ClientTransactionID` (MGMT).
- `UniqueID`: derived from a space of at least 48 bits, ASCII, globally unique, "must never change", retained over power-off, and the same on every network interface. A UUID is recommended, not mandatory (API 4.2.3, 5.7; MGMT).

## 3. URLs and setup pages

- Device API: `/api/v1/<device_type>/<device_number>/<command>`. "All five elements of the API path are case sensitive and must always be in lower case" (API 2.1.2, 2.2.1; DEV intro).
- Device numbers start at 0 for each device type (API 2.1.3).
- `/setup`: "should be provided" (API 4.1.1); must show at least manufacturer and device information (API 4.1.1; MGMT `/setup`).
- `/setup/v1/{device_type}/{device_number}/setup`: MGMT says "**This must be implemented**, even if the response to the user is that the device is not configurable." These return `text/html`; MGMT lists 403 for an unsupported device or method.
- SetupDialog is not an Alpaca endpoint. "Alpaca devices should provide configuration through the Alpaca HTML endpoints" (FOC `#Focuser.SetupDialog`; DEV intro).
- There is no `link` endpoint (FOC `#Focuser.Link`).

## 4. Parameters

| Topic | Fact | Source |
|---|---|---|
| Location | GET: query string. PUT: body, `application/x-www-form-urlencoded`. | API 2.1.4; DEV intro |
| GET name casing | "The parameter key is case insensitive". "Clients and drivers must expect incoming query parameter keys to have arbitrary casing." | API 2.2.2 |
| PUT name casing | "Clients must case Form parameter names as specified in the online API Definition" (`binx` is incorrect for `BinX`). | API 2.2.3 |
| **Contradiction** | DEV and MGMT say "Parameter names are not case sensitive, so clients and drivers should be prepared for parameter names to be supplied and returned with any casing", with no GET/PUT distinction. ConformU follows the strict PUT rule (section 9). | DEV:70; MGMT:58 |
| Boolean | "should be sent as: true or false and can use any casing". `0`/`1` are not listed. ConformU sends `True`/`False`. | API 2.2.2; CU `AlpacaProtocolTestManager.cs:140-150` |
| Numbers | No thousands separators; decimal separator is `.`. | API 2.3.1 |
| String values | Values defined by an interface must be cased as the interface states. | API 2.2.2 |
| Extra parameters, missing ClientID | "Alpaca clients and devices should not return errors when optional elements such as ClientID or ServerTransactionID are not present" and "should not return errors when unrecognised parameters are received". | API 1.7 |
| Missing ClientTransactionID | The device returns "the client transaction number, or zero if no value was supplied". | API 2.6 |
| ID type and range | **Sources differ.** API 2.6: uint32, ClientID recommended 0..65535. DEV: 1..4294967295, "Zero is a reserved value that clients should not use". MGMT: 0..4294967295. | API 2.6; DEV:5533, 6106; MGMT:283 |
| Invalid ID value (empty, negative, text) | **Open in the spec.** See section 9 for what ConformU accepts. | |
| Request parameter names on PUT | `Action`+`Parameters`; `Command`+`Raw`; `Connected`; `TempComp`; `Position`; all PUTs also `ClientID`, `ClientTransactionID`. | DEV |

## 5. Responses

JSON keys are case sensitive (API 2.2.4).

| Key | Type | When | Source |
|---|---|---|---|
| `Value` | per member | members with output | API 2.7 |
| `ClientTransactionID` | uint32 | every HTTP 200 response; echo, or 0 | API 2.6, 2.7 |
| `ServerTransactionID` | uint32 | every HTTP 200 response; "should start this count at 1 and increment by one"; DEV: "must be unique for each client transaction" | API 2.6, 2.7; DEV:6119 |
| `ErrorNumber` | int32 | 0 or 0x400..0xFFF | API 2.7; DEV |
| `ErrorMessage` | string | empty on success; non-empty message requires non-zero number | API 2.7; DEV |

- With an error, clients must not rely on `Value` (it may be absent or `null`) (API 6.1).
- Content type: "Alpaca devices **must** set a Content-Type header indicating that JSON content is being returned", `application/json` or `application/json; charset=utf-8` (API 2.7; revision 9 made it mandatory). API 3.2.2 lists the same header under "Good-practice Optional Headers" (internal contradiction).
- JSON per RFC 8259 (API 2.3.2).

| HTTP | Use | Source |
|---|---|---|
| 200 | Request understood and the ASCOM member was executed, **including ASCOM errors** such as not implemented or invalid value. | API 2.5; DEV |
| 400 | "could not be understood or was rejected": bad path, unknown API version, device type, device number or command, missing or unusable parameters. Body is a plain text message, not JSON. | API 2.5, 2.5.2; DEV |
| 3XX / 4XX | Redirects or rejections such as 403 (access control). | API 2.5, revision 3 |
| 404, 405 | Not mentioned by API or DEV. The API 2.5 decision tree sends an invalid HTTP method or URL to 400. | API 2.5 |
| 500 | "A serious technical error occurred"; plain text body. | API 2.5; DEV |

Verbs: GET for reads without state change, PUT for commands (API 2.4).

## 6. Error numbers

| Number | Meaning | Source |
|---|---|---|
| 0x000 | Success | API 2.8.3 |
| 0x400 | Property or method not implemented | API 2.8.3; EXC |
| 0x401 | Invalid value | API 2.8.3; EXC |
| 0x402 | **Value not set** | API 2.8.3; EXC |
| 0x407 | Not connected ("the driver not being connected to the device. It is not for network outages or bad URLs") | API 2.8.3; EXC |
| 0x408 | Invalid while parked | API 2.8.3; EXC |
| 0x409 | Invalid while slaved | API 2.8.3; EXC |
| 0x40B | **Invalid operation** | API 2.8.3; EXC |
| 0x40C | Action not implemented (unknown name passed to `Action`) | API 2.8.3; EXC |
| 0x40E | Operation cancelled (in EXC and LIB, not in the API 2.8.3 table) | EXC; LIB `ASCOM.Common/ASCOM.Common.Alpaca/AlpacaErrors.cs` |
| 0x4FF | Unspecified error (catch-all; in LIB only) | LIB `AlpacaErrors.cs` |
| 0x500..0xFFF | Driver specific, author-defined. LIB names 0x500 `DriverBase`. | API 2.8.4; EXC |

The range 0x400..0x4FF is reserved for ASCOM (LIB `AlpacaErrors.cs`; API 2.8.3). EXC: the generic driver error should only be used when no listed exception fits.

Check of the claimed codes: 0x400, 0x401, 0x407, 0x40C are correct. 0x402 is **not** InvalidOperation (that is 0x40B). 0x500 is **not** defined as "UnspecifiedError" (it is the start of the driver range; LIB's unspecified code is 0x4FF).

`action` with no custom actions at all: MethodNotImplemented (0x400); unsupported name: ActionNotImplemented (0x40C) (FOC `#Focuser.Action`; DEV:130). `commandblind/bool/string` unimplemented: MethodNotImplemented, i.e. 0x400 (FOC; EXC).

## 7. IFocuserV4

`InterfaceVersion`: "For IFocuserV4, this must be 4" (FOC `#Focuser.InterfaceVersion`).

### Members

"NC" = FOC lists NotConnectedException for the member.

| Member | HTTP | Type / parameters | May be not implemented? | NC | Semantics |
|---|---|---|---|---|---|
| `action` | PUT | `Action`, `Parameters` strings, returns string | yes (0x400) | yes | Action names case-insensitive |
| `commandblind` / `commandbool` / `commandstring` | PUT | `Command` string, `Raw` bool; none / bool / string | yes; deprecated in V4 | yes | |
| `connect`, `disconnect` | PUT | none | **no** | no | section 8 |
| `connected` | GET, PUT `Connected` bool | bool | no | **no** ("Do not use a NotConnectedException here") | Write deprecated for clients, drivers must still accept it; repeated true or false "must not cause an error" |
| `connecting` | GET | bool | no | no | section 8 |
| `description` | GET | string, max 64 characters, describes the device | no | **yes** | |
| `devicestate` | GET | array of `{Name, Value}` | mandatory in V4 | no | section 8 |
| `driverinfo` | GET | string, may be long, describes the driver | no | no | |
| `driverversion` | GET | string "n.n" (major.minor) | no | no | |
| `interfaceversion` | GET | short, 4 | no | no | |
| `name` | GET | short string | no | no | |
| `supportedactions` | GET | string array | no (may be empty) | no | Names may use any casing |
| `absolute` | GET | bool | no | yes | |
| `halt` | PUT | none | yes | yes | "Immediately stop any focuser motion due to a previous Move()"; synchronous, "must be short-lived" |
| `ismoving` | GET | bool | no | yes | |
| `maxincrement` | GET | int | no | yes | "Maximum number of steps allowed in one Move() operation"; usually equals MaxStep |
| `maxstep` | GET | int | (not stated) | yes | "The focuser can step between 0 and MaxStep" |
| `move` | PUT | `Position` int32 | **no** ("Must be implemented") | yes | below |
| `position` | GET | int, steps | yes, when `Absolute` is false | yes | Not to be used to detect completion |
| `stepsize` | GET | double, microns | yes, if not intrinsically known | yes | |
| `tempcomp` | GET, PUT `TempComp` bool | bool | read: no; write: not implemented if `TempCompAvailable` is false | yes | Read "must always return False" when unavailable |
| `tempcompavailable` | GET | bool | no | yes | |
| `temperature` | GET | double, degrees Celsius | yes | yes | |

`SetupDialog` and `Link` are COM only.

### Move, Position, IsMoving

- Absolute focuser: `Position` is the target, "an integer between 0 and MaxStep". Relative: `Position` is a signed distance between -MaxIncrement and +MaxIncrement (FOC `#Focuser.Move`).
- Asynchronous: returns once started "with the IsMoving property = True"; `IsMoving` becomes False after the position is reached and motion stops. "IsMoving must be True upon returning from a Move() call (unless the focuser is already at the requested position)" (FOC `#Focuser.Move`, `#Focuser.IsMoving`).
- **Out of range:** the MaxStep note says "If an attempt is made to move the focuser beyond these limits, it will automatically stop at the limit." Master Interfaces 1.1.0 (28 Oct 2026) states: "The requirement for InvalidValueException to be raised on exceeding the limits of Focuser.MaxStep has been removed for historical reasons" (https://ascom-standards.org/newdocs/introduction.html). `Move` no longer lists InvalidValueException. Conflicting general text: async FAQ names "an out-of-range request" as a common reason for the initiator to raise (https://ascom-standards.org/newdocs/async-faq.html).
- **Distance above MaxIncrement on an absolute focuser:** no behaviour or exception is specified. **Open.**
- **Move while moving:** not specified. **Open.** General rules allow refusing an operation the device cannot start (async-faq).
- **Move while TempComp is on:** V3 removed the InvalidOperation requirement; V3+ drivers must execute the move (FOC historical notes).
- **Halt:** the spec says "Immediately stop". It does not say whether deceleration is allowed or what `IsMoving` reads during it.
- Asynchronous failure after start is reported by raising an error from the completion property (`IsMoving`), and keeps being raised until the next operation resets it (async-faq).

### V3 to V4

Added `Connect`, `Disconnect`, `Connecting`, `DeviceState`; writing `Connected` deprecated for clients; `CommandBlind/Bool/String` deprecated; InterfaceVersion 4 (FOC; https://ascom-standards.org/newdocs/relnotes.html: "These changes are non-breaking").

## 8. Platform 7 members

| Member | Contract | Source |
|---|---|---|
| `Connect()` | Non-blocking. "On return, Connecting must be True unless already connected. Connection has successfully completed when Connecting becomes (or is) False." Mandatory, must not be "not implemented". | FOC `#Focuser.Connect` |
| `Disconnect()` | Same, with "unless already disconnected". | FOC `#Focuser.Disconnect` |
| `Connecting` | True while an asynchronous connect or disconnect is in progress. It is the completion property. | FOC `#Focuser.Connecting` |
| `Connected` | Reports the current hardware state. Writing is deprecated but must still work. | FOC `#Focuser.Connected`; relnotes |
| `DeviceState` | Focuser operational properties: `IsMoving`, `Position`, `Temperature`, `TimeStamp`, "if they are known". | FOC `#Focuser.DeviceState` |

DeviceState rules (https://ascom-standards.org/newdocs/readall-faq.html, `statevalue.html`, DEV:5656):
- An unavailable property is omitted; no error is raised for it.
- If no operational states are available, return an empty list without `TimeStamp`.
- "should only throw exceptions under the most exceptional circumstances".
- No extra values: "Conform will report non-standard StateValue items ... as Issues".
- Names are case sensitive and match the interface member names. The value type is that of the property: `IsMoving` boolean, `Position` integer, `Temperature` number; `TimeStamp` is an ISO 8601 string with trailing `Z` (DEV pattern). LIB reads it as a DateTime (`ASCOM.Common/ASCOM.Common.DeviceStateClasses/FocuserState.cs`).

While disconnected: the NC column in section 7 is the official list. `Connect`, `Disconnect`, `Connecting`, `Connected`, `DriverInfo`, `DriverVersion`, `InterfaceVersion`, `Name`, `SupportedActions`, `DeviceState` list no NotConnectedException; `Description` does.

## 9. ConformU

Two separate runs: `conformance` and `alpacaprotocol` (CU `Program.cs:79-90`). The conformance return code is errors + issues + configuration alerts (`Conform/ConformanceTestManager.cs:521`); the protocol run returns errors + issues. "Information" messages do not count.

### 9.1 Protocol check (`AlpacaProtocolTestManager.cs`)

| Check | Expected | Line |
|---|---|---|
| Device type upper case, unknown type, device number -1 / 99999 / `A`, method `descrip` | 400-407, 409 or 410 (includes 404 and 405) | 106, 454-460 |
| `/apx/`, `/api/1/`, `/api/v/`, `/api/V1/`, `/api/v2/`, POST and DELETE | any status; only run if `ProtocolTestPrimaryUrlStructure` (default off) | 434-451 |
| `Connected` PUT with `""`, `123456`, `asdqwe` | 400 (200 with InvalidValue accepted) | 466-468 |
| Connect by PUT with parameters in another order | 200 | 250-275 |
| GET with lower-case `clientid` / `clienttransactionid`, extra parameter | 200 | 1484-1500 |
| PUT with lower-case `clientid` | 200 | 1629-1700 |
| PUT with lower-case `clienttransactionid` | 200; echo 0 expected. Echoing the sent value is only Information ("device did not treat it as case sensitive"). | 2735 ff. |
| **PUT with inverted-case member parameter** (e.g. `pOSITION`, `tEMPcOMP`) | **400**. In non-strict mode 200 with NotImplemented is also accepted. A 200 success is an Issue. | 1685 |
| PUT with nonsense member value | 400 (200 with InvalidValue, or in non-strict mode NotImplemented, accepted) | 1652-1680 |
| ClientID / ClientTransactionID empty, spaces, negative, text | non-strict (default): 200 or 400; strict: 400 | 1803-1865 |
| Echoed ClientTransactionID on 200 | the sent uint value; 0 if the sent text is not a uint | 2185-2260, 2735 ff. |
| ServerTransactionID | >= 1; 0 or missing is an Issue only in strict mode | 2788 |
| JSON key casing | wrong casing is an Issue; missing transaction/error keys only in strict mode | 2420-2500 |
| `Value` on GET | must be present when ErrorNumber is 0 | after 2500 |
| `DeviceState` items | each has `Name` and `Value` | 2550-2584 |

Focuser sequence (lines 890-938): Connected=true; if version >= 4: `Disconnect`, poll `Connecting`, `Connect`, poll; GET all focuser properties; PUT `TempComp` (current value); PUT `Halt`; PUT `Move` with the current position (repeatedly, so `Disconnect`, `Connect`, `Halt`, `Move` also get the casing and bad-ID variants). Repeated calls in an unchanged state must succeed.

### 9.2 Conformance (`Conform/FocuserTester.cs`, `Conform/DeviceTesterBaseClass/DeviceTesterBaseClass.cs`)

| Check | Detail | Line |
|---|---|---|
| Connect | Sets `Connected=true` and reads true; sets false and reads false; calls `Connect()`, polls `Connecting`, reads `Connected` true. Disconnect uses `Disconnect()`. Timeout 5 s (`Settings.cs:47`). | Base 1113-1215, 1238 ff. |
| Disconnected behaviour | **No NotConnected checks are run for the focuser** (PreConnectCheck flag false). | Tester 41 |
| IsMoving at start | must be False | Tester 195 |
| MaxIncrement | >= 1 and <= MaxStep | Tester ~220-235 |
| Position | 0..MaxStep for absolute | Tester |
| StepSize | > 0, or not implemented | Tester |
| TempComp | True while unavailable is an Issue; writing True while unavailable must give not implemented (0x400) | Tester 340-400 |
| Temperature | not implemented accepted; values <= -50 or >= 50 are Issues | Tester |
| Halt while stationary | must succeed, or be not implemented | Tester ~448 |
| **Halt while moving** | Starts a move, waits 300 ms, calls `Halt`, then reads `IsMoving` **once, immediately**: True is an Issue ("Focuser is still moving after Halt was called"). | Tester 460-525 |
| Move accuracy | final position within 2 steps (`FocuserMoveTolerance`); each move must finish within 60 s (`FocuserTimeout`) | `Settings.cs:243-244`; Tester 842-1010 |
| Travel | moves to 0 and to MaxStep in MaxIncrement-sized steps | Tester 580-690 |
| **Below 0 / above MaxStep** | `Move(max(-MaxIncrement,-10))` and `Move(min(MaxStep+MaxIncrement, MaxStep+10))` must **not raise**; the focuser must end at 0 / MaxStep ("Move should fail gracefully by just moving to position ...; it should not throw an exception"). Any error, InvalidValue included, is an Issue. | Tester 612-721 |
| Distance > MaxIncrement | never sent to an absolute focuser beyond the limit cases above (which stay within MaxIncrement) | Tester |
| Move with TempComp True | only if it can be set True | Tester ~540 |
| DeviceState | unknown or mis-cased name is an Issue; missing `IsMoving`/`Position`/`Temperature` is Information; `TimeStamp` allowed | Base 862-1012 |
| Description | length limit checked only for cameras (68) | Base ~378 |
| Performance | polls DeviceState, Position, IsMoving for 5 s each; rates are only logged | Base 33, 245; Tester 788-815, 1016 ff. |

### 9.3 Timing

| Target | Value | Applies to | Source |
|---|---|---|---|
| Fast | 0.1 s | property reads | `Globals.cs:40` |
| Standard | 1.0 s | `Move`, `Halt`, `Connect`, `Disconnect`, writes | `Globals.cs:45` |

Missed targets are counted as "timing issues" and reported separately; they are not part of the return code. A `Move` that takes more than 1 s and still has `IsMoving` True, or is synchronous, is logged as an Issue (Tester 914 ff.). HTTP client timeouts: connect 5 s, standard 10 s, long 100 s (`AlpacaConfiguration.cs:21-23`). The library client does not send `Expect: 100-continue` by default (LIB `ASCOM.Alpaca/ASCOM.Alpaca.Clients/AlpacaClient.cs:31`).

### 9.4 Discovery

Neither run tests the discovery responder or the `/setup` pages (no such checks in the two test paths). ConformU uses the LIB discovery client to find devices, port 32227, IPv4 on and IPv6 off by default (`AlpacaConfiguration.cs:7-15`).

## Corrections to the current wiki

### `wiki/domain/ascom-alpaca-protocol.md`

| Claim | Verdict | Source |
|---|---|---|
| UDP 32227, `alpacadiscovery1`, unicast `{"AlpacaPort": n}` | Confirmed. Missing: version byte and reserved bytes 16..63, IPv6 group, port must be configurable and shared. | API 5 |
| apiversions expects `[1]` | Confirmed | API 4.2.1 |
| description and configureddevices fields; no error fields | Confirmed | MGMT |
| All-lowercase paths | Confirmed | API 2.2.1 |
| `/setup` and `/setup/v1/focuser/0/setup` "expected" | Confirmed and stronger: the device page "must be implemented". | MGMT |
| Common members list | Incomplete: lacks `connect`, `disconnect`, `connecting`, `devicestate`. | DEV |
| Unsupported Action/Command members answer 0x40C | Imprecise: 0x40C is for an unknown `Action` name; unimplemented `command*` (and `action` with no actions at all) is 0x400. | FOC, DEV:130 |
| Parameter names case-insensitive; ConformU tests lowercase `position=` | **Wrong for PUT member parameters.** True for GET; ConformU expects 400 for wrong-case PUT member parameters (and 200 for lower-case `clientid`). DEV intro contradicts API 2.2.3. | API 2.2; CU:1685 |
| GET query, PUT form body | Confirmed | API 2.1.4 |
| Booleans `0`,`1`,`true`,`false` | Imprecise: spec lists only `true`/`false`, any casing. ConformU expects `123456` to be rejected. | API 2.2.2 |
| 400 plain text acceptable; 404 for unknown routes; no 405 | 400 plain text confirmed. 404/405 are not in the spec; ConformU accepts any 4XX. | API 2.5 |
| Echo ClientTransactionID, own ServerTransactionID | Confirmed. Add: echo 0 if absent; counter starts at 1. | API 2.6 |
| PUT response is the same without `Value` | Confirmed | API 2.7 |
| 0x400, 0x401, 0x407 | Confirmed | API 2.8.3 |
| 0x402 InvalidOperation | **Wrong**: 0x402 is ValueNotSet; InvalidOperation is 0x40B. | API 2.8.3 |
| 0x40C "Action/command not implemented" | Imprecise (see above) | |
| 0x500 UnspecifiedError | **Wrong**: 0x500..0xFFF is the driver range; LIB's UnspecifiedError is 0x4FF. | API 2.8.4; LIB |
| ASCOM errors use HTTP 200 | Confirmed | API 2.5 |
| Missing | Content-Type header is mandatory. | API 2.7 |

### `wiki/domain/ifocuser-v4.md`

| Claim | Verdict |
|---|---|
| V4 added in Platform 7, version 4 | Confirmed |
| Member table | Confirmed in substance. Add: relative semantics of `Move`, `StepSize` may be not implemented, `Halt` may be not implemented. |
| `Temperature` returns 0x400 with no sensor; `TempComp` write 0x400 when unavailable | Confirmed |
| `Halt` "stop motion immediately" | Confirmed |
| Out-of-range `Move` should give InvalidValue 0x401 | **Wrong** since Master Interfaces 1.1.0: stop at the limit; ConformU flags an error response. |
| Members other than connection management return NotConnected | Imprecise: `DriverInfo`, `DriverVersion`, `InterfaceVersion`, `Name`, `SupportedActions`, `DeviceState` list none. |
| Connect/Disconnect/DeviceState semantics unverified | Now covered in section 8. |

### `wiki/requirements/alpaca-interface.md`

| Requirement | Conflict or note |
|---|---|
| REQ-ALP-001 "writing [TempComp] fails with NotImplemented" | Confirmed |
| REQ-ALP-004 discovery on 32227 | Confirmed. The spec also requires a configurable and shared discovery port (host-oriented wording). |
| REQ-ALP-006 "treat parameter names case-insensitively" | **Conflicts** with ConformU for PUT member parameters. |
| REQ-ALP-006 transaction IDs "on every response, error responses included" | Confirmed for HTTP 200; 400/500 bodies are plain text without IDs. |
| REQ-ALP-006 NotConnected / InvalidValue / InvalidOperation | Names valid; see exceptions above for NotConnected. |
| REQ-ALP-007 reject target outside 0..MaxStep with InvalidValue | **Conflicts** with FOC 1.1.0 and fails ConformU. |
| REQ-ALP-007 reject distance > MaxIncrement | Not specified by ASCOM; not exercised by ConformU. |
| REQ-ALP-008 custom actions | Allowed; action names must be matched case-insensitively. |
| REQ-ALP-009 setup page deferred | Conflicts with "This must be implemented" (MGMT); ConformU does not check it. |

### `wiki/requirements/focuser-behaviour.md`

| Requirement | Conflict or note |
|---|---|
| REQ-FOC-002 decelerate, `IsMoving` true until stopped | Spec says "Immediately stop". ConformU reads `IsMoving` once right after `Halt` returns and raises an Issue if True. |
| REQ-FOC-005 `IsMoving` true for the whole backlash sequence; overshoot never reported | `IsMoving` part matches FOC. FOC also says `Position` "may transit through the requested position before finally settling", so it does not require hiding the overshoot. |
| REQ-FOC-001 | Consistent. ConformU also needs MaxIncrement <= MaxStep and each move within 60 s by default. |

### `wiki/open-questions/verify-alpaca-ifocuserv4-spec.md`

Answered by this report, except the open points below.

## Open or contradictory in the official sources

- Discovery: handling of trailing bytes and later version characters.
- PUT parameter casing: DEV/MGMT intro versus API 2.2.3.
- ClientID and ClientTransactionID range (0 or 1 minimum); response to invalid values.
- Content-Type: mandatory (API 2.7) versus optional good practice (API 3.2.2).
- `Move`: distance above MaxIncrement; `Move` while moving.
- `Halt`: deceleration.
- Out-of-range `Move`: FOC 1.1.0 versus the general async FAQ wording.
