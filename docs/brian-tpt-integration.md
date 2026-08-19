# TPT Integration Architecture — Brian Visas

## Scope

This document describes the thesis-specific integration layer in `brian/thesis-tpt-integration`. It should be read alongside the upstream TLCAmpc documentation, not as a replacement for it.

## Responsibility boundaries

### Upstream TLCAmpc responsibilities

- multi-drone simulation
- MPC/DMPC control
- physics and constraints
- scenario configuration
- simulator state and rendering endpoints

### Thesis integration responsibilities

- obtain drone position/state information from the running simulator
- forward position observations to the external BoF prediction service
- retrieve Trajectory Prediction Tubes
- expose current prediction results through a dedicated API
- log integration runs
- generate visual evidence by overlaying TPTs on simulation output and exporting MP4

## Service topology

```text
+-------------------------+
| TLCAmpc                 |
| simulator / controller  |
| :8000                   |
+-----------+-------------+
            |
            | /state, /render
            v
+-------------------------+
| cv_pipeline.py          |
| integration service     |
| :7000                   |
+-----------+-------------+
            |
            | /api/positions
            v
+-------------------------+
| BoF prediction server   |
| :5003                   |
+-----------+-------------+
            |
            | /tpt_batch
            v
+-------------------------+
| latest TPT state        |
| logs / consumers        |
+-------------------------+
```

`tpt_video.py` uses the same simulator-to-BoF concept but drives visualization directly and writes an MP4 result.

## Position-source modes

`cv_pipeline.py` deliberately separates how position observations are obtained from how they are consumed by the prediction service.

### Ground-truth mode

The pipeline obtains drone world positions from the simulator state endpoint. This is useful for deterministic integration testing and prediction evaluation without computer-vision measurement error.

### Computer-vision mode

The pipeline obtains a rendered frame from the simulator and provides a detector integration point before converting image observations into world-coordinate estimates. The detector itself is an extension point; the pipeline architecture does not claim a specific trained detector is implemented in this branch.

## Data lifecycle

For each integration iteration:

1. obtain simulator state or rendered frame
2. derive current drone position observations
3. submit positions to the BoF service
4. request current TPT predictions
5. update thread-safe latest prediction state
6. append the integration result to JSONL logging
7. make current TPT results available to an external consumer

For video generation, the loop also renders the simulator and predicted tubes into output frames before encoding them as MP4.

## Why this integration matters

The upstream simulation and the trajectory-prediction method are separate systems. The integration layer provides the engineering boundary needed to evaluate them together under repeatable simulation scenarios.

That boundary makes it possible to distinguish three questions:

- Is the underlying simulator/controller behaving correctly?
- Is the predictor producing useful future-position estimates?
- Does the complete simulator → predictor → visualization/evaluation pipeline exchange data correctly?

## Evidence in this branch

- `cv_pipeline.py`: service integration and TPT API
- `tpt_video.py`: TPT overlay and MP4 generation
- `cv_pipeline_log.jsonl`: recorded integration execution data

## Attribution

The TLCAmpc framework remains attributed to Linda Mümken and `linda78/TLCAmpc`. This document describes the integration layer added for Brian Visas' thesis workflow and intentionally avoids presenting upstream MPC/DMPC implementation as part of that contribution.
