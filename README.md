# TLCAmpc — Trajectory Prediction Integration

> **Upstream provenance:** this repository is a fork of [`linda78/TLCAmpc`](https://github.com/linda78/TLCAmpc), originally developed and maintained by Linda Mümken. The MPC/DMPC simulator, controller architecture, physics, scenarios, and paper-oriented infrastructure remain attributed to the upstream project.
>
> **Thesis extension:** `brian/thesis-tpt-integration` isolates the trajectory-prediction integration developed for Brian Visas' Master's thesis workflow.

## Brian Visas — contribution overview

This extension connects the TLCAmpc multi-drone simulator to an external Bag-of-Functions trajectory-prediction service and makes Trajectory Prediction Tubes (TPTs) available for evaluation, logging, and video visualization.

### Verified implementation commit

[`8c3a17aabae5d0d2b73fea91f4f88accfc5f4a01`](https://github.com/BrianVisas/TLCAmpcBrian/commit/8c3a17aabae5d0d2b73fea91f4f88accfc5f4a01) — `created a pipeline for creating and analysing drones in an mp4`

GitHub attributes this implementation commit to `BrianVisas`. Compared with this fork's `main` baseline, it adds the clean three-file integration delta:

- `cv_pipeline.py` — simulator/BoF integration service and TPT API
- `tpt_video.py` — live TPT overlay and MP4 generation
- `cv_pipeline_log.jsonl` — recorded integration run

### Architecture

```text
TLCAmpc simulator
   |  /state + /render
   v
Brian's integration pipeline
   |  /api/positions
   v
BoF prediction service
   |  /tpt_batch
   v
Trajectory Prediction Tubes
   |---------------------> API consumer
   |---------------------> JSONL logging
   +---------------------> MP4 visualization
```

## Contribution map

| Component | Responsibility |
| --- | --- |
| `cv_pipeline.py` | Reads simulator observations, forwards positions to BoF, retrieves TPTs, and exposes latest predictions through FastAPI |
| `tpt_video.py` | Drives simulation/prediction exchange, overlays TPTs on the 3D scene, and renders MP4 output |
| `cv_pipeline_log.jsonl` | Integration execution trace retained as an experiment artifact |
| `docs/brian-tpt-integration.md` | Detailed service topology, data lifecycle, and responsibility boundaries |

## Position-source modes

The integration supports two observation paths:

- **Ground-truth (`gt`)** — reads world positions from the simulator state endpoint for deterministic integration testing and prediction evaluation.
- **Computer-vision (`cv`)** — reads rendered frames and provides a detector integration point before converting detections to world coordinates. The branch does not claim a particular trained detector implementation.

## Attribution boundary

The contribution documented here is the **integration layer between the simulator and the trajectory-prediction system**. It does not claim authorship of the underlying TLCAmpc MPC/DMPC implementation.

For the complete thesis-integration explanation, see [`BRIAN_THESIS_EXTENSION.md`](BRIAN_THESIS_EXTENSION.md) and [`docs/brian-tpt-integration.md`](docs/brian-tpt-integration.md).

For Linda Mümken's original repository guide preserved byte-for-byte from this branch, see [`UPSTREAM_README.md`](UPSTREAM_README.md).

## Upstream project

- Upstream repository: `linda78/TLCAmpc`
- License: MIT
- Upstream author/maintainer: Linda Mümken
