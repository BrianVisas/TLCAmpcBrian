# Brian Visas — Trajectory Prediction Integration

## Provenance

This repository is a fork of [`linda78/TLCAmpc`](https://github.com/linda78/TLCAmpc), originally developed and maintained by Linda Mümken. The upstream MPC/DMPC simulation and control framework remains attributed to the upstream project.

This branch, `brian/thesis-tpt-integration`, isolates the trajectory-prediction integration developed for Brian Visas' Master's thesis work.

The integration is directly traceable to the Brian-authored commit:

[`8c3a17aabae5d0d2b73fea91f4f88accfc5f4a01`](https://github.com/BrianVisas/TLCAmpcBrian/commit/8c3a17aabae5d0d2b73fea91f4f88accfc5f4a01) — `created a pipeline for creating and analysing drones in an mp4`

Compared with this fork's `main` baseline, that feature commit adds three files:

- `cv_pipeline.py` — 661 lines
- `tpt_video.py` — 405 lines
- `cv_pipeline_log.jsonl` — 500 logged records

The purpose of this document is to make that extension traceable without implying authorship of the upstream controller or simulation framework.

## Research extension

The extension connects the TLCAmpc simulator to an external Bag-of-Functions (BoF) trajectory-prediction service and exposes Trajectory Prediction Tubes (TPTs) for evaluation and visualization.

```text
TLCAmpc simulator
   |  GET /state + GET /render
   v
Brian's integration pipeline
   |  POST /api/positions
   v
BoF trajectory-prediction service
   |  GET /tpt_batch
   v
TPT results
   |---------------------> REST consumer
   |
   +---------------------> MP4 visualization
   +---------------------> JSONL experiment log
```

## Contribution map

| Component | Role |
| --- | --- |
| `cv_pipeline.py` | Integrates simulator state/rendering with the BoF prediction service and exposes latest TPTs through a FastAPI service |
| `tpt_video.py` | Runs simulation steps, feeds positions to BoF, overlays live TPT predictions, and generates an MP4 visualization |
| `cv_pipeline_log.jsonl` | Preserves an execution trace from the integration workflow |

## `cv_pipeline.py`

The integration pipeline supports two position-source modes:

- `gt`: reads ground-truth world positions from the simulator state endpoint
- `cv`: provides an integration point for image-based drone detection using rendered simulator frames

It coordinates three services:

- TLCAmpc simulator, normally on port 8000
- BoF prediction service, normally on port 5003
- integration API, normally on port 7000

The integration API exposes the latest TPT results to an external consumer while the background workflow continues stepping/polling the simulation and prediction service.

## `tpt_video.py`

The visualization pipeline extends the normal simulator visualization workflow by:

- feeding drone positions to the BoF service during simulation
- retrieving live TPT predictions
- overlaying prediction tubes on the 3D scene
- rendering the resulting experiment to MP4

This provides a visual verification artifact for the trajectory-prediction behaviour rather than relying only on numerical logs.

## Validation boundary

The files above demonstrate the integration boundary and experiment workflow. They do not claim that the TLCAmpc MPC/DMPC implementation itself was authored in this branch.

The upstream controller, physics, simulator, configuration and research-paper infrastructure remain part of Linda Mümken's upstream project and subsequent upstream development.

## Detailed architecture

See [`docs/brian-tpt-integration.md`](docs/brian-tpt-integration.md) for the data flow, service interfaces and responsibility boundaries.
