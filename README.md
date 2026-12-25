# Context-Aware Physical Intrusion Detection

A computer vision prototype that combines polygon zones with pose cues to prioritize physical security alerts. Built for CYSE 689: AI Methods for Cybersecurity at George Mason University.

[Watch the demo](https://youtu.be/1TTiQiFYzfQ) · [Project report](docs/Project%20-%20report.pdf) · [Presentation](docs/Presentation.pdf) · [Quick start](QUICKSTART.md)

## Project overview

A zone violation tells an operator **where** activity occurred. This project adds **how a person is positioned**, then combines those signals to assign alert severity.

The implementation uses pretrained Ultralytics YOLO models for person detection and pose estimation, followed by custom geometry, tracking, and rule-based scoring. It does not train a new action-recognition model. Pose cues are heuristic signals for review; they do not establish a person's intent.

![Annotated demonstration output in a restricted zone](assets/Restricted%20Suspicious%20-%201.jpg)

*Example output from the project demonstration. Zones and thresholds require calibration for each camera view.*

## How it works

```text
Video frame → Person detection → Proximity-based tracking
                                       ↓
                            Bounding-box center in polygon?
                                       ↓
                            Cropped-person pose estimation
                                       ↓
                            Weighted cues + score smoothing
                                       ↓
                            Severity overlay + JSON alert log
```

- **Spatial analysis:** ray casting checks whether a person's bounding-box center lies inside a restricted or monitored polygon.
- **Pose analysis:** 17 keypoints feed rules for raised arms, raised knees, wide stance, crouching, and extreme bending. Hand and knee rules combine pixel and body-height thresholds; other rules use pixels.
- **Prioritization:** zone type and pose score determine severity. Scores are smoothed over two frames, with a raised-knee override.
- **Outputs:** an annotated OpenCV window, a JSON report at the end of a run, and screenshots when the operator presses **S**.

| Zone | Normal pose | Suspicious pose | Aggressive pose label |
| --- | --- | --- | --- |
| Restricted | HIGH | HIGH | CRITICAL |
| Monitored | MEDIUM | MEDIUM | HIGH |
| Outside zones | No alert | No pose analysis | No pose analysis |

“Suspicious” and “aggressive” are scoring labels, not validated intent classifications. Any person in a restricted zone is treated as an unauthorized entry; the prototype does not verify identity or access permissions.

## Run locally

Use Python 3.10+ and a desktop display. Start from the repository root:

```bash
git clone https://github.com/Jodan-jd/yolo-intrusion-detection.git
cd yolo-intrusion-detection
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python src/Yolo_intrusion_detection.py "path/to/video.mp4"
```

Enter **y** at the prompt to draw zones on the first frame, or **n** to use example polygons. First use requires internet access to download weights. CPU execution is supported; speed depends on hardware, frame size, and people in view.

The current entry point expects a video path. Running without arguments prints usage; webcam startup is not exposed by this entry point.

**Q** quits; **S** saves the current frame at any severity. On normal completion or **Q**, `intrusion_report.json` is written in the working directory, replacing the previous report. Screenshots use `alert_frame_*.jpg` names.

See [Quick start](QUICKSTART.md) for calibration and [Troubleshooting](TROUBLESHOOTING.md) for help.

## Evaluation and limitations

The academic demonstration used a single video and a single-person scenario. Original project materials report 100% zone detection accuracy, 95% false-alert reduction, 97% operator-workload reduction, and approximately 15 FPS on CPU. These are historical project claims, not independently reproduced benchmarks of this repository.

**The implementation prioritizes alerts; it still logs a violation for every person, zone, and frame that meets the zone rule.** A severity change alone does not demonstrate reduced false positives or measured operator workload.

The repository does not include a labeled evaluation dataset, a benchmark runner, or an operator study. See [Evaluation notes](docs/EVALUATION.md) for interpretation and reproduction gaps.

Known limits include camera-dependent thresholds, limited crouch and knee-raise validation, simple tracking that can lose identities, and unvalidated multi-person behavior. Individual pose keypoints are not filtered by confidence. This is an academic prototype, not a validated production security system.

## Repository guide

```text
assets/                         Demonstration screenshots
docs/
  Project - report.pdf          Original academic report
  Presentation.pdf              Project presentation
  EVALUATION.md                 Results context and reproduction gaps
src/
  Yolo_intrusion_detection.py    Detection, pose rules, display, reporting
QUICKSTART.md                   Setup and calibration
TROUBLESHOOTING.md              Help for the current implementation
requirements.txt               Runtime dependencies
LICENSE                        Repository license
```

Configuration lives near the top of `src/Yolo_intrusion_detection.py`: `DEFAULT_ZONES`, confidence, pose thresholds, behavior weights, and smoothing. Set `ENABLE_BEHAVIOR_ANALYSIS = False` for a zone-only comparison. Initialization still loads models in that mode.

## Future work

- Evaluate labeled videos across camera views, distances, and multiple people.
- Add keypoint-confidence filtering and robust tracking.
- Group frame violations into distinct events with alert cooldowns.
- Measure false positives, event recall, latency, and operator effort separately.

## License

Repository code is provided under the [MIT license](LICENSE). Third-party libraries and pretrained model weights retain their own terms.
