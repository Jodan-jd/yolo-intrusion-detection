# Quick start

Use Python 3.10+ and a desktop environment supporting OpenCV windows. Run from the repository root. Supply your own video file; demonstration videos are not bundled.

## Install

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run and calibrate

```bash
python src/Yolo_intrusion_detection.py "path/to/video.mp4"
```

First use downloads `yolo11n.pt` and `yolo11n-pose.pt`. The script attempts YOLOv8 fallbacks on loading errors. If pose loading fails entirely, it can continue without behavioral analysis. Check console messages before interpreting results.

Enter **y** at the zone prompt:

1. Click at least three polygon corners on the first frame.
2. Press **r** to save a restricted zone or **m** for a monitored zone.
3. Repeat for more zones. **C** clears the current points.
4. Press **Q** to finish and start detection.

Zone membership uses bounding-box centers. Interactive zones apply only to the current run. To persist them, edit `DEFAULT_ZONES` in `src/Yolo_intrusion_detection.py`, including name, polygon, type, and BGR color.

Entering **n**, or finishing without saving zones, uses example polygons. Calibrate them for your scene and resolution.

The entry point takes a positional video path. Webcam startup and named options such as `--video`, `--confidence`, or `--fps-target` are not implemented.

## Review outputs

- **Q:** stop and generate the report.
- **S:** save the current annotated frame at any severity.
- `intrusion_report.json`: configuration, frame-level alerts, and performance, saved in the working directory.
- `alert_frame_*.jpg`: screenshots saved in the working directory.

Copy or rename the report before another run; it is overwritten. Alert counts represent person-zone-frame violations, not distinct intrusion events.

## Compare zone-only mode

Set `ENABLE_BEHAVIOR_ANALYSIS = False` in the source. Rerun the same video with identical zones and preserve each report separately. This disables frame-level pose scoring, but initialization still loads models.

Compare severity distributions. Accuracy and false-alert measurements require independent ground-truth labels; see [Evaluation notes](docs/EVALUATION.md).

For help, see [Troubleshooting](TROUBLESHOOTING.md).
