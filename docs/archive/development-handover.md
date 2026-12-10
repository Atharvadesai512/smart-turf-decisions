# Historical development handover

> Snapshot from an earlier checkout. Paths, phase status, and next steps below may be stale. Use the repository-root `README.md` for current setup and folder guidance.

Project root is C:\Users\Atharva\Downloads\TURF_PROJECT. This is a local recorded-video umpire for underarm turf cricket. It verifies a bowling delivery and fits the first ground contact in source-image pixels. The rule applies to every calibrated recording.

## Underarm turf rule

- A first bounce on the bowler's side is NO-BALL.
- A first bounce beyond either physical sideline is NO-BALL, including on the batter's side.
- A first bounce on the batter's side and between both sidelines is FAIR DELIVERY.
- A verified airborne crossing is FAIR DELIVERY under the full-toss rule, regardless of the sidelines. A verified bat reversal after the crossing is separate from a ground bounce.
- The middle line and two sidelines must be marked on the ground in each camera's reference frame. Camera cropping and pitch end lines do not define the sidelines. If the camera view changes or the overlay misses the real edges, recalibrate from the corresponding frame. Uncertain contact, uncertain boundary overlap and unreliable camera alignment require REVIEW when the evidence does not establish a call.

## Architecture

- `umpire/cli.py` runs offline analysis and synthetic regression tests. `umpire/live.py` manages per-video analysis, calibration, result caching and persisted results. `backend/server.py` hosts FastAPI and the sequential batch queue, and serves the existing static dashboard in `frontend/`.
- `umpire/activity.py` scans activity and defines the calibrated release region and flight corridor. `UmpirePipeline.process` requires activity near release and sustained, directed departure supported by detector observations. A bounded moving-box retry handles isolated failed seeds.
- `umpire/detector.py` wraps Ultralytics YOLO. Production uses `models/ball_v2_best.pt` at confidence 0.15 with full-image inference at size 1280 and local crops. Crop results map back to source pixels.
- `umpire/delivery.py` tracks a single ball with velocity and bounded acceleration. Detector, crop recovery, appearance and bracket measurements retain source tags. Prediction guides the search. Only actual measurements enter the trajectory. Accepted events hold interior missing-frame counts and tracker rejection evidence.
- `umpire/bounce.py` finds the earliest plausible impulse, checks trajectory continuity, and fits incoming and outgoing motion to estimate contact and uncertainty. `umpire/midline.py` defines signed distance and orientation. The pipeline uses reference-image patches to align the calibrated line around contact.
- `calibration/` stores recording-specific geometry. `sessions/` stores persisted decisions and visual evidence. `results/evaluation/` stores the evaluation references and reports. `data_prep/` and `new_dataset/` hold annotation and training tools and data. Historical experiments live in `archive/` and `legacy_scripts/`.

## Decisions and work completed

- Phase 1 added bounded local YOLO and two-endpoint pixel recovery, kept candidate-only verdicts at REVIEW, and added the release retry that recovered sample contact 2402 in the Phase 1 revision. The previous benchmark and diagnostics are in [the Phase 1 report](results/evaluation/phase1_first_bounce_validation.md).
- The incoming checkout for the coordinated work already had acceleration-aware tracking, recovery provenance, long-gap checks and rejection counters. A temporary source ZIP was made before changes. Git had an uncommitted initial working tree in the prior session. Check `git status --short` and preserve current files before editing.
- The coordinated work modified `umpire/pipeline.py` to publish tracking provenance, release verification frame, termination frame and stop reason. It modified `umpire/bounce.py` to keep in-band contacts at REVIEW and expose calibration evidence, `umpire/live.py` to invalidate old cached decisions, and `umpire/cli.py` to extend the existing tests. No frontend or weights were changed. The complete current replay results and known regressions are in [the coordinated evaluation](results/evaluation/phases_2_3_4_validation.md).

## Requirements and preferences

- Keep this work backend-only. Leave the dashboard and browser closed during Phase 1–4 work. Use the existing virtual environment, project layout, model and recorded footage. Reuse existing pipeline components and keep edits small.
- Verify a genuine release before calling a delivery. Cover both sides of the middle line. Exclude preparation, keeper returns, fielder passes and unrelated post-delivery motion. Preserve original coordinates, timestamps, confidence and uncertainty. Reject ambiguous recovery and use REVIEW whenever contact or side evidence is insufficient.
- Prioritize accuracy and evidence over processing speed. Report candidate, fit and side verdict distinctly. Report genuine-delivery detection separately. Keep development, independent recordings and synthetic test evidence distinct. Phase 1 requires at least 90% of independently labelled scorable contacts confirmed within one frame. Preserve existing manual annotations.

## Commands

Run from the project root in PowerShell. The Python CLI and static dashboard require no compilation.

```powershell
& .\.venv\Scripts\python.exe -B -m umpire.cli --self-test
& .\.venv\Scripts\python.exe -B -m umpire.cli --help
& .\.venv\Scripts\python.exe -B -m umpire.cli --video sample_4min.mp4 --calibration results/evaluation/release_gate/sample_2374_calibration.json --start-frame 2374 --end-frame 2421 --out results/midline_dev
```

The last command writes a result and evidence directory. Use a separate output path when repeating a historical run. The existing server command, for an explicitly authorized dashboard task, is `python -m uvicorn backend.server:app --host 127.0.0.1` or `start_server.ps1`. Dependencies are listed in `requirements.txt`.

## Exact next steps

1. Reproduce sample 2402 and 781 from the source and compare measured samples against the historical Phase 1 traces. At 2402 prioritize recovering the visible contact frame through the existing appearance logic with independent pixel evidence. At 781 audit the 782 detector candidate and the apparent identity switch at 783. Preserve REVIEW until continuity supports a fit.
2. Replay the annotated baselines from `results/evaluation/release_gate/validation.json` and `results/evaluation/underarm_first_bounce.json`. Use the stored calibration and reference image for each window. Run `scan_windows` followed by `begin_window`, `process` with the decoded presentation timestamp, and `finalize`. Keep frame ranges half-open. Include sample 358, 606, 781, 1140 and 2402, turf controls 4156 and 9610, the other annotated turf cases and the seven labelled turf3 contacts.
3. Audit the ambiguous strike interval in turf [5240,5350) and keep it distinct from the post-return negative [5310,5350). Acquire independent source-frame centers and verified release and end labels for identity-switch and segmentation error measurement. Obtain usable per-video release and batter marks for turf4 before any end-to-end claim.
4. Repeat the synthetic suite and per-recording replays after each functional change. Check the 2402 NO-BALL, both legal controls, the 358 boundary, tracking provenance, batching and negative windows. Report the acceptance status of each phase separately. Advance to Phase 5 only after the intended guarantees have real-footage evidence.
