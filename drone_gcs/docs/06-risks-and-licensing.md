# 06 - Risks and Licensing

Four risks called out in the source, each with its mitigation, plus per-platform exposure.

## 6.1 Risk map

```mermaid
flowchart TB
    R["Drone GCS program risks"]
    R --> L["LICENSING<br/>Qt / QGC trap"]
    R --> S["SAFETY<br/>UI-independent RC failsafe"]
    R --> E["ECOSYSTEM<br/>Mission Planner on ARM64"]
    R --> B["COMMERCIAL BOM<br/>silicon ASP is not the socket"]

    L --> LM["Mitigation: permanent core =<br/>mavlink-router + MAVSDK + GStreamer V4L2.<br/>QGC = day-1 eval UI.<br/>Production = MIT LVGL or minimal Qt LGPL"]
    S --> SM["Mitigation: RC daemon / PRUSS / R5F-MSPM0<br/>direct to mavlink-router or RF.<br/>Mandatory kill -9 QGC test, under 20 ms"]
    E --> EM["Mitigation: do NOT port Mission Planner.<br/>Expose TCP 5760 over USB-C RNDIS/NCM<br/>for a Windows laptop"]
    B --> BM["Mitigation: position per tier.<br/>AM62P value leader, AM62L sub-200 RC,<br/>AM625SIP for compact / DDR-shortage cases"]

    style L fill:#fee2e2,stroke:#be123c
    style S fill:#fef3c7,stroke:#d97706
    style E fill:#e2e8f0,stroke:#475569
    style B fill:#e0f2fe,stroke:#0284c7
```

## 6.2 Licensing trap

QGC is dual-licensed (Apache 2.0 / GPLv3) and depends on Qt 6 modules that are open-source only under GPL. A closed-source commercial OEM shipping a proprietary QGC build must buy a commercial Qt license (per source).

> `[Verify]` Licensing is a legal question. Have counsel confirm the Qt module list and QGC license terms before any customer guidance.

```mermaid
flowchart TD
    Q{"OEM ships<br/>closed-source UI?"}
    Q -->|"No, open source ok"| OK1["QGC under GPLv3 / Apache 2.0<br/>acceptable"]
    Q -->|"Yes"| Q2{"Which UI?"}
    Q2 -->|"QGC proprietary build"| BUY["Commercial Qt license required<br/>(per source)"]
    Q2 -->|"LVGL"| MIT["MIT licence<br/>royalty-free"]
    Q2 -->|"Minimal Qt"| LGPL["Qt LGPL modules only<br/>royalty-free path"]

    style BUY fill:#fee2e2,stroke:#be123c
    style MIT fill:#d1fae5,stroke:#059669
    style LGPL fill:#d1fae5,stroke:#059669
```

## 6.3 Failsafe architecture (why the RC path is separate)

```mermaid
sequenceDiagram
    participant Pilot
    participant HW as Gimbals + switches
    participant RT as RT path (R5F / PRU / RC daemon)
    participant UI as QGC / LVGL
    participant RF as RF link / mavlink-router
    participant Drone

    Pilot->>HW: Stick input
    HW->>RT: Poll 100 Hz to 4 kHz
    RT->>RF: Control frames (SBUS/CRSF/MAVLink)
    RF->>Drone: Commands
    UI-xUI: kill -9 (crash test)
    Note over UI: UI is gone
    Pilot->>HW: Stick input continues
    HW->>RT: Poll continues
    RT->>RF: Control frames continue (under 20 ms added)
    RF->>Drone: Pilot retains control, RTL still works
```

Pass criterion from source: `kill -9 QGroundControl` adds **<20 ms** latency and stick/RTL control survives.

## 6.4 Per-platform exposure

| Risk | AM62P | AM625SIP | AM62L |
|---|---|---|---|
| Qt/QGC licensing | **High** - QGC is the primary UI | **High** - trimmed QGC, or switch to GPU LVGL | **Low** - LVGL (MIT) is primary |
| RC failsafe | Independent R5F/MSPM0 | Independent PRU1 + M4F, 50 ms watchdog | Linux RC daemon - UI-independent; OS-independence not stated `[Inferred]` |
| Mission Planner | Laptop via TCP 5760 | Laptop via TCP 5760 | Laptop via TCP 5760 |
| BOM | Ext. LPDDR4, 1,000-nit panel, RF, BQ charger/gauge | Highest silicon ASP; compact build | Lowest silicon; ext. DDR still required |
| Memory | Scalable | **512 MB hard ceiling; OOM risk** | External DDR |
| Thermal | 1,000-nit fanless soak **not yet validated** | Not stated | Not stated |

## 6.5 Open validation risks (stated as pending in source)

- AM62P HW V4L2 video latency (<150 ms) - not yet measured.
- AM62P fanless 40-45 C outdoor thermal soak - not yet run.
- AM625SIP trimmed QGC RSS (<185 MB) - not yet benchmarked on SK-AM62-SIP.
- AM62L LVGL + MAVSDK power (<0.5 W) - not yet measured on TMDS62LEVM.

See [07 - Validation Roadmap](07-validation-roadmap.md).
