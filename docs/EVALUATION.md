# Evaluation notes

## Evidence scope

The [original report](Project%20-%20report.pdf) and [presentation](Presentation.pdf) are retained as historical academic artifacts. The demonstration used one video and a single-person scenario; generalization across scenes and people has not been established.

The repository does not bundle ground-truth annotations, a benchmark runner, or an operator study. Historical headline results are project-reported observations or estimates, not reproducible guarantees.

| Historical claim | Interpretation and evidence needed |
| --- | --- |
| 100% zone detection accuracy | Define labeled units, sample count, boundary conventions, and errors. Geometric containment alone is not end-to-end detection accuracy. |
| 95% false-alert reduction | Requires labeled false alerts and comparable baseline/treatment runs. Severity reclassification does not establish false-positive reduction. |
| 97% operator-workload reduction | Requires a defined workload model or measured review effort. Counts alone do not establish time savings. |
| Approximately 15 FPS on CPU | Record hardware, models, resolution, people in view, and timing boundaries. This benchmark has not been independently reproduced here. |

## Current measurements

`intrusion_report.json` contains configuration, frame counts, frame-level alerts, and performance summaries. An alert represents a person in a zone on a frame, not a distinct entry, confirmed threat, or labeled false positive.

Average FPS comes from `process_frame` timings, including detection, pose inference, overlays, and console alert output. It excludes video reading, display/key waiting, and initial model loading. CPU and memory percentages are system-wide `psutil` measurements, not process-specific utilization.

## Reproduction protocol

1. Record video source and usage permission, resolution, duration, frame count, hardware, OS, Python/package versions, and actual models loaded.
2. Save fixed zones and thresholds. Annotate person presence, zone membership, and pose cues independently of predictions.
3. Run with `ENABLE_BEHAVIOR_ANALYSIS = False` and preserve the JSON.
4. Run the same frames and zones with behavior enabled and preserve that JSON separately.
5. Compare severity distributions separately from correctness. Report false positives, false negatives, precision, and recall against labels with explicit units and denominators.
6. For event evaluation, define how consecutive frame records are grouped. Grouping and cooldowns are not implemented in this version.
7. Measure operator review time separately for workload claims. Distinguish processing throughput from end-to-end playback speed.

Include multiple people, camera angles, distances, occlusions, and ordinary actions resembling pose rules. Report weak behaviors as well as successful examples.
