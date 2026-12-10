# 01 - Feature-Driven Architecture (Acoustic Imaging Camera)

Architecture organised by **what an acoustic imaging camera must do**, mapped onto the **silicon blocks** of AM275x, AM62A7 and AM67A. Structure mirrors [drone GCS doc 08](../../drone_gcs/docs/08-feature-architecture.md). Software stack detail (SDKs, UI frameworks, libraries) is intentionally left out except where it decides what a platform can do.

> **Platforms.** This source covers **AM275x, AM62A7 and AM67A**, not AM62L / AM625SIP.
> **Provenance.** The source is an engineering reference architecture (`source/acoustic_imaging_camera_reference_architecture.html`). It publishes no feature list. The feature list (AC1-AC16), priorities (1.6) and gap review (1.7) are `[Inferred]` by the doc author. Hardware facts come from the source and have **not** been checked against TI datasheets.
> **Maturity.** The source states no bench, validation or certification status for any platform. Everything below is an architecture claim. The "2027-2028 reference design" framing is the source's own.
> **Source caveat.** The source's simulator (beamforming viewfinder) uses illustrative values, not performance data. Several source figures disagree with each other; see 1.8.
> Diagrams have not been rendered in a Mermaid renderer.

## 1.1 Reading the status tags

| Tag | Meaning |
|---|---|
| **SoC** | Provided by the SoC itself |
| **EXT** | Needs an external chip, sensor or module (mics, front-end chips, FPGA, cameras, panel) |
| **HOST** | Done by the tethered phone or a server, not the device |
| **LTD** | Supported with constraints |
| **NONE** | Omitted on this platform |
| **N/S** | Not stated in the source |

Diagram colours: green = SoC, blue = external, purple = host, amber = limited, red = omitted.

**Key architectural fact:** acoustic beamforming runs on-device on all three platforms. What changes is **who owns imaging and UI**: the phone (AM275x), the device itself (AM62A7), or the device with thermal and depth fusion (AM67A). The SoC choice therefore decides camera input, display, recording and power, more than the acoustic math.

## 1.2 What an acoustic imaging camera needs

```mermaid
flowchart TB
    CAM(["Acoustic imaging camera"])

    CAM --> ACO["Acoustic sensing and compute"]
    CAM --> IMG["Imaging and fusion"]
    CAM --> OUT["Output and interface"]
    CAM --> PLT["Platform"]

    ACO --> AC1["AC1 Mic array capture<br/>2-100 kHz"]
    ACO --> AC2["AC2 Mic front-end<br/>PDM decimation, phase trim"]
    ACO --> AC3["AC3 Beamforming<br/>FFT, CSM, DAS, CLEAN-SC, DAMAS"]
    ACO --> AC4["AC4 Fault classification AI<br/>leak, partial discharge, bearing"]

    IMG --> AC5["AC5 Visible camera + ISP"]
    IMG --> AC6["AC6 Thermal LWIR imaging"]
    IMG --> AC7["AC7 Depth + parallax correction"]
    IMG --> AC8["AC8 Acoustic-optical-thermal fusion"]

    OUT --> AC9["AC9 Display + touch UI"]
    OUT --> AC10["AC10 Video recording"]
    OUT --> AC11["AC11 Inspection reporting"]
    OUT --> AC12["AC12 Host link + streaming"]

    PLT --> AC13["AC13 Power, battery, thermal"]
    PLT --> AC14["AC14 Connectivity"]
    PLT --> AC15["AC15 Storage"]
    PLT --> AC16["AC16 Security, OTA, boot"]
```

## 1.3 Generic functional architecture

Every platform needs the same acoustic chain. What differs is where the imaging and UI blocks live.

```mermaid
flowchart LR
    SRC(["Sound source<br/>leak, discharge, bearing"])
    USER(["Inspector"])

    subgraph ACOU["Acoustic chain, on-device"]
        AC1["AC1 Mic array"]
        AC2["AC2 Front-end"]
        AC3["AC3 Beamforming"]
        AC4["AC4 Fault AI"]
    end

    subgraph IMGB["Imaging"]
        AC5["AC5 Visible camera"]
        AC6["AC6 Thermal"]
        AC7["AC7 Depth + parallax"]
    end

    AC8["AC8 Fusion overlay"]

    subgraph OUTB["Output"]
        AC9["AC9 Display + touch"]
        AC10["AC10 Recording"]
        AC11["AC11 Reports"]
        AC12["AC12 Host link + stream"]
    end

    AC13["AC13 Power + thermal"]
    AC14["AC14 Connectivity"]
    AC15["AC15 Storage"]
    AC16["AC16 Security + OTA"]

    SRC --> AC1 --> AC2 --> AC3 --> AC4
    AC3 --> AC8
    AC5 --> AC8
    AC6 --> AC8
    AC7 --> AC8
    AC8 --> AC9
    AC4 --> AC9
    AC8 --> AC10
    AC4 --> AC11
    AC8 --> AC12
    AC9 --> USER
    AC10 --> AC15
    AC11 --> AC15
    AC12 --> AC14
    AC13 -.- ACOU
    AC16 -.- AC14
```

Design point: **AC3 beamforming sits ahead of fusion**, so a platform without imaging blocks can still produce a heatmap and hand fusion to a host. That is exactly the AM275x model.

## 1.4 Silicon resources (platform attributes, not features)

| Attribute | AM275x (AM2754-Q1) | AM62A7 | AM67A (AM67A94) |
|---|---|---|---|
| Control cores | Quad 1 GHz lockstep Cortex-R5F | Quad 1.4 GHz A53 + 2x 800 MHz R5F | Quad 1.4 GHz A53 + 3x 800 MHz R5F |
| DSP / AI | 2x C7x, 80 GFLOPS + MMA2F (TOPS N/S) | 1x C7x, 40 GFLOPS; 2 TOPS INT8 | 2x C7x, 80 GFLOPS; 4 TOPS INT8 |
| Memory | None external; ~10.75 MB on-chip ECC SRAM | 32-bit LPDDR4, 3733 MT/s, inline ECC | 32-bit LPDDR4, 4000 MT/s, inline ECC |
| Mic ingest | 5x McASP, 26 data pins, up to 50 MHz; 2x 16-ch HW ASRC | 3x McASP, or FPGA via CSI-2 / SPI | PCIe Gen3 1-lane, CSI-2 virtual channel, or 5x McASP |
| Camera input | None | 1x 4-lane CSI-2 (2.5 Gbps/lane) + VPAC ISP | 4x 4-lane CSI-2 + VPAC + DMPAC stereo depth |
| Display | None | 1x DPI 24-bit RGB, 1080p60 | 3x (DSI / OLDI / DPI) |
| 3D GPU | None | None | IMG BXS-4-64, 50 GFLOPS |
| Video codec | None | 4K H.264 / H.265 | 4K60 H.264 / H.265 |
| Network / USB | USB 2.0; 2-port GbE (PTP / TSN) | 2-port GbE | 2x GbE; USB 3.1 shares SERDES with PCIe |
| Security | HSM; OptiFlash OSPI FOTA / OTFA | N/S | N/S |
| OS / SDK | FreeRTOS MCU+ SDK | Linux Edge AI SDK | Linux Edge AI SDK |
| Boot | Under 1 s (source claim) | N/S | N/S |
| Package | N/S | N/S | 18 x 18 mm |
| Active power (system) | 2.5-3.8 W | 4.5-6.0 W | 6.5-9.0 W |
| Target product price | ~$900 puck; fixed PoE node | $1.5k-$5k handheld | $5k-$15k+ flagship / robot |

SoC silicon prices are N/S for all three.

**Reference-design choices, not SoC features:** MEMS microphones (Knowles / Infineon / TDK class), 8x TI PCMD3180 front-end, Lattice / Gowin FPGA, 5-12 MP CMOS sensor, 640x512 LWIR core, stereo / ToF depth sensor, 3.5-7 inch panel, RGB-to-DSI bridge, Wi-Fi 6 module, eMMC / TF card, 3.6 V 5000 mAh (18.5 Wh) Li-ion, USB-C PD, 802.3af PoE, IP54 / IP55 enclosure.

## 1.5 Feature status heatmap

| ID | Feature | AM275x | AM62A7 | AM67A |
|---|---|---|---|---|
| AC1 | Mic array capture | **EXT** 64 mics; **SoC** McASP ingest | **EXT** 64-128 mics; **SoC** McASP or CSI-2 / SPI ingest | **EXT** 128 mics; **SoC** PCIe / CSI-2 VC / McASP ingest |
| AC2 | Mic front-end | **EXT** 8x PCMD3180, FPGA-free, 163 ns phase trim | **EXT** PCMD3180 bank (32-64 ch) or FPGA (128 ch) | **EXT** FPGA aggregator |
| AC3 | Beamforming | **SoC** 2x C7x + MMA2F; 64-ch at 30-60 fps in SRAM (source claim) | **SoC** 1x C7x, 40 GFLOPS | **SoC** 2x C7x, 80 GFLOPS |
| AC4 | Fault classification AI | **LTD** compact models on MMA2F | **SoC** 2 TOPS | **SoC** 4 TOPS |
| AC5 | Visible camera + ISP | **NONE** (phone camera, **HOST**) | **SoC** 1x CSI-2 + VPAC, 5-12 MP | **SoC** 4x CSI-2 + VPAC, 12 MP |
| AC6 | Thermal LWIR | **NONE** | **LTD** via USB / SPI or virtual-channel mux; sensor **EXT** | **SoC** CSI-2; sensor **EXT** (LWIR core $1k+) |
| AC7 | Depth + parallax | **NONE**; mechanical alignment on phone | **NONE** no DMPAC; VPAC lens warp only, distance input `[Inferred: manual]` | **SoC** DMPAC stereo depth |
| AC8 | Fusion overlay | **HOST** phone app / GPU | **LTD** VPAC lens correction + A53 + display, 2D | **SoC** DMPAC + 3D GPU |
| AC9 | Display + touch UI | **HOST** phone screen | **LTD** single DPI panel, no 3D GPU; touch controller **EXT** | **SoC** triple display + 3D GPU |
| AC10 | Video recording | **NONE** | **SoC** 4K H.264 / H.265 | **SoC** 4K60 H.265 |
| AC11 | Inspection reporting | N/S | **SoC** local ISO 50001-style PDF / CSV | **SoC** same stated for the Linux tier |
| AC12 | Host link + streaming | **SoC** USB 2.0 heatmap ~1.5 Mbps, or GbE | **SoC** H.265 + RTSP | **SoC** RTSP over GbE (robot payload) |
| AC13 | Power, battery, thermal | **SoC** 2.5-3.8 W; ~5.8 hrs claimed | **LTD** 4.5-6.0 W; ~3.5 hrs claimed; sealed limit 6 W | **LTD** 6.5-9.0 W; exceeds sealed handheld limit |
| AC14 | Connectivity | **SoC** USB 2.0, 2-port GbE; PoE (**EXT**) | **SoC** GbE; **EXT** Wi-Fi 6, USB-C | **SoC** 2x GbE; ROS 2 / RTSP bridge |
| AC15 | Storage | N/S (firmware in OSPI) | **EXT** eMMC / TF card | N/S |
| AC16 | Security, OTA, boot | **SoC** HSM, OptiFlash FOTA / OTFA; under 1 s boot | N/S (Linux, standard CVE exposure) | N/S (Linux, standard CVE exposure) |

## 1.6 Priority by product tier `[Inferred]`

Priority is the author's judgement from each tier's description in the source. It needs customer validation. **M** = must, **S** = should, **O** = optional.

| ID | Feature | Phone puck / PoE node (AM275x) | Standalone handheld (AM62A7) | Tri-modal / robot (AM67A) |
|---|---|---|---|---|
| AC1-AC3 | Capture, front-end, beamforming | M | M | M |
| AC4 | Fault AI | S | M | M |
| AC5 | Visible camera | O (phone) | M | M |
| AC6 | Thermal | O | O | M |
| AC7 | Depth + parallax | O | S | M |
| AC8 | Fusion overlay | S (phone) | M | M |
| AC9 | Display + touch | O (phone) | M | M |
| AC10 | Recording | O | M | S |
| AC11 | Reporting | O | M | S |
| AC12 | Host link + streaming | M | S | M (robot RTSP) |
| AC13 | Power + thermal | M | M | M |
| AC14 | Connectivity | M | M | M |
| AC15 | Storage | O | M | S |
| AC16 | Security + OTA | M (EU CRA) | S | S |

## 1.7 Gap review `[Inferred]`

### Platform-specific

| Platform | Item | Status | Consequence |
|---|---|---|---|
| AM275x | AC5-AC10 | **NONE** / **HOST** by design | Source says do not force standalone video recording onto it. Needs a phone app, which the source does not scope, and the source admits mobile-app maintenance and mechanical parallax alignment as costs |
| AM275x | PoE node UI | N/S | A fixed substation node has no phone. The source does not say what displays its heatmap |
| AM275x | Channel scaling | Source ambiguous | Source says above 64 ch an FPGA is the crossover, yet gives no high-speed ingest for AM275x (no CSI-2, PCIe N/S). On paper 16 TDM pins fit in the 26 available `[Inferred]`, but the source never validates it |
| AM275x | Memory | No budget given | Beamforming runs from ~10.75 MB SRAM with no DDR. One full 64x64 complex float32 covariance matrix is 32 KB per frequency bin `[Inferred arithmetic]`, so bin count, steering data and FFT buffers decide whether it fits `[Verify]` |
| AM275x | AC4 | TOPS N/S | "Compact models" only; detection accuracy is not stated for any platform |
| AM62A7 | CSI-2 contention | One 4-lane port | The same port serves the visible camera and, for 128 ch, the FPGA mic stream via virtual channels. Source acknowledges "virtual-channel muxing" without a bandwidth plan `[Verify]` |
| AM62A7 | Display | DPI only | A DSI panel needs an RGB-to-DSI bridge (extra BOM) |
| AM62A7 | 128-ch handheld | Exceeds budget | By the source's own advisor coefficients (4.4 + 0.9 + 0.3 + 0.6) it computes 6.2 W against the 6.0 W sealed limit, ~3.0 hrs. 64 ch at 100 kHz computes 5.7 W, ~3.2 hrs |
| AM62A7 | FPGA | +$6-$12, +0.5-0.8 W | The source's cost for 128-ch handhelds |
| AM62A7 | Tri-modal | **NONE** depth, no 3D GPU, thermal only via USB / SPI | Cannot reach flagship fusion |
| AM67A | Power | 6.5-9.0 W | Above the 6 W sealed limit; needs a finned IP55 chassis or a 12-24 V rail. With the advisor coefficients, 128 ch + 100 kHz + tri-modal computes 8.8 W, ~2.1 hrs on 18.5 Wh |
| AM67A | BOM | LPDDR4 + $1k+ LWIR core | Only makes sense at $5k-$15k+ |
| AM67A | SERDES | PCIe Gen3 and USB 3.1 share lanes | Lane plan needed early; PCIe is the 128-ch ingest path |
| AM67A | Integration | 3D shaders, ROS 2 / RTSP bridges | Source flags higher software effort |

### Source inconsistencies to resolve `[Verify]`

| Item | What the source says | Issue |
|---|---|---|
| Sample rate vs band | "2-100 kHz" capture; 64 ch at 200 kSPS = 204.8 Mbps | 200 kSPS gives exactly 100 kHz Nyquist, no guard band. The advisor uses 220 kSPS for the 100 kHz option (64 ch = 225.3 Mbps, 28.2 MHz TDM clock) |
| AM62A7 power | Architecture card: 5.2 W, ~3.5 hrs. Advisor default: computes 5.7 W, ~3.2 hrs | Two figures for the same configuration |
| AM275x power | Card: ~3.2 W, ~5.8 hrs. Advisor: 3.3 W at 64 ch + 100 kHz | Minor |
| AM67A streams | "Dual 4K60 H.265 RTSP streams (Thermal + Acoustic-Optical)" | The thermal core is 640x512, so a 4K60 thermal stream would be upscaled. The source lists the codec as "4K60" and never says it can encode two 4K60 streams at once |
| AM275x with 128 mics | Advisor advises FPGA over "CSI-2 / high-speed bus" | AM275x has no CSI-2 |
| AM62A7 camera | Hero: "12 MP ISP"; pipeline: "5-12 MP" | Resolution limit unclear |

## 1.8 Platform architectures by silicon block

Each diagram is organised around that SoC's own blocks and the features each serves.

### 1.8.1 AM275x - DDR-less headless puck / PoE node

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        MIC["64 PDM MEMS mics, 2-100 kHz<br/>AC1"]:::ext
        FE["8x PCMD3180 PDM-to-TDM<br/>163 ns phase trim, AC2"]:::ext
        PWR["3.6 V 5000 mAh Li-ion or 802.3af PoE<br/>TI PMIC + low-noise LDO, AC13"]:::ext
        NET["Substation network<br/>PTP / TSN, AC14"]:::ext
    end

    subgraph PH["Host"]
        APP["Phone app<br/>camera, display, recording, fusion<br/>AC5 AC8 AC9 AC10"]:::host
    end

    subgraph SOC["AM275x SoC, DDR-less"]
        MC["5x McASP, 26 pins, 50 MHz<br/>+ 2x 16-ch ASRC, AC1 ingest"]:::full
        C7["2x C7x 80 GFLOPS + MMA2F<br/>AC3 beamforming, AC4 compact AI"]:::full
        SR["~10.75 MB ECC SRAM<br/>no external DRAM"]:::limited
        R5["Quad 1 GHz lockstep R5F<br/>FreeRTOS, I/O stack"]:::full
        IO["USB 2.0 + 2-port GbE<br/>AC12 AC14"]:::full
        SEC["HSM + OptiFlash FOTA / OTFA<br/>AC16"]:::full
        NOC["No CSI-2, no display, no codec<br/>AC5 AC6 AC7 AC9 AC10 omitted"]:::none
    end

    MIC --> FE -->|"8 TDM lines, 25.6 MHz"| MC
    MC -->|"DMA"| SR
    SR --- C7
    C7 --> R5
    R5 --> IO
    IO -->|"USB 2.0, ~1.5 Mbps heatmap"| APP
    IO -->|"GbE"| NET
    PWR --> SOC
    SEC --- R5

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef host fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** no imaging, display or recording on-device; depends on a phone app; 64-ch ceiling is unproven beyond; no stated memory budget.

### 1.8.2 AM62A7 - standalone handheld

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        MIC["64-128 PDM MEMS mics<br/>AC1"]:::ext
        FE["PCMD3180 bank 32-64 ch<br/>or Lattice / Gowin FPGA for 128 ch<br/>AC2"]:::ext
        CAM["5-12 MP CMOS sensor<br/>AC5"]:::ext
        LW["LWIR sensor, optional<br/>AC6"]:::ext
        PNL["3.5-7 inch touch panel<br/>RGB-to-DSI bridge if DSI, AC9"]:::ext
        STO["eMMC / TF card<br/>AC15"]:::ext
        WIFI["Wi-Fi 6 + USB-C<br/>AC14"]:::ext
        PWR["5000 mAh pack + USB-C PD<br/>AC13"]:::ext
    end

    subgraph SOC["AM62A7 SoC"]
        MC["3x McASP<br/>AC1 ingest"]:::full
        C7["1x C7x 40 GFLOPS + MMA 2 TOPS<br/>AC3 beamforming, AC4 AI"]:::full
        CSI["1x 4-lane CSI-2 + VPAC ISP<br/>AC5, lens correction for AC8"]:::limited
        A53["Quad A53 1.4 GHz + 2x R5F<br/>UI, AC8 AC11"]:::full
        COD["4K H.264 / H.265 codec<br/>AC10 AC12"]:::full
        DPI["1x DPI 24-bit RGB, 1080p60<br/>AC9"]:::limited
        MEM["32-bit LPDDR4 3733 MT/s, ECC"]:::full
        NG["No 3D GPU, no DMPAC depth<br/>AC7 omitted"]:::none
    end

    MIC --> FE
    FE -->|"TDM"| MC
    FE -.->|"128 ch: CSI-2 virtual channel or SPI"| CSI
    MC --> C7
    CAM --> CSI --> A53
    LW -.->|"USB / SPI"| A53
    C7 --> A53
    A53 --> COD
    A53 --> DPI --> PNL
    A53 --- MEM
    A53 --- STO
    A53 --- WIFI
    PWR --> SOC

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** one CSI-2 port shared by camera and 128-ch ingest; DPI-only panel; no depth or 3D GPU; 128-ch handheld exceeds the 6 W budget by the source's own numbers.

### 1.8.3 AM67A - tri-modal flagship / robot payload

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        MIC["128 PDM MEMS mics<br/>aperture 160-220 mm, AC1"]:::ext
        FPGA["FPGA aggregator<br/>PDM to PCIe / CSI-2 / GPMC, AC2"]:::ext
        VIS["12 MP visible CMOS<br/>AC5"]:::ext
        LW["640x512 LWIR core<br/>AC6"]:::ext
        DEP["Stereo / ToF depth sensors<br/>AC7"]:::ext
        PNL["5-7 inch high-nit DSI panel<br/>AC9"]:::ext
        ROB["Robot / network payload<br/>GbE, RTSP, ROS 2, AC12 AC14"]:::ext
        PWR["12-24 V robot rail or finned IP55 pack<br/>AC13"]:::ext
    end

    subgraph SOC["AM67A SoC, 18x18 mm"]
        PCI["PCIe Gen3 1-lane + 5x McASP<br/>AC1 ingest"]:::full
        C7["2x C7x 80 GFLOPS + MMA 4 TOPS<br/>AC3 beamforming, AC4 AI"]:::full
        CSI["4x 4-lane CSI-2 + VPAC<br/>AC5 AC6"]:::full
        DMP["DMPAC stereo depth<br/>AC7"]:::full
        GPU["3D GPU 50 GFLOPS<br/>AC8 fusion, AC9 UI"]:::full
        COD["4K60 H.264 / H.265 codec<br/>AC10 AC12"]:::full
        A53["Quad A53 1.4 GHz + 3x R5F<br/>UI, AC11"]:::full
        DSP3["3x display: DSI / OLDI / DPI<br/>AC9"]:::full
        MEM["32-bit LPDDR4 4000 MT/s, ECC"]:::full
        SER["PCIe and USB 3.1 share SERDES"]:::limited
    end

    MIC --> FPGA -->|"512 Mbps"| PCI
    PCI --> C7
    VIS --> CSI
    LW --> CSI
    DEP --> CSI
    CSI --> DMP
    CSI --> A53
    DMP --> GPU
    C7 --> GPU
    GPU --> DSP3 --> PNL
    A53 --> COD -->|"GbE"| ROB
    A53 --- MEM
    PCI --- SER
    PWR --> SOC

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
```

**Gaps:** 6.5-9.0 W needs a finned or robot-powered design; highest sensor BOM; lane sharing; highest integration effort.

## 1.9 Non-functional requirements and claims

| Requirement | AM275x | AM62A7 | AM67A |
|---|---|---|---|
| Product tier | $900 puck; PoE node | $1.5k-$5k | $5k-$15k+ |
| Active power | 2.5-3.8 W | 4.5-6.0 W | 6.5-9.0 W |
| Thermal envelope | Fanless pocket enclosure (advisor: up to 4.2 W "ultra-cool") | Sealed IP54 up to 6 W, aluminium spreader | Finned IP55 or robot / PoE+ rail up to 12 W |
| Runtime (18.5 Wh) | ~5.8 hrs at 3.2 W (claim) | ~3.5 hrs at 5.2 W (claim); advisor 3.2 hrs | N/S; advisor ~2.1 hrs for the heaviest configuration |
| Boot | Under 1 s (claim) | N/S | N/S |
| Real-time behaviour | Deterministic RTOS (claim) | Linux | Linux |
| Raw acoustic bandwidth | 64 ch: 204.8 Mbps | 64-128 ch: 163.8-450.6 Mbps | 128 ch: 512 Mbps |
| Range | Wider beam at long range (above 50 m) | N/S | 120-200 m (claim) |

Claims the source makes. None is established by choosing a SoC.

| Claim | Where | Status |
|---|---|---|
| Dec 2027 EU CRA advantage (minimal SBOM and CVE surface for RTOS) | AM275x stack card | `[Verify]`; a design intent, not a compliance result |
| ISO 50001 PDF / CSV energy-loss reports | AM62A7, AM67A | `[Verify]`; a report format does not confer compliance, and leak-rate (L/min, $/yr) accuracy is not stated |
| Leak, PRPD and bearing classification | AC4 | Accuracy, training data and false-alarm rates are N/S |
| Beamformer performance (30-60 fps, sidelobe rejection) | AM275x, simulator | The simulator values are illustrative `[Verify]` |
| Competitor reference classes (FOTRIC, Fluke, Metravi, FLIR, Deep Robotics) | Hero and matrix | Not verified here |

## 1.10 Key data flows

### Acoustic pipeline: where each stage runs

```mermaid
flowchart LR
    S1["1 Capture<br/>MEMS mics"] --> S2["2 Decimation<br/>phase align"] --> S3["3 FFT + CSM<br/>spectral math"] --> S4["4 Beamforming<br/>DAS, CLEAN-SC, DAMAS"] --> S5["5 Edge AI<br/>leak, PD, bearing"] --> S6["6 Fusion<br/>optical, thermal, acoustic"] --> S7["7 Output<br/>UI, record, report, stream"]
```

| Stage | AM275x | AM62A7 | AM67A |
|---|---|---|---|
| 2 Decimation | 8x PCMD3180 | FPGA or PCMD3180 | FPGA to PCIe / CSI-2 VC |
| 3 FFT + CSM | C7x #1, ECC SRAM | C7x | C7x #1, 2.25 MB L2 |
| 4 Beamforming | C7x #2 + MMA2F | C7x + MMA | Dual C7x + MMA |
| 5 Edge AI | MMA2F, compact models | TIDL, 2 TOPS | Dual MMA, 4 TOPS |
| 6 Fusion | Phone app / GPU | VPAC lens correction + A53 + display | DMPAC depth + 3D GPU |
| 7 Output | USB 2.0 / 2-port GbE | H.265 + DPI UI + eMMC | 4K60 H.265 + 3 displays + RTSP |

### Mic channel scaling (AC1 + AC2)

```mermaid
flowchart TB
    Q{"How many mic channels?"} -->|"Up to 64"| A["8x PCMD3180<br/>FPGA-free, 8 TDM pins<br/>204.8 Mbps at 200 kSPS"]
    Q -->|"128"| B["FPGA aggregator<br/>PDM decimation"]
    A --> P1{"Platform"}
    P1 -->|"AM275x"| A1["McASP ingest, no FPGA"]
    P1 -->|"AM62A7"| A2["McASP ingest"]
    B --> P2{"Platform"}
    P2 -->|"AM62A7"| B1["CSI-2 virtual channel or SPI<br/>contends with camera, power over budget"]:::limited
    P2 -->|"AM67A"| B2["PCIe Gen3 1-lane<br/>512 Mbps is under 7 percent of 8 Gbps"]
    P2 -->|"AM275x"| B3["No high-speed path stated<br/>see 1.7"]:::none

    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

### Platform selection `[Inferred]`

Derived from the source's advisor logic and guardrails.

```mermaid
flowchart TB
    START(["Acoustic imager concept"]) --> Q1{"Own screen, camera and recording?"}
    Q1 -->|"No: phone or server hosts UI"| R1["AM275x<br/>headless, 64 ch, RTOS"]
    Q1 -->|"Yes"| Q2{"Thermal fusion, stereo depth or 3D UI?"}
    Q2 -->|"No"| Q3{"128 channels at 100 kHz?"}
    Q3 -->|"No"| R2["AM62A7<br/>sealed IP54 handheld"]
    Q3 -->|"Yes"| R3["AM62A7 over 6 W budget<br/>reduce channels or band, or relax thermal"]:::limited
    Q2 -->|"Yes"| R4["AM67A<br/>finned IP55 or 12-24 V rail"]

    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
```

### Raw bus bandwidth (source formula: channels x kSPS x 16 bit)

| Config | Bandwidth |
|---|---|
| 64 ch, 160 kSPS | 163.84 Mbps |
| 64 ch, 200 kSPS | 204.80 Mbps |
| 64 ch, 220 kSPS | 225.28 Mbps |
| 128 ch, 220 kSPS | 450.56 Mbps |
| 128 ch, 250 kSPS | 512.00 Mbps |
| Heatmap to phone, 64x48 float16 at 30 fps | ~1.5 Mbps |

## 1.11 Open questions

- AM275x: how is a fixed PoE node viewed, and how is a 128-ch variant ingested?
- AM275x: what is the memory budget for covariance and steering data in ~10.75 MB SRAM?
- AM62A7: is a 128-ch handheld within the 6 W sealed limit, given the source's own advisor math gives 6.2 W?
- AM62A7: how are the camera and an FPGA mic stream shared on one CSI-2 port?
- AM67A: which enclosure and power architecture does the 6.5-9.0 W flagship use, and what are the actual stream resolutions?
- All: detection accuracy, leak-rate estimation accuracy, boot time (AM62A7, AM67A), and storage (AM275x, AM67A) are not stated.
- SoC silicon prices are not given for any platform.
- Priorities in 1.6 and gaps in 1.7 need customer validation; claims in 1.9 need review before external use.
