# Smart Room

Assignment #03, Embedded Systems and IoT (a.y. 2022-2023). A prototype IoT system that monitors a room and controls its light and roller blinds.

Full specification: [doc/Assignment #03 - Smart Room.pdf](doc/Assignment%20%2303%20-%20Smart%20Room.pdf)

## Architecture

```mermaid
flowchart LR
    ESP["Room Sensor-Board<br/>(ESP32)"] -- HTTP --> SVC["Room Service<br/>(Java, PC)"]
    DASH["Room Dashboard<br/>(web app)"] <-- HTTP --> SVC
    SVC <-- serial --> CTRL["Room Controller<br/>(Arduino UNO)"]
    APP["Room App<br/>(Android)"] <-- Bluetooth --> CTRL
```

| Subsystem | Folder | Technology |
|---|---|---|
| Sensor-Board | `src/room-sensor-board` | ESP32, Arduino sketch |
| Service | `src/room-service/TestIoT` | Java 11, Vert.x 4.2.6, jSerialComm |
| Controller | `src/room-controller/arduino` | Arduino UNO, PlatformIO |
| Dashboard | `src/room-dashboard` | PHP page, JavaScript, Bootstrap, Axios |
| App | `src/room-app` | Android (min SDK 26, target SDK 33) |

## Behaviour

- The light is off when nobody is in the room.
- The light turns on when someone is in a dark room.
- The blinds roll up the first time someone enters after 8:00.
- The blinds unroll after 19:00 once the room is empty.
- The app can switch the light and position the blinds.
- The dashboard can do the same and shows the room state.

Blind position is a servo angle: `0` is fully rolled up, `180` fully unrolled.

## Hardware and wiring

### Room Controller (Arduino UNO)

| Component | Pin |
|---|---|
| Green LED (light) | 7 |
| Servo (blinds) | 5 |
| HC-05 / HC-06 `TXD` | 8 |
| HC-05 / HC-06 `RXD` | 9 |

### Room Sensor-Board (ESP32)

| Component | GPIO |
|---|---|
| Photoresistor | 4 |
| PIR | 5 |

## Setup

### 1. Room Controller

```sh
cd src/room-controller/arduino
pio run -t upload
```

### 2. Room Service

1. Import `src/room-service/TestIoT` into Eclipse as a Gradle project.
2. Set the serial port in `src/main/MainApp.java` (default `COM9`).
3. Run `main.MainApp`. The service listens on port `8080`.

`gradle build` alone does not work: the sources are not in Gradle's default layout and `jSerialComm` is not a Gradle dependency.

### 3. Room Sensor-Board

1. In `src/room-sensor-board/esp_code/esp_code.ino`, set `ssid`, `password` and `serviceURI` (the service PC's address, port `8080`).
2. Upload with the Arduino IDE, with ESP32 board support installed.

The board sends its readings every 30 seconds.

### 4. Room Dashboard

Run on the same PC as the service:

```sh
cd src/room-dashboard
php -S localhost:8000
```

Then open <http://localhost:8000>. Bootstrap is loaded from a CDN, so styling needs an internet connection.

### 5. Room App

1. Pair the phone with the Bluetooth module in the Android settings.
2. Build and install from `src/room-app` with Android Studio (or `./gradlew installDebug`).
3. On Android 12 or later, grant the app the "Nearby devices" permission in the system settings.
4. Open the app, tap connect and select the module.

## Protocol

All links exchange the same command format:

```
<source>,<destination>{<device>}[<value>]
```

| Code | Endpoint | | ID | Device | Value |
|---|---|---|---|---|---|
| `A` | Arduino | | `1` | Light | `0` off, greater than `0` on |
| `B` | Backend (service) | | `2` | Blinds | `0`-`180` |
| `S` | Smartphone | | `3` | PIR | `0` empty, greater than `0` occupied |
| `E` | ESP32 | | `4` | Light sensor | raw ADC reading |
| `F` | Frontend (dashboard) | | | | |

On serial and Bluetooth each message ends with `|`. Controller lines starting with `#` are debug output.

### HTTP API

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/data` | Submit a command: `{"command": "F,B{1}[111]"}` |
| `GET` | `/api/data` | Current device values and state history |

The history is kept in memory and is lost when the service stops.

## Controller state machine

The controller runs a synchronous finite state machine:

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> COMMAND_RECEIVED: message from serial or Bluetooth
    COMMAND_RECEIVED --> LED_ON: light, value > 0
    COMMAND_RECEIVED --> LED_OFF: light, value = 0
    COMMAND_RECEIVED --> SERVO_MOVEMENT: blinds
    LED_ON --> SEND_TO_APP: from service
    LED_ON --> SEND_TO_PC: from app
    LED_OFF --> SEND_TO_APP: from service
    LED_OFF --> SEND_TO_PC: from app
    SERVO_MOVEMENT --> SEND_TO_APP: from service
    SERVO_MOVEMENT --> SEND_TO_PC: from app
    SEND_TO_APP --> IDLE
    SEND_TO_PC --> IDLE
```

## Known limitations

- **Dashboard state view:** `file.js` does not match the shape of the `GET /api/data` response, so the displayed values do not update correctly. Sending commands is unaffected.
- **Light usage tracking:** the dashboard does not yet show when and for how long the light was on.
- **Sensor-Board LED:** the green presence LED is not implemented.
- **Light sensor pin:** GPIO4 is on the ESP32's ADC2, which cannot be read reliably while Wi-Fi is on. Use an ADC1 pin (GPIO32-39).
- **Manual control:** the automatic light rules run again on each command from the app, and can immediately override it.
- **Automatic blinds:** rules are evaluated only when a value changes, and the "first entry" flag is not reset each day.
