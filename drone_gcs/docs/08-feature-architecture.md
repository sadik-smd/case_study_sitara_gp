# 08 - Feature-Driven Architecture

Architecture organised by **what a drone ground controller must do**, then mapped onto the **silicon blocks** of AM62L, AM625SIP, and AM62P. Software stack details (daemons, UI frameworks, Yocto layers) are intentionally left out; see [03 - Architecture](03-architecture.md) for those.

> `[Inferred]` The source does not publish a GCS feature list. F1-F12 are derived from the functions its diagrams implement. Hardware facts come from the source; gaps are marked.
> Diagrams have not been rendered in a Mermaid renderer.

Colour key in platform diagrams:
- Green = served natively by the SoC
- Amber = constrained, or needs an external chip
- Red = omitted on this platform
- Grey = not stated in the source

## 8.1 What a drone ground controller needs

```mermaid
flowchart TB
    GCS(["Drone ground controller"])

    GCS --> CTRL["Control"]
    GCS --> LINK["Links"]
    GCS --> UX["Pilot experience"]
    GCS --> SYS["Platform"]

    CTRL --> F1["F1 Pilot inputs<br/>gimbals, switches"]
    CTRL --> F2["F2 RC link + failsafe"]

    LINK --> F3["F3 Telemetry + commands"]
    LINK --> F4["F4 Video downlink"]
    LINK --> F7["F7 RTK corrections"]
    LINK --> F10["F10 Connectivity"]

    UX --> F5["F5 Display + HUD"]
    UX --> F6["F6 Map + mission planning"]
    UX --> F8["F8 Laptop tuning access"]
    UX --> F12["F12 Tablet / BYOD extension"]

    SYS --> F9["F9 Power + battery"]
    SYS --> F11["F11 Offline data + storage"]
```

## 8.2 Generic functional architecture

Every platform needs the same functional blocks. What differs is which silicon implements each one.

```mermaid
flowchart LR
    PILOT(["Pilot"])
    DRONE(["Drone"])

    subgraph INPUT["Control inputs"]
        F1["F1 Gimbals + switches"]
    end

    subgraph RTP["Real-time path"]
        F2["F2 RC encode + failsafe"]
    end

    subgraph LINKS["Links"]
        F3["F3 Telemetry + commands"]
        F4["F4 Video downlink"]
        F7["F7 RTK corrections"]
    end

    subgraph UXL["Pilot experience"]
        F5["F5 Display + HUD"]
        F6["F6 Map + mission"]
    end

    subgraph EXT["Extensions"]
        F8["F8 Laptop tuning"]
        F12["F12 Tablet / BYOD"]
    end

    subgraph SYSL["Platform"]
        F9["F9 Power + battery"]
        F10["F10 Connectivity"]
        F11["F11 Offline data"]
    end

    PILOT --> F1 --> F2 --> DRONE
    DRONE <--> F3
    DRONE --> F4
    F7 --> F3
    F3 <--> F5
    F4 --> F5
    F5 --- F6
    F11 --> F6
    F3 --> F8
    F3 --> F12
    F4 -.-> F12
    F10 --- F3
    F10 --- F7
    F9 --- RTP
    F9 --- UXL
    PILOT --> F5
```

## 8.3 Feature-to-silicon mapping

| ID | Feature | AM62P | AM625SIP | AM62L |
|---|---|---|---|---|
| F1 | Pilot inputs | Ext. SPI ADC or TI MSPM0, read by Cortex-R5F (100-250 Hz) | Ext. SPI ADC, read by PRU (1-4 kHz) | **On-chip** 4-ch 12-bit ADC (~10-bit ENOB) |
| F2 | RC link + failsafe | Cortex-R5F / MSPM0; <20 ms bypass; independent of the UI | PRU + M4F; native SBUS/CRSF output; 50 ms watchdog on the main cores | Main A53 cores only `[Inferred: no MCU/PRU listed]` |
| F3 | Telemetry + commands | UART / Ethernet to RF link | 9x UART, 3x CAN-FD, 2-port GbE | UART / Ethernet to RF link |
| F4 | Video downlink | **HW** 4K H.264/H.265 decoder; <150 ms target | **No decoder**; optional 480p preview or tablet pass-through | **No decoder**; tablet only |
| F5 | Display + HUD | 50 GFLOPS GPU; triple display (OLDI, MIPI-DSI, DPI); 1000-nit 7" panel | >8 GFLOPS GPU; dual display (OLDI / DPI, **no DSI**) | **No 3D GPU**; single display (DSI **or** DPI); 2D HUD, 5" panel |
| F6 | Map + mission planning | Full app on-device; 60 fps offline maps | Reduced app, bounded by 512 MB RAM | **Not on-device**; 2D raster map only |
| F7 | RTK corrections | 4G modem | 4G modem | 4G modem |
| F8 | Laptop tuning access | USB-C | USB-C | USB-C |
| F9 | Power + battery | TPS65224 PMIC; BQ charger + gauge; 3-4 W typ.; MCU-only standby | TPS65219 PMIC; low-power modes (figures not stated) | TPS65214 PMIC; 353-451 mW active; DeepSleep 10.97 mW; RTC+DDR 3.46 mW |
| F10 | Connectivity | USB-C, 2.4/5.8 GHz RF, 4G LTE, Ethernet | UART RF, 4G, 2-port GbE | RF UART/Ethernet, USB-C, Wi-Fi AP, 4G |
| F11 | Offline data | External LPDDR4, 2-4 GB+ | 512 MB in-package LPDDR4 (ECC), fixed | External 16-bit DDR4/LPDDR4 |
| F12 | Tablet / BYOD | Optional `[Inferred]` | Video pass-through | **Primary** alternate mode over USB-C or Wi-Fi |

## 8.4 Platform architectures by feature

### 8.4.1 AM62P - all features native on-device

```mermaid
flowchart TB
    subgraph CTRL["Control"]
        F1["F1 Pilot inputs<br/>ext. SPI ADC / MSPM0"]:::ext
        F2["F2 RC + failsafe<br/>Cortex-R5F, under 20 ms"]:::full
    end
    subgraph LINKS["Links"]
        F3["F3 Telemetry<br/>UART / Ethernet RF"]:::full
        F4["F4 Video<br/>HW 4K decoder"]:::full
        F7["F7 RTK<br/>4G modem"]:::full
        F10["F10 Connectivity<br/>USB-C, RF, LTE, Ethernet"]:::full
    end
    subgraph UXL["Pilot experience"]
        F5["F5 Display + HUD<br/>50 GFLOPS GPU, triple display"]:::full
        F6["F6 Map + mission<br/>full on-device"]:::full
        F8["F8 Laptop tuning<br/>USB-C"]:::full
        F12["F12 BYOD<br/>optional"]:::grey
    end
    subgraph SYSL["Platform"]
        F9["F9 Power<br/>3-4 W, no sub-watt mode"]:::limited
        F11["F11 Offline data<br/>2-4 GB+ external LPDDR4"]:::full
    end

    F1 --> F2 --> F3
    F3 <--> F5
    F4 --> F5
    F7 --> F3
    F5 --- F6
    F11 --> F6
    F3 --> F8

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef ext fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
    classDef grey fill:#f1f5f9,stroke:#94a3b8,color:#475569
```

**Omitted or constrained:** external ADC/MSPM0 for gimbals; no sub-watt operation; no NPU; external LPDDR4 required.

### 8.4.2 AM625SIP - telemetry-first, no HW video

```mermaid
flowchart TB
    subgraph CTRL["Control"]
        F1["F1 Pilot inputs<br/>ext. SPI ADC read by PRU, 1-4 kHz"]:::ext
        F2["F2 RC + failsafe<br/>PRU + M4F, native SBUS/CRSF"]:::full
    end
    subgraph LINKS["Links"]
        F3["F3 Telemetry<br/>9x UART, 3x CAN-FD, 2x GbE"]:::full
        F4["F4 Video<br/>NO decoder<br/>480p preview / tablet only"]:::none
        F7["F7 RTK<br/>4G modem"]:::full
        F10["F10 Connectivity<br/>UART RF, LTE, 2x GbE"]:::full
    end
    subgraph UXL["Pilot experience"]
        F5["F5 Display + HUD<br/>8 GFLOPS GPU, OLDI/DPI only, no DSI"]:::limited
        F6["F6 Map + mission<br/>reduced app, bounded by RAM"]:::limited
        F8["F8 Laptop tuning<br/>USB-C"]:::full
        F12["F12 BYOD<br/>video pass-through"]:::limited
    end
    subgraph SYSL["Platform"]
        F9["F9 Power<br/>low-power modes, figures not stated"]:::grey
        F11["F11 Offline data<br/>fixed 512 MB, ECC"]:::limited
    end

    F1 --> F2 --> F3
    F3 <--> F5
    F4 -. "not available" .-> F5
    F7 --> F3
    F5 --- F6
    F11 --> F6
    F12 -. "video" .-> F5

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef ext fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
    classDef grey fill:#f1f5f9,stroke:#94a3b8,color:#475569
```

**Omitted or constrained:** video decoder; full map/mission app; MIPI-DSI; RAM beyond 512 MB; highest silicon price ($43.99).

### 8.4.3 AM62L - lowest cost, no video, no full GCS app

```mermaid
flowchart TB
    subgraph CTRL["Control"]
        F1["F1 Pilot inputs<br/>ON-CHIP 4-ch 12-bit ADC"]:::full
        F2["F2 RC + failsafe<br/>A53 cores only, no MCU/PRU"]:::limited
    end
    subgraph LINKS["Links"]
        F3["F3 Telemetry<br/>UART / Ethernet RF"]:::full
        F4["F4 Video<br/>NO decoder, NO 3D GPU<br/>tablet only"]:::none
        F7["F7 RTK<br/>4G modem"]:::full
        F10["F10 Connectivity<br/>USB-C, Wi-Fi AP, RF, LTE"]:::full
    end
    subgraph UXL["Pilot experience"]
        F5["F5 Display + HUD<br/>2D only, single panel"]:::limited
        F6["F6 Map + mission<br/>NOT on-device, 2D raster map only"]:::none
        F8["F8 Laptop tuning<br/>USB-C"]:::full
        F12["F12 BYOD<br/>PRIMARY alternate mode"]:::full
    end
    subgraph SYSL["Platform"]
        F9["F9 Power<br/>353-451 mW, DeepSleep 10.97 mW"]:::full
        F11["F11 Offline data<br/>external 16-bit DDR"]:::limited
    end

    F1 --> F2 --> F3
    F3 <--> F5
    F4 -. "not available" .-> F5
    F7 --> F3
    F3 --> F12
    F12 -. "full map + video on tablet" .-> F6

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
    classDef grey fill:#f1f5f9,stroke:#94a3b8,color:#475569
```

**Omitted or constrained:** video; on-device map/mission app; 3D GPU; MCU/PRU core (so F2 likely depends on the main cores `[Inferred]`); dual-core only; single display.

## 8.5 Feature coverage scoreboard

| ID | Feature | AM62P | AM625SIP | AM62L |
|---|---|---|---|---|
| F1 | Pilot inputs | Ext. chip | Ext. chip | **Native** |
| F2 | RC + failsafe | **Dedicated real-time core** | **Dedicated real-time core** | Main cores only `[Inferred]` |
| F3 | Telemetry | Native | Native | Native |
| F4 | Video decode | **Native HW** | **Omitted** | **Omitted** |
| F5 | Display + HUD | **Full** | Reduced | 2D only |
| F6 | Map + mission | **Full** | Limited | **Omitted** (tablet) |
| F7 | RTK | Native | Native | Native |
| F8 | Laptop tuning | Native | Native | Native |
| F9 | Power | 3-4 W | Not stated | **Sub-0.5 W** |
| F10 | Connectivity | Native | Native | Native |
| F11 | Offline data | 2-4 GB+ | 512 MB fixed | External DDR |
| F12 | BYOD | Optional | Video only | **Primary** |

## 8.6 Key data flows

### Stick input to drone (F1 + F2)

```mermaid
flowchart LR
    S(["Pilot stick"]) --> P62["AM62P<br/>ext. ADC / MSPM0 to Cortex-R5F"]
    S --> PSIP["AM625SIP<br/>ext. SPI ADC to PRU to M4F"]
    S --> P62L["AM62L<br/>on-chip ADC to A53 cores"]
    P62 --> RF["RF link"]
    PSIP --> RF
    P62L --> RF
    RF --> D(["Drone"])
```

### Video to screen (F4 + F5)

```mermaid
flowchart LR
    D(["Drone video"]) --> RF["RF / network"]
    RF --> SPLIT{"Platform"}
    SPLIT -->|"AM62P"| DEC["HW decoder + GPU"] --> SCR["Handheld screen"]
    SPLIT -->|"AM625SIP"| PREV["480p preview<br/>or pass-through"] --> TAB1["Tablet"]
    SPLIT -->|"AM62L"| PASS["Pass-through only"] --> TAB2["Tablet"]
```

### RTK corrections (F7)

```mermaid
flowchart LR
    BASE["RTK correction service"] --> LTE["4G modem"] --> SOC["SoC"] --> RF["RF link"] --> D(["Drone GNSS"])
```

### Tuning and BYOD (F8 + F12)

```mermaid
flowchart LR
    SOC["SoC telemetry"] -->|"USB-C"| LAP["Laptop tuning tool"]
    SOC -->|"USB-C or Wi-Fi"| TAB["Phone / tablet<br/>full map + video"]
```

## 8.7 Open questions

- F2 on AM62L: the source lists no MCU/PRU. Confirm whether failsafe must survive an OS hang; if so an external MCU is needed.
- F11 log storage (flash / eMMC / SD) is not described in the source for any platform.
- F9 AM625SIP active power is not stated.
- Features commonly expected on a GCS but absent from the source (audio alerts, haptics, camera/payload control, geofence UI, secure boot, OTA update) are not covered. Say if you want them added as F13+.
