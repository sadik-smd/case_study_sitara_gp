# Handheld Ultrasound (POCUS) Case Study

Sitara platform strategy for handheld point-of-care ultrasound, covering three tiers: **AM275x** (DDR-less wireless pocket probe), **AM62A7** (AI-guided handheld) and **AM67A** (flagship all-in-one / 3D).

Source: [`source/handheld_ultrasound_pocus_reference_architecture.html`](source/handheld_ultrasound_pocus_reference_architecture.html)

## Documents

| # | Document | Purpose |
|---|---|---|
| 01 | [Feature-Driven Architecture](docs/01-feature-architecture.md) | Ultrasound features (US1-US18) mapped onto AM275x, AM62A7 and AM67A, with priorities, gaps, source inconsistencies and diagrams |

## Related

- Same method as [`../drone_gcs/docs/08-feature-architecture.md`](../drone_gcs/docs/08-feature-architecture.md), [`../medical_hmi/docs/01-feature-architecture.md`](../medical_hmi/docs/01-feature-architecture.md) and [`../acoustic_imaging/docs/01-feature-architecture.md`](../acoustic_imaging/docs/01-feature-architecture.md).
- Shares the AM275x / AM62A7 / AM67A platform set with the acoustic imaging case study. Unlike drone GCS and medical HMI, it does not cover AM62L or AM625SIP.

## Source-fidelity notes

- Hardware facts come from the source HTML and have not been checked against TI datasheets.
- The source states no validation, clinical or regulatory status. Nothing here is a measurement or a clinical claim.
- Several source figures disagree with each other; they are listed in section 1.7 of the doc.
- `[Inferred]` marks the author's derivations; `[Verify]` marks items to confirm before external use, especially regulatory and clinical claims.
