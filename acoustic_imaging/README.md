# Acoustic Imaging Camera Case Study

Sitara platform strategy for industrial acoustic imaging cameras (ultrasonic leak, partial-discharge and bearing inspection), covering three tiers: **AM275x** (headless puck / PoE node), **AM62A7** (standalone handheld) and **AM67A** (tri-modal flagship / robot payload).

Source: [`source/acoustic_imaging_camera_reference_architecture.html`](source/acoustic_imaging_camera_reference_architecture.html)

## Documents

| # | Document | Purpose |
|---|---|---|
| 01 | [Feature-Driven Architecture](docs/01-feature-architecture.md) | Acoustic camera features (AC1-AC16) mapped onto AM275x, AM62A7 and AM67A, with priorities, gaps, source inconsistencies and diagrams |

## Related

- Same method as [`../drone_gcs/docs/08-feature-architecture.md`](../drone_gcs/docs/08-feature-architecture.md) and [`../medical_hmi/docs/01-feature-architecture.md`](../medical_hmi/docs/01-feature-architecture.md).
- Unlike the other two case studies, this one does not cover AM62L or AM625SIP.

## Source-fidelity notes

- Hardware facts come from the source HTML and have not been checked against TI datasheets.
- The source states no validation or certification status. Nothing here is a measurement.
- Several source figures disagree with each other; they are listed in section 1.7 of the doc.
- `[Inferred]` marks the author's derivations; `[Verify]` marks items to confirm before external use.
