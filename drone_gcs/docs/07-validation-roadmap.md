# 07 - Validation Roadmap

Two phases, from the source. Phase 1 uses existing EVMs plus off-the-shelf add-ons; Phase 2 is an integrated handheld reference design.

> The source labels Phase 1 "Next 4-6 Wks" and Phase 2 "Q2-Q3 Target". These are reproduced from the source as its own planning labels, not estimates made here.

## 7.1 Roadmap

```mermaid
flowchart LR
    NOW(["Today<br/>AM62P: QGC + mavlink-router on EVM"]) --> P1

    subgraph P1["Phase 1: EVM proof-of-concept"]
        A["Gimbal + kill -9 failsafe<br/>KPI: under 20 ms"]
        B["AM62P video latency + RF recovery<br/>KPI: under 150 ms, under 2 s"]
        C["Rail power profiling + cold boot<br/>KPI: 6-8+ hrs, under 15 s"]
        D["AM625SIP EGLFS + AM62L LVGL<br/>KPI: under 185 MB RSS, under 0.5 W"]
    end

    P1 --> GATE{"Phase 1<br/>KPIs met?"}
    GATE -->|"Yes"| P2
    GATE -->|"No"| FIX["Rework architecture / UI tier"] --> P1

    subgraph P2["Phase 2: handheld reference design"]
        E["Outdoor display + TI battery power tree"]
        F["Digital RF + 4G RTK/NTRIP"]
        G["Fanless 40-45 C thermal soak<br/>KPI: 0% throttling"]
        H["Collaterals + meta-ti-gcs release"]
    end

    P2 --> DONE(["TI.com reference design"])
```

## 7.2 Phase 1 - EVM proof-of-concept

| # | Task | Platforms | KPI | Evaluation board |
|---|---|---|---|---|
| 1.1 | Physical gimbal + 4 switches, `kill -9` failsafe test | All (AM62L on-chip ADC; MSPM0 or PRUSS on others) | <20 ms added latency | per platform |
| 1.2 | HW V4L2 1080p60 H.264 glass-to-glass latency; 10 s RF drop recovery | AM62P | <150 ms latency; <2 s recovery | AM62P EVM |
| 1.3 | Rail power profiling (active + DeepSleep/MCU-Only) via EVM INA monitors; Yocto boot trim | All, esp. AM62P | 6-8+ hrs on 2S pack; <15 s boot | EVMs |
| 1.4 | Weston-free trimmed QGC RSS; TI LVGL + MAVSDK HUD | AM625SIP; AM62L | <185 MB RSS; <0.5 W | SK-AM62-SIP; TMDS62LEVM |

## 7.3 Phase 2 - Handheld reference design

| # | Task | Deliverable |
|---|---|---|
| 2.1 | 5.5"/7" 1,000-nit DSI/OLDI panel; TI BQ USB-PD buck-boost charger + fuel gauge + 2S Li-ion reporting SoC% to Linux | Full TI power tree |
| 2.2 | 2.4/5.8 GHz digital RF module + 4G LTE modem injecting RTCM3 corrections | Field flight demo |
| 2.3 | 2-hour fanless soak at 40-45 C (1080p decode + QGC + RF + charging) | KPI: 0% throttling @ 45 C |
| 2.4 | Schematics/Gerbers, reusable Yocto layer, TI-vs-competitor BOM and battery-life datasheet | TI.com reference design |

## 7.4 Per-platform validation status

```mermaid
flowchart TB
    subgraph AM62P
        P1["Done: QGC + mavlink-router on EVM"]:::done
        P2["Pending: video latency"]:::todo
        P3["Pending: thermal soak"]:::todo
        P4["Pending: power profile + boot"]:::todo
        P5["Pending: R5F/MSPM0 gimbal failsafe"]:::todo
    end
    subgraph AM625SIP
        S1["Done: architecture defined"]:::done
        S2["Pending: RSS benchmark on SK-AM62-SIP"]:::todo
        S3["Pending: PRU0/PRU1 gimbal + SBUS failsafe"]:::todo
        S4["Pending: zram / CMA OOM test"]:::todo
    end
    subgraph AM62L
        L1["Done: LVGL demo in tisdk-default-image + ADC example"]:::done
        L2["Pending: power on TMDS62LEVM"]:::todo
        L3["Pending: dual hall gimbal via IIO"]:::todo
        L4["Pending: BYOD mavlink2rest tablet test"]:::todo
    end

    classDef done fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef todo fill:#fef3c7,stroke:#d97706,color:#78350f
```

> `[Inferred]` The pending items for AM625SIP and AM62L beyond those named in the source's Phase 1 table (PRU gimbal/SBUS test, zram/CMA OOM test, BYOD tablet test, IIO gimbal test) are derived from the architecture claims, not listed as tasks in the source.

## 7.5 Acceptance KPIs

```mermaid
flowchart LR
    K1["Failsafe latency<br/>under 20 ms"] --> OK
    K2["Video latency<br/>under 150 ms"] --> OK
    K3["RF recovery<br/>under 2 s"] --> OK
    K4["AM62P boot<br/>under 15 s"] --> OK
    K5["AM62P runtime<br/>6-8+ hrs"] --> OK
    K6["AM625SIP QGC RSS<br/>under 185 MB"] --> OK
    K7["AM62L power<br/>under 0.5 W"] --> OK
    K8["Thermal<br/>0% throttling at 45 C"] --> OK
    OK(["Reference design release"])
```
