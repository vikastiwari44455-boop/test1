# AI-Based Real-Time Exercise Biomechanics & Telemetry Backend (Exhibition 2 — Multi-Exercise)

**Course:** DSN2098 / Project Exhibition-II (Review 1)  
**Supported Exercises:** `squat`, `push-up`, `lunge`, and `plank` (across Mode 1 Offline Pipeline, Mode 2 Live 4-Lane Engine, and Mode 3 REST API Server).

---

## 1. Supported Exercises & Biomechanical Rules

| Exercise | Primary Tracking Signal | Rep / Hold Logic | Form Rules & Penalties (100 pt baseline) |
| :--- | :--- | :--- | :--- |
| **`squat`** | Mean `knee_left` / `knee_right` angle | Causal FSM (`<= 130°` depth, `>= 35°` ROM) | Depth (`<=100°` full, `100–130°` `-10`, `>130°` `-20`), Back Lean (`spine < 120°` `-15`), L/R Knee Symmetry (`>15°` `-10`) |
| **`push-up`** | Mean `elbow_left` / `elbow_right` angle | Causal FSM (`<= 115°` elbow bend, `>= 35°` ROM) | Elbow Depth (`<=90°` full, `90–115°` `-10`, `>115°` `-20`), Body-Line Hip Alignment (`hip < 145°` `-15`), L/R Elbow Symmetry (`>15°` `-10`) |
| **`lunge`** | Lead knee `min(knee_left, knee_right)` | Causal FSM (`<= 130°` front knee, `>= 35°` ROM) | Lead-Knee Depth (`<=100°` full, `100–130°` `-10`, `>130°` `-20`), Torso Uprightness (`spine < 135°` `-15`) |
| **`plank`** | Horizontal body line (`hip >= 140°`, `spine <= 125°`) | Isometric Hold Timer (scored every `5.0 s`) | Hip Alignment (`>=165°` clean, `150–165°` `-10`, `<150°` `-20` mid-hold alert) |

---

## 2. Architecture Overview (4-Lane Asynchronous Backend)

| Lane | Module(s) | Responsibility |
| :--- | :--- | :--- |
| **Lane 1** | `src/live/camera.py`, `src/live/subject_lock.py` | DirectShow (`MJPG`, `1280x720`) frame capture + **YOLO11n** crowd-immune primary subject lock (IoU + centroid tracking, automatic OpenCV HOG fallback). |
| **Lane 2** | `src/live/pose_processor.py`, `src/live/biomechanics_3d.py` | MediaPipe Tasks `PoseLandmarker` 2D + 3D metric world coordinates (`pose_world_landmarks`), **Velocity Loss ($VL\%$)**, **Bilateral Symmetry Index ($BSI\%$)**, and **2-Link Inverse-Dynamics Joint Torques** (knee/hip for squat & lunge; elbow/shoulder for push-up & plank). |
| **Lane 3** | `src/live/rppg_pos.py` | Forehead skin ROI extraction + **Plane-Orthogonal-to-Skin (POS)** RGB chrominance projection, zero-phase Butterworth bandpass (`0.75–3.0 Hz`), and FFT **Heart Rate (BPM) & SNR** telemetry. |
| **Lane 4** | `src/live/coach.py`, `rep_counter.py`, `form_analyzer.py`, `voice.py`, `telemetry_bus.py` | Multi-exercise FSM / isometric hold tracker, mid-rep & per-rep biomechanical rules, non-blocking Windows SAPI TTS failover, and atomic JSON / HTTP telemetry publishing. |

---

## 3. Running Commands

### Mode 1: Offline Video Analysis (`pipeline.py`)
```bash
cd src
python pipeline.py --session-id session02 --side ../data/raw/session01_side.mp4 --exercise squat --data-dir ../data
python pipeline.py --session-id session03 --side <pushup_video.mp4> --exercise push-up --data-dir ../data
python pipeline.py --session-id session04 --side <lunge_video.mp4> --exercise lunge --data-dir ../data
python pipeline.py --session-id session05 --side <plank_video.mp4> --exercise plank --data-dir ../data
```

### Mode 2: Live 4-Lane Coach (`live_coach.py`)
```bash
cd src
python live_coach.py --camera 1 --exercise squat
python live_coach.py --camera 1 --exercise push-up
python live_coach.py --camera 1 --exercise lunge
python live_coach.py --camera 1 --exercise plank
```

### Mode 3: Pure Backend HTTP/JSON REST Server (`backend_server.py`)
```bash
cd src
python backend_server.py --host 127.0.0.1 --port 8000
```
Start any exercise over HTTP via `POST /coach/start` with `{"camera": 1, "exercise": "push-up", "body_mass_kg": 70, "body_height_m": 1.75}`.
