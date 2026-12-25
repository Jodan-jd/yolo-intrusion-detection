# Troubleshooting

These instructions match `src/Yolo_intrusion_detection.py`. Run from the repository root in the Python environment used for installation.

## Missing imports

```bash
python -m pip install -r requirements.txt
python -c "import cv2, numpy, psutil; from ultralytics import YOLO; print('Imports OK')"
```

For installation failures, record your Python version, OS, and full error. Requirements specify minimum versions rather than a locked environment.

## Script cannot be found or only usage appears

```bash
python src/Yolo_intrusion_detection.py "path/to/video.mp4"
```

Running without arguments prints usage rather than starting a webcam. Configuration is in Python constants, not `config.json`. Named CLI flags are not implemented.

## Video cannot open

Confirm the file exists, quote paths with spaces, and try an absolute path. Check local playback. Codec support depends on your OpenCV installation. A video-open failure returns before report generation.

## Model loading fails

First use requires internet access and write access for downloaded weights. Test loading separately:

```bash
python -c "from ultralytics import YOLO; YOLO('yolo11n.pt'); YOLO('yolo11n-pose.pt')"
```

The script attempts YOLOv8 fallback models. Pose failure can disable behavioral analysis; record models actually loaded when comparing runs.

## No display window

The UI uses `cv2.imshow` and needs a desktop display. Use a desktop session with `opencv-python`; headless OpenCV installations do not support this UI.

## Zones or behaviors look wrong

Create zones at the startup prompt. Membership uses bounding-box centers, not feet or full-body overlap. Default polygons are examples.

Pose rules depend on camera angle, visibility, distance, and thresholds. Inspect `DETECTION_CONF`, behavior thresholds and weights, and severity thresholds near the top of the source. Tune against labeled examples. Lowering detection confidence may add detections and false positives.

Crouch and knee-raise behavior need further validation. Missing or unreliable keypoints can affect scoring; the rules do not filter individual keypoints by confidence.

## Slow processing

Try a lower-resolution video and close resource-heavy applications. Recalibrate zones and pixel thresholds after resizing. Pose inference runs separately for each tracked person in a zone. The historical 15 FPS claim is not a hardware-independent guarantee.

## Missing screenshots or report

Press **S** with the video window focused. Any severity is allowed. Images and JSON are saved in the working directory, not an `output/` folder.

The JSON report is generated after normal completion or **Q**. Crashes and video-open failures may prevent it. Ensure the working directory is writable. Preserve reports before rerunning because the JSON filename is reused.

## High alert counts

Each person-zone violation is logged on every frame. A person remaining in a zone generates repeated records; overlapping zones can add multiple records per person per frame. Counts are not unique events. Behavior analysis changes severity rather than suppressing zone records.

See [Evaluation notes](docs/EVALUATION.md) before interpreting counts as accuracy, false positives, or workload.
