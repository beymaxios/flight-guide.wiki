# INAV GCS — Technical Documentation

## System Architecture

INAV GCS uses a layered architecture separating communication, telemetry processing, mission logic, and user interface rendering.

The architecture is designed to support multiple transport layers while keeping the telemetry engine independent from the UI.

```
Flight Controller
      │
      │ MSP (MultiWii Serial Protocol)
      │
Transport Layer
      │
      ├─ WebSerial (Desktop)
      ├─ Android USB Bridge
      └─ WebSocket Bridge (ESP32)
      │
MSP Parser
      │
Telemetry State Engine
      │
Application Logic
      │
UI Layer (Map + Mission Planner + Telemetry)
```

---

# Core Modules

## Transport Layer

The transport layer is responsible for establishing communication between the Ground Control Station and the flight controller.

Supported transports:

### WebSerial

Used on desktop browsers and Tauri desktop builds.

```
LoRa Ground Module → USB Serial → WebSerial API → INAV GCS
```

### Android USB Bridge

Android builds use a native USB serial bridge through Capacitor.

```
LoRa Ground Module → USB OTG → Android USB Bridge → INAV GCS
```

### WebSocket Bridge

For platforms that do not support WebSerial (such as iOS browsers), an ESP32 is used as a serial-to-WebSocket bridge.

```
LoRa Ground Module → ESP32 UART → WebSocket → INAV GCS
```

---

# MSP Communication Engine

Communication with the flight controller is performed using the **MultiWii Serial Protocol (MSP)**.

The GCS periodically requests telemetry packets using a polling loop.

### MSP Poll Cycle

```
Cycle 1 → MSP_RAW_GPS
Cycle 2 → MSP_STATUS
Cycle 3 → MSP_ANALOG
Cycle 4 → MSP_ALTITUDE
Cycle 5 → MSP_ATTITUDE
Cycle 6 → MSP_LINK_STATS
```

The polling loop runs continuously during an active connection to maintain real-time telemetry updates.

---

# Telemetry State Engine

The telemetry state engine stores and updates runtime flight data.

Key telemetry values tracked:

### GPS Data

```
Latitude
Longitude
Altitude
Ground Speed
Satellite Count
HDOP
```

### Flight Status

```
Flight Mode
Armed State
Navigation Mode
Heading
```

### Battery Data

```
Battery Voltage
Power Status
```

### Link Metrics

```
Link Latency
Signal Quality
```

All telemetry values are stored in a central runtime state which is used to update the user interface.

---

# Home Position Detection

The home location is captured when the drone transitions from **disarmed → armed state**.

When the arming event is detected:

```
HomeLat = Current GPS Latitude
HomeLon = Current GPS Longitude
```

A home marker is placed on the map and used for:

- distance to home calculation
- navigation reference
- mission visualization

---

# Mission Planner

The mission planner allows users to create and edit flight paths directly on the map.

### Waypoint Creation

Waypoints are created by clicking on the map.

Each waypoint contains:

```
Latitude
Longitude
Altitude
Speed
Command Type
```

### Supported Mission Types

```
WAYPOINT
POI
PH_TIME
LAND
```

### Mission Editing Features

- Drag waypoint markers
- Edit altitude and speed
- Modify command parameters
- Real-time route visualization

Mission routes are rendered using Leaflet polylines.

---

# Map System

The map interface uses **Leaflet.js** for rendering.

Features include:

- satellite imagery tiles
- waypoint markers
- drone position marker
- heading rotation
- live flight trail
- mission polylines

Drone movement is smoothed to reduce visual jitter caused by GPS update noise.

---

# Live Telemetry Visualization

Telemetry values are displayed in the top status bar.

Displayed data includes:

```
Satellite count
Battery voltage
Signal quality
Armed state
Flight mode
Serial link latency
```

The drone position is continuously updated on the map using the latest GPS coordinates.

---

# LoRa Telemetry Integration

The system supports long-range telemetry using **LoRa-900A modules configured as transparent serial bridges**.

These modules extend UART communication wirelessly.

### Drone Side

```
INAV Flight Controller
        ↓
UART
        ↓
LoRa-900A (Air Unit)
```

### Ground Side

```
LoRa-900A (Ground Unit)
        ↓
USB Serial / UART
        ↓
Ground Control Station
```

LoRa modules forward MSP packets without modification.

---

# ESP32 WebSocket Bridge

For devices that do not support serial APIs, an ESP32 can act as a bridge between UART telemetry and WebSocket connections.

### Bridge Flow

```
LoRa Ground Module
       ↓
ESP32 UART
       ↓
WebSocket Server
       ↓
Browser
```

The browser GCS connects to the ESP32 WebSocket endpoint and communicates with the flight controller.

---

# Project Source Structure

Main project directories:

```
src/core
MSP parsing and telemetry logic

src/transports
Serial and WebSocket communication

src/map
Map rendering and waypoint handling

src/mission
Mission planner logic

src/ui
User interface components
```

The build system uses **Vite** for fast TypeScript compilation.

---

# Build System

The project can be built for multiple platforms.

### Desktop Build

```
Tauri
```

Produces a standalone executable.

### Android Build

```
Capacitor
```

Produces an Android APK.

### Web Build

```
Vite
```

Produces static web assets for browser use.

---

# Known Limitations

Current limitations include:

- Mission upload support is limited
- Offline map tiles are not supported
- Multiple vehicle support is not implemented
- Telemetry logging is not yet available

---

# Development Goals

Planned improvements include:

```
Mission upload support
Telemetry recording
Offline map support
Multi vehicle tracking
Mission simulation
```

---

# Troubleshooting

### USB device not detected

Verify the telemetry module appears as a serial device in the operating system.

### Android connection fails

Ensure USB OTG is supported and permission is granted.

### No telemetry data

Check UART wiring and LoRa module configuration.

### Map not loading

Ensure internet connectivity for map tiles.

---
## Screenshots


### Device Connection

<p align="center">
<img src="https://raw.githubusercontent.com/beymaxios/INAV-CrossDevice-gcs/main/screenshots/desktp_connect_serial.png" width="900">
</p>


### Live Telemetry

<p align="center">
<img src="https://raw.githubusercontent.com/beymaxios/INAV-CrossDevice-gcs/main/screenshots/Telemtry_desktop.png" width="900">
</p>


### Mission Planning

<p align="center">
<img src="https://raw.githubusercontent.com/beymaxios/INAV-CrossDevice-gcs/main/screenshots/create_mission_desktop.png" width="900">
</p>


### Mission Fetch From Flight Controller

<p align="center">
<img src="https://raw.githubusercontent.com/beymaxios/INAV-CrossDevice-gcs/main/screenshots/mission_fetch_FC.png" width="900">
</p>

### GPS Position Tracking

<p align="center">
<img src="https://raw.githubusercontent.com/beymaxios/INAV-CrossDevice-gcs/main/screenshots/gpsoverlap_desktop.png" width="900">
</p>
