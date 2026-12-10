# 08 - Feature-Driven Architecture

Architecture organised by **what a drone ground controller must do**, mapped onto the **silicon blocks** of AM62L, AM625SIP, and AM62P. Software stack detail (daemons, UI frameworks, Yocto layers) is intentionally left out; see [03 - Architecture](03-architecture.md).

> **Provenance.** The source publishes no GCS feature list. The feature list, the priorities (8.6) and the gap review (8.7) are `[Inferred]` by the doc author. Hardware facts come from the source.
> **Maturity.** Only AM62P is bench-integrated. AM625SIP and AM62L capabilities are architecture claims in the source, not measurements. AM62P video latency, boot time and thermals are targets, not yet validated.
> Diagrams have not been rendered in a Mermaid renderer.

## 8.1 Reading the status tags

| Tag | Meaning |
|---|---|
| **SoC** | Provided by the SoC itself |
| **EXT** | Needs an external chip or module (identical need on all platforms unless noted) |
| **LTD** | Supported with constraints |
| **NONE** | Omitted on this platform |
| **N/S** | Not stated in the source |

Diagram colours: green = SoC, blue = external module, amber = limited, red = omitted, grey = not stated.

## 8.2 What a drone ground controller needs

Three kinds of item are kept apart: flight functions, pilot-interface functions, and platform services and modes.

```mermaid
flowchart TB
    GCS(["Drone ground controller"])

    GCS --> FLT["Flight functions"]
    GCS --> UIF["Pilot interface"]
    GCS --> SVC["Platform services and modes"]

    FLT --> F1["F1 Stick + switch input"]
    FLT --> F2["F2 RC link + failsafe"]
    FLT --> F3["F3 Telemetry + flight commands"]
    FLT --> F4["F4 Video downlink"]
    FLT --> F5["F5 RTK corrections"]
    FLT --> F6["F6 Camera / payload control<br/>Inferred"]

    UIF --> F7["F7 Display + HUD"]
    UIF --> F8["F8 Map + mission planning"]
    UIF --> F9["F9 Touch + button input"]
    UIF --> F10["F10 Audio / haptic alerts<br/>Inferred"]

    SVC --> F11["F11 Power + battery + standby"]
    SVC --> F12["F12 Connectivity"]
    SVC --> F13["F13 Storage + logging"]
    SVC --> F14["F14 Service port<br/>laptop access"]
    SVC --> F15["F15 Tablet / BYOD mode"]
    SVC --> F16["F16 Secure boot + OTA<br/>Inferred"]
```

F6, F10 and F16 are standard GCS needs the source never mentions. They are listed so gaps are visible, and are tagged **N/S** on every platform.

## 8.3 Generic functional architecture

```mermaid
flowchart LR
    PILOT(["Pilot"])
    DRONE(["Drone"])
    RF["RF link<br/>external module, F12"]

    subgraph INP["Pilot input"]
        F1["F1 Sticks + switches"]
        F9["F9 Touch + buttons"]
    end

    F2["F2 RC encode + failsafe<br/>real-time path"]

    subgraph CORE["Application"]
        F3["F3 Telemetry + commands"]
        F8["F8 Map + mission"]
        F7["F7 Display + HUD"]
    end

    F4["F4 Video decode"]
    F5["F5 RTK corrections<br/>via 4G modem"]
    F11["F11 Power"]
    F13["F13 Storage + logs"]
    F14["F14 Service port"]
    F15["F15 Tablet / BYOD"]

    PILOT --> F1 --> F2 --> RF
    PILOT --> F9 --> F7
    RF <--> DRONE
    RF <--> F3
    RF --> F4 --> F7
    F5 --> F3
    F3 <--> F7
    F7 --- F8
    F13 --> F8
    F3 --> F14
    F3 --> F15
    F4 -.-> F15
    F7 --> PILOT
    F11 -.- F2
    F11 -.- CORE
```

Failsafe design point: F2 sits **beside** the application block, not behind it. That is why stick control can survive an application crash on platforms where F2 is separate.

## 8.4 Silicon resources (platform attributes, not features)

Kept separate from features so resource limits are not mistaken for functions.

| Attribute | AM62P | AM625SIP | AM62L |
|---|---|---|---|
| Application cores | Quad A53 @ 1.4 GHz | Quad A53 @ 1.4 GHz | Dual A53 @ 1.25 GHz |
| Real-time cores | 2x Cortex-R5F | M4F + dual 333 MHz PRUSS | None listed |
| GPU | 50 GFLOPS | >8 GFLOPS | None (no 3D GPU) |
| Video decoder | HW 4K H.264/H.265 | None | None |
| Display outputs | OLDI, MIPI-DSI, DPI (triple HD) | OLDI, DPI (dual 1080p60, **no DSI**) | Single 1080p60, DSI **or** DPI |
| RAM | External 32-bit LPDDR4, 2-4 GB+ | Fixed 512 MB LPDDR4 in package, inline ECC | External 16-bit DDR4/LPDDR4 |
| On-chip ADC | None listed | None listed | 4-ch 12-bit (~10-bit ENOB) |
| I/O counts | N/S | 9x UART, 3x CAN-FD, 2-port GbE | N/S |
| PMIC | TPS65224 | TPS65219 | TPS65214 |
| Active power | 3-4 W typ. | N/S | 353-451 mW |
| Low-power state | MCU-only standby (figure N/S) | DeepSleep / MCU-only (figures N/S) | DeepSleep 10.97 mW; RTC+DDR 3.46 mW |
| 1kU silicon price | ~$21.83 (+ ext. DDR) | ~$43.99 (incl. 512 MB) | ~$5.50 (+ ext. DDR) |

I/O counts are blank for AM62P and AM62L because the source does not list them, not because they lack the I/O.

**Reference-design choices, not SoC features:** 1000-nit 7" panel (AM62P), 5" 2D panel (AM62L), 2.4/5.8 GHz RF module, 4G modem, BQ charger and gauge, 2S battery pack.

## 8.5 Feature status heatmap

| ID | Feature | AM62P | AM625SIP | AM62L |
|---|---|---|---|---|
| F1 | Stick + switch input | **EXT** SPI ADC or MSPM0 | **EXT** SPI ADC | **SoC** on-chip ADC |
| F2 | RC link + failsafe | **SoC** R5F, under 20 ms target | **SoC** PRU + M4F, native SBUS/CRSF | **LTD** main cores only `[Inferred]` |
| F3 | Telemetry + flight commands | **SoC** + EXT RF | **SoC** + EXT RF | **SoC** + EXT RF |
| F4 | Video downlink | **SoC** HW decode, under 150 ms target | **NONE** (480p preview or tablet only) | **NONE** (tablet only) |
| F5 | RTK corrections | **EXT** 4G modem | **EXT** 4G modem | **EXT** 4G modem |
| F6 | Camera / payload control | N/S | N/S | N/S |
| F7 | Display + HUD | **SoC** full, GPU | **LTD** reduced, no DSI | **LTD** 2D only, single panel |
| F8 | Map + mission planning | **SoC** full on-device | **LTD** reduced app, RAM-bound | **NONE** on-device (2D map only) |
| F9 | Touch + button input | N/S `[Inferred: likely]` | Touch stated (panel controller is EXT) | Touch + switches stated (panel controller is EXT) |
| F10 | Audio / haptic alerts | N/S | N/S | N/S |
| F11 | Power + battery + standby | **LTD** 3-4 W, no sub-watt mode | **N/S** active power | **SoC** sub-0.5 W, 10.97 mW DeepSleep |
| F12 | Connectivity | **SoC** USB-C, Ethernet + **EXT** RF, 4G | **SoC** UART/CAN-FD/GbE + **EXT** RF, 4G | **SoC** USB-C + **EXT** RF, 4G, Wi-Fi AP |
| F13 | Storage + logging | N/S | N/S | N/S |
| F14 | Service port (laptop) | **SoC** USB-C | **SoC** USB-C | **SoC** USB-C |
| F15 | Tablet / BYOD mode | **LTD** optional `[Inferred]` | **LTD** video pass-through | **SoC** primary alternate mode |
| F16 | Secure boot + OTA | N/S | N/S | N/S |

Offline map storage (flash, eMMC, SD) is **N/S** on all platforms. RAM size affects F8 but is not storage; see 8.4.

## 8.6 Priority by customer segment `[Inferred]`

Priority is the author's judgement from each segment's description in the source. It needs customer validation. **M** = must, **S** = should, **O** = optional.

| ID | Feature | Premium video handheld (AM62P) | Compact telemetry (AM625SIP) | Sub-$200 agri RC (AM62L) |
|---|---|---|---|---|
| F1 | Stick + switch input | M | M | M |
| F2 | RC link + failsafe | M | M | M |
| F3 | Telemetry + commands | M | M | M |
| F4 | Video downlink | M | O | O (tablet) |
| F5 | RTK corrections | S | S | M (spray precision) |
| F6 | Payload control | S | O | O |
| F7 | Display + HUD | M | M | M |
| F8 | Map + mission | M | S | S (tablet) |
| F9 | Touch + buttons | M | M | M |
| F10 | Alerts | S | S | S |
| F11 | Power + battery | M | M | M (critical) |
| F12 | Connectivity | M | M | M |
| F13 | Storage + logging | S | S | S |
| F14 | Service port | S | S | S |
| F15 | BYOD | O | S | M |
| F16 | Secure boot + OTA | S | S | S |

## 8.7 Gap review: must-haves not fully met on the segment's own platform `[Inferred]`

| Platform | Must-have | Status | Consequence |
|---|---|---|---|
| AM62P | F1 input | **EXT** | Extra ADC or MSPM0 on BOM |
| AM62P | F4, F11 | Targets not yet validated | Latency, boot, thermal and runtime numbers are unproven |
| AM625SIP | F1 input | **EXT** (F2 is met by PRU + M4F) | Gimbal ADC still on BOM |
| AM625SIP | F7 | **LTD**, no DSI | Panel choice limited to OLDI/DPI |
| AM62L | F2 | **LTD** | Failsafe may not survive a main-core OS hang; confirm requirement or add an external MCU |
| AM62L | F5 | Needs EXT 4G modem | Adds BOM cost against the sub-$200 target |
| AM62L | F7 | **LTD** | 2D HUD only; full UI moves to tablet |

## 8.8 Platform architectures by silicon block

Each diagram is organised around that SoC's actual blocks, with the features each block serves.

### 8.8.1 AM62P

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        STK["Gimbals + switches"]:::ext
        ADC["External SPI ADC or MSPM0<br/>F1"]:::ext
        RFM["RF module + 4G modem<br/>F3 F5 F12"]:::ext
        MEM["External 32-bit LPDDR4<br/>2-4 GB+, RAM for F8"]:::ext
        PWR["TPS65224 + BQ charger / gauge<br/>F11"]:::ext
        PNL["Display panel"]:::ext
    end

    subgraph SOC["AM62P SoC"]
        R5["2x Cortex-R5F<br/>F1 polling, F2 failsafe"]:::full
        A53["Quad A53 1.4 GHz<br/>F3, F8, F9, F13"]:::full
        VD["HW 4K H.264/H.265 decoder<br/>F4"]:::full
        GPU["50 GFLOPS GPU<br/>F7"]:::full
        DISP["OLDI + MIPI-DSI + DPI<br/>F7"]:::full
        USB["USB-C<br/>F14 F15"]:::full
        NPU["No NPU"]:::none
    end

    STK --> ADC --> R5
    R5 --> RFM
    R5 <--> A53
    RFM <--> A53
    RFM --> VD --> GPU --> DISP --> PNL
    MEM --- A53
    PWR --> SOC
    A53 --- USB

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** external ADC/MSPM0 for gimbals; no sub-watt power; no NPU; external LPDDR4 required.

### 8.8.2 AM625SIP

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        STK["Gimbals + switches"]:::ext
        ADC["External SPI ADC<br/>F1"]:::ext
        RFM["RF link + 4G modem<br/>F3 F5 F12"]:::ext
        PWR["TPS65219 PMIC<br/>F11"]:::ext
        PNL["OLDI or DPI panel"]:::ext
        TAB["Tablet<br/>video pass-through, F15"]:::ext
    end

    subgraph SOC["AM625SIP SoC, 13x13 mm"]
        PRU0["PRU0 333 MHz<br/>F1 polling 1-4 kHz"]:::full
        PRU1["PRU1 + M4F<br/>F2 native SBUS/CRSF failsafe"]:::full
        A53["Quad A53 1.4 GHz<br/>F3, F8 reduced, F9, F13"]:::full
        GPU[">8 GFLOPS GPU<br/>F7 reduced"]:::limited
        MEM["512 MB LPDDR4 in package, ECC<br/>fixed, RAM for F8"]:::limited
        IO["9x UART, 3x CAN-FD, 2x GbE<br/>F3 F12"]:::full
        USB["USB-C<br/>F14"]:::full
        VD["No video decoder<br/>F4 omitted"]:::none
        DSI["No MIPI-DSI"]:::none
    end

    STK --> ADC --> PRU0 --> PRU1 --> RFM
    PRU0 <--> A53
    RFM <--> IO <--> A53
    GPU --> PNL
    A53 --- MEM
    A53 --- GPU
    A53 --- USB
    A53 -.-> TAB
    PWR --> SOC

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** no video decoder; full map/mission app; MIPI-DSI; RAM beyond 512 MB; highest silicon price.

### 8.8.3 AM62L

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        STK["Hall gimbals + switches"]:::ext
        RFM["RF link + 4G modem<br/>F3 F5 F12"]:::ext
        MEM["External 16-bit DDR4 / LPDDR4"]:::ext
        PWR["TPS65214 PMIC<br/>F11"]:::ext
        PNL["Single 2D panel"]:::ext
        WIFI["Wi-Fi AP module<br/>F15"]:::ext
        TAB["Phone / tablet<br/>F4, F8 full, F15"]:::ext
    end

    subgraph SOC["AM62L SoC"]
        ADC["On-chip 4-ch 12-bit ADC<br/>F1"]:::full
        A53["Dual A53 1.25 GHz<br/>F2 RC path, F3, F9, F13"]:::limited
        DISP["Single DSI or DPI<br/>F7 2D HUD"]:::limited
        USB["USB-C<br/>F14 F15"]:::full
        PWRM["DeepSleep 10.97 mW<br/>F11"]:::full
        GPU["No 3D GPU"]:::none
        VD["No video decoder<br/>F4 omitted"]:::none
        RT["No MCU / PRU core<br/>F2 not isolated"]:::none
    end

    STK --> ADC --> A53
    A53 <--> RFM
    A53 --- MEM
    A53 --> DISP --> PNL
    A53 --- USB
    USB -.-> TAB
    A53 -.-> WIFI -.-> TAB
    PWR --> PWRM

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** video; on-device map/mission; 3D GPU; MCU/PRU core (F2 likely shares the main cores `[Inferred]`); dual core only; single display.

## 8.9 Non-functional requirements

Requirements the source stresses that cut across features.

| Requirement | AM62P | AM625SIP | AM62L |
|---|---|---|---|
| Boot time | Target <15 s | N/S | Target <5 s cold boot (2D HUD) |
| Battery runtime | KPI 6-8+ hrs (2S pack) | N/S | 10+ hrs claimed |
| Failsafe latency | Target <20 ms added | 50 ms Linux watchdog before PRU takes over | N/S |
| Outdoor thermal | Fanless 40-45 C soak **pending** | N/S | N/S |
| Sunlight readability | 1000-nit panel (reference design) | N/S | N/S |
| Longevity, NDAA | 10+ yr, NDAA-compliant (portfolio claim, all three) | same | same |

## 8.10 Key data flows

### Stick input to drone (F1 + F2)

```mermaid
flowchart LR
    S(["Pilot stick"]) --> A62P["AM62P<br/>ext. ADC or MSPM0 to R5F"]
    S --> ASIP["AM625SIP<br/>ext. SPI ADC to PRU to M4F"]
    S --> A62L["AM62L<br/>on-chip ADC to A53 cores"]
    A62P --> RF["RF link"]
    ASIP --> RF
    A62L --> RF
    RF --> D(["Drone"])
```

### Video to screen (F4 + F7)

```mermaid
flowchart LR
    D(["Drone video"]) --> RF["RF link"]
    RF --> SPLIT{"Platform"}
    SPLIT -->|"AM62P"| DEC["HW decoder + GPU"] --> SCR["Handheld screen"]
    SPLIT -->|"AM625SIP"| PREV["480p preview or pass-through"] --> TAB1["Tablet"]
    SPLIT -->|"AM62L"| PASS["Pass-through only"] --> TAB2["Tablet"]
```

### Service port and tablet (F14 + F15)

```mermaid
flowchart LR
    SOC["Handheld telemetry"] -->|"USB-C"| LAP["Laptop<br/>autopilot tuning, technician use"]
    SOC -->|"USB-C or Wi-Fi"| TAB["Phone / tablet<br/>full map + video"]
```

F14 is a maintenance function: a technician connects a laptop to configure the autopilot through the handheld's telemetry link. It is identical on all three platforms and does not influence platform choice.

## 8.11 Open questions

- AM62L F2: confirm whether failsafe must survive a main-core OS hang. If so, an external MCU is needed.
- F13 storage and logging are not described in the source for any platform (flash, eMMC or SD).
- AM625SIP active power and low-power figures are not stated.
- F6, F10 and F16 are absent from the source. Confirm whether they are in scope for the case study.
- Priorities in 8.6 and gaps in 8.7 need customer validation.
