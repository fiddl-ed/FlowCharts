# FlightMatrix App Flow

## System Overview

```mermaid
flowchart TD
    subgraph Startup
        A[app.py starts] --> B[Init GPIO / RevPi IO]
        B --> C[Init MQTT client]
        C --> D[Start Flask + SocketIO]
        D --> E[Spawn plc_loop thread]
        D --> F[Spawn mqtt_status_loop thread]
    end
```

---

## PLC Poll Loop

```mermaid
flowchart TD
    A([plc_loop start]) --> B[Connect to PLC via CIPDriver]
    B --> C[Read process image\nservice 0x0E / instance 100]
    C --> D{Data received?}
    D -- No --> E[Log error] --> WAIT
    D -- Yes --> F[parse data\ncounter, system_address,\nmsd, buttons, psd1/2/3]
    F --> G[controller.update]
    G --> H[Update latest_parsed\nstate_lock]
    H --> I[socketio.emit update\nto browser]
    I --> WAIT[Sleep 100ms] --> C
```

---

## Controller Logic

```mermaid
flowchart TD
    A([controller.update]) --> B[Read psd1\ngreen_ok, estop_ok, rssi_ok]

    B --> C{ESTOP active?\nmsd or psd1}
    C -- Yes --> D[output = False]
    D --> E[publishEstop to MQTT]
    E --> F[set_output OFF]
    F --> RETURN([return state])

    C -- No --> G{REQUEST active?}
    G -- Yes --> H{req_start set?}
    H -- No --> I[Start req timer]
    H -- Yes --> J{Timer >= 1s\nand not sent?}
    J -- Yes --> K[publish return_home\nto MQTT]
    J -- No --> L
    G -- No --> M[Reset req timer]

    I --> L
    K --> L
    M --> L

    L --> N[set_output based\non self.output]

    N --> O{All conditions met?\ngreen + estop + rssi}
    O -- No --> P[Reset start timer\noutput stays OFF]
    O -- Yes --> Q{start timer set?}
    Q -- No --> R[Start output timer]
    Q -- Yes --> S{Timer >= 1s?}
    S -- No --> T[Wait...]
    S -- Yes --> U[output = True]

    P --> RETURN2
    R --> RETURN2
    T --> RETURN2
    U --> V{RSSI gone bad\nor ESTOP?}
    V -- Yes --> W[output = False\nreset timer]
    V -- No --> RETURN2

    W --> RETURN2([return state])
```

---

## MQTT Status Loop

```mermaid
flowchart TD
    A([mqtt_status_loop start]) --> B{mqtt_client\nconnected?}
    B -- No --> WAIT
    B -- Yes --> C{latest_parsed\navailable?}
    C -- No --> WAIT[Sleep 1s] --> B
    C -- Yes --> D[Read msd.COMLOSS\nfrom latest_parsed]
    D --> E[Publish to\nthing/msd/.../comms\nwith timestamp]
    E --> WAIT
```

---

## Output Path

```mermaid
flowchart TD
    A([set_output on/off]) --> B{PLATFORM?}
    B -- rpi --> C{GPIO available?}
    C -- Yes --> D[GPIO.output HIGH/LOW\non OUTPUT_PIN 17]
    C -- No --> E[No-op]
    B -- revpi --> F{RevPi available?}
    F -- Yes --> G[Read RevPiLED byte]
    G --> H{on?}
    H -- Yes --> I[Set bit 6]
    H -- No --> J[Clear bit 6]
    I --> K[Write byte back]
    J --> K
    F -- No --> L[No-op]
```

---

## Browser HMI

```mermaid
flowchart LR
    A[SocketIO emit\nfrom plc_loop] --> B[Browser receives\nupdate event]
    B --> C[Update alarm banner\nESTOP / COMLOSS / NORMAL]
    B --> D[Update MSD panel\nESTOP, COMLOSS, buttons]
    B --> E[Update Logic panel\noutput, timers, conditions]
    B --> F[Update MQTT panel\nconnected, sent, timestamp]
    B --> G[Update PSD panel\nPSD1 / PSD2 / PSD3]
```
