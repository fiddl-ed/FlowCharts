# FlightMatrix App Flow

## System Overview

```mermaid
flowchart TD
    subgraph Startup
        A[app.py starts] --> B[Load config.json\nstrip comments]
        B --> C[Init GPIO / RevPi IO\nbased on PLATFORM]
        C --> D[Init FlightLogger]
        D --> E[Init MQTT client\nsubscribe to dock + aircraft OSD]
        E --> F[Start dedicated reset MQTT client]
        F --> G[Start Flask + SocketIO]
        G --> H[Spawn threads]
        H --> H1[plc_loop]
        H --> H2[mqtt_status_loop]
        H --> H3[mqtt_disconnect_pulse]
        H --> H4[cabinet_sensor_loop]
        H --> H5[weather_loop\nif enabled]
    end
```

---

## PLC Poll Loop

```mermaid
flowchart TD
    A([plc_loop]) --> B{SIMULATE_PLC?}
    B -- Yes --> C[Build parsed from\nsim_plc_state]
    B -- No --> D{PLC connected?}
    D -- No --> E[Attempt CIPDriver\nconnection]
    E -- Fail --> F[set_output OFF\nwait 5s] --> D
    E -- OK --> G[Read process image]
    G --> H{Data ok?}
    H -- Error --> I[Close connection] --> D
    H -- Yes --> J[parse data]
    C --> K[controller.update]
    J --> K
    K --> L[Emit update to browser]
    L --> M[flight_log.log controller_state]
    M --> N[Sleep POLL_RATE] --> B
```

---

## Controller Logic

```mermaid
flowchart TD
    A([controller.update]) --> B[Read psd1\ngreen_ok, estop_ok, rssi_ok]

    B --> REQ{REQUEST held 1s?}
    REQ -- Yes --> PUB[publish return_home]
    REQ -- No --> REL

    PUB --> REL
    REL{Output on AND\nstate == ARMED?}
    REL -- Yes --> RELT{MQTT connected?}
    RELT -- Yes --> RELC{Aircraft mode 0?}
    RELC -- Yes timeout --> RESET[_reset output low]
    RELC -- No --> SM
    RELT -- No --> WARN[release_warning = true]
    REL -- No --> SM

    WARN --> SM
    SM[flight_sm.update] --> SMR{SM requests reset?}
    SMR -- Yes --> RESET

    SMR -- No --> ESTOP{ESTOP active?}
    ESTOP -- Yes --> EST_STATE{Flight state?}
    EST_STATE -- IN_FLIGHT/LANDING --> SEND_ONCE[publishEstop once\noutput stays high]
    EST_STATE -- ARMED --> SEND_LOW[publishEstop once\noutput goes low]
    EST_STATE -- Other --> LOW[output goes low]
    ESTOP -- No --> CLEAR[estop_sent = false]

    CLEAR --> ARM{Conditions met\n1 second?}
    ARM -- Yes --> ON[output = True]
    ARM -- No --> RSSI

    ON --> RSSI{RSSI loss?}
    RSSI -- Pre-flight --> DISARM[output = False]
    RSSI -- In-flight --> RTH[publish RTH\noutput stays high\nrssi_lost warning]
    RSSI -- No --> OUT[set_output]

    DISARM --> OUT
    RTH --> OUT
    SEND_ONCE --> RET
    SEND_LOW --> RET
    LOW --> RET
    OUT --> RET([return state])
    RESET --> RET
```

---

## Flight State Machine

```mermaid
flowchart TD
    IDLE([IDLE]) -->|Output high| ARMED([ARMED])

    ARMED -->|Dock debug mode| DEBUG_HOLD
    ARMED -->|Aircraft takeoff/airborne| IN_FLIGHT([IN FLIGHT])
    ARMED -->|Aircraft landing modes| LANDING([LANDING])
    ARMED -->|Output low| IDLE

    IN_FLIGHT -->|Aircraft landing modes| LANDING
    IN_FLIGHT -->|Dock debug mode| DEBUG_HOLD
    IN_FLIGHT -->|Output low| IDLE

    LANDING -->|Dock idle + aircraft standby| LANDED_WAIT([LANDED\nWAIT POWER OFF])
    LANDING -->|Dock debug mode| DEBUG_HOLD
    LANDING -->|Output low| IDLE

    LANDED_WAIT -->|device_online_status = 0| RESET_LOW([IDLE + output low])
    LANDED_WAIT -->|Aircraft takes off again| IN_FLIGHT
    LANDED_WAIT -->|Aircraft landing again| LANDING
    LANDED_WAIT -->|Dock debug mode| DEBUG_HOLD([DEBUG HOLD])
    LANDED_WAIT -->|Output low| IDLE

    DEBUG_HOLD -->|Debug off + aircraft off| RESET_LOW
    DEBUG_HOLD -->|Output low| IDLE
```

---

## MQTT Architecture

```mermaid
flowchart TD
    subgraph Main MQTT Client
        A[Subscribe dock OSD] --> B[Parse mode_code\nflighttask_step_code\nsub_device.device_online_status\ndrone_in_dock, rainfall\nwind_speed, temperature\ncover_state, emergency_stop_state\ndrone_charge_state, sdr quality\nmedia_file_detail.remain_upload]
        C[Subscribe aircraft OSD] --> D[Parse mode_code\nbattery.capacity_percent\nposition_state RTK/GPS]
        B --> E[Emit dji_update]
        D --> E
    end

    subgraph Reset MQTT Client
        F[Subscribe reset topic] --> G{payload = 1?}
        G -- Yes --> H[Pulse O_2 high\nfor 1.5s]
    end

    subgraph Outbound
        I[publish return_home] --> J[services topic]
        K[publish drone_emergency_stop] --> L[drc/down topic]
        M[publish msd status] --> N[comms topic\nevery 1s]
        O[dock_command from UI] --> J
    end
```

---

## MQTT Disconnect Pulse

```mermaid
flowchart TD
    A([mqtt_disconnect_pulse]) --> B{Was connected\nand now disconnected?}
    B -- No --> WAIT[Sleep 200ms] --> A
    B -- Yes --> C[set_output OFF]
    C --> D[Sleep 2s]
    D --> E{Was output on?}
    E -- Yes --> F[set_output ON]
    E -- No --> WAIT
    F --> WAIT
```

---

## Flight Logger

```mermaid
flowchart TD
    A[Output goes HIGH] --> B[flight_log.start\ncreate JSONL file]
    B --> C[Log events:\nmqtt_in, mqtt_out\noutput_change\nflight_sm transitions\ncontroller_state]
    C --> D{Output goes LOW}
    D --> E[Schedule stop\nin 30s]
    E --> F{Output HIGH again\nbefore timer?}
    F -- Yes --> G[Cancel stop\ncontinue recording]
    F -- No timer fires --> H[Close file\nstop recording]
```

---

## Dashboard Panels

```mermaid
flowchart LR
    A[plc_loop] -->|update| B[MSD\nLogic\nMQTT\nPSD]
    C[on_message] -->|dji_update| D[DJI Dock Status\nFlight Status]
    E[flight_sm] -->|flight_state_update| F[Flight Status bar]
    G[on_connect/disconnect] -->|mqtt_status| H[MQTT overlay]
    I[weather_loop] -->|weather_data| J[Weather panel]
    K[cabinet_sensor_loop] -->|cabinet_sensor| L[Cabinet panel]
    M[flight_log] -->|logger_status| N[Logger indicator]
    O[reset_pulse] -->|reset_pulse| P[Reset indicator]
```

---

## Hidden Panel (Ctrl+Shift+P)

```mermaid
flowchart TD
    A[Password auth via socketio] --> B{Authenticated?}
    B -- Yes --> C[Show controls]
    C --> D[PLC SIM toggle]
    C --> E[PSD buttons:\nRelease, RTH Req, ESTOP\nRSSI control]
    C --> F[Dock commands:\nDebug, Cover, Aircraft\nCharge, Reboot]
    D -->|psd_sim_toggle_plc| G[Toggle SIMULATE_PLC\nat runtime]
    E -->|psd_sim_cmd| H[Inject into\nsim_plc_state]
    F -->|dock_command| I[Publish to\nservices topic]
```
