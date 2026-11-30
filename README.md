# AutoCore IVI

**An Android Automotive-style instrument-cluster and infotainment demo**

AutoCore IVI is a portfolio project for exploring vehicle-data flows and Android automotive concepts through a working simulator-to-dashboard prototype. It combines two Android apps, a Python WebSocket gateway, and selectable vehicle-data backends.

> **Scope note:** This is an application-level learning/demo project. The Mock VHAL is implemented in app code; the native C++ store is app-local; and the AAOS path is a client that reads properties through the Android Car API where a compatible AAOS environment and permissions are available. This repository is not a full AOSP/AAOS build, a production VHAL implementation, or a connection to physical vehicle hardware.

## Screenshots

### Digital Instrument Cluster

AutoCore IVI features an Android Automotive-style digital instrument cluster
with real-time vehicle-state visualization, battery monitoring, speed display,
gear selection, and vehicle status indicators.

![AutoCore IVI Digital Instrument Cluster](./screenshots/aaos-digital-instrument-cluster.png)

*Digital instrument cluster displaying simulated vehicle data, battery charge,
speed, gear position, and vehicle status.*

### Infotainment Dashboard

The infotainment interface combines vehicle visualization, navigation,
climate control, and an analog clock in a unified Android Automotive-style UI.

![AutoCore IVI Infotainment Dashboard](./screenshots/aaos-infotainment-dashboard.png)

*Infotainment home screen featuring vehicle status, navigation, and climate controls.*

### Car Simulator

The phone-based simulator generates vehicle-state updates for the IVI dashboard, including speed, gear, battery level, and vehicle controls.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/car-simulator-dashboard.jpeg"
           alt="Car Simulator Dashboard"
           width="100%">
      <br>
      <strong>Speed Control</strong>
      <br>
      <em>Speedometer, speed control, and vehicle state.</em>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/car-simulator-gear-battery.jpeg"
           alt="Car Simulator Gear and Battery"
           width="100%">
      <br>
      <strong>Gear & Battery</strong>
      <br>
      <em>Gear selection, battery status, and vehicle state.</em>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/car-simulator-controls.jpeg"
           alt="Car Simulator Vehicle Controls"
           width="100%">
      <br>
      <strong>Vehicle Controls</strong>
      <br>
      <em>Ignition, headlights, climate control, and gateway connection.</em>
    </td>
  </tr>
</table>

### Vehicle Door Control

Control individual vehicle doors or open and close all four doors simultaneously through the IVI dashboard. Real-time door status updates are reflected in the digital instrument cluster, providing an interactive demonstration of vehicle property control.

<table>
  <tr>
    <td width="25%" align="center">
      <img src="./screenshots/car-simulator-door-controls.jpeg" alt="AutoCore Car Simulator dashboard" width="100%">
      <br>
      <strong>Vehicle State &amp; Instrument Cluster</strong>
      <br>
      <sub>Monitor vehicle speed, gear, battery level, and driving state.</sub>
    </td>
    <td width="80%" align="center">
      <img src="./screenshots/aaos-dashboard-doors-open.png" alt="AutoCore IVI door controls" width="100%">
      <br>
      <strong>Individual Door Controls</strong>
      <br>
      <sub>Control individual doors or operate all four doors together.</sub>
    </td>
  </tr>
</table>

*Individual door control, Open All / Close All operations, and real-time door status visualization.*

## Door Ajar Warning

AutoCore IVI demonstrates vehicle-door monitoring with synchronized visual feedback across the digital instrument cluster and infotainment interface. Opening an individual door triggers a corresponding warning on the cluster and updates the door-control interface.

<table>
  <tr>
    <td align="center" width="80%">
      <img src="./screenshots/aaos-door-ajar-warning.png" alt="Digital instrument cluster displaying a front-right door ajar warning" width="100%">
      <br>
      <strong>Digital Instrument Cluster</strong>
      <br>
      <em>Front-right door ajar warning displayed on the instrument cluster.</em>
    </td>
    <td align="center" width="30%">
      <img src="./screenshots/ivi-door-controls-ajar.jpeg" alt="IVI Controls interface showing the partially open front-right door" width="100%">
      <br>
      <strong>IVI Door Controls</strong>
      <br>
      <em>Door-control interface reflecting the partially open vehicle door.</em>
    </td>
  </tr>
</table>

*Real-time door-ajar warning displayed on the digital instrument cluster, highlighting the open door and alerting the driver to its status.*

### Vehicle State Selector

The IVI dashboard supports switching between Simulation, AAOS, and Native vehicle data sources. This feature allows users to select the active vehicle-state provider and observe how the digital instrument cluster responds to different data sources.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshots/vehicle-source-selector.png"
           alt="Vehicle Source Selector"
           width="100%">
      <br>
      <strong>Vehicle Source Selector</strong>
      <br>
      <em>Select between Simulation, AAOS, and Native vehicle data sources.</em>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/vehicle-state-simulation.png"
           alt="Simulation Vehicle State"
           width="100%">
      <br>
      <strong>Simulation Mode</strong>
      <br>
      <em>Vehicle state displayed using the Simulation data source.</em>
    </td>
    <td align="center" width="33%">
      <img src="./screenshots/vehicle-state-aaos.png"
           alt="AAOS Vehicle State"
           width="100%">
      <br>
      <strong>AAOS Mode</strong>
      <br>
      <em>Vehicle state displayed using the AAOS data source.</em>
    </td>
  </tr>
</table>

### Drive Mode (D) — Gear Selection</h3>

The screenshots below show the AutoCore IVI system in Drive mode (D), across
the mobile dashboard, center gear display, and digital speedometer.
The selected gear is reflected consistently across the views.

<table>
  <tr>
    <td align="center" valign="top" rowspan="2">
      <strong>Mobile Dashboard</strong><br><br>
      <img src="screenshots/mobile-drive.jpeg"
           alt="Mobile dashboard in Drive mode"
           width="300">
    </td>
    <td align="center" valign="top">
      <strong>Center Gear Display</strong><br><br>
      <img src="screenshots/center-box-drive.png"
           alt="Center gear display showing Drive mode"
           width="300">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>Digital Speedometer</strong><br><br>
      <img src="screenshots/speedometer-drive.png"
           alt="Digital speedometer showing Drive mode"
           width="300">
    </td>
  </tr>
</table>

<h3>Gear Selection — Drive (D) &amp; Reverse (R)</h3>

<p>
  These screenshots show AutoCore IVI gear selection in Drive and Reverse modes.
  Each mode is presented with its mobile dashboard, center gear display, and
  digital speedometer to show how the selected gear is reflected across the UI.
</p>

<table>
  <tr>
    <th colspan="2" align="center">Drive Mode (D)</th>
    <th colspan="2" align="center">Reverse Mode (R)</th>
  </tr>
  <tr>
    <td align="center" valign="top" rowspan="2">
      <strong>Mobile Dashboard</strong><br><br>
      <img src="screenshots/mobile-drive.jpeg"
           alt="Mobile dashboard in Drive mode"
           width="220">
    </td>
    <td align="center" valign="top">
      <strong>Center Gear Display</strong><br><br>
      <img src="screenshots/center-box-drive.png"
           alt="Center gear display showing Drive mode"
           width="220">
    </td>
    <td align="center" valign="top" rowspan="2">
      <strong>Mobile Dashboard</strong><br><br>
      <img src="screenshots/mobile-reverse.jpeg"
           alt="Mobile dashboard in Reverse mode"
           width="220">
    </td>
    <td align="center" valign="top">
      <strong>Center Gear Display</strong><br><br>
      <img src="screenshots/center-box-reverse.png"
           alt="Center gear display showing Reverse mode"
           width="220">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>Digital Speedometer</strong><br><br>
      <img src="screenshots/speedometer-drive.png"
           alt="Digital speedometer showing Drive mode"
           width="220">
    </td>
    <td align="center" valign="top">
      <strong>Digital Speedometer</strong><br><br>
      <img src="screenshots/speedometer-reverse.png"
           alt="Digital speedometer showing Reverse mode"
           width="220">
    </td>
  </tr>
</table>

<h3>Gear Selection — Drive (D) &amp; Reverse (R)</h3>

<p>
  These screenshots show AutoCore IVI gear selection in Drive and Reverse modes.
  Each mode includes the mobile dashboard, center gear display, and digital
  speedometer to show how the selected gear is reflected across the UI.
</p>

<table>
  <tr>
    <th colspan="2" align="center">Drive Mode (D)</th>
    <th colspan="2" align="center">Reverse Mode (R)</th>
  </tr>
  <tr>
    <td align="center" valign="top" rowspan="2">
      <strong>Mobile Dashboard</strong>
      <p><em>Selection device: Circular gear selector</em></p>
      <img src="screenshots/mobile-drive.jpeg"
           alt="Mobile dashboard with Drive selected"
           width="220">
    </td>
    <td align="center" valign="top">
      <strong>Center Gear Display</strong>
      <p><em>Selection device: Center gear-mode indicator</em></p>
      <img src="screenshots/center-box-drive.png"
           alt="Center gear display showing Drive mode"
           width="220">
    </td>
    <td align="center" valign="top" rowspan="2">
      <strong>Mobile Dashboard</strong>
      <p><em>Selection device: Circular gear selector</em></p>
      <img src="screenshots/mobile-reverse.jpeg"
           alt="Mobile dashboard with Reverse selected"
           width="220">
    </td>
    <td align="center" valign="top">
      <strong>Center Gear Display</strong>
      <p><em>Selection device: Center gear-mode indicator</em></p>
      <img src="screenshots/center-box-reverse.png"
           alt="Center gear display showing Reverse mode"
           width="220">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>Digital Speedometer</strong>
      <p><em>Selection device: Horizontal P-R-N-D gear selector</em></p>
      <img src="screenshots/speedometer-drive.png"
           alt="Digital speedometer with Drive selected"
           width="220">
    </td>
    <td align="center" valign="top">
      <strong>Digital Speedometer</strong>
      <p><em>Selection device: Horizontal P-R-N-D gear selector</em></p>
      <img src="screenshots/speedometer-reverse.png"
           alt="Digital speedometer with Reverse selected"
           width="220">
    </td>
  </tr>
</table>

## Demo architecture

```text
┌──────────────────────────┐
│ AutoCore Car Simulator   │
│ Android phone app        │
└────────────┬─────────────┘
             │ WebSocket / JSON
             ▼
┌──────────────────────────┐
│ Python WebSocket Gateway │
│ Port 8765                │
└────────────┬─────────────┘
             │ WebSocket / vehicle state
             ▼
┌──────────────────────────────────────────────┐
│ AutoCore IVI Dashboard                       │
│                                              │
│ VehicleRepository + selectable data source   │
│   ├─ Simulation (WebSocket)                  │
│   ├─ Native (app-local C++ property store)   │
│   └─ AAOS (Android Car API client)           │
│                                              │
│ Mock VHAL/property model → service/state → UI│
└──────────────────────────────────────────────┘
```

The simulation source is the end-to-end phone-to-dashboard demo path. The dashboard also includes separate Native and AAOS source options for demonstrating alternative data-source integrations.

## Features

- Live vehicle-state updates from the phone simulator to the IVI dashboard.
- Instrument-cluster and dashboard UI built with Kotlin and Jetpack Compose.
- Simulated speed, battery, ignition, headlight/beam, HVAC/temperature, gear, and individual door states.
- Mock VHAL-style property definitions, IDs, area IDs, configuration/value conversion, and an in-memory property store.
- Vehicle-property service APIs and AIDL interfaces for property reads/writes and change callbacks.
- JNI bridge to an app-local C++ property store for the Native data source.
- Selectable Simulation, Native, and AAOS data sources in the dashboard.
- AAOS client path for reading supported vehicle properties through Car Service on a compatible AAOS device/emulator.
- Unit tests for core property mapping, conversion, Mock VHAL, and service behavior.

## Technology stack

| Area | Technologies |
|---|---|
| Android apps | Kotlin, Jetpack Compose, Android SDK |
| Async/state | Kotlin Coroutines, `StateFlow` |
| Communication | OkHttp WebSocket, JSON |
| Gateway | Python, `websockets` |
| IPC | Android AIDL / Binder (app-level service interfaces) |
| Native | C++, JNI, CMake |
| Automotive concepts | AAOS Car API client, Mock VHAL-style property model |
| Tests | JUnit and Android instrumentation-test dependencies |

## Repository layout

```text
AOSP_Connected_Apps/
├── AutoCoreCarSimulator/       # Phone-side vehicle control simulator
├── AutoCoreIVIDashboard/       # IVI dashboard, data sources, property model, IPC/native code
├── gateway/
│   ├── gateway.py              # WebSocket server and shared vehicle state
│   └── requirements.txt        # Python dependencies
└── README.md
```

## Run the simulation demo

### 1. Start the Python gateway

From the repository root:

```bash
cd gateway
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python gateway.py
```

The gateway listens on port `8765` and broadcasts the latest validated vehicle state to connected clients.

### 2. Configure the Android apps

- Connect the phone and the IVI emulator/device to a network that can reach the computer running the gateway.
- Update the `GATEWAY_URL` constant in each app’s `VehicleGatewayClient.kt` to the gateway computer’s reachable address and port `8765`. The dashboard default `10.0.2.2` is the Android Emulator host bridge; for a physical phone, use the computer’s LAN IP. The simulator default `192.168.1.100` is a placeholder and must be replaced with your gateway computer’s LAN IP.
- Allow the gateway port through the computer's firewall if required.

### 3. Launch and verify

1. Open `AutoCoreCarSimulator` in Android Studio and run it on the phone or a phone emulator.
2. Open `AutoCoreIVIDashboard` and run it on an Android emulator/device.
3. Select the **Simulation** vehicle-data source in the dashboard.
4. Change simulator controls and confirm that the dashboard reflects the updated state.

## Data flow

```text
Simulator controls
  → WebSocket JSON message
  → Python gateway validates and broadcasts state
  → Dashboard WebSocket client
  → VehicleRepository / SimulationVehicleDataSource
  → Mock VHAL property mapping and property service
  → observable vehicle state
  → Compose dashboard UI
```

The AIDL interfaces define property read/write and callback contracts. They demonstrate Binder IPC at the application level; they are not Android platform CarService or VHAL interfaces.

## Vehicle-data source options

- **Simulation:** Receives state from the Python gateway. Use this for the complete phone-to-dashboard demonstration.
- **Native:** Uses JNI to access the dashboard app's local C++ property store. It is an app-local demonstration, not a hardware-backed VHAL.
- **AAOS:** Uses the Android Car API client path to observe supported properties from AAOS Car Service. Availability depends on the target AAOS build, supported properties, and granted permissions; it is not the default simulator transport.

## Development notes

- Open each Android project folder separately in Android Studio.
- Use the SDK and JDK versions required by the Gradle configuration in the project.
- Keep machine-specific `local.properties` files and generated build/IDE files out of commits.
- The gateway's bind address is configured in `gateway.py`; use a reachable host address in the Android apps.

## Current boundaries

- Vehicle values are simulated; no physical vehicle bus or ECU is connected.
- The Mock VHAL models property behavior inside the app and does not replace the platform VHAL service.
- The C++ property store is local to the app process/library and is not an automotive HAL.
- The AAOS path requires a compatible AAOS environment and permissions and may not work on a standard Android emulator.
- This project does not include a complete AOSP source build or production vehicle integration.

## Learning focus

AutoCore IVI is intended to demonstrate practical understanding of Android automotive-style HMI development, vehicle-property modeling, state propagation, WebSocket-based simulation, app-level Binder/AIDL IPC, JNI/C++, and the boundary between application code and platform automotive services.
