<!-- Raw research source. Produced 2026-12-23 by a research sub-agent (claude-code/claude-sonnet-5-6) for this project. Analysed: github.com/indilib/indi @ f6aac5adba4efa934291dbcd5b86bb5af32c519f (includes bundled cpp-httplib 0.29.0 and nlohmann json 3.10.5). Immutable: do not edit; supersede with a new dated report. -->

# INDI `indi_alpaca_focuser`: what it requires from an Alpaca server

Method: source reading only. Nothing was built or run. No URL was blocked (github.com and api.github.com were reachable; indilib.org and docs.indilib.org were not tried). `indi-3rdparty` was not cloned because the driver and everything it uses are in `indi`. "Inferred" marks conclusions not directly visible in code.

File shorthand (paths in `indilib/indi`):

| Short | Path |
|---|---|
| `drv.cpp`, `drv.h` | `drivers/focuser/indi_alpaca_focuser.cpp`, `.h` |
| `tcp.cpp` | `libs/indibase/connectionplugins/connectiontcp.cpp` |
| `dd.cpp` | `libs/indibase/defaultdevice.cpp` |
| `foc.cpp`, `fi.cpp` | `libs/indibase/indifocuser.cpp`, `indifocuserinterface.cpp` |
| `httplib.h`, `json.hpp` | `libs/httplib/httplib.h`, `libs/indijson.hpp` |

## Most consequential findings

1. The driver opens a raw TCP connection to host:port before any HTTP and keeps it open, idle, while HTTP runs on other connections (`tcp.cpp:182-200, 231-235`). Disconnect does not close it (`drv.cpp:184-196`).
2. Every HTTP request uses a new TCP connection with `Connection: close` (`httplib.h:1990, 12850ff, 13667-13675`).
3. GET requests carry no parameters at all, so no `ClientID` or `ClientTransactionID` (`drv.cpp:470-474`).
4. No discovery. Host and port are entered by hand (default `alpaca.local:32323`); device number is fixed at 0 (`drv.cpp:49-50`, `drv.h:77`).
5. `/temperature` is polled every 500 ms even if it always fails, logging a warning each time (`drv.cpp:330`, `500-501`).
6. Wrong JSON types in `Value` raise exceptions that the driver does not catch (`drv.cpp:148-168, 207-259, 333, 404, 421`).
7. A lost or erroring server during a move leaves the position property Busy with no recovery; after Halt the position is not re-read (`drv.cpp:303-321, 355-384, 390-422`).

## 1. Location, version, maturity

| Item | Finding |
|---|---|
| Location | `drivers/focuser/indi_alpaca_focuser.cpp/.h`, in core `indi`. Build: `drivers/focuser/CMakeLists.txt:415-421`. Catalog: `drivers.xml:487-490` ("Alpaca Focuser") |
| Driver version | 1.0 (`drv.cpp:30`) |
| Not to be confused with | `drivers/alpaca/` is the opposite direction (`indi_alpaca_server`, exposes INDI devices as Alpaca), including its own discovery code |
| Added | commit `f575bc37c`, 2026-03-08 (PR #2338, Gord Tulloch) |
| First tag containing it | `v2.2.0` (tag commit dated 2026-03-31). In that tag the target links only `indidriver`; the httplib link was added by `fd95c3d74` (PR #2354, "Compilation otherwise fails"), first tagged `v2.2.1` (2026-04-23) |
| Later driver changes | `2958e2d70` (2026-05-03, in `v2.2.2`): TCP connection setup rewritten, formatting. `92b9c1a23` (2026-06-28, PR #2430, in `v2.2.4`): TempComp support |
| Latest tag seen | `v2.2.6.1` |
| Maturity | Three commits touch the driver. The repo README calls Alpaca interoperability "preliminary" (`README.md:227`) and does not list the focuser among the drivers (`README.md:235ff`). No driver-specific test found in `test/drivers/` |
| GitHub issues (searched "alpaca", 2026-12-23) | No open issue found about this driver (the one open hit is PR #2489, unrelated). Closed #2384 (no Main Control tab for the focuser; a maintainer could not reproduce; closed 2026-06-29). Closed PR #2561 is titled "Alpaca Telescope: configure device number"; the focuser still has no such setting at the analysed commit |

Which INDI version a given Linux distribution ships was not checked.

## 2. Finding the server

| Topic | Behaviour | Evidence |
|---|---|---|
| Discovery (UDP 32227) | Not used. The driver links only `indidriver` and httplib and contains no discovery or management calls | `CMakeLists.txt:420`, `drv.cpp` |
| Host / port | Manual, via INDI's generic TCP connection property; defaults `alpaca.local`, `32323`; saved to driver config after a successful connect | `drv.cpp:49-50`, `tcp.cpp:319-320, 394-411` |
| Device number | Hard-coded 0; no property to change it | `drv.h:77`, `drv.cpp:470, 519` |
| Name resolution | The raw pre-connect uses `gethostbyname`, IPv4 socket only, first address. httplib then resolves again with `getaddrinfo` (`AF_UNSPEC`) on every request | `tcp.cpp:158-171`, `httplib.h:5728-5802` |
| `alpaca.local` | Works only if the system resolver can resolve it (mDNS or hosts file). Inferred | |
| Link-local / multiple interfaces | No interface selection or binding by the driver; the kernel routing table decides. An IPv6 address would fail at the IPv4-only pre-connect (inferred) | `tcp.cpp:167-182` |
| "LAN Search" option | Off by default. If on and the connect fails for an IPv4 literal, scans hosts .1-.254 of each local interface's /24. This driver's handshake reads the host from the unchanged property, so it keeps contacting the original host during the scan (inferred) | `tcp.cpp:67-71, 248-310`, `drv.cpp:111-114` |

## 3. Request sequence

All paths are under `/api/v1/focuser/0`. `N` is a counter incremented per PUT only; `ClientID` is always 1 (`drv.h:78-79`, `drv.cpp:521-526`).

### Connect (`tcp.cpp:208-235`, `drv.cpp:106-181, 198-261`)

| # | Request | Body | If it fails |
|---|---|---|---|
| 0 | TCP connect only, no data, left open | | Connect fails |
| 1 | `GET /connected` | | Connect fails. The value is not inspected |
| 2 | `PUT /connected` | `Connected=true&ClientID=1&ClientTransactionID=N` | Connect fails |
| 3 | `GET /description` | | ignored |
| 4 | `GET /driverinfo` | | ignored |
| 5 | `GET /driverversion` | | ignored |
| 6 | `GET /interfaceversion` | | ignored |
| 7 | `GET /maxstep` | | ignored |
| 8 | `GET /position` | | ignored |
| 9 | `GET /temperature` | | ignored |
| 10 | `GET /absolute` | | ignored (only logged) |
| 11 | `GET /tempcompavailable` | | ignored |
| 12 | `GET /tempcomp` | | only sent if 11 returned true |

No further requests are made between the handshake and the first poll.

### Polling (`drv.cpp:323-388`)

Default period 500 ms (`drv.cpp:74`); user-adjustable through INDI's polling property, saved value reloaded (`dd.cpp:1029`). The timer is single-shot and restarted after the requests return (`drv.cpp:387`), so the real interval is 500 ms plus request time.

| State | Requests per tick, in order |
|---|---|
| Idle | `GET /temperature`; `GET /tempcomp` only if available |
| After a Move by this driver | the above, then `GET /ismoving`, then `GET /position` |

Position and IsMoving are **not** polled when idle, so motion caused by another client or by the device itself is not reflected until this driver moves again.

### Commands

| Action | Request | Body | Evidence |
|---|---|---|---|
| Move | `PUT /move` | `Position=<n>&ClientID=1&ClientTransactionID=N` | `drv.cpp:263-301` |
| Abort | `PUT /halt` | `ClientID=1&ClientTransactionID=N` | `drv.cpp:303-321` |
| TempComp switch (only if available) | `PUT /tempcomp` | `TempComp=true` or `false`, then `&ClientID=1&ClientTransactionID=N` | `drv.cpp:424-452` |
| Disconnect | `PUT /connected` | `Connected=false&ClientID=1&ClientTransactionID=N`; result ignored, disconnect always succeeds | `drv.cpp:184-196` |

The raw socket from step 0 is closed only by the next connect attempt (`tcp.cpp:149-150`) or process exit, because the driver's `Disconnect()` does not call the base class or `TCP::Disconnect()` (`drv.cpp:184-196`, `tcp.cpp:339-348`). The driver never reads or writes it, so it does not depend on the server keeping it open after the handshake (inferred).

## 4. Members used

| Used | Never called |
|---|---|
| `connected` (GET, PUT), `description`, `driverinfo`, `driverversion`, `interfaceversion`, `maxstep`, `position`, `temperature`, `absolute`, `tempcompavailable`, `tempcomp` (conditional), `ismoving`, `move`, `halt` | `name`, `maxincrement`, `stepsize`, `supportedactions`, `action`, `commandblind`, `commandbool`, `commandstring`, `connect`, `disconnect`, `connecting`, `devicestate`, all `/management/*`, `/setup` |

- Uses the classic `Connected` property only.
- `InterfaceVersion` is read and displayed, never compared (`drv.cpp:164-168`).
- `Absolute` false only produces a log warning; the driver still moves absolutely (`drv.cpp:232-243`).

## 5. Request format

| Aspect | Behaviour | Evidence |
|---|---|---|
| Parameter casing | Exactly `Connected`, `Position`, `TempComp`, `ClientID`, `ClientTransactionID`; booleans lowercase `true`/`false` | `drv.cpp:139, 276, 437, 524-525` |
| GET | No query string | `drv.cpp:470-474` |
| PUT | Form body; `Content-Type: application/x-www-form-urlencoded`; `Content-Length` | `drv.cpp:530`, `httplib.h:12850ff` |
| Protocol | HTTP/1.1 (cpp-httplib 0.29.0 in the bundled build; `INDI_SYSTEM_HTTPLIB` can substitute a distro version, default off, `CMakeLists.txt:117, 205-215`) | |
| Other headers | `Host: host:port` (port omitted when 80), `Accept: */*`, `Accept-Encoding` (value depends on build flags, may be empty), `User-Agent: cpp-httplib/0.29.0`, `Connection: close`. No `Expect` from the client | `httplib.h:10561-10576, 12850ff, 13667-13675` |
| Connections | New TCP connection per request (keep-alive off by default, not enabled) | `httplib.h:1990, 12682ff` |
| Concurrency | Requests are sequential and blocking. The only concurrent connection is the idle raw socket | `drv.cpp`, `tcp.cpp:231-235` |
| Timeouts | connect 5 s, read 10 s (per socket read), write 5 s (library default) | `drv.cpp:125-126`, `httplib.h:90` |
| Retries | None | `drv.cpp:465-572` |

Inferred consequence: a server must be able to accept a second TCP connection while the first one stays open and silent; one that serves a single connection at a time would not answer request 1.

## 6. Response parsing

| Check | Behaviour | Evidence |
|---|---|---|
| Status line | Must match `HTTP/1.0` or `HTTP/1.1`, 3-digit code, CRLF | `httplib.h:12644-12652` |
| Framing | Chunked, `Content-Length`, or else read until the server closes. With neither length nor close, the read times out (inferred from the last) | `httplib.h:7080-7112, 6935-6965` |
| HTTP status | Anything but 200 is failure; body ignored; redirects not followed | `drv.cpp:482-486, 538-542`, `httplib.h:1991` |
| Response Content-Type | Not checked | `drv.cpp:488-490` |
| Body | Must parse as JSON, else failure (caught) | `drv.cpp:488-511` |
| `ErrorNumber` | Checked on every GET and PUT if present. Non-zero means failure, with a warning containing `ErrorMessage`. Absent means success | `drv.cpp:493-503, 549-559` |
| `Value` | Used only if present; absent is silently skipped | `drv.cpp:146` etc. |
| `ClientTransactionID`, `ServerTransactionID` | Ignored | `drv.cpp` |
| Extra fields | Ignored | `drv.cpp` |

Types expected in `Value`:

| Members | Accepted | Otherwise |
|---|---|---|
| `description`, `driverinfo`, `driverversion` | JSON string | exception |
| `interfaceversion`, `maxstep`, `position` | any JSON number (floats are truncated); boolean, string, null rejected | exception |
| `temperature` | any JSON number | exception |
| `absolute`, `tempcompavailable`, `tempcomp`, `ismoving` | JSON `true`/`false` only (0/1 rejected) | exception |

(`json.hpp:4305-4360`.) The `get<>` calls on `Value` are outside any `try`, so a type error propagates out of the handshake or timer. That this terminates the driver process is inferred; I found no handler above it but did not trace every caller. A wrong type in `ErrorNumber` or `ErrorMessage` is inside the `try` and only fails the request.

## 7. Specific scenarios

| Scenario | Client behaviour |
|---|---|
| Temperature not implemented (HTTP 200, `ErrorNumber` 0x400) | Connect still succeeds. A "Temperature" property is shown regardless, at 0, state Idle (`drv.cpp:86`). `GET /temperature` repeats every tick for the whole session and each failure logs a warning (`drv.cpp:330, 501`). No back-off or disable |
| TempCompAvailable false | No TempComp switch; `tempcomp` is never read or written (`drv.cpp:88, 249-251, 341`) |
| StepSize not implemented | Irrelevant; never requested |
| MaxStep | Stored in INDI "Max. Position" and used to reject larger targets before sending (`drv.cpp:203-210, 266-271`). The absolute-position property's own limits are not updated by the driver: they stay 0..100000 unless INDI's FOCUS_MAX is set or loaded from saved config (`fi.cpp:53, 209-233`). So targets above 100000 are rejected by the base class even if MaxStep is larger (`fi.cpp:303-309`) |
| MaxStep outside 1000..1e6 | These are the declared limits of the Max. Position property (`fi.cpp:67`); the driver's `setValue` applies no check. Client UI effect not determined |
| MaxStep edited by the user | Changes only the local limit; nothing is sent (`fi.cpp:209-214`) |
| MaxIncrement | Never read. A move up to the full range can be sent; a server limit below that yields an error and the property goes Alert |
| Absolute true | Logged; nothing else changes |
| Move accepted | Property Busy until a later `ismoving` is false, then `position` is read and state set OK (`drv.cpp:298-300, 355-374`). If `ismoving` is false right after `move` while motion has not started, completion is declared early (inferred) |
| Move out of range (server error) | Request treated as failed; property Alert; `ErrorMessage` logged (`drv.cpp:278-282, 544-559`) |
| Move while moving | No client-side guard; sends another `move` |
| Halt | On success: `m_Moving` cleared, property set Idle, **position not re-read** (`drv.cpp:309-320`), and idle polling does not read it, so the displayed position stays at the last polled value until the next move completes. On failure the abort is marked Alert (`fi.cpp:467-486`) |
| Server unreachable mid-session | Driver stays "Connected". Each temperature poll logs errors. If moving, a failed `ismoving` counts as "stopped" and a failed `position` returns -1, so polling of the move ends and the property stays Busy (`drv.cpp:355-374, 394-397, 411-414`). One transient failure is enough. Blocking calls can stall the driver up to the timeouts |
| Server reboot | Driver never re-sends `Connected=true` and never checks `connected` again. If the server then answers NotConnected, commands and reads fail until the user disconnects and reconnects (inferred from the request list). No automatic reconnect |

## 8. INDI features without an Alpaca counterpart

Declared capabilities are only absolute move and abort (`drv.cpp:31`). Sync, reverse, backlash, variable speed and relative move are therefore not offered (`fi.cpp:92-124`); nothing is emulated and nothing is sent. INDI presets and joystick mapping come from the base class (`foc.cpp:49-67, 103-124`); presets call the same Move path.

## 9. Vendor endpoints and extra SupportedActions

The driver builds only the fixed paths listed in section 3 and never requests `supportedactions` or `action`. Extra `/x/` endpoints and extra actions cannot affect it.

## 10. Bugs and deviations a server has to live with

| Client behaviour | Note |
|---|---|
| No `ClientID`/`ClientTransactionID` on GET | A server requiring them would break it |
| Idle extra TCP connection, never closed on disconnect | See finding 1 and section 3 |
| Fixed device number 0 | Other numbers are unreachable |
| Temperature polled despite "not implemented" | Continuous warnings |
| Temperature property shown even without a sensor | Shows 0 |
| `connected` value from the first GET ignored | Only success matters; it must succeed before `PUT connected` |
| Type errors in `Value` uncaught | Server types must be exact as in section 6 |
| Position stale after Halt; Busy stuck after a failed poll | Client bugs |
| Absolute-position limits not updated from MaxStep | Client bug |
| `m_Moving` and `m_TempCompAvailable` are not reset on reconnect | `drv.cpp:184-196`, `drv.h:71, 83` |

## Relevance to the current wiki

| Page / claim | Effect of this source |
|---|---|
| Open question `indi-alpaca-focuser-requirements`: endpoints, discovery, parameter style, error handling, tolerance of `/x/` | Answered from source (sections 2-9). Testing against firmware remains |
| Protocol page: UDP discovery, management API, `/setup` | Neither confirmed nor contradicted as spec; this client uses none of them |
| Protocol page: "GET requests carry parameters in the query string" | This client sends none on GET |
| Protocol page: PUT parameters form-encoded; `ErrorNumber` with HTTP 200; HTTP 400 for malformed | Consistent: client sends form bodies, reads `ErrorNumber` only on status 200 |
| Protocol page: client may send `ClientTransactionID`, server echoes it | Consistent ("may"); echo is not checked |
| IFocuserV4 page: `Connect`/`Disconnect`/`Connecting`/`DeviceState` | Not used by this client; `Connected` is required |
| REQ-ALP-001 "device number is configurable" | This client only reaches number 0 |
| REQ-ALP-001 `TempCompAvailable` false | No TempComp traffic. Missing temperature causes repeating warnings |
| REQ-ALP-003 acceptance (connect, position, moves, halt, disconnect) | All are implemented by the client, with the caveat that position is not refreshed after halt |
| REQ-ALP-004 discovery | Does not help INDI; its acceptance names only N.I.N.A./ConformU |
| REQ-ALP-006 NotConnected while disconnected | `GET /connected` must work while disconnected (it is a connection member); all other calls follow `PUT connected` |
| REQ-ALP-007 MaxIncrement rejection | Client never reads MaxIncrement |
| REQ-ALP-008 custom actions | No effect on this client |
| REQ-NET-004 default `169.254.42.1` | The user must enter this address; the default `alpaca.local` will not reach it unless that name resolves |
| REQ-NET-006 mDNS (deferred) | The client's default host name depends on name resolution |

## Not determinable from this source

- Behaviour of INDI front ends (KStars/Ekos, etc.): UI limits, whether they load saved config on connect, how they show a stuck Busy state.
- Actual process behaviour on an uncaught JSON exception (not run).
- Versions packaged by distributions.
- Behaviour with a non-bundled (system) httplib version.
