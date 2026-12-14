# BC250_Power_Management_Module

**A power management and hardware telemetry module for the AMD BC-250, specifically designed to integrate with [NexGen3D's DIY Steam Machine — REDUX Edition](https://www.printables.com/model/1649679-nexgen3d-diy-steam-machine-redux-edition).**

Built around the Waveshare ESP32-S3-LCD-1.28-B, the module complements the REDUX enclosure with an integrated circular status display, illuminated power button, custom ATX power interface and headless Linux power control. It is an add-on to NexGen3D's enclosure project, not a standalone replacement for it.

[![BC250 power control](https://github.com/matteorossini997-lab/BC250_Power_Management_Module/actions/workflows/bc250-tests.yml/badge.svg)](https://github.com/matteorossini997-lab/BC250_Power_Management_Module/actions/workflows/bc250-tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

The BC-250 Power Management Module started as a fork of [Scarab Monitor (dragoncraft87/PC-Monitor)](https://github.com/dragoncraft87/PC-Monitor), a Windows-oriented hardware monitor for four round LCDs. The goal of this project was to adapt that design to a compact, single-display device for a Linux PC, and then extend it into an independent power and monitoring interface for an AMD BC-250 system.

## Prototype in action

<p align="center">
  <a href="docs/media/final-pre-assembly-test.mp4"><img src="docs/media/final-pre-assembly-test.gif" width="300" alt="Animated demonstration of the BC-250 module integrated into NexGen3D's REDUX enclosure"></a>
</p>

<p align="center"><em>Final pre-assembly bench test — 22-second silent animation.</em><br><a href="docs/media/final-pre-assembly-test.mp4">Watch the MP4 video</a> · <a href="docs/media/README.md">Test details</a></p>

The current implementation combines embedded C firmware, a Python Linux agent, a hardware-aware power state machine, systemd lifecycle integration and an optional authenticated web interface. Telemetry is collected on the host and rendered locally on the ESP32 rather than streaming display frames from the PC.

> **Project status:** software implemented, host tests and ESP-IDF firmware builds passing in CI. A final pre-assembly prototype demonstration has been recorded; complete electrical and power-state validation remains necessary. Native suspend/resume is not qualified on this hardware. Read the [BC-250 setup and safety guide](docs/BC250_POWER.md) before wiring or flashing.

## What this fork adds

| Area | Work implemented in this project |
| --- | --- |
| Linux telemetry | Python hardware collector using psutil, AMD GPU detection and nvtop, with optional NVIDIA NVML support. |
| Single-display firmware | Adaptation to the Waveshare ESP32-S3-LCD-1.28-B, including Quad PSRAM, GC9A01 display configuration and CH343 UART transport. |
| Embedded UI | Unified concentric-ring and split-ring layouts, configurable colors, GPU power telemetry and temperature alerts. |
| Firmware reliability | Changes addressing USB CDC boot/reset issues, LVGL synchronization, mutex timeouts and SPI DMA tearing. |
| Headless operation | A dedicated serial agent with handshake, reconnect handling, a persistent device path and systemd boot/restart integration. |
| Power management | A fail-safe state machine coordinating ATX power, the BC-250 power-button interface and Linux lifecycle events. |
| LAN control | Optional ESP32-hosted HTTPS interface and bearer-token authenticated API, independent of the host PC being online. |
| Lifecycle visualization | Animated shutdown, confirmed-OFF countdown, LCD blanking and a sleep/wake overlay. |
| Verification | Native C and Python regression tests, pseudo-terminal integration tests, real LVGL host rendering tests and ESP-IDF build matrix in GitHub Actions. |

The original Scarab Monitor firmware, protocol, Windows client and associated assets form the upstream foundation. The focus of this fork is Linux, single-display hardware and the BC-250 integration.

## Architecture

```mermaid
flowchart TD
    subgraph Linux["Linux host · AMD BC-250"]
        Sensors["psutil / nvtop / NVML"]
        Hooks["systemd lifecycle hooks"]
        Agent["Python telemetry and power agent"]
        Sensors --> Agent
        Hooks <--> Agent
    end

    subgraph ESP["Waveshare ESP32-S3 · standby powered"]
        Serial["Serial protocol"]
        FSM["Power state machine"]
        UI["LVGL resource and power display"]
        API["Optional LAN HTTPS API"]
        Serial <--> FSM
        Serial --> UI
        FSM --> UI
        API --> FSM
    end

    Agent <-->|"USB / CH343 UART"| Serial
    Browser["Browser / LAN API client"] --> API
    Button["Physical button"] --> FSM
    FSM <-->|"Power requests / STATE feedback"| Interface["BC-250 / ATX interface PCB"]
```

The Linux agent owns the serial connection and sends both telemetry and lifecycle events. The ESP32 owns the display and power-state policy. The UI observes that policy; it does not issue ATX commands. Standby power allows the microcontroller to remain operational even when the main ATX rails and Linux host are off.

## Linux hardware monitoring

The collector in [linux_client/pc_monitor.py](linux_client/pc_monitor.py) provides:

- CPU utilization and temperature, RAM usage, and network throughput through psutil.
- AMD GPU utilization, temperature, memory and power through `nvtop -s`, cached for one second.
- Optional NVIDIA GPU telemetry through NVML.
- Configurable display layout and theme colors sent to the ESP32 at startup.

Available sensors depend on the kernel, drivers and GPU tools. Missing readings are not guaranteed to be available; the current collector also uses fixed LAN/link-speed labels rather than automatic link detection.

For the BC-250/headless configuration, [power_agent.py](linux_client/power_agent.py) reuses the collector, performs the Scarab handshake and handles serial reconnection and lifecycle notifications. It can run without a graphical desktop or user login.

### Communication protocol

Newline-terminated ASCII over USB serial (115200 baud, 8N1), retaining the original Scarab handshake:

```text
Host   -> ESP32: WHO_ARE_YOU?
ESP32  -> Host:  SCARAB_CLIENT_OK
```

Example telemetry frame (illustrative values):

```text
CPU:45,CPUT:62.5,GPU:30,GPUT:55.0,VRAM:4.2/12.0,RAM:16.5/32.0,PWR:35.0,NET:LAN,SPEED:1000 Mbps,DOWN:125.5,UP:10.2
```

The existing protocol is extended with UI configuration and power commands, lifecycle notifications, acknowledgements and status reporting.

## Embedded firmware and display

The firmware uses **ESP-IDF 5.4.3, C, FreeRTOS and LVGL 9.3**. The target is a 240 × 240 circular display, with rendering performed on the ESP32.

Two resource-monitoring layouts are implemented:

- **Unified:** concentric rings for CPU, GPU, RAM and network information.
- **Split ring:** CPU, GPU and RAM segments with temperature-based alerts and configurable theme colors.

The power overlay adds a shutdown animation, an OFF countdown, an animated sleep indicator and startup/wake feedback. Only after confirmed OFF has lasted ten seconds does the controller blank the LCD and backlight. The ESP32 remains running from standby power, and missing telemetry alone never triggers this behavior.

## BC-250 power controller

The controller was developed to make a BC-250 system manageable through a physical button and a local network interface while coordinating with the operating system.

| Input or event | Implemented behavior |
| --- | --- |
| Short press while confirmed OFF | Enable ATX power; conditionally pulse the BC-250 power button. |
| Short press while running | Request a clean Linux shutdown. |
| Physical button held for five seconds | Force power-off only when the latch is known ON; data loss is possible. |
| Linux poweroff/halt | Wait for final OS confirmation and stable LOW STATE before releasing ATX. |
| Linux reboot | Keep ATX enabled. |
| Suspend / wake | Preserve ATX and require corroborated sleep state before a hardware wake pulse. Hardware support is not yet validated. |
| Communication failure or ambiguous state | Avoid automatic ATX cuts and contradictory toggle requests. |

The ATX latch is toggle-controlled and has no direct readback in the current hardware interface. Firmware therefore starts in an unknown state after reset and does not assume that a missing host or LOW STATE signal means that power is off. This is a deliberate safety constraint, not a fully solved hardware-feedback problem.

The implementation includes debounce, duplicate-command suppression, bounded acknowledgements and explicit handling of failed or pending operations.

### Linux lifecycle integration

- A systemd service starts the agent at boot, with restart attempts every three seconds after unexpected exits.
- A local Unix socket carries lifecycle notifications; the agent does not expose a TCP service.
- A system-sleep hook reports suspend/resume events.
- A small native C shutdown notifier sends the final poweroff confirmation without depending on Python or the main agent during late shutdown.

### Local web interface

When explicitly enabled, the ESP32 provides an HTTPS web UI and API for status, start, clean shutdown, sleep and wake. Requests are authenticated with a locally generated bearer token and TLS certificate; power-changing operations are POST requests.

Wi-Fi is disabled by default. There is no unauthenticated HTTP fallback, cloud dependency or remote forced-off endpoint. Credentials and private keys are generated locally and must not be committed or distributed in firmware binaries.

See [BC-250 power documentation](docs/BC250_POWER.md) for API usage, wiring requirements, state recovery and installation.

### Local configuration and placeholders

The repository does not require publishing your personal network settings or credentials. Replace the placeholders below with values from your own installation **locally**, before running setup commands or enabling the controller.

| Placeholder / setting | Replace with |
| --- | --- |
| `REPLACE_WITH_ESP32_LAN_IP` | The private IPv4 address reserved for your ESP32 on your own LAN. |
| `BC250_WIFI_SSID` | Your actual Wi-Fi network name, entered locally in ESP-IDF menuconfig. |
| `BC250_WIFI_PASSWORD` | Your actual Wi-Fi password, entered locally in ESP-IDF menuconfig. |
| `BC250_API_TOKEN` | The randomly generated token from `local/api-token`; do not use a fixed example token. |
| `REPLACE_WITH_DEVICE_ID` | Your actual serial device identifier under `/dev/serial/by-id/`. |
| `<LOCAL_VERIFICATION_DIR>` | Your own local verification/log directory, if reproducing the historical test procedures. |

Generate a new TLS certificate, private key and random token for your installation using [the setup guide](docs/BC250_POWER.md). Do not commit generated `sdkconfig`, the `local/` directory, private keys, tokens, passwords or firmware binaries containing credentials. The GitHub Actions workflow uses synthetic network settings for compilation tests only; they are not deployment credentials.


<!-- BC250-PCB-START -->
## Custom BC-250 power interface

A dedicated **60 × 40 mm** power interface coordinates ATX standby power, ESP32 control signals and the BC-250 power button. The circuit uses a fused standby input, Schmitt-trigger conditioning, a 74HC74 latch, a 2N7000 PS_ON# output and optocouplers.

### Electrical schematic

[![BC-250 electrical schematic — English, vector overview](hardware/pcb/images/schematic-en.svg)](hardware/pcb/images/schematic-en.svg)

*Click the schematic for the full-resolution SVG. The eight functional blocks use English headings and retain the original KiCad component references, pin numbers and net labels.*

[Detailed schematic notes](hardware/pcb/SCHEMATIC.md)

### Component render

![BC-250 isometric component render](hardware/pcb/images/render.svg)

*Illustrative isometric view based on the KiCad footprint positions. Component body shapes are approximate; this is not a photograph or a native KiCad 3D export.*

See the [hardware section](hardware/pcb/README.md) and [BC-250 setup and safety guide](docs/BC250_POWER.md). Physical hardware validation remains required.
<!-- BC250-PCB-END -->

## Mechanical integration and 3D-printable enclosure

The power-management module was specifically developed to integrate into NexGen3D's REDUX enclosure. The modified front case and faceplate are mechanical adaptations of the [original DIY Steam Machine — REDUX Edition](https://www.printables.com/model/1649679-nexgen3d-diy-steam-machine-redux-edition), which remains the reference for the rest of the enclosure. The design accommodates the circular Waveshare display and a separate illuminated power button.

Two modified STEP exports (front case and faceplate) are documented in the [mechanical integration section](hardware/enclosure/README.md).

**Special thanks to NexGen3D (NexGen-3D-Printing)** for the original enclosure design: [DIY Steam Machine — REDUX Edition on Printables](https://www.printables.com/model/1649679-nexgen3d-diy-steam-machine-redux-edition).

## Final pre-assembly bench test

The physical prototype has been demonstrated on the bench before final installation, with resource telemetry visible on the circular display and the illuminated power button fitted to the front panel. See the [test recording section](docs/media/README.md).

<!-- bench-preview-start -->
The full recording is available as [MP4](docs/media/final-pre-assembly-test.mp4). The looping preview is displayed at the top of this README under [Prototype in action](#prototype-in-action).
<!-- bench-preview-end -->

This recording is a prototype demonstration, not full electrical qualification.

## Hardware target

| Component | Current configuration |
| --- | --- |
| Board | [Waveshare ESP32-S3-LCD-1.28-B](https://www.waveshare.com/product/esp32-s3-lcd-1.28-b.htm) — CNC metal enclosure |
| MCU | ESP32-S3R2, 2 MB Quad PSRAM |
| Flash | 16 MB |
| Display | Integrated GC9A01, 240 × 240 |
| Host transport | CH343 USB-to-UART bridge |
| Power interface | External BC-250 / ATX interface PCB; see the hardware section |
| Host | AMD BC-250 running Linux with systemd |

The exact display module used is the **Waveshare ESP32-S3-LCD-1.28-B**, the metal-case variant of the ESP32-S3-LCD-1.28. See the [official product page](https://www.waveshare.com/product/esp32-s3-lcd-1.28-b.htm) and [Waveshare documentation](https://docs.waveshare.com/ESP32-S3-LCD-1.28) for pinout, specifications and board resources.

**Do not use the upstream four-display DevKit wiring for this configuration.** The current defaults target the Waveshare board, including its UART bridge and power-control GPIOs. Consult the dedicated guide and verify voltage levels, standby supply and signal behavior before connecting an external power interface.

## Getting started

### 1. Inspect Linux telemetry without hardware

Clone the project and create a Python environment:

```bash
git clone https://github.com/matteorossini997-lab/BC250_Power_Management_Module.git
cd BC250_Power_Management_Module
python3 -m venv .venv
source .venv/bin/activate
pip install -r linux_client/requirements.txt
python linux_client/pc_monitor.py --test
```

Install `nvtop` using your distribution's package manager for AMD GPU telemetry. Test mode prints metrics without opening a serial port.

### 2. Build the ESP32 firmware

With ESP-IDF 5.4.3 and the ESP32-S3 toolchain installed and activated:

```bash
idf.py -DIDF_TARGET=esp32s3 build
```

Before flashing, check the board variant, PSRAM settings, power GPIO mapping and UART configuration in `sdkconfig.defaults` and `idf.py menuconfig`. Follow the [BC-250 guide](docs/BC250_POWER.md) for the actual flashing and setup procedure.

### 3. Deploy the Linux agent

For the supported headless deployment, use the systemd installation and stable `/dev/serial/by-id/...` device path described in the [setup guide](docs/BC250_POWER.md). Only one process should own the serial connection. The legacy telemetry-only script uses a fixed `/dev/ttyACM0` path and is not the recommended BC-250 production entry point.

The agent also offers a `--dry-run` option for rejecting OS power requests. This does **not** disable physical GPIO actions on a connected ESP32.

## Testing and verification

The power-control extension was developed using RED → GREEN regression checkpoints, including tests for contradictory STATE feedback, premature wake requests, the five-second physical-button threshold and the ten-second display-OFF deadline.

| Verification | Recorded result |
| --- | --- |
| Native power FSM | 17 scenarios passed |
| Native security / ACK parser | Passed |
| Display policy | 5 scenarios passed |
| Linux agent, lifecycle hooks and autostart | 31 Python tests passed at the autostart checkpoint |
| Real LVGL 9.3 host rendering | Passed |
| ESP-IDF 5.4.3 firmware, Wi-Fi disabled | CI build passed |
| ESP-IDF 5.4.3 firmware, HTTPS enabled | CI build passed |

The [verified GitHub Actions run](https://github.com/matteorossini997-lab/BC250_Power_Management_Module/actions/runs/39394819418) passed all four jobs at commit [29c3a23](https://github.com/matteorossini997-lab/BC250_Power_Management_Module/commit/29c3a234551701281150bd94222847c7b642dc90). The evidence documents below preserve the earlier local test checkpoints, before remote CI and firmware builds were verified.

Run the host tests from the repository root:

```bash
python -m pip install pyserial
python -m unittest discover -s tests -v

cc -std=c11 -Wall -Wextra -Werror -Imain/power \
  tests/test_power_fsm.c main/power/power_fsm.c -o /tmp/bc250-tests
/tmp/bc250-tests
```

Tests do not execute real system shutdowns or operate physical power GPIOs.

### Remaining hardware validation

Passing software tests and target compilation do not establish that the real power circuit is safe to operate. Physical validation remains necessary for TPMS1 STATE voltage and timing, latch synchronization after reset, actual ATX and button pulse behavior, USB availability during shutdown, display/backlight control and native BC-250 suspend/resume. Community reports indicate that native suspend may not wake correctly; a software pseudo-sleep alternative is not implemented here.

## Repository layout

```text
main/
  drivers/          Serial communication
  screens/          Unified and split-ring resource displays
  power/            Power FSM, hardware controller, security and HTTPS
  ui/               Power overlays, screensavers and UI management
  storage/          Persistent settings and assets
linux_client/
  pc_monitor.py     Linux hardware collector and legacy telemetry client
  power_agent.py    Headless telemetry and power bridge
  power_event.py    Lifecycle event forwarding
  power_protocol.py Serial power protocol
  systemd/          Service, sleep hook and native final-shutdown notifier
tests/              C/Python regression and LVGL rendering tests
tools/              Local TLS and token generation
docs/               Setup, hardware research and verification evidence
PCMonitorClient/    Upstream Windows C# / .NET Framework client
.github/workflows/  Automated tests and firmware build matrix
```

## Documentation

- [BC-250 setup, operation and electrical safety](docs/BC250_POWER.md)
- [Power-controller test evidence](docs/BC250_TEST_EVIDENCE.md)
- [Display and LVGL test evidence](docs/BC250_DISPLAY_TEST_EVIDENCE.md)
- [TPMS1 signal and suspend research](docs/BC250_TPMS1_RESEARCH.md)
- [Original four-display hardware guide (upstream reference)](docs/HARDWARE.md)
- [Original software guide (historical upstream reference)](docs/SOFTWARE.md)

## Credits and license

This project builds on [Scarab Monitor by Richard Mabrouk (dragoncraft87)](https://github.com/dragoncraft87/PC-Monitor). The upstream project and its original Windows client are retained with their license and attribution.

The Linux port, Waveshare adaptation and BC-250 monitoring/power-control extensions are the focus of this repository.

The enclosure CAD remix is derived from [NexGen3D's REDUX design](https://www.printables.com/model/1649679-nexgen3d-diy-steam-machine-redux-edition). Its upstream licensing terms apply separately from the software license; see the [mechanical integration notes](hardware/enclosure/README.md).

Software licensed under the [MIT License](LICENSE). See [third-party notices](THIRD-PARTY-NOTICES.txt) for bundled libraries and components.
