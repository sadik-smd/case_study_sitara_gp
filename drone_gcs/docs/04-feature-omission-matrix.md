# 04 - Feature Omission Matrix

**Question answered:** if we choose platform X, which GCS features do we give up?

Legend: **Yes** = supported. **Limited** = possible with stated constraints. **No** = omitted.
Provenance: unmarked = stated in the source. `[Inferred]` = derived by the doc author. `[Verify]` = confirm against TI datasheet/TRM.

## 4.1 Master matrix

| # | Feature | AM62P | AM625SIP | AM62L |
|---|---|---|---|---|
| **UI and applications** | | | | |
| 1 | Full QGroundControl on-device | **Yes** (Wayland/EGLFS) | **Limited** - trimmed build only, Weston-free EGLFS, ~165 MB RSS | **No** - CPU `llvmpipe` unusable |
| 2 | Mission Planner on-device | **No** (Mono/X11, unstable on ARM64) | **No** | **No** |
| 3 | Mission Planner via laptop over USB-C (TCP 5760) | Yes | Yes | Yes |
| 4 | Lightweight 2D HUD (LVGL) | Yes (optional) | Yes (GPU-accelerated LVGL) | **Yes - primary UI**, pre-integrated |
| 5 | Custom Qt 6 UI | Yes | Limited (memory-bound) | No `[Inferred: no 3D GPU]` |
| 6 | Headless BYOD relay (`mavlink2rest`) | Yes `[Inferred]` | Yes `[Inferred]` | **Yes - primary alt. mode** |
| 7 | Weston / Wayland compositor | Yes | **No** - dropped to save ~35-60 MB | **No** |
| **Video** | | | | |
| 8 | HW-decoded 4K H.264/H.265 | **Yes** | **No** | **No** |
| 9 | Live video inside QGC (zero-copy `qml6glsink`) | **Yes** | **No** - GStreamer disabled | **No** |
| 10 | Live video of any kind on the handheld | Yes (<150 ms target) | **Limited** - optional 480p preview or tablet pass-through | **No** on-device; via BYOD tablet |
| **Graphics and display** | | | | |
| 11 | 3D GPU acceleration | Yes (50 GFLOPS, GLES 3.2) | Yes (>8 GFLOPS, GLES 3.1) | **No** |
| 12 | QGC 3D view | Yes | **No** - disabled | **No** |
| 13 | MIPI-DSI panel | Yes | **No** (OLDI/DPI only) | Yes (single, DSI **or** DPI) |
| 14 | OLDI (LVDS) panel | Yes | Yes | **No** `[Inferred: listed DSI/DPI only]` |
| 15 | Multiple displays | Triple HD | Dual 1080p60 | **Single** 1080p60 |
| 16 | 60 fps smooth map / HUD | Yes | Limited `[Inferred]` | 2D only |
| 17 | Offline maps (MBTiles) | Yes (60 fps) | Limited - bounded size | 2D raster only |
| **Memory and compute** | | | | |
| 18 | Scale memory beyond 512 MB | **Yes** (2-4 GB+) | **No** - fixed 512 MB | Yes, external 16-bit DDR (ceiling not stated) `[Verify]` |
| 19 | Quad-core A53 | Yes (1.4 GHz) | Yes (1.4 GHz) | **No** - dual A53 @ 1.25 GHz |
| 20 | Inline ECC on DRAM | Not stated `[Verify]` | **Yes** | Not stated `[Verify]` |
| 21 | NPU / on-device AI | **No** | **No** | **No** |
| **Real-time and RC** | | | | |
| 22 | Dedicated MCU-class core | Yes (2x R5F) | Yes (M4F) | **No** |
| 23 | PRUSS (deterministic I/O) | Not listed `[Verify]` | **Yes** (dual 333 MHz) | **No** |
| 24 | Gimbal read with **no external chip** | **No** - ext. SPI ADC or MSPM0 | **No** - ext. SPI ADC (read by PRU) | **Yes** - on-chip 4-ch 12-bit ADC |
| 25 | Native SBUS (inverted 100k 8E2) / CRSF without external MCU | Limited `[Inferred]` | **Yes** (PRU1) | **No** `[Inferred: no PRU/MCU]` |
| 26 | Failsafe survives Linux hang | Yes `[Inferred: R5F/MSPM0 independent of A53]` | **Yes** (PRU1 + M4F, 50 ms watchdog) | **No** `[Inferred]` |
| 27 | Failsafe survives UI crash (`kill -9`) | Yes (<20 ms) | Yes | Yes (RC daemon) |
| **Power and thermal** | | | | |
| 28 | Sub-0.5 W active | **No** (3-4 W) | Not stated | **Yes** (353-451 mW) |
| 29 | 10+ hr handheld battery runtime | Not claimed (KPI target is 6-8+ hrs) | Not stated | **Yes** (claimed) |
| 30 | Ultra-low standby (~11 mW) | MCU-Only standby (figure not stated) | DeepSleep / MCU-Only (figure not stated) | **Yes** (10.97 mW) |
| 31 | Fanless outdoor 45 C soak | **Pending validation** | Not stated | Not stated |
| **Hardware / BOM** | | | | |
| 32 | No external DRAM | **No** - ext. LPDDR4 | **Yes** - 512 MB in-package | **No** - ext. DDR4/LPDDR4 |
| 33 | Smallest PCB / no DDR layout risk | No | **Yes** (13x13 mm) | No |
| 34 | Insulated from DDR sourcing shortages | No | **Yes** | No |
| 35 | Lowest silicon cost | No ($21.83) | **No - highest** ($43.99) | **Yes** ($5.50) |
| 36 | CAN-FD, 9x UART, dual GbE | Not listed | Yes (3x CAN-FD, 9x UART, 2-port GbE) | Not listed |

## 4.2 What you omit by choosing each platform

### Choose AM62P - you omit:

```mermaid
flowchart LR
    P["Choose AM62P"] --> O1["No sub-0.5 W operation<br/>3-4 W active"]
    P --> O2["No on-chip gimbal ADC<br/>needs ext. SPI ADC or MSPM0"]
    P --> O3["No zero-DDR option<br/>needs external LPDDR4 + layout"]
    P --> O4["No NPU<br/>cannot chase QCS6490 tier"]
    P --> O5["No ATAK / Android ecosystem"]
    P --> O6["No PRUSS / native SBUS-CRSF<br/>in source [Verify]"]
    P --> O7["No 10+ hr runtime claim<br/>KPI is 6-8+ hrs"]
    P --> KEEP["Keeps: full QGC, HW 4K video,<br/>triple display, 2-4 GB+ RAM,<br/>R5F failsafe"]
    style KEEP fill:#d1fae5,stroke:#059669
```

| Omitted | Why it matters |
|---|---|
| Sub-watt power | Display (4-8 W) + RF (2-5 W) dominate anyway, so SoC 3-4 W is judged acceptable by the source |
| On-chip ADC | Extra BOM line and RC MCU/ADC design effort |
| Integrated DDR | Discrete LPDDR4 sourcing and layout risk |
| NPU | Concedes premium AI/ATAK controllers to Qualcomm; NXP 8M Plus/95 lead on NPU |

### Choose AM625SIP - you omit:

```mermaid
flowchart LR
    S["Choose AM625SIP"] --> O1["No HW video decoder<br/>no 4K, no live QGC video"]
    S --> O2["No full QGC<br/>trimmed build only"]
    S --> O3["No Weston / Wayland"]
    S --> O4["No MIPI-DSI<br/>OLDI / DPI only"]
    S --> O5["No RAM scaling<br/>fixed 512 MB"]
    S --> O6["No QGC 3D view<br/>no GStreamer in QGC"]
    S --> O7["No NPU"]
    S --> O8["Highest silicon price<br/>$43.99"]
    S --> KEEP["Keeps: PRUSS + M4F failsafe,<br/>zero-DDR layout, ECC,<br/>GPU, quad A53, CAN-FD"]
    style KEEP fill:#d1fae5,stroke:#059669
```

| Omitted | Why it matters |
|---|---|
| Video decode | Video must come via tablet pass-through, or optional 480p preview |
| Full QGC | Without trimming (GStreamer off, 3D off, zram, CMA tuned) it will OOM under Weston |
| DSI | Panel selection limited to OLDI/DPI - common phone-class MIPI-DSI panels excluded |
| RAM headroom | Only ~145 MB headroom in the source budget; future features compete for it |
| Price advantage | Pays off mainly in low-volume or compact builds, per the source |

### Choose AM62L - you omit:

```mermaid
flowchart LR
    L["Choose AM62L"] --> O1["No QGC on-device"]
    L --> O2["No Mission Planner on-device"]
    L --> O3["No 3D GPU<br/>no OpenGL UI"]
    L --> O4["No HW video codec<br/>no live video on-device"]
    L --> O5["No Wayland / Weston"]
    L --> O6["No MCU / PRU core<br/>[Inferred]"]
    L --> O7["Single display only<br/>no OLDI [Inferred]"]
    L --> O8["Dual A53, 1.25 GHz<br/>not quad"]
    L --> O9["No NPU"]
    L --> KEEP["Keeps: 0.35-0.45 W active,<br/>10.97 mW DeepSleep, on-chip ADC,<br/>lowest price, LVGL pre-integrated,<br/>BYOD tablet mode"]
    style KEEP fill:#d1fae5,stroke:#059669
```

| Omitted | Why it matters |
|---|---|
| QGC / Mission Planner on-device | The pilot must accept a 2D LVGL HUD, or bring a tablet |
| Video | HD video offloaded entirely to a tablet in BYOD mode |
| MCU/PRU failsafe `[Inferred]` | RC path is UI-independent but depends on Linux staying up; consider an external MCU where OS-hang survival is required |
| 3D / 3D map views | 2D raster maps only |

## 4.3 Feature-level view: who loses what (relative to AM62P)

```mermaid
flowchart TB
    BASE["AM62P feature set<br/>full QGC, HW 4K, 3D GPU, triple display,<br/>scalable RAM, quad A53, R5F"]

    BASE -->|"drop codec, drop Weston,<br/>cap RAM at 512 MB, drop DSI"| SIP["AM625SIP<br/>adds: PRUSS, M4F, ECC, zero-DDR"]
    BASE -->|"drop codec, drop 3D GPU,<br/>drop QGC, drop 2 cores,<br/>drop MCU core, single display"| L62["AM62L<br/>adds: on-chip ADC, sub-0.5 W,<br/>10.97 mW DeepSleep, lowest price"]

    SIP -->|"drop 3D GPU, drop quad core,<br/>drop M4F/PRUSS, drop trimmed QGC"| L62
```

## 4.4 Capability ladder

```mermaid
flowchart LR
    A["AM62L<br/>2D HUD<br/>telemetry + RC<br/>no video"] --> B["AM625SIP<br/>trimmed QGC<br/>telemetry + RC failsafe<br/>no HW video"] --> C["AM62P<br/>full QGC<br/>HW 4K video<br/>R5F failsafe"]
```

## 4.5 Mission-driven shortcuts

| If you MUST have... | Then you cannot choose... |
|---|---|
| Live HD/4K video on the handheld | AM625SIP, AM62L |
| Full, unmodified QGroundControl | AM625SIP, AM62L |
| Sub-$200 retail controller | AM625SIP (silicon $43.99), likely AM62P `[Inferred]` |
| Gimbal read with zero external chips | AM62P, AM625SIP |
| Failsafe that survives an OS hang | AM62L `[Inferred]` |
| Zero external DRAM / smallest PCB | AM62P, AM62L |
| MIPI-DSI display | AM625SIP |
| 10+ hr battery runtime (as claimed in source) | AM62P (KPI is 6-8+ hrs), AM625SIP (not stated) |
| More than 512 MB RAM | AM625SIP |
| On-device AI / NPU | All three |
