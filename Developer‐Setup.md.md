# Developer Setup — Building INAV GCS from Source

This guide explains how to set up a development environment and build **INAV GCS** from source.

The project is built using modern web technologies and can run on multiple platforms including:

- Desktop
- Android
- Browser (ESP32 WebSocket bridge)

---

# Prerequisites

Before building the project, install the following tools.

### Node.js

Install Node.js (version 18 or later)

https://nodejs.org

Verify installation:

```
node -v
npm -v
```

---

### Git

Install Git for version control.

https://git-scm.com

Verify installation:

```
git --version
```

---

### Rust (Required for Desktop Build)

Desktop builds use **Tauri**, which requires Rust.

Install Rust:

https://rustup.rs

Verify installation:

```
rustc --version
```

---

### Android Studio (Optional – for Android builds)

Install Android Studio if building the Android APK.

https://developer.android.com/studio

Required components:

- Android SDK
- Android Build Tools
- Java Development Kit

---

# Clone the Repository

Clone the project from GitHub.

```
git clone https://github.com/YOUR_USERNAME/inav-gcs.git
```

Navigate into the project directory:

```
cd inav-gcs
```

---

# Install Dependencies

Install all Node.js dependencies.

```
npm install
```

This will install packages such as:

- Leaflet
- Vite
- TypeScript
- FontAwesome

---

# Run Development Server

Start the local development server.

```
npm run dev
```

The application will start on a local development server.

Example:

```
http://localhost:5173
```

The dev server provides:

- hot module reload
- fast build times
- debugging tools

---

# Build Web Version

To generate a production web build:

```
npm run build
```

The compiled output will be placed in:

```
dist/
```

These files can be hosted on any static web server.

---

# Desktop Build (Tauri)

INAV GCS desktop builds are created using **Tauri**.

### Install Tauri CLI

```
npm install -g @tauri-apps/cli
```

### Run Desktop App in Development Mode

```
npm run tauri dev
```

This launches the application as a desktop window while using the development server.

### Build Desktop Executable

```
npm run tauri build
```

The compiled executable will be located in:

```
src-tauri/target/release/bundle
```

Example output:

```
INAV-GCS.exe
```

---

# Android Build (Capacitor)

Android builds are created using **Capacitor**.

### Install Capacitor

```
npm install @capacitor/core
npm install @capacitor/cli
```

Initialize Capacitor if needed:

```
npx cap init
```

---

### Build Web Assets for Android

```
npm run build:android
```

This compiles the frontend into the Android web directory.

---

### Sync Capacitor

```
npx cap sync
```

---

### Open Android Studio

```
npx cap open android
```

Android Studio will launch the project.

From Android Studio you can:

- run on emulator
- run on device
- build APK
- build Play Store bundle

---

# ESP32 Bridge Development

The ESP32 bridge enables browser connectivity for platforms that do not support WebSerial.

Typical workflow:

1. Connect ESP32 to development computer
2. Flash ESP32 firmware
3. Configure WiFi credentials
4. Start WebSocket server
5. Connect GCS to WebSocket endpoint

The ESP32 firmware forwards UART telemetry to WebSocket clients.

---

# Debugging Tools

## Browser Developer Tools

Open browser developer tools to inspect logs and network activity.

```
F12 → Console
```

Useful for debugging:

- telemetry parsing
- WebSocket communication
- UI state updates

---

## Android Debugging

Use **Chrome Remote Debugging** for inspecting Android WebView.

```
chrome://inspect
```

Connect Android device via USB and inspect the running WebView.

---

## Logcat

For Android USB debugging:

```
adb logcat
```

Useful for debugging:

- USB serial bridge
- permission handling
- device connection

---

# Project Directory Overview

```
src/

core/
MSP packet builder and parser

transport/
Serial and WebSocket communication

mission/
Mission planner logic

map/
Leaflet map integration

ui/
User interface components
```

---

# Coding Guidelines

Recommended practices for contributors:

- Use **TypeScript strict mode**
- Keep modules isolated and reusable
- Avoid global variables
- Follow modular architecture
- Document new telemetry fields

---

# Contribution Workflow

Typical workflow for contributing:

1. Fork the repository
2. Create a feature branch
3. Implement changes
4. Test locally
5. Submit pull request

Example:

```
git checkout -b feature/new-feature
git commit -m "Add new telemetry display"
git push origin feature/new-feature
```

---

# Reporting Issues

If you encounter problems, create a GitHub issue including:

- platform used
- connection method
- logs or screenshots
- steps to reproduce

---

# Next Steps

Developers interested in extending the system should review:

- MSP protocol documentation
- telemetry parser implementation
- mission planner logic
- transport layer architecture

These components define the core functionality of INAV GCS.