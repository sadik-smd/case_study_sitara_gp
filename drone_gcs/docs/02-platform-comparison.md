# 02 - Platform Comparison

All values are from the source case study unless marked otherwise.

## Silicon and system

| Parameter | AM62L (Entry / BYOD) | AM625SIP (Compact Telemetry) | AM62P (Hero Video GCS) |
|---|---|---|---|
| Target tier | Sub-$200 2D agri RC or headless BYOD relay | Compact industrial telemetry handheld (zero ext. DDR) | Smart handheld with live HD/4K video and QGC |
| 1kU price | $5.50 (+ ext. DDR) | $43.99 (incl. 512 MB LPDDR4) | $21.83 (+ ext. DDR) |
| CPU | Dual A53 @ 1.25 GHz | Quad A53 @ 1.4 GHz | Quad A53 @ 1.4 GHz |
| Real-time cores | None | M4F + dual 333 MHz PRUSS | 2x Cortex-R5F |
| Memory | External 16-bit DDR4/LPDDR4 | Fixed 512 MB 16-bit LPDDR4 in-package, inline ECC | External 32-bit LPDDR4, 2-4 GB+ scalable |
| GPU | No 3D GPU | >8 GFLOPS (GLES 3.1 per diagram) | 50 GFLOPS (GLES 3.2 per diagram) |
| Video codec | None | None | HW 4K H.264/H.265 |
| Display | Single 1080p60 (MIPI-DSI **or** DPI) | Dual 1080p60 (OLDI / DPI, **no DSI**) | Triple HD (OLDI, MIPI-DSI, DPI) |
| On-chip ADC | 4-ch 12-bit (~10-bit ENOB) | Not listed | Not listed |
| PMIC | TPS65214 | TPS65219 | TPS65224 |
| Package note | - | 13 x 13 mm SiP | - |
| Power | 353-451 mW active; 10.97 mW DeepSleep; 3.46 mW RTC+DDR | Low-power modes (DeepSleep / MCU-Only) | 3-4 W typ.; MCU-Only standby |
| Boot target | <5 s cold (LVGL) | not stated | <15 s |

## Software strategy

| Aspect | AM62L | AM625SIP | AM62P |
|---|---|---|---|
| Recommended UI | TI LVGL (DRM/KMS) or headless `mavlink2rest` | Weston-free EGLFS trimmed QGC, or GPU LVGL | QGC (Wayland/EGLFS + `qml6glsink`) or custom Qt6 |
| Gimbal input | On-chip ADC via Linux IIO | External SPI ADC polled by PRU0 | External SPI ADC on R5F, or TI MSPM0 co-processor |
| RC failsafe path | Linux RC daemon `[Inferred: not hardware-independent of Linux]` | PRU1 + M4F: SBUS/CRSF, 50 ms Linux watchdog | R5F / MSPM0, <20 ms bypass |
| Pre-integrated | `ti-lvgl-demo` in `tisdk-default-image` | - | QGC + mavlink-router on EVM |
| Eval board | TMDS62LEVM | SK-AM62-SIP | AM62P EVM |

## Competitive position

```mermaid
flowchart TB
    subgraph SITARA["TI Sitara"]
        L["AM62L"]
        S["AM625SIP"]
        P["AM62P"]
    end

    subgraph COMP["Competitors"]
        N1["NXP i.MX 91/93<br/>STM32MP13"]
        N2["NXP i.MX 93 / 8M Mini<br/>Octavo OSD32MP1"]
        N3["NXP i.MX 8M Plus<br/>STM32MP25<br/>RK3568J"]
        Q["Qualcomm QCS6490<br/>Android + ATAK + 12 TOPS"]
        R["Rockchip RK3588<br/>6 TOPS NPU, >10 W"]
    end

    L ---|"direct"| N1
    S ---|"direct"| N2
    P ---|"direct"| N3
    P -. "does not chase" .-> Q
    P -. "wins on NDAA, thermals" .-> R
```

### Where Sitara wins vs. trails (source claims)

| Competitor | Sitara wins | Competitor leads |
|---|---|---|
| Qualcomm QCS6490 | Lower BOM, open Yocto, simpler PMIC/RF bring-up, sub-1 W entry (AM62L) | Android 15/16 + ATAK ecosystem; 12+ TOPS ground-side AI |
| NXP i.MX 8M Plus / 93 / 95 | AM62P: GPU (50 GFLOPS) + 4K codec at $21.83; AM625SIP: 3D GPU + SiP vs. i.MX 93 | Integrated NPU (8M Plus/95); deeper i.MX8 Android BSPs |
| STM32MP25 | AM62P: Quad A53 + 4K codec + 50 GFLOPS vs. dual A35 and 1080p60 codec ceiling | European industrial account pull; SESIP Level 3 branding |
| Rockchip RK3568J / RK3588 | NDAA/US-origin, 10+ yr longevity, mainline Yocto, passive 3-4 W vs. RK3588 >10 W | Aggressive consumer pricing; turnkey Android SDKs; 6 TOPS NPU (RK3588) |

## Price vs. capability

```mermaid
quadrantChart
    title Silicon price vs. GCS capability (qualitative placement)
    x-axis "Low silicon price" --> "High silicon price"
    y-axis "Low on-device capability" --> "High on-device capability"
    quadrant-1 "Premium capability"
    quadrant-2 "Value leader"
    quadrant-3 "Entry"
    quadrant-4 "Niche premium"
    AM62L: [0.1, 0.2]
    AM62P: [0.4, 0.9]
    AM625SIP: [0.9, 0.5]
```

> `[Inferred]` Placement is qualitative. AM625SIP's price includes 512 MB LPDDR4; AM62L and AM62P prices exclude external DDR, so silicon prices are **not** like-for-like. Source notes silicon ASP alone does not win the socket (see [06](06-risks-and-licensing.md)).
