# 03 - Architecture

Per-platform reference architectures, plus the shared software core. Component names and numbers come from the source diagrams.

## 3.1 Shared core (`meta-ti-gcs`)

```mermaid
flowchart LR
    subgraph LINKS["Links"]
        RF["Digital RF<br/>MAVLink v2 + RC"]
        LTE["4G LTE<br/>NTRIP / RTCM3"]
        USBC["USB-C<br/>RNDIS / NCM"]
    end

    ROUTER["mavlink-routerd"]
    MAVSDK["MAVSDK<br/>C++ / RC daemon"]

    subgraph UI["UI tier - differs per SoC"]
        QGC["QGroundControl"]
        LVGL["LVGL 2D HUD"]
        REST["mavlink2rest<br/>BYOD relay"]
    end

    RF <--> ROUTER
    LTE --> ROUTER
    ROUTER <--> MAVSDK
    ROUTER <-->|"UDP 127.0.0.1:14550"| QGC
    MAVSDK --> LVGL
    ROUTER --> REST
    ROUTER <-->|"TCP 5760"| USBC
    USBC --> LAPTOP["Laptop: Mission Planner"]
    REST --> TABLET["Phone / tablet: full QGC"]
```

## 3.2 AM62P - Smart Video Handheld

Target: <150 ms video latency, <15 s boot.

```mermaid
flowchart TB
    subgraph A53["Cortex-A53 domain - TI Processor SDK Linux, Yocto"]
        QGC["QGroundControl Qt6 / QML<br/>Wayland or EGLFS<br/>GStreamer qml6glsink zero-copy<br/>60 fps offline MBTiles"]
        ROUTER["mavlink-routerd<br/>RF UART/Eth mux<br/>4G NTRIP inject<br/>USB-C TCP 5760"]
        MM["V4L2 4K H.264/H.265 decode<br/>50 GFLOPS GPU, GLES 3.2<br/>Weston / KMS"]
        KERN["Kernel: tidss, IMG Rogue, V4L2 codec,<br/>RemoteProc/RPMsg, power_supply, WireGuard"]
        QGC <-->|"UDP 14550"| ROUTER
        QGC --> MM
        MM --> KERN
    end

    subgraph RT["Real-time failsafe domain"]
        R5["Cortex-R5F / MSPM0<br/>100-250 Hz gimbal poll<br/>RTL / spray switch<br/>survives kill -9 QGC<br/>under 20 ms bypass"]
        IO["Physical RC I/O<br/>dual hall gimbals<br/>external SPI ADC / HID<br/>mode / RTL / pump switches"]
        R5 --- IO
    end

    ROUTER <-->|"RPMsg"| R5

    HW["AM62P + TPS65224 PMIC + external LPDDR4<br/>TI BQ charger / gauge<br/>DSI/OLDI 1000-nit 7 inch panel"]
    A53 --- HW
    RT --- HW

    AIR["Air-to-ground links to AM67A / AM62A drone<br/>1080p60 / 4K RTP over UDP<br/>MAVLink v2 + RTCM3 + SBUS/CRSF"]
    HW <--> AIR
```

### Design decisions

1. **Zero-copy video HUD** - `qml6glsink` binds V4L2 decode buffers into Qt 6 QML with no CPU copy.
2. **Decoupled `mavlink-router`** - muxes RF, NTRIP, local QGC, and exposes TCP 5760 for laptop Mission Planner.
3. **UI-independent RC failsafe** - R5F / MSPM0 polls gimbals and switches so stick control survives a QGC crash.
4. **Thermal and power balance** - 3-4 W active against a 4-8 W display and 2-5 W RF link, on a 2S 5000-10000 mAh pack.

## 3.3 AM625SIP - Compact Zero-DDR Telemetry

Fixed 512 MB LPDDR4. PRUSS and M4F run from on-chip SRAM (0 MB DDR).

```mermaid
flowchart TB
    subgraph A53["Cortex-A53 domain - stripped Yocto, NO Weston"]
        QGC["Trimmed QGC, 140-185 MB RSS<br/>GStreamer OFF, 3D view OFF<br/>bounded offline MBTiles + Qt virtual KB<br/>QPA eglfs_kms"]
        DMN["Headless daemons, ~22 MB<br/>mavlink-routerd<br/>rc-bridge over rpmsg<br/>4G NTRIP client"]
        KERN["Direct DRM/KMS<br/>ti-img-rogue-umlibs GLES 3.1, libgbm, libinput<br/>CMA 64-80 MB, zram LZ4 192 MB<br/>tidss OLDI/DPI<br/>remoteproc + rpmsg_pru / rpmsg_char"]
        QGC <--> DMN
        QGC --> KERN
    end

    subgraph RTD["PRUSS + M4F - 0 MB LPDDR4"]
        PRU0["PRU0 333 MHz<br/>1-4 kHz external SPI ADC<br/>gimbals + switches<br/>debounce to 32 KB shared SRAM"]
        PRU1["PRU1 + M4F failsafe<br/>inverted 100k 8E2 SBUS<br/>CRSF / PPM trainer<br/>50 ms Linux watchdog"]
    end

    KERN <-->|"rpmsg"| PRU0
    PRU0 --> PRU1

    HW["AM625SIP 13x13 mm, 512 MB LPDDR4 ECC, TPS65219<br/>OLDI/DPI panel, 9x UART, 3x CAN-FD, 2-port GbE"]
    A53 --- HW
    RTD --- HW

    EXT["Telemetry-first RF link<br/>MAVLink v2, direct SBUS/CRSF<br/>optional 480p preview or tablet pass-through"]
    HW <--> EXT
```

### 512 MB memory budget (Weston-free)

```mermaid
pie showData
    title "AM625SIP 512 MB LPDDR4 budget (MB)"
    "Firmware / carveouts" : 40
    "Linux kernel" : 68
    "Tuned CMA" : 72
    "Daemons" : 22
    "Trimmed QGC (EGLFS)" : 165
    "Page cache + headroom" : 145
```

Sum = 512 MB. Plus 192 MB zram LZ4 swap as an OOM safety net.

### Design decisions

1. **Drop Weston, use EGLFS** - reclaims ~35-60 MB; with GStreamer and 3D view off, QGC stays near 165 MB RSS.
2. **PRU0 replaces the external RC MCU** - 1-4 kHz SPI ADC polling from on-chip SRAM.
3. **PRU1 native SBUS/CRSF failsafe** - holds manual control if Linux hangs.
4. **CMA + zram safety net** - CMA cut from 256 MB to 72 MB, plus 192 MB zram, prevents OOM during parameter sync.

## 3.4 AM62L - Sub-0.5 W LVGL HUD and BYOD RC

No 3D GPU, no Wayland, no video codec.

```mermaid
flowchart TB
    subgraph A53["Dual Cortex-A53 1.25 GHz - TI Processor SDK Linux, no 3D GPU"]
        LVGL["Option A: TI LVGL 2D HUD<br/>DRM/KMS, no OpenGL<br/>horizon, battery, RSSI<br/>offline 2D raster MBTiles<br/>MIT, under 5 s cold boot"]
        CORE["Shared telemetry core<br/>mavlink-routerd, MAVSDK / RC daemon<br/>Linux IIO 4-ch ADC<br/>4G NTRIP RTK"]
        BYOD["Option B: headless BYOD hub<br/>mavlink2rest REST/WS<br/>USB-C RNDIS/NCM or Wi-Fi AP<br/>full QGC + video on pilot tablet"]
        LVGL <--> CORE
        CORE <--> BYOD
    end

    KERN["Kernel: DRM/KMS single DSI/DPI, IIO 12-bit ADC, evdev<br/>DeepSleep 10.97 mW, RTC+DDR 3.46 mW, button wake"]
    A53 --- KERN

    HW["AM62L + 16-bit DDR4/LPDDR4 + TPS65214<br/>direct hall gimbals via on-chip ADC<br/>RF UART/Eth, USB-C tether, 5 inch 2D display"]
    KERN --- HW
```

### Power profile (TI SDAA019A, per source)

```mermaid
xychart-beta
    title "AM62L power by state (mW, linear scale)"
    x-axis ["RTC+DDR", "DeepSleep", "Active low", "Active high"]
    y-axis "mW" 0 --> 500
    bar [3.46, 10.97, 353, 451]
```

### Design decisions

1. **LVGL over QGC** - without a 3D GPU QGC falls back to CPU `llvmpipe`, which is unusable.
2. **On-chip ADC cuts BOM** - the 4-ch 12-bit ADC reads dual hall gimbals via Linux IIO; no external RC MCU.
3. **Headless BYOD mode** - `mavlink-router + mavlink2rest` lets a phone/tablet host full QGC and HD video.
4. **Sortie standby** - agri drones land every 10-15 min; DeepSleep at 10.97 mW with instant wake stretches battery over a workday.

## 3.5 Failsafe path comparison

```mermaid
flowchart LR
    subgraph P["AM62P"]
        P1["Gimbals"] --> P2["Ext SPI ADC"] --> P3["R5F or MSPM0"] --> P4["RF / mavlink-router"]
    end
    subgraph S["AM625SIP"]
        S1["Gimbals"] --> S2["Ext SPI ADC"] --> S3["PRU0 to PRU1 + M4F"] --> S4["SBUS / CRSF direct"]
    end
    subgraph L["AM62L"]
        L1["Gimbals"] --> L2["On-chip ADC"] --> L3["Linux IIO + RC daemon"] --> L4["mavlink-router"]
    end
```

> `[Inferred]` AM62L has no MCU or PRU core listed in the source, so its RC path runs under Linux. It is **UI-independent** (survives a UI crash) but, unlike AM62P/AM625SIP, **not OS-independent** (does not survive a Linux hang). The source does not state this explicitly - confirm before customer use.
