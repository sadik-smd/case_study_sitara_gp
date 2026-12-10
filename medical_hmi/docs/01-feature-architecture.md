# 01 - Feature-Driven Architecture (Medical HMI)

Architecture organised by **what a handheld medical HMI must do**, mapped onto the **silicon blocks** of AM62L and AM625SIP. Structure mirrors [drone GCS doc 08](../../drone_gcs/docs/08-feature-architecture.md). Software stack detail (OS, UI frameworks, drivers) is intentionally left out.

> **Provenance.** The source is an engineering reference architecture (`source/TI Sitara Handheld Medical HMI.html`). It publishes no feature list. The feature list, priorities (1.6) and gap review (1.7) are `[Inferred]` by the doc author. Hardware facts come from the source unless marked *(AM62L product page)*, which is TI's public AM62L page.
> **Maturity.** The source states no bench, validation or regulatory status for either platform. Everything below is an architecture claim, not a measurement.
> **Mockup caveat.** The source's end-equipment mockup (tab 4) shows the AM625SIP feature set: barcode window, alarm light bar, M4F buzzer. Do not read those as AM62L features. Its demo values (99.2 % confidence, 134 BPM AFib) are placeholders, not performance data.
> Diagrams have not been rendered in a Mermaid renderer.

## 1.1 Reading the status tags

| Tag | Meaning |
|---|---|
| **SoC** | Provided by the SoC itself |
| **PATCH** | Done by the wearable sensor, not the handheld |
| **EXT** | Needs an external chip or module on the handheld (same need on both platforms unless noted) |
| **LTD** | Supported with constraints |
| **NONE** | Omitted on this platform |
| **N/S** | Not stated in the source |

Diagram colours: green = SoC, teal = wearable patch, blue = external module, amber = limited, red = omitted.

**Key architectural fact:** the handheld is a **viewer and alarm unit**. ECG acquisition, temperature and arrhythmia classification run on the patient-worn patch. The SoC choice therefore decides display quality, alarm robustness, patient count, workflow peripherals and cost, not signal acquisition.

## 1.2 What a handheld medical HMI needs

```mermaid
flowchart TB
    HMI(["Handheld medical HMI"])

    HMI --> SENS["Patient sensing"]
    HMI --> CLIN["Handheld clinical functions"]
    HMI --> SVC["Platform services"]

    SENS --> H1["H1 ECG + respiration"]
    SENS --> H2["H2 On-patch arrhythmia detection"]
    SENS --> H3["H3 Body temperature"]
    SENS --> H4["H4 SpO2 + pleth"]
    SENS --> H5["H5 CGM glucose"]

    CLIN --> H6["H6 Patch wireless link"]
    CLIN --> H7["H7 Waveform + numeric display"]
    CLIN --> H8["H8 Touch + side keys"]
    CLIN --> H9["H9 Clinical alarms + supervision"]
    CLIN --> H10["H10 Patient ID binding"]
    CLIN --> H11["H11 Clinician login"]
    CLIN --> H12["H12 Multi-patient view + history"]
    CLIN --> H13["H13 Bedside mirroring"]
    CLIN --> H14["H14 Telemedicine video"]

    SVC --> H15["H15 Hospital connectivity"]
    SVC --> H16["H16 Power, charging, standby"]
    SVC --> H17["H17 Storage + patient data"]
    SVC --> H18["H18 Security"]
    SVC --> H19["H19 Secure update"]
```

## 1.3 Generic functional architecture

```mermaid
flowchart LR
    PT(["Patient"])
    CL(["Clinician"])
    HOSP(["Hospital IT"])
    BLE["H6 Patch wireless link<br/>external radio"]

    subgraph PATCHG["Wearable sensors"]
        H1["H1 ECG + respiration"]
        H2["H2 Arrhythmia detection"]
        H3["H3 Temperature"]
        H5["H5 CGM glucose"]
    end

    H4["H4 SpO2 probe<br/>wired"]

    subgraph APP["Handheld application"]
        H7["H7 Waveform + numerics"]
        H12["H12 Multi-patient + history"]
        H8["H8 Touch + keys"]
    end

    H9["H9 Alarm output + supervision<br/>independent path"]
    H10["H10 Patient ID binding"]
    H11["H11 Clinician login"]
    H13["H13 Bedside mirroring"]
    H15["H15 Hospital link"]
    H17["H17 Storage + patient data"]
    H18["H18 Security"]
    H16["H16 Power + battery"]

    PT --> H1 --> H2
    H3 --> BLE
    H5 --> BLE
    H2 --> BLE
    BLE --> H7
    BLE --> H9
    H4 --> H7
    H7 --> CL
    CL --> H8 --> H7
    H9 --> CL
    H10 --> H7
    H11 --> H7
    H7 --- H12
    H7 --> H13
    H7 <--> H15 <--> HOSP
    H17 --> H12
    H18 --- H17
    H18 --- H15
    H16 -.- APP
    H16 -.- H9
```

Alarm design point: H9 sits **beside** the application block, not behind it, so alarms can outlive an application hang on platforms where the path is isolated. Either way H9 depends on data arriving over H6: if the wireless link drops, on-patch detection cannot reach the handheld (see 1.7).

## 1.4 Silicon resources (platform attributes, not features)

| Attribute | AM62L | AM625SIP |
|---|---|---|
| Application cores | Dual A53 @ 1.25 GHz | Quad A53 @ 1.4 GHz |
| Isolated real-time core | None listed | Cortex-M4F @ 400 MHz |
| GPU | None; 2D UI only | 3D GPU |
| Display outputs | Single 1080p60: 4-lane MIPI DSI **or** 24-bit RGB (DPI) | Dual: OLDI/LVDS primary + RGB secondary (no DSI) |
| Camera input | Not listed in source or in the AM62L product-page summary `[Verify]` | MIPI CSI-2 RX |
| RAM | External 16-bit LPDDR4/DDR4 (256 MB-1 GB in source diagram); 160 KB on-chip SRAM | 512 MB LPDDR4 in package, inline ECC; no external DRAM routing |
| Max RAM supported by SoC | 2 GB LPDDR4 / 4 GB DDR4 *(AM62L product page)* | Fixed 512 MB |
| Storage interfaces | eMMC, QSPI/OSPI; also 2x SD/SDIO *(AM62L product page)* | eMMC 5.1, OSPI, SDIO |
| Security | Secure boot, TrustZone TEE, AES/SHA/TRNG crypto; also RoT, anti-rollback, secure storage *(AM62L product page)* | Secure boot + hardware security module (HSM) |
| Peripherals used | SDIO, UART, USB 2.0, I2C, McASP/PWM | SDIO, UART, USB 2.0, SPI, I2C |
| Other I/O on SoC | 8x UART, 4x SPI, 5x I2C, 3x CAN-FD, 2x USB DRD *(AM62L product page)* | 9x UART, 3x CAN-FD, 2-port GbE (from drone case study) |
| PMIC / charger | TPS65214; BQ2562x Li-ion charger + fuel gauge | TPS65219; USB-C PD charging |
| Battery | Single-cell Li-ion | High-capacity Li-ion pack |
| Active power | <1 W (source). The drone case study quotes 353-451 mW for a lighter workload. | N/S |
| Low-power states | DeepSleep, RTC+DDR | N/S |
| Package | 11.9 x 11.9 mm | Single-part system-in-package |
| 1kU price (from drone case study) | ~$5.50 (+ external DRAM) | ~$43.99 (incl. 512 MB) |

**Reference-design choices, not SoC features:** CC3351 Wi-Fi 6 + BLE module, TIDA-010288 ECG patch (AFE159RP4, MSPM0, TMP119, CC2340R5), TIDA-010267 SpO2 probe (MSPM0L1306), TIDA-010300 CGM patch, TRF7970A NFC reader, QR camera module, I2C touch controller, buzzer, LED alarm bar, RGB-to-HDMI bridge, battery pack, dock pogo-pins.

## 1.5 Feature status heatmap

| ID | Feature | AM62L | AM625SIP |
|---|---|---|---|
| H1 | ECG + respiration | **PATCH** AFE159RP4, 4-ch / 6-lead | **PATCH** same |
| H2 | On-patch arrhythmia detection | **PATCH** MSPM0 CNN | **PATCH** same |
| H3 | Body temperature | **PATCH** TMP119 | **PATCH** same |
| H4 | SpO2 + pleth | **EXT** optional wired probe over UART/USB | **EXT** wired probe over UART/USB |
| H5 | CGM glucose | N/S | **PATCH** TIDA-010300 over BLE |
| H6 | Patch wireless link | **LTD** 1 patch; **EXT** CC3351 | **EXT** CC3351; 4-6 patches |
| H7 | Waveform + numeric display | **LTD** 2D, single panel, 60 fps | **SoC** 3D GPU, 60 fps multi-lead |
| H8 | Touch + side keys | **EXT** I2C touch controller; side keys (Silence Alarm, Mark Event) shown in the mockup, not in the block diagrams | **EXT** I2C glove-touch controller; same side keys shown in the mockup |
| H9 | Clinical alarms + supervision | **LTD** buzzer/speaker via McASP/PWM, driven by main cores; no LED bar | **SoC** isolated M4F drives piezo buzzer + LED bar, stays active if main cores reset |
| H10 | Patient ID binding | **NONE** (no camera path) | **SoC** CSI-2 + **EXT** camera |
| H11 | Clinician login | N/S | **EXT** NFC reader (TRF7970A) |
| H12 | Multi-patient view + history | N/S (single patient) | **SoC** triage grid, NEWS2 analytics, 72 h history |
| H13 | Bedside mirroring | **NONE** (single display) | **SoC** dual display + **EXT** RGB-to-HDMI bridge |
| H14 | Telemedicine video | **NONE** | **LTD** `[Verify]` no HW video decoder; see 1.7 |
| H15 | Hospital connectivity | **EXT** CC3351 Wi-Fi 6, MQTT/TLS alerts | **EXT** CC3351; HL7/FHIR/MQTT, TLS 1.3 |
| H16 | Power, charging, standby | **SoC** DeepSleep + RTC+DDR; **EXT** BQ2562x; <1 W active | **EXT** TPS65219, USB-C PD, dock; figures N/S |
| H17 | Storage + patient data | **SoC** eMMC/QSPI; **EXT** DRAM | **SoC** eMMC 5.1/OSPI; encrypted patient database |
| H18 | Security | **SoC** secure boot, TEE, crypto | **SoC** secure boot + HSM; "FDA / EU CRA hardware security" is a source claim |
| H19 | Secure update | N/S | **SoC** A/B partitioning stated |

## 1.6 Priority by customer segment `[Inferred]`

Priority is the author's judgement from the segment descriptions in the source. It needs clinical and customer validation. **M** = must, **S** = should, **O** = optional.

| ID | Feature | Compact ECG viewer (AM62L) | Clinical triage hub (AM625SIP) |
|---|---|---|---|
| H1-H3 | ECG, arrhythmia, temperature | M | M |
| H4 | SpO2 | O | S |
| H5 | CGM | O | S |
| H6 | Patch link | M | M |
| H7 | Waveform display | M | M |
| H8 | Touch + keys | M | M |
| H9 | Clinical alarms | M | M |
| H10 | Patient ID binding | O | S |
| H11 | Clinician login | O | S |
| H12 | Multi-patient + history | O | M |
| H13 | Bedside mirroring | O | S |
| H14 | Telemedicine | O | O |
| H15 | Hospital connectivity | M | M |
| H16 | Power + battery | M (cost and runtime driven) | M |
| H17 | Storage + patient data | S | M |
| H18 | Security | M | M |
| H19 | Secure update | S | M |

## 1.7 Gap review `[Inferred]`

### Platform-specific

| Platform | Feature | Status | Consequence |
|---|---|---|---|
| AM62L | H9 alarms | **LTD**: no isolated core, alarms run on the main cores | A main-core hang or reset can silence local alarms. Confirm alarm requirements with regulatory staff (IEC 60601-1-8 covers alarm systems) or add an external supervisor MCU `[Verify]` |
| AM62L | H6 | Single patch only per source | Reason not stated; a multi-patient ward use case is not covered |
| AM62L | H10, H11, H12, H13 | **NONE** / N/S | Workflow features (ID binding, login, triage, mirroring) are absent. Whether a USB scanner could substitute is untested `[Inferred]` |
| AM62L | RAM | External DRAM required | Discrete DRAM sourcing and routing, the source's stated reason for AM625SIP |
| AM625SIP | H14 | **LTD** | The source claims WebRTC telemedicine, but the drone case study lists no hardware video decoder for AM625SIP. Video would be software-decoded at limited resolution `[Verify]` |
| AM625SIP | RAM | Fixed 512 MB | Must hold the UI, patient database, 72 h history, 4-6 patch streams and any video. The source gives no memory budget `[Inferred: pressure]` |
| AM625SIP | H9 | Isolated output, input path unclear | The source says the M4F supervises arrhythmia and lead-off alarms, but the BLE module attaches over SDIO/UART. It does not say how alarm conditions reach the M4F if the main cores hang. At minimum the M4F can raise a "monitor failed" alarm on watchdog loss `[Inferred]` |
| AM625SIP | Cost | ~$43.99 vs ~$5.50 | Offset only where DRAM sourcing or board size matter |

### Applies to both

| Item | Issue | Action |
|---|---|---|
| Wireless link loss | If BLE drops, on-patch arrhythmia detection cannot reach the handheld | Add a link-loss / signal-lost technical alarm on both platforms `[Inferred]` |
| Wired SpO2 option (H4) | The source claims the BLE air gap avoids patient isolation on the handheld. A wired probe connects a patient applied part to the handheld | Isolation requirement for the wired option `[Verify]` |
| IEC 60601-1 claim | "Isolated via BLE patch" removes patient-circuit isolation, not the handheld's own safety evaluation (enclosure, charging path via USB-C PD and dock) | Regulatory review `[Verify]` |
| Alarm data path | Detection is on the patch, alarm is on the handheld | Define end-to-end alarm latency across patch, radio, SoC and buzzer |

## 1.8 Platform architectures by silicon block

Each diagram is organised around that SoC's own blocks and the features each serves.

### 1.8.1 AM62L - compact single-patch ECG viewer

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        PATCH["TIDA-010288 ECG patch<br/>H1 H2 H3, one patch"]:::patch
        SPO2["Wired SpO2 probe, optional<br/>H4"]:::ext
        RFM["CC3351 Wi-Fi 6 + BLE<br/>H6 H15"]:::ext
        MEM["External 16-bit LPDDR4/DDR4<br/>256 MB-1 GB"]:::ext
        FLASH["eMMC / QSPI<br/>H17"]:::ext
        PWR["TPS65214 + BQ2562x charger/gauge<br/>single-cell, H16"]:::ext
        PNL["4.3-5 inch touch panel<br/>I2C touch, H8"]:::ext
        BUZ["Buzzer / speaker<br/>H9"]:::ext
    end

    subgraph SOC["AM62L SoC"]
        A53["Dual A53 1.25 GHz<br/>H6 link control, H7, H9 alarm logic, H17"]:::limited
        DISP["Single DSI or DPI, up to 1080p60<br/>H7"]:::limited
        AUD["McASP / PWM<br/>H9 audible alert"]:::limited
        SEC["Secure boot, TEE, crypto<br/>H18"]:::full
        USB["USB 2.0 + UART<br/>H4 probe input"]:::full
        PM["DeepSleep, RTC+DDR<br/>H16"]:::full
        GPU["No 3D GPU"]:::none
        RT["No isolated alarm core<br/>H9 shares main cores"]:::none
        CAM["No camera path<br/>H10 omitted"]:::none
    end

    PATCH -.->|"BLE 5.3"| RFM
    RFM <-->|"SDIO / UART"| A53
    SPO2 --> USB --> A53
    A53 --- MEM
    A53 --- FLASH
    A53 --> DISP --> PNL
    PNL -->|"I2C touch"| A53
    A53 --> AUD --> BUZ
    SEC --- A53
    PWR --> PM
    PM --- A53

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef patch fill:#ccfbf1,stroke:#0d9488,color:#115e59
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

**Gaps:** alarms not isolated from the main cores; one patch; no camera, NFC, history, mirroring or telemedicine; external DRAM; 2D UI only.

### 1.8.2 AM625SIP - clinical triage hub

```mermaid
flowchart LR
    subgraph OFF["Off-chip"]
        PATCH["4-6x TIDA-010288 ECG patches<br/>H1 H2 H3"]:::patch
        CGM["TIDA-010300 CGM patch<br/>H5"]:::patch
        SPO2["Wired SpO2 probe<br/>H4"]:::ext
        RFM["CC3351 Wi-Fi 6 + BLE<br/>H6 H15"]:::ext
        QR["QR / barcode camera module<br/>H10"]:::ext
        NFC["NFC reader TRF7970A<br/>H11"]:::ext
        PWR["TPS65219 + USB-C PD + dock pogo-pins<br/>H16"]:::ext
        PNL["5-7 inch OLDI/LVDS glove-touch panel<br/>H7 H8"]:::ext
        BRG["RGB-to-HDMI bridge<br/>bedside / OR dock, H13"]:::ext
        ALM["Piezo buzzer + 360 degree LED bar<br/>H9"]:::ext
        FLASH["eMMC 5.1 / OSPI<br/>H17"]:::ext
    end

    subgraph SOC["AM625SIP SoC"]
        M4["Cortex-M4F 400 MHz<br/>H9 alarm supervision + watchdog"]:::full
        A53["Quad A53 1.4 GHz<br/>H6 H12 triage + history, H15"]:::full
        MEM["512 MB LPDDR4 in package, ECC<br/>fixed, shared by H7 H12 H14"]:::limited
        GPU["3D GPU<br/>H7 60 fps multi-lead"]:::full
        DSS["Dual display: OLDI + RGB<br/>H7 H13"]:::full
        CSI["MIPI CSI-2 RX<br/>H10"]:::full
        SEC["Secure boot + HSM<br/>H18 H19"]:::full
        VID["No HW video decoder<br/>H14 limited"]:::limited
        DSI["No MIPI-DSI"]:::none
    end

    PATCH -.->|"BLE 5.3"| RFM
    CGM -.->|"BLE"| RFM
    RFM <-->|"SDIO / UART"| A53
    SPO2 -->|"UART / USB"| A53
    QR -->|"CSI-2"| CSI --> A53
    NFC -->|"SPI / I2C"| A53
    A53 --- MEM
    A53 --- FLASH
    A53 --- GPU --> DSS
    DSS --> PNL
    DSS --> BRG
    PNL -->|"I2C touch"| A53
    A53 <-->|"heartbeat"| M4
    M4 -->|"GPIO / PWM"| ALM
    SEC --- A53
    PWR --> SOC

    classDef full fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef patch fill:#ccfbf1,stroke:#0d9488,color:#115e59
    classDef ext fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
```

The "heartbeat" edge between the A53 cores and the M4F is `[Inferred]`: the source does not describe how the M4F learns of a main-core failure or of alarm conditions.

**Gaps:** no hardware video decoder; fixed 512 MB shared by many functions; no MIPI-DSI; highest silicon price; M4F input path unspecified.

## 1.9 Non-functional requirements and compliance claims

| Requirement | AM62L | AM625SIP |
|---|---|---|
| Alarm independence | None; main cores only | M4F survives main-core reset (source claim) |
| Active power | <1 W | N/S |
| Standby | DeepSleep, RTC+DDR | N/S |
| Boot time | N/S | N/S |
| Battery runtime | N/S | N/S |
| Waveform rendering | 60 fps claimed, 2D | 60 fps multi-lead claimed, 3D GPU |
| Display size | 4.3-5 inch (diagram); 5-5.5 inch (mockup) | 5-7 inch |
| Enclosure | IP54 wipeable antimicrobial (mockup; reference-design choice) | same |

Claims the source makes about security and regulation. None is established by choosing a SoC.

| Claim | Where | Status |
|---|---|---|
| IEC 60601-1: patient isolation avoided via BLE air gap | Header, step 01 | `[Verify]`; does not cover the handheld's own evaluation or the wired SpO2 option |
| FDA / EU CRA hardware security | AM625SIP HSM block | `[Verify]`; a hardware feature, not a compliance result |
| HIPAA role-based access via NFC login | AM625SIP workflow | `[Verify]`; needs software and process, not only an NFC reader |
| TLS 1.3 hospital link, encrypted patient database | AM625SIP | Design intent; N/S for AM62L beyond TLS to the nurse station |

## 1.10 Key data flows

### ECG to screen and alarm (H1, H2, H6, H7, H9)

```mermaid
flowchart LR
    PT(["Patient"]) --> AFE["Patch AFE159RP4<br/>ECG + respiration"] --> AI["Patch MSPM0<br/>arrhythmia CNN"] --> BLE["BLE 5.3"] --> RFM["CC3351"]
    RFM --> SPLIT{"Platform"}
    SPLIT -->|"AM62L"| L1["A53 cores<br/>2D display + audible alert"] --> L2(["Clinician"])
    SPLIT -->|"AM625SIP"| S1["A53 cores<br/>3D display, triage grid"] --> S2(["Clinician"])
    S1 -.->|"alarm condition"| M4["M4F"] --> ALM["Buzzer + LED bar"] --> S2
```

### Alarm robustness (H9)

```mermaid
flowchart TB
    EVT["Alarm condition<br/>arrhythmia, lead-off, link loss"] --> P{"Platform"}
    P -->|"AM62L"| A1["Main cores raise alarm"]
    A1 --> A2{"Main cores healthy?"}
    A2 -->|"Yes"| A3["Audible alert"]
    A2 -->|"Hang or reset"| A4["No local alarm<br/>unless external supervisor added"]:::none
    P -->|"AM625SIP"| S1["Main cores flag alarm to M4F"]
    S1 --> S2{"Main cores healthy?"}
    S2 -->|"Yes"| S3["M4F drives buzzer + LED bar"]
    S2 -->|"Hang or reset"| S4["M4F holds outputs active<br/>source claim, trigger path Verify"]:::limited

    classDef none fill:#fee2e2,stroke:#be123c,color:#7f1d1d
    classDef limited fill:#fef3c7,stroke:#d97706,color:#78350f
```

### Patient binding and hospital sync (H10, H11, H15, H17)

```mermaid
flowchart LR
    WB["Patient wristband QR"] -->|"CSI-2"| SOC["AM625SIP"]
    BADGE["Clinician NFC badge"] -->|"SPI / I2C"| SOC
    SOC --> DB["Encrypted patient database<br/>eMMC / OSPI"]
    SOC -->|"Wi-Fi 6, TLS"| HOSP(["Hospital IT<br/>HL7 / FHIR / MQTT"])
    AM62L["AM62L"] -->|"Wi-Fi 6, TLS"| NS(["Nurse station<br/>MQTT alerts"])
```

## 1.11 Open questions

- AM62L H9: must clinical alarms survive a main-core hang? If so an external supervisor is needed, or this tier is limited to non-critical viewing.
- AM625SIP H9: how do alarm conditions reach the M4F independently of the main cores?
- AM625SIP H14: confirm achievable telemedicine video resolution without a hardware decoder, and the 512 MB memory budget.
- AM62L H6: why one patch only, and can it be raised?
- Is the wired SpO2 option in scope given the isolation claim?
- Battery runtime, boot time and alarm latency are not stated for either platform.
- Priorities in 1.6 and gaps in 1.7 need clinical and customer validation.
- Compliance claims in 1.9 need regulatory review before any customer-facing use.
