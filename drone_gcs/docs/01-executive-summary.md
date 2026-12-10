# 01 - Executive Summary

## Thesis

A single shared software core (`meta-ti-gcs` Yocto layer: `mavlink-router`, MAVSDK, RF/NTRIP middleware) runs on all three Sitara SoCs. Only the **UI tier** and the **real-time failsafe path** change per platform.

Target market: NDAA-compliant, 10+ year longevity Linux handheld GCS for commercial and agricultural drones, competing with NXP i.MX 8M Plus/93, STM32MP25, and Rockchip RK3568/3588.

## Three tiers

```mermaid
flowchart LR
    CORE["Shared core: meta-ti-gcs<br/>mavlink-router + MAVSDK + RF/NTRIP"]

    CORE --> T1["Tier 1: AM62P<br/>Smart Video Handheld"]
    CORE --> T2["Tier 2: AM625SIP<br/>Compact Telemetry"]
    CORE --> T3["Tier 3: AM62L<br/>Ultra-Low-Cost RC"]

    T1 --> U1["QGroundControl<br/>HW 4K video"]
    T2 --> U2["Trimmed QGC or GPU LVGL<br/>Weston-free EGLFS"]
    T3 --> U3["LVGL 2D HUD<br/>or headless BYOD relay"]
```

## Key numbers (from source)

| | AM62P | AM625SIP | AM62L |
|---|---|---|---|
| Role | Hero smart video handheld | Compact / fast-turn telemetry | Ultra-low-cost, long battery |
| 1kU price | ~$21.83 (+ ext. DDR) | ~$43.99 (incl. 512 MB LPDDR4) | ~$5.50 (+ ext. DDR) |
| Active power | 3-4 W typ. | not stated | 353-451 mW |
| Standby | MCU-Only standby | DeepSleep / MCU-Only | 10.97 mW DeepSleep |
| Readiness | **Bench integrated** (QGC + mavlink-router on EVM) | Architecture defined | LVGL SDK ready (no QGC) |

## Where we are

```mermaid
flowchart LR
    A["AM62P<br/>QGC + mavlink-router<br/>running on EVM"]:::done
    B["AM625SIP<br/>Architecture defined<br/>next: SK-AM62-SIP"]:::next
    C["AM62L<br/>LVGL demo in tisdk-default-image<br/>no QGC by design"]:::partial

    A --> A2["Pending: video latency,<br/>thermal soak"]
    B --> B2["Pending: RSS benchmark<br/>on SK-AM62-SIP"]
    C --> C2["Pending: power + ADC<br/>gimbal test on TMDS62LEVM"]

    classDef done fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef next fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef partial fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
```

## Top three takeaways

1. **AM62P is the only tier that runs full QGroundControl with hardware-decoded live video.** It is the lead product.
2. **AM625SIP trades video and RAM headroom for zero external-DDR layout risk and a PRUSS-based failsafe.** Full QGC under Weston will OOM; it needs Weston-free EGLFS and a trimmed QGC.
3. **AM62L does not run QGC or Mission Planner on-device.** Its value is price, on-chip ADC, and battery life; video and full ground-station UI come from a BYOD tablet.

For the detailed feature trade-offs see [04 - Feature Omission Matrix](04-feature-omission-matrix.md).
