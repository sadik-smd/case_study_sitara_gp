# Drone GCS Case Study

Sitara Linux platform strategy for commercial and agricultural drone Ground Control Stations (GCS), covering three SoC tiers: **AM62L**, **AM625SIP**, **AM62P**.

Source: [`source/TI Sitara Drone GCS Portfolio Case Study.html`](source/TI%20Sitara%20Drone%20GCS%20Portfolio%20Case%20Study.html)

## Documents

| # | Document | Purpose |
|---|---|---|
| 01 | [Executive Summary](docs/01-executive-summary.md) | One-page positioning, tiers, and key numbers |
| 02 | [Platform Comparison](docs/02-platform-comparison.md) | Side-by-side specs, price/power, competitors |
| 03 | [Architecture](docs/03-architecture.md) | Mermaid block diagrams and data flows per platform |
| 04 | [Feature Omission Matrix](docs/04-feature-omission-matrix.md) | **What you give up when you choose each platform** |
| 05 | [Platform Selection Flow](docs/05-platform-selection-flow.md) | Decision flowcharts for choosing a SoC |
| 06 | [Risks and Licensing](docs/06-risks-and-licensing.md) | Qt/QGC licensing, failsafe, Mission Planner, BOM |
| 07 | [Validation Roadmap](docs/07-validation-roadmap.md) | Phased plan and KPIs |
| 08 | [Feature-Driven Architecture](docs/08-feature-architecture.md) | **GCS features (F1-F16) mapped onto each SoC, with segment priorities and gaps** |

## Reading order

- Decision maker: 01 → 04 → 05
- Architect: 02 → 08 → 03 → 04 → 06
- Program manager: 01 → 07

## Source-fidelity notes

- Numbers (price, power, memory budget, KPIs) are copied from the source HTML and are **not independently verified**.
- Statements marked `[Inferred]` are derived by the doc author from the source's stated hardware, not stated in it.
- Statements marked `[Verify]` should be checked against TI datasheets/TRMs before external use.
