# Road Watch vehicle and plate demo

This local demo combines OpenCV video, an Ultralytics YOLO vehicle tracker, a YOLO license-plate detector, and EasyOCR.

## Run

```bash
cd "/Users/apple/Documents/vehicle control system"
source .venv/bin/activate
python -m pip install -r requirements.txt
python vehicle.py
```

The default run shows demo speed estimates using an assumed 10 m zone between the blue lines. For a real camera setup, replace `10` with the measured road distance for that view:

```bash
python vehicle.py --speed-distance 10
```

Open `http://127.0.0.1:8000`. Road Watch now processes the supplied `traffic-system-prototype.mp4` by default and loops it continuously. To use the Mac's default camera instead:

```bash
python vehicle.py --source 0
```

macOS may ask for camera access. Use `python vehicle.py --help` to see the input, model, count-line, and port options.

## What it does

- Counts tracked cars, motorcycles, buses, and trucks when they cross the green line.
- Detects number-plate regions with `models/alpr_26n.pt` and attempts to read characters with EasyOCR.
- Streams the annotated image to the local dashboard at `/video_feed` and count/read data at `/api/status`.
- Estimates average and per-pass vehicle speed using a 10 m demo zone by default; supply `--speed-distance` with the measured road distance between the blue lines for a calibrated setup. Speed values depend on camera angle and tracker quality.
- Adds a light-blue glass vehicle bubble to the left workspace sidebar; its decorative animation respects reduced-motion settings.
- Shows an interactive map fitted and restricted to the London area, with a TfL road-disruption heatmap refreshed every five minutes, public traffic-camera locations from OpenEye, and London pothole markers when the included report snapshot contains them. Heat intensity reflects the severity of reported incidents, works, and closures; it does not show vehicle speeds or total traffic volume. Camera positions are fixed locations, not moving vehicles, and image availability depends on each operator. The map uses OpenStreetMap tiles.
- Adds a Traffic System Prototype section with the supplied three-minute traffic video and links to the live Road Watch, London map, and road safety guide. The supplied footage is a video preview; detections are shown in the live OpenCV feed.
- Keeps plate reads in memory for the current run only; it does not write recognized plate text to disk. Vehicle type tags use distinct colors for cars, trucks, bikes/motorcycles, and buses in the pass table.
- Saves vehicle reports submitted through the dashboard to `vehicle_reports.json` on this computer for local review; it does not send email or text notifications.
- Downloads plate detector weights if the bundled model is missing. EasyOCR stores its English OCR weights in `models/easyocr`.

Plate recognition is best-effort. Small, blurred, angled, reflective, or unfamiliar plate formats can be missed or misread. The included detector's model card does not validate results for every region or camera, so review detections against your own footage.

## Model licensing

The included Ultralytics package and YOLO plate checkpoint are distributed under AGPL-3.0. Check those terms before redistributing or deploying this project.
