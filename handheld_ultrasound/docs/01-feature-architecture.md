# 01 - Feature-Driven Architecture (Handheld Ultrasound / POCUS)

Architecture organised by **what a handheld point-of-care ultrasound (POCUS) device must do**, mapped onto the **silicon blocks** of AM275x, AM62A7 and AM67A. Structure mirrors [drone GCS doc 08](../../drone_gcs/docs/08-feature-architecture.md) and the [acoustic imaging doc](../../acoustic_imaging/docs/01-feature-architecture.md). Software stack detail (SDKs, UI frameworks, libraries) is intentionally left out except where it decides what a platform can do.

> **Platforms.** This source covers **AM275x, AM62A7 and AM67A**, not AM62L / AM625SIP.
> **Provenance.** The source is an engineering reference architecture (`source/handheld_ultrasound_pocus_reference_architecture.html`). It publishes no feature list. The feature list (US1-US18), priorities (1.6) and gap review (1.7) are `[Inferred]` by the doc author. Hardware facts come from the source and have **not** been checked against TI datasheets.
> **Maturity.** The source states no bench, validation, clinical or regulatory status for any platform. It calls itself an "Engineering Evaluation Blueprint" and says to verify thermal and IEC 60601-1 compliance on the target PCB.
> **Medical caveat.** This is a diagnostic imaging device. Nothing here is a clinical claim. AI features (Auto-EF, B-lines, needle tracking) have no stated accuracy, training data or regulatory pathway.
> Diagrams have not been rendered in a Mermaid renderer.

## 1.1 Reading the status tags

| Tag | Meaning |
|---|---|
| **SoC** | Provided by the SoC itself |
| **EXT** | Needs an external chip or module (transducer, pulser, AFE, FPGA, radio, panel) |
| **HOST** | Done by the companion tablet or phone, not the probe |
| **LTD** | Supported with constraints |
| **NONE** | Omitted on this platform |
| **N/S** | Not stated in the source |

Diagram colours: green = SoC, blue = external, purple = host tablet, amber = limited, red = omitted.

**Key architectural fact:** the **analog and beamforming front end is identical on all three platforms** (TX7332, AFE5832LP, front-end FPGA). The SoC never touches the analog signal. The platform choice therefore decides **post-beamforming processing, AI, imaging modes, display and storage**, not image acquisition.

## 1.2 What a handheld ultrasound device needs

```mermaid
flowchart TB
    US(["Handheld ultrasound device"])

    US --> ACQ["Acquisition"]
    US --> PROC["Image processing"]
    US --> CLIN["Clinical output"]
    US --> PLT["Platform"]

    ACQ --> US1["US1 Transducer array<br/>2-15 MHz"]
    ACQ --> US2["US2 HV transmit + T/R"]
    ACQ --> US3["US3 Receive AFE<br/>LNA, TGC, ADC"]
    ACQ --> US4["US4 Front-end beamforming<br/>+ data ingest to SoC"]

    PROC --> US5["US5 B-mode imaging<br/>IQ, envelope, log"]
    PROC --> US6["US6 Scan conversion<br/>+ speckle reduction"]
    PROC --> US7["US7 Doppler<br/>color, PW, CW"]
    PROC --> US8["US8 Elastography"]
    PROC --> US9["US9 3D / 4D volume"]
    PROC --> US10["US10 AI guidance"]

    CLIN --> US11["US11 Display + touch UI"]
    CLIN --> US12["US12 Wireless streaming"]
    CLIN --> US13["US13 Storage + DICOM"]

    PLT --> US14["US14 Power + battery"]
    PLT --> US15["US15 Thermal safety"]
    PLT --> US16["US16 Security + OTA"]
    PLT --> US17["US17 Hospital connectivity"]
    PLT --> US18["US18 Boot + responsiveness"]
```

## 1.3 Generic functional architecture

```mermaid
flowchart LR
    PAT(["Patient"])
    CLN(["Clinician"])
    HOSP(["Hospital IT<br/>PACS, HL7"])

    subgraph FE["Front end, identical on all tiers"]
        US1["US1 Transducer"]
        US2["US2 HV TX + T/R"]
        US3["US3 Receive AFE"]
        US4["US4 FPGA beamformer"]
    end

    LINK["Data ingest link<br/>differs per SoC"]

    subgraph PR["Image processing, on SoC"]
        US5["US5 B-mode"]
        US6["US6 Scan conversion"]
        US7["US7 Doppler"]
        US8["US8 Elastography"]
        US9["US9 3D / 4D"]
        US10["US10 AI guidance"]
    end

    subgraph OUT["Clinical output"]
        US11["US11 Display + touch"]
        US12["US12 Wireless stream"]
        US13["US13 Storage + DICOM"]
    end

    US14["US14 Power"]
    US15["US15 Thermal throttle"]
    US16["US16 Security + OTA"]
    US17["US17 Hospital link"]

    US1 --> US2
    US2 --> US1
    US1 --> US3 --> US4 --> LINK
    LINK --> US5 --> US6
    US5 --> US7
    US6 --> US10
    US6 --> US11
    US6 --> US12
    US8 -.-> US6
    US9 -.-> US6
    US10 --> US11
    US12 --> CLN
    US11 --> CLN
    US6 --> US13
    US13 --> US17 --> HOSP
    CLN --> US11
    US2 -->|"ultrasound energy"| PAT
    PAT -->|"echoes"| US1
    US14 -.- FE
    US14 -.- PR
    US15 -.->|"throttle PRF"| US2
    US16 -.- US17
```

Design point: **US15 closes a thermal loop back to US2** (PRF and frame-rate duty cycle). Tissue-contact surface temperature, not SoC temperature, is the binding constraint.

## 1.4 Silicon resources (platform attributes, not features)

| Attribute | AM275x (AM2752 / AM2754-Q1) | AM62A7 | AM67A (AM67A94 / AM67A74) |
|---|---|---|---|
| Control cores | Up to quad 1 GHz lockstep R5F, no Cortex-A | Quad 1.4 GHz A53 + 2x R5F | Quad 1.4 GHz A53 + 3x R5F |
| DSP / AI | 2x 1 GHz C7x, 80 GFLOPS + MMA2F (TOPS N/S) | 1x C7x, 40 GFLOPS; 2 TOPS | 2x C7x, 80 GFLOPS; 4 TOPS |
| Local L2 SRAM | 2.25 MB ECC per C7x | 1.25 MB ECC | 2.25 MB ECC per C7x |
| Memory | None external; ~10.75 MB on-chip ECC SRAM; OptiFlash OSPI XIP | 32-bit LPDDR4, up to 3733 MT/s, up to 8 GB, inline ECC | 32-bit LPDDR4, up to 4000 MT/s, up to 8 GB, inline ECC |
| FPGA ingest | 5x McASP TDM / HS-SPI / HyperBus | 1x 4-lane CSI-2, up to 2.5 Gbps/lane | PCIe Gen3 1-lane, or up to 4x CSI-2 |
| Vision | None | VPAC ISP, 315 MP/s | VPAC3L 600 MP/s + DMPAC dense optical flow |
| Display / GPU | None | 1x DPI, up to 2048x1080; no 3D GPU | Up to 3 displays (DSI / OLDI / DPI); 3D GPU on AM67A94 only |
| Video codec | None | H.264 / H.265, up to 4K | H.264 / H.265, multi-stream |
| I/O | 2-port GbE TSN, 1x USB 2.0, 5x CAN-FD | 2-port GbE, 2x USB 2.0, 3x CAN-FD | PCIe Gen3 / USB 3.1 Gen1 / SGMII sharing 2 SERDES; 2-port GbE |
| Security | Dual-M4F HSM, SECDED ECC, OptiFlash FOTA / OTFA | HSM secure boot, inline ECC | HSM secure boot, inline ECC, isolated R5F safety islands |
| OS / SDK | FreeRTOS / bare-metal MCU+ SDK | Linux Edge AI SDK | Linux Edge AI SDK |
| Package | 15.8 x 15.8 mm, 0.8 mm pitch | 18 x 18 mm, 0.8 mm pitch | 18 x 18 mm, 0.65 mm pitch |
| Boot | Under 1 s (claim) | N/S | N/S |

SoC silicon prices are N/S for all three.

**Front-end, identical on all tiers (reference-design choices, not SoC features):**

| Block | Part / spec |
|---|---|
| Transducer | 64-128 element PZT or CMUT; linear, convex or phased; 2-15 MHz |
| HV transmit | 2-4x TI TX7332: 32-ch, +/-100 V 3-level pulser, active T/R switch, 200 MHz TX beamformer, 16.4 mW/ch |
| Receive AFE | 2x TI AFE5832LP: 32-ch LNA, digital TGC 0-48 dB, 12-bit 40 MSPS or 10-bit 50 MSPS ADC, passive CW mixer, 18.5 mW/ch, 1 Gbps LVDS |
| Front-end FPGA | Lattice / AMD / Microchip low-power; 16-32 LVDS lanes; delay-and-sum RX beamforming; ~0.6-1.0 W |
| Power | Li-ion + TI BQ25792 USB-C PD charger / gauge; +/-70 to +/-100 V programmable boost; low-noise LDOs; TI PMIC (TPS6594 / 65219); TMP117 / TMP112 skin-temperature sensors |
| Wireless | TI CC3351 Wi-Fi 6 + BLE 5.4 |

## 1.5 Feature status heatmap

| ID | Feature | AM275x | AM62A7 | AM67A |
|---|---|---|---|---|
| US1 | Transducer array | **EXT** | **EXT** | **EXT** |
| US2 | HV transmit + T/R | **EXT** TX7332 | **EXT** TX7332 | **EXT** TX7332 |
| US3 | Receive AFE | **EXT** AFE5832LP | **EXT** AFE5832LP | **EXT** AFE5832LP |
| US4 | Front-end beamforming + ingest | **EXT** FPGA; **SoC** McASP / SPI / HyperBus link | **EXT** FPGA; **SoC** 1x CSI-2 link, one probe | **EXT** FPGA; **SoC** PCIe or 4x CSI-2, dual-probe capable |
| US5 | B-mode imaging | **SoC** C7x #1 | **LTD** shared C7x time-sliced with AI | **SoC** dedicated C7x |
| US6 | Scan conversion + speckle | **LTD** C7x, or **HOST** tablet GPU | **SoC** VPAC lens-distortion and scaling blocks | **SoC** VPAC3L + 3D GPU |
| US7 | Doppler (color, PW, CW) | **SoC** C7x #2 | **LTD** C7x + A53 | **SoC** C7x #1 |
| US8 | Elastography | N/S | N/S | **SoC** DMPAC dense optical flow |
| US9 | 3D / 4D volume | **NONE** | **NONE** no 3D GPU | **SoC** 3D GPU (AM67A94 only) |
| US10 | AI guidance | **LTD** compact quantised models in SRAM | **SoC** 2 TOPS at 15-30 fps | **SoC** 4 TOPS, 2+ concurrent models |
| US11 | Display + touch UI | **HOST** tablet | **LTD** single DPI panel, 2D | **SoC** up to 3 displays + external monitor |
| US12 | Wireless streaming | **LTD** compressed frames, no HW encoder; **HOST** tablet app | **SoC** HW H.264 / H.265 over Wi-Fi 6 | **SoC** HW H.265 multi-stream |
| US13 | Storage + DICOM | **HOST** tablet | **SoC** eMMC + local DICOM | **SoC** NVMe / eMMC + PACS archive |
| US14 | Power + battery | **SoC** 3.35-3.65 W (advisor) | **SoC** 4.1-5.15 W (advisor) | **LTD** 5.75-8.0 W (advisor) |
| US15 | Thermal safety | **SoC** R5F reads sensors; duty-cycle loop | same | same; exceeds 5 W continuous |
| US16 | Security + OTA | **SoC** dual-M4F HSM, A/B FOTA, OTFA flash encryption | **SoC** HSM secure boot | **SoC** HSM secure boot, R5F safety islands |
| US17 | Hospital connectivity | **HOST** via tablet | **SoC** TLS 1.3, WPA3-Enterprise, DICOM, HL7 | **SoC** same, plus GbE |
| US18 | Boot + responsiveness | **SoC** under 1 s (claim) | N/S | N/S |

## 1.6 Priority by product tier `[Inferred]`

Priority is the author's judgement from each tier's description in the source. It needs clinical and customer validation. **M** = must, **S** = should, **O** = optional.

| ID | Feature | Wireless pocket probe (AM275x) | AI-guided handheld (AM62A7) | Flagship / 3D (AM67A) |
|---|---|---|---|---|
| US1-US4 | Acquisition chain | M | M | M |
| US5 | B-mode | M | M | M |
| US6 | Scan conversion | M | M | M |
| US7 | Doppler | S | S | M |
| US8 | Elastography | O | O | S |
| US9 | 3D / 4D | O | O | S |
| US10 | AI guidance | S | M | M |
| US11 | Display + touch | O (tablet) | M | M |
| US12 | Wireless streaming | M | M | S |
| US13 | Storage + DICOM | O (tablet) | M | M |
| US14 | Power + battery | M | M | S |
| US15 | Thermal safety | M | M | M |
| US16 | Security + OTA | M | M | M |
| US17 | Hospital connectivity | O (tablet) | M | M |
| US18 | Boot | M | S | S |

## 1.7 Gap review `[Inferred]`

### Platform-specific

| Platform | Item | Status | Consequence |
|---|---|---|---|
| AM275x | Ingest bandwidth | See 1.11 and source inconsistencies below | Source says the 5x McASP / SPI / HyperBus link carries beamformed IQ, with "lower peak bandwidth than CSI-2 or PCIe". No data rate is stated, so whether it supports the source's own tier is unproven |
| AM275x | Video encode | **NONE** | Source says "no hardware H.265 encoder" yet streams "compressed frames" over Wi-Fi 6. The compression method and its CPU / SRAM cost are not stated |
| AM275x | Tablet dependency | **HOST** | The UI, cine loop, DICOM and cloud upload all live in an iOS / Android app, which the source does not scope. The source admits the app must be maintained |
| AM275x | Clinical regulatory scope | N/S | The tablet app is part of the medical device system, so the regulated product is larger than the probe `[Verify]` |
| AM275x | AI model size | Fits in ~10.75 MB SRAM | The source gives no model sizes. SRAM also holds Doppler, demodulation and frame buffers `[Verify]` |
| AM62A7 | Single CSI-2 port | One 4-lane port | One probe at a time. Multi-probe or high-channel raw RF needs AM67A |
| AM62A7 | Shared C7x | One C7x core | Source says it "time-slices IQ demodulation and log compression with AI". Frame rate with AI active is not stated |
| AM62A7 | Display | DPI only, 2D | No 3D, and DSI panels need a bridge `[Inferred]` |
| AM62A7 | Storage | eMMC only listed | Raw RF capture is not supported (USB 2.0 only) |
| AM67A | Power | 5.75-8.0 W by the source's own advisor | Above the source's own 4-5 W continuous handheld envelope. Needs a split chassis with the AFE in the handpiece and compute in a tablet or cart-lite |
| AM67A | SERDES | PCIe, USB 3.1 and SGMII share 2 lanes | Lane plan needed before schematic: e.g. 1 PCIe for FPGA + 1 USB 3.1 for NVMe, which leaves no SGMII |
| AM67A | SKU | AM67A94 vs AM67A74 | 3D GPU exists only on the AM67A94. The source says choose the 74 to save BOM if headless |
| AM67A | Package | 0.65 mm pitch | Harder layout and fabrication |
| All | Front end | **EXT** FPGA mandatory | No Sitara captures 16-32 LVDS lanes. The FPGA adds BOM, ~0.6-1.0 W, a bitstream to maintain, and a regulated-software-of-unknown-provenance question `[Verify]` |

### Source inconsistencies to resolve `[Verify]`

| Item | What the source says | Issue |
|---|---|---|
| Raw ingest vs link | Per channel: 12-bit x 40 MSPS = 480 Mbps. The source's own max, 64 ch, is 30.72 Gbps of raw data | Raw data exceeds every ingest link (CSI-2 ~10 Gbps, PCIe 8 Gbps, USB 2.0 480 Mbps). It works only because the FPGA beamforms first, which collapses 64 channels into a few IQ lines. The source never states the post-beamform data rate |
| LVDS lane count | "16-32 lanes of 1 Gbps" for 2 AFE5832LP (64 ch) | At 12 bit x 40 MSPS x 64 ch = 30.72 Gbps, 32 lanes at 1 Gbps (32 Gbps) leaves ~4 % margin. Lane rate needs checking `[Verify]` |
| Power: probe | KPI card says "4-5 W continuous handheld envelope" | The AFE and TX parts at 64 ch alone come to ~2.2 W by their quoted per-channel figures (16.4 + 18.5 mW/ch x 64), before FPGA, SoC and radio. The advisor uses 1.2-1.7 W `[Inferred arithmetic]`. TX power also depends on duty cycle |
| Power: AM275x | Advisor range 3.35-3.65 W for the recommended AM275x configurations | Lowest of the three, yet still near the source's 4-5 W limit once Wi-Fi is active |
| Power: AM67A | Output block says "exceeds 5 W in continuous flagship mode" | Advisor gives 5.75-8.0 W when AM67A is recommended |
| Thermal limit | "<41 C surface" in the hero; "<41-43 C skin contact" in the advisor | The IEC 60601-1 applied-part limits depend on contact duration and material. The source does not say which applies `[Verify]` |
| Wi-Fi stream | AM275x row says "USB 2.0 480 Mbps or Wi-Fi 6 compressed frames" | No frame size, compression ratio, or latency target is given for any platform |
| AM62A7 display | "DPI up to 2048x1080" | The acoustic source gives "1080p60" for the same SoC |
| AM67A-A74 | "AM67A74 to save BOM/power if headless" | The source gives no AM67A74 spec differences beyond "no 3D GPU" |
| Medical standards | Only IEC 60601-1 is named | A diagnostic ultrasound device is also subject to acoustic output limits (e.g. IEC 60601-2-37) and software lifecycle rules (e.g. IEC 62304), none of which are mentioned `[Verify]` |

## 1.8 Platform architectures by silicon block

Each diagram shows what lives on the SoC, what is off-chip, and what stays with the tablet.

### 1.8.1 AM275x - DDR-less wireless pocket probe

```mermaid
flowchart LR
    subgraph FE["Front end, off-chip, same on all tiers"]
        XD["64-128 element transducer<br/>US1"]:::ext
        TX["2-4x TX7332<br/>HV pulser + T/R, US2"]:::ext
        AFE["2x AFE5832LP<br/>LNA, TGC, ADC, US3"]:::ext
        FPGA["Low-power FPGA<br/>LVDS in, DAS beamformer, US4"]:::ext
    end

    subgraph HOSTG["Companion tablet app"]
        TAB["UI, cine loop, scan conversion option<br/>DICOM, cloud<br/>US6 US11 US13 US17"]:::host
    end

    subgraph SOC["AM275x SoC, DDR-less"]
        LNK["5x McASP / HS-SPI / HyperBus<br/>US4 ingest, DMA to SRAM"]:::full
        C7A["C7x #1<br/>US5 IQ, envelope, log"]:::full
        C7B["C7x #2<br/>US7 Doppler, US6 optional"]:::full
        MMA["MMA2F<br/>US10 compact AI"]:::limited
        SRAM["~10.75 MB ECC SRAM<br/>2.25 MB L2 per C7x"]:::limited
        R5["Quad lockstep R5F<br/>FreeRTOS, US15 thermal loop, US18"]:::full
        IO["USB 2.0 + 2-port GbE TSN<br/>US12"]:::full
        SEC["Dual-M4F HSM + OptiFlash<br/>US16"]:::full
        NO["No display, no CSI-2, no HW encoder<br/>US8 US9 US11 omitted or hosted"]:::none
    end

    WIFI["CC3351 Wi-Fi 6 + BLE 5.4<br/>US12"]:::ext
    PWR["Li-ion + BQ25792 + HV boost + LDOs + PMIC<br/>US14"]:::ext
    TMP["Skin-temperature sensors<br/>US15"]:::ext

    XD <--> TX
    TX --> AFE
    AFE -->|"LVDS"| FPGA
    FPGA -->|"IQ"| LNK
    LNK --> SRAM
    SRAM --- C7A
    SRAM --- C7B
    C7A --> C7B
    C7B --> MMA
    C7B --> IO
    IO -->|"USB 2.0 or SDIO/SPI"| WIFI
    IO --> TAB
    WIFI --> TAB
    TMP -->|"I2C"| R5
    R5 -.->|"throttle PRF"| FPGA
    SEC --- R5
    PWR --> SOC

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef host fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** no display, encoder or 3D; depends on a tablet app (in regulatory scope); no stated ingest data rate; AI and Doppler share limited SRAM.

### 1.8.2 AM62A7 - AI-guided handheld

```mermaid
flowchart LR
    subgraph FE["Front end, off-chip, same on all tiers"]
        XD["Transducer<br/>US1"]:::ext
        TX["TX7332<br/>US2"]:::ext
        AFE["AFE5832LP<br/>US3"]:::ext
        FPGA["Low-power FPGA<br/>CSI-2 TX IP, US4"]:::ext
    end

    subgraph OUTG["Off-chip output"]
        PNL["5-6 inch DPI touch panel<br/>US11"]:::ext
        EMMC["eMMC<br/>US13"]:::ext
        WIFI["CC3351 Wi-Fi 6 + BLE 5.4<br/>US12 US17"]:::ext
        TAB["Clinician tablet<br/>optional, H.265 stream"]:::host
    end

    subgraph SOC["AM62A7 SoC"]
        CSI["1x 4-lane CSI-2, 2.5 Gbps/lane<br/>US4 ingest, one probe"]:::limited
        VP["VPAC ISP 315 MP/s<br/>US6 scan conversion, denoise"]:::full
        C7["1x C7x + MMA, 2 TOPS, 40 GFLOPS<br/>US5 B-mode, US7 Doppler, US10 AI"]:::limited
        A53["Quad A53 1.4 GHz + 2x R5F<br/>UI, DICOM, spectral trace, US15"]:::full
        COD["H.264 / H.265 codec<br/>US12"]:::full
        DPI["1x DPI up to 2048x1080<br/>US11"]:::limited
        MEM["32-bit LPDDR4 inline ECC, up to 8 GB"]:::full
        SEC["HSM secure boot<br/>US16"]:::full
        NO["No 3D GPU, no PCIe, USB 2.0 only<br/>US8 US9 omitted"]:::none
    end

    PWR["Li-ion + BQ25792 + HV boost + LDOs + PMIC<br/>US14"]:::ext
    TMP["Skin-temperature sensors<br/>US15"]:::ext

    XD <--> TX
    TX --> AFE
    AFE -->|"LVDS"| FPGA
    FPGA -->|"CSI-2"| CSI
    CSI --> VP
    VP --> C7
    C7 --> A53
    A53 --> COD
    A53 --> DPI --> PNL
    A53 --- MEM
    A53 --- EMMC
    COD --> WIFI --> TAB
    A53 --- WIFI
    TMP -->|"I2C"| A53
    A53 -.->|"throttle PRF"| FPGA
    SEC --- A53
    PWR --> SOC

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef host fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** one probe, one C7x shared between imaging and AI, 2D only, no raw RF capture.

### 1.8.3 AM67A - flagship / 3D / elastography

```mermaid
flowchart LR
    subgraph FE["Front end, off-chip, same on all tiers"]
        XD["Transducer, dual probe possible<br/>US1"]:::ext
        TX["2-4x TX7332<br/>US2"]:::ext
        AFE["AFE5832LP<br/>US3"]:::ext
        FPGA["Low-power FPGA<br/>PCIe or CSI-2 TX, US4"]:::ext
    end

    subgraph OUTG["Off-chip output"]
        PNL["DSI / OLDI touch panel + external monitor<br/>US11"]:::ext
        NVME["NVMe + USB 3.1<br/>raw RF, DICOM, US13"]:::ext
        WIFI["CC3351 Wi-Fi 6 + GbE<br/>US12 US17"]:::ext
    end

    subgraph SOC["AM67A SoC, AM67A94"]
        PCI["PCIe Gen3 1-lane or 4x CSI-2<br/>US4 ingest"]:::full
        VP["VPAC3L 600 MP/s<br/>US6"]:::full
        DMP["DMPAC dense optical flow<br/>US8 strain elastography"]:::full
        C7A["C7x #1<br/>US5 B-mode, US7 Doppler"]:::full
        C7B["C7x #2 + MMA<br/>US10 multi-model AI, 4 TOPS"]:::full
        GPU["3D GPU<br/>US9 3D/4D, US11 UI"]:::full
        A53["Quad A53 1.4 GHz + 3x R5F<br/>UI, DICOM, US15 US16"]:::full
        COD["H.264 / H.265, multi-stream<br/>US12"]:::full
        DISP["Up to 3 displays<br/>US11"]:::full
        MEM["32-bit LPDDR4 4000 MT/s ECC"]:::full
        SER["2 shared SERDES<br/>PCIe, USB 3.1, SGMII"]:::limited
    end

    PWR["Li-ion + BQ25792 + HV boost + LDOs + PMIC<br/>US14, exceeds 5 W"]:::limited

    XD <--> TX
    TX --> AFE
    AFE -->|"LVDS"| FPGA
    FPGA --> PCI
    PCI --> C7A
    C7A --> VP
    VP --> DMP
    VP --> GPU
    C7A --> C7B
    C7B --> A53
    GPU --> DISP --> PNL
    A53 --> COD --> WIFI
    A53 --- MEM
    PCI --- SER
    SER --- NVME
    PWR --> SOC

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
```

**Gaps:** 5.75-8.0 W by the source's advisor; AM67A74 drops the GPU; SERDES shared; split-chassis likely.

## 1.9 Non-functional requirements and claims

| Requirement | AM275x | AM62A7 | AM67A |
|---|---|---|---|
| Product tier | Wireless pocket probe | AI-guided wireless / single-screen handheld | Flagship all-in-one / 3D |
| Source power range (advisor) | 3.35-3.65 W | 4.1-5.15 W | 5.75-8.0 W |
| Continuous handheld limit | 4.0-5.0 W | same | exceeded; tablet / cart-lite |
| Surface temperature | Under 41 C (hero) / 41-43 C skin (advisor) | same | same |
| Boot | Under 1 s | N/S | N/S |
| AI rate | Compact models only | 15-30 fps | 2+ concurrent |
| Wireless frame rate | N/S | 30-60 fps (claim) | N/S |
| Cybersecurity surface | Minimal SBOM, no Linux (claim) | Linux CVE management required | same |

Claims the source makes. None is established by choosing a SoC.

| Claim | Where | Status |
|---|---|---|
| IEC 60601-1 thermal compliance | Hero, power block | `[Verify]`; source itself says verify on the target PCB. Thermal loop is a design intent |
| Minimal EU CRA / FDA cybersecurity footprint | AM275x stack card | `[Verify]`; a small SBOM helps but is not a compliance result |
| Auto-EF, B-line scoring, needle guidance, vessel / bladder detection | AI rows | No accuracy, dataset, validation or clearance pathway stated `[Verify]`; these are clinical decision-support functions |
| DICOM, PACS, HL7 interoperability | AM62A7, AM67A | Stated as enabled by Linux networking; no conformance claim is made |
| "Verified hardware specifications" | Comparison section header | Not verified in this repo `[Verify]` |

## 1.10 Key data flows

### Pipeline: where each stage runs

```mermaid
flowchart LR
    S1["1 HV excitation<br/>TX7332"] --> S2["2 LNA, TGC, ADC<br/>AFE5832LP"] --> S3["3 LVDS capture + RX beamforming<br/>FPGA"] --> S4["4 IQ demod, envelope, log"] --> S5["5 Scan conversion<br/>+ speckle"] --> S6["6 Doppler / elastography"] --> S7["7 AI guidance"] --> S8["8 Encode, stream, UI, DICOM"]
```

Stages 1-3 are identical on all tiers. Stages 4-8:

| Stage | AM275x | AM62A7 | AM67A |
|---|---|---|---|
| 4 IQ, envelope, log | C7x #1 | Shared C7x | Dedicated C7x #1 |
| 5 Scan conversion | C7x, or tablet GPU | VPAC + C7x | VPAC3L + 3D GPU |
| 6 Doppler / flow | C7x #2 | C7x + A53 | C7x #1 + DMPAC |
| 7 AI | MMA2F, compact | C7x + MMA, 2 TOPS | Dual C7x + MMA, 4 TOPS |
| 8 Output | R5F to tablet | H.265 + A53 + DPI | GPU + multi-display + NVMe |

### Platform selection `[Inferred]`

Derived from the source's configurator logic (re-run here; the source lists no decision tree).

```mermaid
flowchart TB
    START(["POCUS concept"]) --> Q1{"Flagship form factor,<br/>elastography, 2+ AI models<br/>or raw RF NVMe capture?"}
    Q1 -->|"Yes"| R3["AM67A<br/>5.75-8.0 W, split chassis"]
    Q1 -->|"No"| Q2{"Integrated screen, H.265 stream,<br/>or DDR allowed?"}
    Q2 -->|"Yes"| R2["AM62A7<br/>4.1-5.15 W"]
    Q2 -->|"No: headless, DDR-less priority"| R1["AM275x<br/>3.35-3.65 W, tablet app"]
```

Branch order matters: the source tests AM67A conditions first, then AM62A7, so a DDR-less requirement is overridden by any AM67A trigger.

### Thermal loop (US15)

```mermaid
flowchart LR
    SENS["Skin-temperature sensors<br/>TMP117 / TMP112"] -->|"I2C"| CTL["R5F or A53<br/>thermal controller"]
    PWRT["BQ25792 + PMIC telemetry"] -->|"I2C"| CTL
    CTL -->|"limit PRF / frame rate"| TXC["TX7332 excitation<br/>via FPGA"]
    CTL -->|"idle freeze"| IMG["Imaging pipeline"]
    TXC --> HEAT["Probe heat"] --> SENS
```

### Source advisor power model (reproduced)

Total = AFE+TX + FPGA + SoC + I/O, in watts.

| Term | Formula in source |
|---|---|
| AFE + TX | 1.2 + 0.3 (Doppler) + 0.2 (elastography) |
| FPGA | 0.65 + 0.25 (AM67A) or 0.15 (AM62A7) |
| SoC | 0.95 (AM275x) / 1.55 (AM62A7) / 2.65 (AM67A), + 0.45 multi-AI, + 0.30 elastography |
| I/O | 0.55 Wi-Fi, + 0.75 handheld screen, + 1.45 flagship screen + NVMe, + 0.55 NVMe |

| Reference configuration (Doppler on) | Recommended | Total |
|---|---|---|
| Pocket probe | AM275x | 3.65 W |
| Integrated-screen handheld | AM62A7 | 5.15 W |
| Flagship | AM67A | 7.05 W |
| Pocket probe + elastography | AM67A | 6.10 W |

Note the handheld default (5.15 W) already sits above the source's 5.0 W marker.

## 1.11 Open questions

- All: what is the post-beamforming data rate into the SoC, per tier? Raw front-end data (30.72 Gbps at 64 ch) is far above any ingest link, so this number decides whether AM275x's McASP / SPI path is adequate.
- AM275x: how are frames compressed with no encoder, and what do the tablet app and its regulatory scope look like?
- AM275x: can Doppler, demodulation, frame buffers and AI models fit in ~10.75 MB SRAM?
- AM62A7: what is the frame rate when the single C7x is time-sliced between imaging and AI?
- AM67A: how is a 5.75-8.0 W design packaged as a handheld, and how are the 2 SERDES lanes allocated across FPGA, NVMe and Ethernet?
- All: acoustic output limits, software lifecycle and cybersecurity standards beyond IEC 60601-1 are not addressed in the source.
- All: AI accuracy, validation and regulatory pathway are not stated.
- SoC silicon prices, AM62A7 and AM67A boot time, and AM275x storage are not stated.
- Priorities in 1.6 and gaps in 1.7 need clinical and customer validation; claims in 1.9 need regulatory review before external use.
