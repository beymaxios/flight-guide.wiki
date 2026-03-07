# MSP Commands Used by INAV GCS

INAV GCS communicates with the flight controller using the **MultiWii Serial Protocol (MSP)**.

MSP is a lightweight binary protocol used by INAV and other flight controller firmware to exchange telemetry, configuration data, and commands.

The protocol operates over a standard **UART serial connection** and is designed to be extremely efficient for embedded systems.

---

# MSP Packet Structure

MSP packets follow a simple binary format.

### MSP v1 Packet Format

```
$M< size command payload checksum
```

Breakdown:

```
$      → Start byte (36)
M      → Protocol identifier
<      → Direction (host → FC)

size   → payload size
cmd    → MSP command ID
data   → payload bytes
crc    → checksum
```

Example:

```
24 4D 3C 00 6C 6C
```

Meaning:

```
$M<      → outgoing packet
00       → payload size
6C       → command
6C       → checksum
```

---

# MSP v2 Packet Structure

MSP v2 extends the protocol with larger command space and CRC validation.

Format:

```
$X< flags cmd_low cmd_high size_low size_high payload CRC
```

Example structure:

```
24 58 3C
flags
command
size
payload
crc
```

MSP v2 uses **CRC8-DVB-S2** for error detection.

---

# MSP Commands Used by INAV GCS

The GCS polls several telemetry commands in sequence.

---

# MSP_RAW_GPS

Command ID:

```
106
```

Purpose:

Retrieve GPS telemetry information.

Returned data includes:

```
fix type
satellite count
latitude
longitude
altitude
ground speed
ground course
hdop
```

This command provides the primary position data used for map rendering.

---

# MSP_STATUS

Command ID:

```
101
```

Purpose:

Retrieve flight controller status.

Fields include:

```
cycle time
i2c error count
sensor status
flight mode flags
arming status
```

This packet is used to determine:

```
armed state
flight modes
failsafe conditions
```

---

# MSP_ANALOG

Command ID:

```
110
```

Purpose:

Retrieve analog telemetry values.

Data returned:

```
battery voltage
mAh consumed
RSSI value
amperage
```

These values are used to populate battery and signal indicators in the GCS.

---

# MSP_ALTITUDE

Command ID:

```
109
```

Purpose:

Returns altitude estimation from the flight controller.

Fields include:

```
estimated altitude
vario
barometer altitude
```

This data is used for altitude display and telemetry overlays.

---

# MSP_ATTITUDE

Command ID:

```
108
```

Purpose:

Retrieve drone orientation.

Fields include:

```
roll
pitch
yaw
heading
```

Heading is used to rotate the drone marker on the map.

---

# MSP_LINK_STATS

Command ID:

```
150
```

Purpose:

Retrieve link statistics from telemetry hardware.

Typical data includes:

```
link quality
signal strength
RF mode
latency
```

This command is used to measure telemetry latency.

---

# MSP Polling Loop

INAV GCS continuously cycles through a telemetry polling loop.

Example sequence:

```
pollCycle 0 → MSP_ATTITUDE
pollCycle 1 → MSP_ANALOG
pollCycle 2 → MSP_RAW_GPS
pollCycle 3 → MSP_STATUS
pollCycle 4 → MSP_ALTITUDE
pollCycle 5 → MSP_LINK_STATS
```

The loop repeats every few hundred milliseconds to maintain real-time telemetry updates.

---

# MSP Packet Builder

Outgoing MSP packets are constructed dynamically.

Example TypeScript implementation:

```ts
export function buildMSP(command: number, payload: number[] = []): Uint8Array {

  const size = payload.length
  let checksum = size ^ command

  const buffer = new Uint8Array(6 + size)

  buffer[0] = 36
  buffer[1] = 77
  buffer[2] = 60
  buffer[3] = size
  buffer[4] = command

  for (let i = 0; i < size; i++) {
    buffer[5 + i] = payload[i]
    checksum ^= payload[i]
  }

  buffer[5 + size] = checksum

  return buffer
}
```

---

# MSP Packet Parsing

Incoming telemetry data is parsed by the MSP parser.

The parser reconstructs packets from the serial stream and dispatches them to telemetry handlers.

Processing steps:

```
Serial Stream
   ↓
MSP Packet Detection
   ↓
Checksum Validation
   ↓
Command Identification
   ↓
Telemetry Data Parsing
   ↓
Telemetry State Update
```

---

# Telemetry State Updates

Once parsed, the telemetry values are stored in the runtime telemetry state.

Example fields:

```
currentLat
currentLon
currentAlt
currentSpeed
currentSat
currentHdop
currentHeading
currentNavMode
currentIsArmed
```

These values drive the UI updates including:

```
drone marker position
map rotation
telemetry indicators
home position detection
```

---

# Home Position Logic

INAV GCS determines the home location automatically when the drone is armed.

Logic:

```
if (drone becomes armed) {
    homeLat = currentLat
    homeLon = currentLon
}
```

This location is then displayed on the map as the **home marker**.

---

# Error Handling

Common communication issues include:

### Packet corruption

Detected through MSP checksum validation.

### Serial buffer overflow

Handled by streaming parser reconstruction.

### Telemetry loss

Detected through missing poll responses.

---

# Future MSP Extensions

Future updates may include support for:

```
MSP_WP_GET
MSP_WP_SET
MSP_MISSION_UPLOAD
MSP_NAV_STATUS
```

These commands will allow full mission upload and advanced navigation telemetry.

---

# References

INAV Firmware Repository

https://github.com/iNavFlight/inav

MSP Protocol Documentation

https://github.com/iNavFlight/inav/blob/master/src/main/msp/msp_protocol.h