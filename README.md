# Rush SR GCU firmware releases

This is where Rush SR owners download firmware for the **Gear Control Unit (GCU)**, the box that runs the car's pneumatic sequential paddle shifter. It holds the release downloads, the release notes, and the flashing guide. The firmware source code lives in a separate, private repository.

The current unit is the **GCU Mk3**, the third-generation GCU. The rest of this page is mostly about it.

## Releases

**[Download the latest release](../../releases/latest)**, or pick a version below. Check [which GCU is in your car](#which-gcu-is-in-my-car) first: 5.x is for the GCU Mk3 and 3.x is for the Legacy GCU.

| Version | Released | For | Download | Notes |
|---|---|---|---|---|
| [5.1.4](../../releases/tag/v5.1.4) | December 2026 | GCU Mk3 | [rush_GCU_5.1.4.zip](../../releases/download/v5.1.4/rush_GCU_5.1.4.zip) | [What changed](CHANGELOG.md#514--december-2026) |
| [5.1.3](../../releases/tag/v5.1.3) | December 2026 | GCU Mk3 | [rush_GCU_5.1.3.zip](../../releases/download/v5.1.3/rush_GCU_5.1.3.zip) | [What changed](CHANGELOG.md#513--december-2026) |
| [5.1.2](../../releases/tag/v5.1.2) | November 2026 | GCU Mk3 | [rush_GCU_5.1.2.zip](../../releases/download/v5.1.2/rush_GCU_5.1.2.zip) | [What changed](CHANGELOG.md#512--november-2026) |
| [5.1.1](../../releases/tag/v5.1.1) | November 2026 | Internal development build, not released to owners. Its changes ship in 5.1.2. | | [What changed](CHANGELOG.md#511--november-2026-internal-development-build) |
| [5.1.0](../../releases/tag/v5.1.0) | October 2026 | Internal development build, not released to owners. Its changes ship in 5.1.2. | | [What changed](CHANGELOG.md#510--october-2026-internal-development-build) |
| [5.0.0](../../releases/tag/v5.0.0) | August 2026 | GCU Mk3 | [rush_GCU_5.0.0.zip](../../releases/download/v5.0.0/rush_GCU_5.0.0.zip) | [What changed](CHANGELOG.md#500--august-2026) |
| [3.1.1](../../releases/tag/v3.1.1) | July 2026 | Legacy GCU | [rush_GCU_3.1.1.zip](../../releases/download/v3.1.1/rush_GCU_3.1.1.zip) | [What changed](CHANGELOG.md#311--july-2026) |
| [3.1.0](../../releases/tag/v3.1.0) | March 2026 | Legacy GCU | [rush_GCU_3.1.0.zip](../../releases/download/v3.1.0/rush_GCU_3.1.0.zip) | [What changed](CHANGELOG.md#310--march-2026) |
| [3.0.6](../../releases/tag/v3.0.6) | October 2025 | Legacy GCU | [rush_GCU_3.0.6.zip](../../releases/download/v3.0.6/rush_GCU_3.0.6.zip) | [What changed](CHANGELOG.md#306--october-2025) |
| [3.0.5](../../releases/tag/v3.0.5) | June 2025 | Legacy GCU | [rush_GCU_3.0.5.zip](../../releases/download/v3.0.5/rush_GCU_3.0.5.zip) | [What changed](CHANGELOG.md#305--june-2025) |
| [3.0.4](../../releases/tag/v3.0.4) | June 2025 | Legacy GCU | [rush_GCU_3.0.4.zip](../../releases/download/v3.0.4/rush_GCU_3.0.4.zip) | [What changed](CHANGELOG.md#304--june-2025) |

## Which GCU is in my car?

Rush has shipped two GCU designs. Check which one you have before you flash.

| | **GCU Mk3** | **Legacy GCU** |
|---|---|---|
| **Hardware** | Small flat black box, one multicolor LED | Large grey box, two metal connectors, red, yellow, and green LEDs |
| **Firmware** | **5.x** (`.bin` files) | **3.x** (`.hex` files) |
| **USB port** | USB-C on the piggyback harness (dealer-installed if absent) | USB-B on the unit |

The Legacy GCU works on every Rush SR. GCU Mk3 firmware is published for Gen2 cars (accelerator pedal sensor, no throttle cable).

## The GCU Utility

The GCU Mk3 comes with the **GCU Utility**, a desktop app for macOS and Windows that includes the flasher. It ships in the release download starting with firmware 5.1.2. Connect a laptop to the car over USB and the Utility lets you update firmware, watch live data, pull session logs, and change settings.

![GCU Utility Overview page for a connected car, showing the current gear, tank pressure, and a healthy CAN link, with shortcuts to Update Firmware, Live Data, Sessions, and Settings](docs/images/gcu-utility-overview.png)

*Overview: the connected car, its firmware version, and a quick health summary, with shortcuts to the other pages.*

![GCU Utility Update Firmware page ready to flash 5.1.1 over 5.1.0, with every preflight check reading ok and nothing written yet](docs/images/gcu-utility-update.png)

*Update Firmware: read-only checks run first, and nothing is written until you click Flash.*

![GCU Utility Live Data page showing gear 3 from the gear sensor, engine RPM, speed, tank pressure, front and rear brake pressure, and throttle](docs/images/gcu-utility-live-data.png)

*Live Data: what the GCU sees right now.*

![GCU Utility Logs page with a session on the GCU selected, showing its shift count, one missed shift, and the event with an Export report button](docs/images/gcu-utility-logs.png)

*Logs: copy sessions from the GCU to your laptop and read what happened. The originals stay on the GCU.*

![GCU Utility Settings page listing each setting with its factory, saved, and live values, and buttons to save all changes or restore factory settings](docs/images/gcu-utility-settings.png)

*Settings: try a change temporarily, then save it to the GCU or restore the factory settings.*

## What the GCU Mk3 does

The Legacy GCU fires a valve on a timer and assumes the gear went in. The GCU Mk3 talks to the engine ECU and the AiM dash over CAN and reads its own gear-position sensor, so it knows the gear, the engine RPM, and whether each shift landed.

The **Firmware** column says which release a feature arrives in. Features marked 5.1 or 5.1.1 reach owners in 5.1.2, because those two were internal builds.

### Shifting

| Feature | What it does | Firmware |
|---|---|---|
| Closed-loop shifting | Watches the gear-position sensor and ends each shift when the new gear is confirmed. Every shift is logged as a success or a failure. | 5.0 |
| Throttle cut and blip | Signals the ECU to cut on an upshift or blip on a downshift, timed to when the gear barrel moves. | 5.0 |
| Money-shift protection | Works out the RPM a downshift would land on, and refuses the shift if it would over-rev the engine. The dash shows why. | 5.0 |
| Missed-shift retry | Retries a 1-2 or 2-1 shift that lands in neutral. Needs a working gear-position sensor. | 5.0 |
| Auto-downshift | Optional. Hold the down paddle and the gearbox walks down one gear at a time, as fast as money-shift protection allows. Stops at 2nd, and letting go of the paddle stops it. CAN cars only. | 5.0 |
| Shift lockout at a standstill | At idle, stopped, with the throttle closed, the paddles are refused so a bumped paddle can't put the car in gear. With a working clutch switch, pull the clutch to shift. On any car, hold N and pull a paddle to leave neutral, or pull the paddles three times quickly to turn it off until the next power cycle. Off by default from 5.1.3 (turn on in Settings > Shift lockout at idle), CAN cars only. | 5.1.1 |
| Per-gear shift trims | A separate timing trim for each gear change, so one stubborn shift can be adjusted without touching the rest. | 5.1.2 |

### Air system

| Feature | What it does | Firmware |
|---|---|---|
| Compressor control | Keeps the tank between a cut-in and a cut-out pressure. You can change both. | 5.0 |
| Compressor watchdog | If a refill stops building pressure or the tank sensor reads garbage, shuts the compressor off and keeps it off. The fault is logged and sent to the dash. A power cycle clears it. | 5.1 |
| Compressor wiring setting | A running compressor can pull the gear-position reading low, and the GCU corrects for that by default. If your shift harness runs the compressor ground straight to the battery, set `compressor_gnd_bat` to 1 (`relay_flyback_installed` on 5.1.0-5.1.3) to turn the correction off. It survives firmware updates and Restore Factory Settings. | 5.1 |

### Logging and data

| Feature | What it does | Firmware |
|---|---|---|
| On-board session logging | Writes every shift, refusal, and fault to the GCU's flash memory, stamped with the AiM dash's GPS clock. Logs survive a power cycle, so a whole weekend's history can be pulled in the paddock. | 5.0 |
| Logs page | Imports sessions from the GCU to your laptop, summarizes each one, and opens or exports the full report. Importing never deletes anything from the GCU. | 5.1 |
| Live data | Shows gear, shift state, RPM, tank pressure, and CAN health as they happen. | 5.0 |
| Dash alarms over CAN | Sends the dash a warning for each refused shift (money shift, top gear, lowest gear, low RPM), high tank pressure, stale ECU data, and CAN faults. From 5.1 every active warning shows at once and clears when the cause is gone. 5.1.2 adds a gear-position sensor fault, lost closed-loop shifting, and a count of back-to-back failed shifts. Your AiM config decides which ones show as alarms. | 5.0 |
| Session fuel used | Adds up the ECU's fuel channel into a running total for the session and sends it to the dash. Treat it as a relative figure until it has been calibrated against a fill-up. | 5.1 |
| Brake light | On cars wired for it, switches the brake light from measured brake pressure. If the pressure signal is lost, the light stays on. | 5.0 |

The [owner's manual GCU Mk3 page](https://manual.rush.sr/maintenance/electronics-and-wiring/gcu/gen3) has the full detail: settings, LED codes, dash channels, and how to read a log.

## Get the firmware

Download a release from the [list above](#releases). Each release zip contains the firmware for the matching unit and the app to flash it:

- **GCU Mk3 (5.x):** `release_CAN_feather-X.X.X.bin`
- **Legacy GCU (3.x):** `release_CAN-X.X.X.hex` or `release_KLine-X.X.X.hex`

## Flash it

- **GCU Mk3:** follow [Flashing firmware](https://manual.rush.sr/maintenance/electronics-and-wiring/gcu/gen3#flashing-firmware) on the manual's [GCU Mk3 page](https://manual.rush.sr/maintenance/electronics-and-wiring/gcu/gen3). You need a laptop, a USB-C cable to the harness piggyback, and the car powered on.
- **Legacy GCU:** follow [`docs/flashing.md`](docs/flashing.md). You need a USB-B cable and the GCU Flasher app.

## Version history

[`CHANGELOG.md`](CHANGELOG.md) is the source of truth for what changed in each release. Versions 3.0.3 and earlier are not published here. Contact Rush Auto Works if you need one.

---

*Maintained by Rush Auto Works. The [owner's manual GCU pages](https://manual.rush.sr/maintenance/electronics-and-wiring/gcu/README) mirror this repo's releases.*
