# Smart Turf Umpire model handoff

Use **v2_production.pt** to reproduce the current app. Try **v4_ball_detector.pt** when working on ball detection. V4 found more balls in the image benchmark, but it missed the frame-2402 NO-BALL control that V2 called correctly.

## Run a ball detector

From the project root in PowerShell with the existing Ultralytics environment installed:

```powershell
& ./.venv/Scripts/python.exe -c "from ultralytics import YOLO; YOLO(r'developer_model_bundle/v4_ball_detector.pt').predict(source=r'path/to/frame.jpg', imgsz=1280, conf=0.15, save=True)"
```

Replace the weights path with `developer_model_bundle/v2_production.pt` to run V2. The output shows ball boxes. Delivery verification, tracking, first-bounce estimation, and calibrated LEGAL / NO-BALL / REVIEW decisions require the existing project. To replay the production V2 decision control from the project root:

```powershell
& ./.venv/Scripts/python.exe -B -m umpire.cli --video sample_4min.mp4 --calibration results/evaluation/release_gate/sample_2374_calibration.json --start-frame 2374 --end-frame 2421 --out results/developer_replay
```

## Measured results

The two detectors were scored on the same 22 historical labelled images.

| Model | Precision | Recall | F1 | mAP50 | mAP50–95 | Centres matched |
|---|---:|---:|---:|---:|---:|---:|
| V2 | 11.1% | 9.1% | 10.0% | 2.6% | 0.9% | 7/22 |
| V4 | 35.7% | 31.8% | 33.7% | 17.5% | 3.7% | 16/22 |

Centre matches used a 22-pixel tolerance at detection confidence 0.15. In the separate historical umpiring replay, both models made 3 correct calls in 11 labelled binary deliveries and deferred eight. V2 called one of two NO-BALLs; V4 called neither. Neither issued a wrong-side call. Unseen-recording accuracy has not been established.
