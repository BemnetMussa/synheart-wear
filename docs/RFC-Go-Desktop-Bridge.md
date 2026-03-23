# RFC: Synheart Go Desktop Bridge

Status: Draft
Author: Community Contribution
Date: 2026-03-23

Version: 0.1
Repository: [github.com/synheart-ai/synheart-wear](https://github.com/synheart-ai/synheart-wear)

---

## Overview

The Synheart Go Desktop Bridge is a proposed Go-native background daemon that extends the `synheart-wear` ingestion ecosystem to **desktop operating systems** (Linux and macOS). It connects directly to BLE heart rate monitors, captures high-resolution biometric data including raw R-R intervals, normalizes it to the **Synheart Data Schema v1.0**, and broadcasts it locally via WebSockets to desktop applications.

This component acts as a strict **Connector** in the Synheart architecture — it does not store, analyze, or transmit data externally. It maps raw BLE payloads to the exact JSON contracts defined in [`schema/metrics.schema.json`](../schema/metrics.schema.json) and hands them off to local consumers.

---

## Motivation

The current `synheart-wear` ecosystem is heavily optimized for **mobile and edge devices**: Flutter SDKs for Android/iOS, native platform adapters via HealthKit, Google Fit, and vendor REST APIs. BLE HRM support (see [RFC-BLE-HRM](RFC-BLE-HRM.md)) targets mobile OS Bluetooth stacks.

However, a significant class of use cases requires biometric ingestion on **desktop environments**:

- **Deep Work monitoring** — developers using VS Code, JetBrains, or terminal-based workflows who want real-time HRV/stress feedback without reaching for a phone.
- **Trading and high-focus professions** — multi-monitor desktop setups where a background daemon can feed biometric state into Electron or web-based dashboards.
- **Research and affective computing** — desktop lab setups running experiment software that needs low-latency biosignal input.

No current Synheart connector addresses this. Mobile BLE stacks (CoreBluetooth on iOS, Android BLE) do not apply to Linux/macOS desktop environments where applications run as native processes, not sandboxed mobile apps.

**The gap**: there is no lightweight, privacy-first bridge that runs as a background process on a developer's workstation, negotiates BLE directly with the OS, and outputs Synheart-compliant JSON to local consumers.

---

## Goals

### Primary Goals

1. **Direct OS-level BLE access** — Interface with the host Bluetooth stack to discover, connect to, and read data from standard BLE Heart Rate Profile (0x180D) devices. Start with Linux/BlueZ via D-Bus; extend to macOS CoreBluetooth.

2. **High-resolution R-R interval capture** — Negotiate optimal MTU and parse BLE Heart Rate Measurement characteristic (0x2A37) to extract beat-to-beat R-R intervals in milliseconds, enabling downstream HRV computation.

3. **Strict Connector role** — Map raw BLE data to the **Synheart Data Schema v1.0** as defined in [`schema/metrics.schema.json`](../schema/metrics.schema.json). The bridge produces normalized JSON and nothing else — no analytics, no storage, no network calls.

4. **Low-latency local broadcast** — Serve normalized data over a local WebSocket server with target latency under 5ms from BLE notification to WebSocket frame delivery. This supports Electron, web-based, and native desktop clients.

5. **100% on-device privacy** — Zero outbound network calls. All BLE communication and data normalization happens locally. No telemetry, no cloud sync, no external dependencies at runtime.

### Non-Goals

- Long-term data storage or caching (consumers handle persistence).
- HRV computation or derived metric calculation (consumers compute from `rr_ms`).
- Cloud synchronization or remote API access.
- Mobile platform support (covered by existing Flutter/native SDKs).

---

## Architecture

```
+---------------------------------------------+
|              Desktop Environment             |
|                                              |
|  +------------------+    +-----------------+ |
|  | Electron / Web   |    | Native Desktop  | |
|  | Dashboard        |    | Application     | |
|  +--------+---------+    +--------+--------+ |
|           |                       |          |
|           +----------+------------+          |
|                      |                       |
|              WebSocket (ws://localhost)       |
|                      |                       |
|  +-------------------+---------------------+ |
|  |        Go Desktop Bridge Daemon         | |
|  |                                         | |
|  |  +-------------+    +----------------+  | |
|  |  | BLE Scanner |    | WS Server      |  | |
|  |  | & Reader    |    | (goroutine)    |  | |
|  |  +------+------+    +-------+--------+  | |
|  |         |                    ^           | |
|  |         v                    |           | |
|  |  +------+--------------------+--------+  | |
|  |  |     Normalization Engine           |  | |
|  |  |  (raw BLE -> Synheart Data Schema) |  | |
|  |  +------------------------------------+  | |
|  +------------------------------------------+ |
|                      |                       |
|              OS Bluetooth Stack               |
|          (BlueZ/D-Bus or CoreBluetooth)       |
|                      |                       |
+----------------------+-----------------------+
                       |
               BLE Heart Rate Monitor
          (Polar, Wahoo, Garmin HRM, WHOOP, etc.)
```

### Components

1. **BLE Scanner & Reader** — Discovers BLE devices advertising the Heart Rate Service (UUID `0x180D`), connects, subscribes to Heart Rate Measurement notifications (UUID `0x2A37`), and negotiates MTU for optimal throughput.

2. **Normalization Engine** — Parses the raw BLE Heart Rate Measurement characteristic according to the Bluetooth SIG specification:
   - Extracts heart rate value (uint8 or uint16).
   - Extracts R-R interval values (1/1024 second resolution, converted to milliseconds).
   - Extracts sensor contact status and energy expended if present.
   - Packages the result into Synheart Data Schema v1.0 JSON.

3. **WebSocket Server** — A lightweight goroutine-based server bound to `localhost` that pushes normalized JSON frames to connected clients. Supports multiple simultaneous consumers.

---

## Output Format

All output strictly conforms to [`schema/metrics.schema.json`](../schema/metrics.schema.json).

### Example: Real-time BLE Heart Rate Frame

```json
{
  "timestamp": "2026-03-23T14:05:32.841Z",
  "device_id": "polar_h10_A1B2C3D4",
  "source": "go_desktop_ble",
  "metrics": {
    "hr": 68,
    "hrv_rmssd": 42.3,
    "hrv_sdnn": 58.1
  },
  "meta": {
    "battery": 0.91,
    "firmware_version": "5.1.0",
    "synced": false
  },
  "rr_ms": [882, 871, 894, 867, 890]
}
```

**Field notes:**

| Field | Value | Rationale |
|-------|-------|-----------|
| `source` | `"go_desktop_ble"` | Identifies this connector in the Synheart ecosystem |
| `synced` | `false` | Always `false` — the bridge never syncs to cloud |
| `rr_ms` | Array of integers | Raw interbeat intervals from BLE characteristic 0x2A37, converted from 1/1024s to ms |
| `hrv_rmssd` / `hrv_sdnn` | Computed from `rr_ms` | Optional; may be omitted if the bridge delegates HRV computation to consumers |

---

## BLE Protocol Details

### Heart Rate Service (0x180D)

The bridge targets the standard Bluetooth LE Heart Rate Profile as defined by the Bluetooth SIG:

| Characteristic | UUID | Purpose |
|----------------|------|---------|
| Heart Rate Measurement | `0x2A37` | Notifications with HR value, R-R intervals, contact status |
| Body Sensor Location | `0x2A38` | Read sensor placement (chest, wrist, etc.) |
| Heart Rate Control Point | `0x2A39` | Reset energy expended counter |

### R-R Interval Extraction

The Heart Rate Measurement characteristic flags byte determines the payload layout:

- **Bit 0**: HR format (0 = uint8, 1 = uint16)
- **Bit 1-2**: Sensor contact status
- **Bit 3**: Energy expended present
- **Bit 4**: R-R interval present

When bit 4 is set, one or more R-R interval values follow the HR value. Each R-R value is a uint16 in units of 1/1024 seconds. The bridge converts these to milliseconds for the `rr_ms` array.

---

## Platform Support

| Platform | BLE Stack | Implementation | Priority |
|----------|-----------|----------------|----------|
| Linux | BlueZ 5.x via D-Bus | Pure Go using `godbus/dbus` | P0 — Primary target |
| macOS | CoreBluetooth | cgo bridge to Objective-C CoreBluetooth API | P1 — Second target |
| Windows | WinRT BLE | cgo or `go-ole` bridge to Windows.Devices.Bluetooth | P2 — Future |

### Linux (BlueZ) — Primary Target

BlueZ exposes BLE operations over D-Bus, which Go can access natively via `godbus/dbus` without cgo. This makes Linux the ideal starting platform:

- Device discovery via `org.bluez.Adapter1.StartDiscovery`
- GATT characteristic subscriptions via `org.bluez.GattCharacteristic1.StartNotify`
- MTU negotiation via `org.bluez.Device1.AcquireNotify`

### macOS (CoreBluetooth) — Secondary Target

macOS requires cgo to call into the Objective-C CoreBluetooth framework. The bridge will use a thin cgo shim that exposes `CBCentralManager` scanning and `CBPeripheral` characteristic subscription to Go.

---

## Privacy Model

The Go Desktop Bridge enforces a strict privacy posture:

- **Zero network calls** — The binary makes no outbound connections. All communication is `localhost` only.
- **No persistent storage** — The bridge holds data in memory only for the duration of normalization. No files are written to disk.
- **No telemetry** — No usage analytics, crash reporting, or phone-home behavior.
- **No PII collection** — Device IDs are BLE MAC addresses (already locally scoped). No user identity is captured or inferred.
- **Auditable** — Single-binary Go build with no external runtime dependencies. The source is fully open and inspectable.

---

## Daemon Lifecycle

```
                ┌─────────────┐
                │    Start     │
                └──────┬──────┘
                       │
                       v
              ┌────────────────┐
              │ Initialize BLE │
              │ (BlueZ/D-Bus)  │
              └───────┬────────┘
                      │
                      v
              ┌────────────────┐
              │ Scan for HRM   │◄──────────┐
              │ Devices (0x180D)│           │
              └───────┬────────┘           │
                      │                    │
                      v                    │
              ┌────────────────┐           │
              │ Connect &      │    Device │
              │ Subscribe to   │    lost   │
              │ Notifications  │───────────┘
              └───────┬────────┘
                      │
                      v
              ┌────────────────┐
              │ Normalize &    │
              │ Broadcast via  │
              │ WebSocket      │
              └───────┬────────┘
                      │
                      v
              ┌────────────────┐
              │ Running        │
              │ (SIGINT/SIGTERM│
              │  to stop)      │
              └────────────────┘
```

The daemon runs as a background process managed by systemd (Linux) or launchd (macOS). Configuration is via a single TOML or YAML file specifying the WebSocket port, target device filters, and logging level.

---

## Local IPC: WebSocket Design

### Why WebSocket

- **Electron and browser compatibility** — WebSocket is the only bidirectional transport natively available in browser and Electron renderer contexts. Unix sockets require Node.js native addons.
- **Multi-client support** — Multiple desktop applications can subscribe simultaneously without coordination.
- **Ecosystem alignment** — The Synheart desktop client ecosystem targets web-based UIs (Electron, Tauri, browser dashboards).

### Endpoint

```
ws://localhost:9741/v1/stream
```

Clients connect and immediately begin receiving JSON frames conforming to Synheart Data Schema v1.0. No authentication is required (localhost-only binding).

### Message Format

Each WebSocket text frame contains a single JSON object as shown in the Output Format section above. Frames are pushed on every BLE notification (typically once per heartbeat, ~1 Hz at rest, faster during exercise).

---

## Compatibility with Existing Connectors

The Go Desktop Bridge is designed as a **Tier 0 Connector** in the taxonomy defined in [CONNECTORS.md](CONNECTORS.md) — a direct BLE connection with no cloud API dependency. It extends the existing BLE HRM support from mobile platforms to desktop.

| Aspect | Mobile BLE (existing) | Desktop Bridge (proposed) |
|--------|----------------------|---------------------------|
| Platform | iOS / Android | Linux / macOS |
| BLE Stack | CoreBluetooth / Android BLE | BlueZ D-Bus / CoreBluetooth (cgo) |
| Output | Synheart Data Schema v1.0 | Synheart Data Schema v1.0 |
| Transport | In-process SDK callback | WebSocket (localhost) |
| Language | Dart / Swift / Kotlin | Go |

The output JSON is identical. Any consumer built against the Synheart Data Schema works with both mobile and desktop sources without modification.

---

## Roadmap

| Phase | Milestone | Description |
|-------|-----------|-------------|
| 0.1 | Linux BLE + WebSocket | BlueZ D-Bus scanner, HR + R-R parsing, local WebSocket server |
| 0.2 | macOS support | CoreBluetooth cgo bridge, launchd integration |
| 0.3 | Multi-device | Connect to multiple BLE HRM devices simultaneously |
| 0.4 | Extended metrics | Battery service (0x180F), Device Information Service (0x180A) |
| 1.0 | Stable release | Full Synheart Connector certification, published binary releases |

---

## Open Questions

Seeking feedback from the core team and hardware/ingestion maintainers:

1. **Schema alignment** — Does the proposed `source: "go_desktop_ble"` identifier and `rr_ms`-first output approach align with the Synheart Data Schema v1.0 roadmap? Should `hrv_rmssd` / `hrv_sdnn` be computed in the bridge or left to consumers?

2. **Local IPC transport** — WebSocket is proposed for maximum compatibility with Electron/web desktop clients. Should Unix domain sockets (Linux/macOS) or named pipes (Windows) be supported as an alternative for native consumers?

3. **Windows timeline** — WinRT BLE access from Go is less mature. Should Windows support be deferred to post-1.0, or is there demand that warrants earlier investment?

4. **Connector certification** — What testing and validation criteria (per the Synheart Signal Integrity Standard) apply to a desktop BLE connector?

---

## References

- [Synheart Data Schema v1.0](../schema/metrics.schema.json)
- [RFC: synheart_wear (v0.1)](RFC.md)
- [RFC: BLE Heart Rate Monitor Support](RFC-BLE-HRM.md)
- [Connector Interface Documentation](CONNECTOR_INTERFACE.md)
- [Synheart Connectors Program](CONNECTORS.md)
- [Bluetooth SIG Heart Rate Profile](https://www.bluetooth.com/specifications/specs/heart-rate-profile-1-0/)
- [BlueZ D-Bus API](https://git.kernel.org/pub/scm/bluetooth/bluez.git/tree/doc)
