# Medical HMI Case Study

Sitara platform strategy for handheld medical HMIs (wireless ECG and multi-parameter patient monitors), covering two SoC tiers: **AM62L** (compact viewer) and **AM625SIP** (clinical triage hub).

Source: [`source/TI Sitara Handheld Medical HMI.html`](source/TI%20Sitara%20Handheld%20Medical%20HMI.html)

## Documents

| # | Document | Purpose |
|---|---|---|
| 01 | [Feature-Driven Architecture](docs/01-feature-architecture.md) | Medical HMI features (H1-H19) mapped onto AM62L and AM625SIP, with priorities, gaps and diagrams |

## Related

- Same method as [`../drone_gcs/docs/08-feature-architecture.md`](../drone_gcs/docs/08-feature-architecture.md).

## Source-fidelity notes

- Hardware facts come from the source HTML. Facts marked *(AM62L product page)* come from TI's public AM62L page and are not in the source.
- The source states no validation or regulatory status. Nothing here is a measurement.
- `[Inferred]` marks the author's derivations; `[Verify]` marks items to confirm before external use, especially regulatory claims.
