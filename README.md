# Case Studies: New Markets

Collection of TI Sitara market-entry case studies. Each case study lives in its own folder with a `source/` (original artifact), and `docs/` (derived documents with Mermaid diagrams).

## Case studies

| Folder | Topic | Platforms | Status |
|---|---|---|---|
| [`drone_gcs/`](drone_gcs/README.md) | Commercial & agricultural drone Ground Control Stations | AM62L, AM625SIP, AM62P | Docs in progress |
| [`medical_hmi/`](medical_hmi/README.md) | Handheld medical HMI (wireless ECG, multi-parameter monitor) | AM62L, AM625SIP | Feature architecture drafted |
| [`acoustic_imaging/`](acoustic_imaging/README.md) | Industrial acoustic imaging cameras (leak, partial discharge, bearing) | AM275x, AM62A7, AM67A | Feature architecture drafted |
| [`handheld_ultrasound/`](handheld_ultrasound/README.md) | Handheld point-of-care ultrasound (POCUS) | AM275x, AM62A7, AM67A | Feature architecture drafted |

## Conventions

- One folder per case study, named `<topic>/`.
- `source/` holds original, unmodified inputs. Do not edit; derive into `docs/`.
- `docs/` files are numbered (`01-`, `02-`, ...) in reading order.
- Diagrams are Mermaid code blocks (render natively on GitHub/GitLab and in VS Code with a Mermaid extension).
- Claims taken from the source are stated plainly. Claims **inferred** by the doc author are marked `[Inferred]`; items needing verification are marked `[Verify]`.

## Adding a new case study

```
<topic>/
  README.md
  source/
  docs/
```

Then add a row to the table above.
