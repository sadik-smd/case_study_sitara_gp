# 05 - Platform Selection Flow

Decision flowcharts for picking a Sitara SoC for a drone GCS. Branch conditions are derived from the capability gaps in [04](04-feature-omission-matrix.md). The ordering of questions is a `[Inferred]` author choice, not from the source.

## 5.1 Primary decision tree

```mermaid
flowchart TD
    START(["New GCS handheld design"]) --> Q1{"Live video on the<br/>handheld screen?"}

    Q1 -->|"Yes, HD / 4K"| Q1A{"Need on-device<br/>QGroundControl?"}
    Q1A -->|"Yes"| AM62P["AM62P<br/>Full QGC + HW 4K decode"]
    Q1A -->|"No, custom UI ok"| AM62P

    Q1 -->|"Preview only, 480p"| Q2
    Q1 -->|"No, or via tablet"| Q2

    Q2{"Need QGC on-device?"}
    Q2 -->|"Yes, trimmed ok"| Q3{"Is 512 MB RAM ceiling<br/>and no DSI acceptable?"}
    Q3 -->|"Yes"| SIP["AM625SIP<br/>Trimmed QGC, EGLFS, PRUSS failsafe"]
    Q3 -->|"No"| AM62P

    Q2 -->|"No, 2D HUD ok"| Q4{"What dominates<br/>the requirement?"}
    Q4 -->|"Lowest BOM / battery life<br/>10+ hr"| AM62L["AM62L<br/>LVGL 2D HUD or BYOD relay"]
    Q4 -->|"Zero-DDR / compact PCB /<br/>DDR sourcing risk"| SIP
    Q4 -->|"OS-hang-proof failsafe<br/>with no external MCU"| SIP

    style AM62P fill:#fee2e2,stroke:#CC0000
    style SIP fill:#fef3c7,stroke:#d97706
    style AM62L fill:#e0f2fe,stroke:#0284c7
```

## 5.2 Hardware constraint filter

```mermaid
flowchart TD
    S(["Start"]) --> D{"Display panel type"}
    D -->|"MIPI-DSI"| D1{"Which SoCs have DSI?"}
    D1 --> DSI["AM62P, AM62L<br/>(not AM625SIP)"]
    D -->|"OLDI / LVDS"| OLDI["AM62P, AM625SIP<br/>(AM62L: not listed)"]
    D -->|"DPI / parallel RGB"| DPI["All three"]

    S --> M{"Memory plan"}
    M -->|"Integrated, no DDR layout"| SIPM["AM625SIP only<br/>fixed 512 MB"]
    M -->|"2-4 GB+ needed"| PM["AM62P<br/>32-bit LPDDR4"]
    M -->|"Minimum cost external DDR"| LM["AM62L<br/>16-bit DDR4 / LPDDR4"]

    S --> G{"Gimbal input"}
    G -->|"No external chip"| GL["AM62L<br/>on-chip 4-ch ADC"]
    G -->|"Deterministic PRU polling"| GS["AM625SIP<br/>PRU0 + SPI ADC"]
    G -->|"R5F / MSPM0 real-time"| GP["AM62P"]
```

## 5.3 Power-driven selection

```mermaid
flowchart TD
    A(["Battery runtime target"]) --> B{"SoC active power budget"}
    B -->|"Under 0.5 W"| C["AM62L<br/>353-451 mW"]
    B -->|"Display + RF dominate,<br/>SoC 3-4 W acceptable"| D["AM62P<br/>KPI 6-8+ hrs on 2S pack"]
    B -->|"Not stated in source"| E["AM625SIP<br/>measure on SK-AM62-SIP"]

    C --> C1{"Frequent short sorties?<br/>agri, 10-15 min"}
    C1 -->|"Yes"| C2["Use DeepSleep 10.97 mW<br/>between sorties"]
    C1 -->|"No"| C3["Stay in active mode"]
```

## 5.4 Segment-to-platform map

```mermaid
flowchart LR
    subgraph SEG["Customer segment"]
        S1["Premium video handheld<br/>commercial inspection"]
        S2["Agri spray RC<br/>sub-$200"]
        S3["Compact industrial<br/>telemetry controller"]
        S4["BYOD tablet users<br/>want long-life RC"]
        S5["Premium Android / ATAK<br/>with on-device AI"]
    end

    S1 --> AM62P
    S2 --> AM62L
    S3 --> AM625SIP
    S4 --> AM62L
    S5 --> OUT["Out of scope<br/>Qualcomm QCS6490 territory"]

    style OUT fill:#f1f5f9,stroke:#94a3b8,stroke-dasharray: 5 5
```

## 5.5 Upgrade / migration paths

Because the shared core (`meta-ti-gcs`: `mavlink-router`, MAVSDK, RF/NTRIP) is common, only the UI tier and RC-failsafe layer change when moving between SoCs.

```mermaid
flowchart LR
    L["AM62L<br/>LVGL + BYOD"] -->|"needs live video + QGC"| P["AM62P<br/>QGC + HW video"]
    L -->|"needs PRU failsafe<br/>+ more compute"| S["AM625SIP<br/>trimmed QGC"]
    S -->|"needs video + RAM"| P
    P -->|"cost / battery down-spec"| L
```

| Migration | Reuse | Rework |
|---|---|---|
| AM62L to AM62P | `mavlink-router`, MAVSDK, NTRIP | UI (LVGL to QGC/Qt6), add video pipeline, add R5F/MSPM0 RC path |
| AM62L to AM625SIP | Core daemons, LVGL (GPU-accelerated) | RC path (IIO ADC to PRU + ext. SPI ADC), display (DSI to OLDI/DPI) |
| AM625SIP to AM62P | Core daemons, trimmed QGC config as baseline | Move PRU RC logic to R5F/MSPM0, enable Weston + GStreamer, add LPDDR4 |
| AM62P to AM62L | Core daemons | Drop QGC to LVGL/BYOD, drop video, move gimbals to on-chip ADC |
