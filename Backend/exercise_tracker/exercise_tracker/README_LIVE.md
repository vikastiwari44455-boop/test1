# Live Coach Mode (added on top of the offline pipeline)

Two modes now exist side by side. **Nothing in the offline pipeline was modified**
(`preprocessing.py`, `pose_estimation.py`, `rep_counting.py`, `form_analysis.py`, `pipeline.py` are byte-identical to the original).

| Mode | Command |
|---|---|
| 1. Analysis (recorded video) | `cd src && python pipeline.py --session-id session02 --side ... --exercise squat --data-dir ../data` |
| 2. Live Coach (webcam) | `cd src && python live_coach.py` |

```bash
pip install -r requirements.txt
cd src
python live_coach.py                          # webcam 0, FULLSCREEN, voice on
python live_coach.py --list-cameras           # which camera numbers work (and their resolution)
python live_coach.py --voice-test             # check speakers / voice engine, then exit
python live_coach.py --windowed               # not fullscreen
python live_coach.py --camera 1 --no-voice
python live_coach.py --source ../data/raw/session01_side.mp4 --headless --no-voice   # replay a file through the LIVE pipeline
python ../tests/test_live.py                  # 31 tests
```
Setup tip: single camera, side-on, whole body in frame (head to feet), stand still ~1 s so the counter arms (phase leaves `WAITING`).

## Architecture
```
FrameSource(thread, latest frame) -> LivePoseProcessor -> LiveCoach.step(ts, angles)
   LiveRepCounter (FSM) -> LiveFormAnalyzer -> FeedbackEvents -> FeedbackManager -> VoiceFeedbackManager (own thread)
                                  \-> SuggestionEngine (rolling last-N reps, optional LLM) --^
   HUD (OpenCV) + LiveSession (in memory) -> saved once, at exit, as sessionNN_feedback.json
```
| New file (`src/live/`) | Role | Reuses from offline code |
|---|---|---|
| `pose_processor.py` | per-frame landmarks + angles + raw hip/knee/ankle pixel coords + visibility | `compute_angles`, `_draw_skeleton`, `LM`, model file |
| `rep_counter.py` | stateful FSM `WAITING→UP→DESCENDING→BOTTOM→ASCENDING→UP` | constants: 7-frame smoothing, 20° prominence, 0.6 s min rep |
| `form_analyzer.py` | back lean mid-rep; depth + symmetry at the bottom; per-rep score | `_check_squat_depth/_back_angle/_knee_symmetry` + all thresholds |
| `events.py` | `FeedbackEvent` (type/code/message/priority/timestamp) | |
| `feedback_manager.py` | priority + cooldown + one-voice-at-a-time; only caller of voice | |
| `voice.py` | async TTS (queue + worker thread; pyttsx3 → espeak/say → console) | |
| `suggestion_engine.py` | trend-based coaching (separate from faults) + optional LLM hook | |
| `session_state.py`, `coach.py`, `camera.py`, `hud.py` | state, wiring, capture, display | |

**Faults vs suggestions are separate:** faults (`BACK_LEAN`, `SHALLOW_SQUAT`, `ASYMMETRY`, `TOO_FAST`) come from `LiveFormAnalyzer`; suggestions (`IMPROVE_DEPTH`, `DEPTH_IMPROVING`, `CONTROL_DESCENT`, `SYMMETRY_IMPROVING`, `CONSISTENT`, `TAKE_REST`) come from `SuggestionEngine`. Suggestions are held back until ≥4 s after the last spoken fault.

## What was actually verified
- Replaying the recorded `session01` side angles frame-by-frame through the live coach: **5 reps, scores 90/100/100/100/100 = 98.0 average — identical to the offline result.**
- Running `live_coach.py --source session01_side.mp4 --headless` end-to-end through real MediaPipe: 5 reps, 98.0, **~15 ms/frame** on the build machine (CPU).
- 18 automated tests (`tests/test_live.py`): clean reps counted; pure noise = 0 reps; noisy reps not double-counted; tiny dips and 0.4 s twitches rejected; no phantom rep when starting mid-squat; 300 frames of the same fault → 2 spoken (cooldown); priority arbitration; non-blocking voice; suggestion rules; symmetry suppressed when far leg unreliable.

## NOT verified (be upfront in your report)
- **Never run with a physical webcam, window, or speaker** (build environment has none). Camera capture, `imshow` window, and actual audio output are untested; the HUD was only rendered to an image.
- `pyttsx3` was not installed in the build environment; the voice thread/queue logic is tested with an injected speak function.
- `--llm` (Anthropic API) is untested (no network). It is optional and off by default.
- Only one real person/camera angle (the stock side-view video) was available. Thresholds (cooldowns, `BACK_LEAN_FRAMES`, `TOO_FAST_REP_SEC`, FSM tolerances) are starting values **to be tuned with your own webcam footage**.

## Honest behaviour notes
- **Depth/symmetry feedback is about the rep that is just finishing** (known only at the bottom), not the one in progress. Back lean is the only truly mid-rep correction.
- Live and offline rep counts can differ on some clips: live has no "clip boundary" fallback (that would create a phantom rep at start), and needs ~1 s standing to arm.
- Continuous ultra-fast bouncing (no return to standing) can merge into one rep — an undercount, never an overcount.
- Single camera, 2D image-plane angles only. No 3D reconstruction, no clinical/lab-grade biomechanics claims. Squat only (same scope as offline form rules; other exercises fail fast with a clear error).
- Live mode does not run the front-view check. Raw landmark coordinates are now exposed by `PoseFrame.landmarks_px` for building a real knee-valgus check later.
- Known pre-existing offline issue (untouched): `_front_view_valgus_check` never runs because `standing_ratio` is hardcoded `None`.
- Live sessions are saved with the same schema as offline feedback JSON (plus `"mode": "live"`), so the trend comparison works across both modes.

## Tuning knobs
`FeedbackManager(code_cooldown=8, global_gap=2, suggestion_cooldown=20, suggestion_quiet=4)` · `form_analyzer.BACK_LEAN_FRAMES / TOO_FAST_REP_SEC` · `LiveRepCounter(...)` · `SuggestionEngine(window, llm_every)`.

---
## v2 changes (from first real-world test)

| # | Problem you reported | Cause | Fix |
|---|---|---|---|
| 1 | Window only used part of the screen | video shown at its native size | Starts **fullscreen**; image letterboxed to any window size; panel drawn at screen resolution. Keys: `f` toggle fullscreen, `--windowed` to start windowed |
| 2 | Voice spoke once, then never again | reusing one `pyttsx3` engine is a known Windows bug (silent after first phrase) | New voice layer: Windows SAPI (pywin32) -> PowerShell -> pyttsx3 (fresh engine each time) with **automatic failover**; newest phrase wins if the queue is full; every phrase also printed as `[voice:...]`. `python live_coach.py --voice-test` |
| 3 | Wanted feedback after every rep | only faults were spoken | **One verdict per rep** ("Rep 3. Go a little deeper next rep." / "Rep 4. Better depth!" / "Rep 5. Nailed it."). Trend suggestions are spoken between reps. Last-rep panel + score history on screen |
| 4 | Very laggy on external camera | (a) many external/virtual cams default to a huge raw format at a few FPS; (b) pose + drawing shared one loop | DirectShow + MJPG + 1280x720 requested; capture, pose/coaching and display now run in **3 threads** (display never waits for the model; latest frame wins, no queue); pose runs on a 480 px copy. Flags: `--width --height --fps --backend --infer-height`; `--list-cameras` |
| 5 | Info bar not friendly | small raw text | Big rep counter, coloured phase pill, score bar, plain-language status (Full depth / Straight / Balanced / In frame), "Get in position" guide, bottom coaching banner, `a` shows raw angles |
| 6 | Small knee bend counted as a rep (and 18 phantom reps at the desk) | counter only needed a 20 deg dip; MediaPipe invents legs that are out of frame | A rep must bend >= 35 deg **and** reach <= 130 deg knee angle (`--count-angle`, lower = deeper). Attempts that fall short say "Not counted...". Legs must be confidently visible, **inside the frame**, ankle below knee, or they are ignored; leaving the frame disarms the counter |

### Honest notes for v2
- Verified here: 31 tests; real-MediaPipe replay of session01 (5 reps, 98.0) in both the sequential and the **threaded webcam code path**; screenshots of the new display at 1920x1080.
- **NOT verified (no webcam / Windows / speakers in the build environment):** the SAPI and PowerShell voice backends, DirectShow/MJPG camera opening on your hardware, and real camera FPS. `--voice-test` and `--list-cameras` exist so you can check these in 30 seconds.
- The skeleton is drawn from the newest *finished* analysis, so it can trail the video by one analysis step (~tens of ms) -- the price of smooth video.
- `--count-angle 130` is a starting value. Tune it on your own footage (e.g. 120 for stricter, 140 for more forgiving).
