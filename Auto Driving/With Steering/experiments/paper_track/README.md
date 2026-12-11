# Auto Driving (steering-servo robot)

This folder preserves the post-steering-linkage autonomous-driving work from
the local `Steering robot test` workspace as of 2026-10-14. It is a **PC
snapshot**, not an automatically deployed Raspberry Pi image. Read
[`HANDOFF.md`](HANDOFF.md) before changing the controller or testing hardware.

## 흰 종이 트랙과 검은 차선

이 차량은 흰 종이 위의 검은 차선을 따라갑니다. 카메라에는 종이 바깥의 바닥과 이음새도 함께 보이므로, 검은 선을 찾은 다음 그 선이 종이 안쪽에 있는지 확인합니다.

1. **흰 노면을 찾습니다.** 영상 높이의 12~92% 구간에서 Lab 색공간의 밝기와 색 성분으로 밝고 중성색에 가까운 영역을 고릅니다. 화면 중앙과 차량 바로 앞의 흰 노면 비율을 따로 계산해 트랙 끝을 확인합니다.
2. **검은 차선과 종이 끝을 구별합니다.** 회색조 영상에서 주변보다 어두운 부분을 찾고 작은 잡음을 제거합니다. 검은 선 후보 양옆에 흰 노면이 있는지 검사하고, 종이 외곽선은 흰 노면 마스크에서 따로 추출합니다.
3. **경로를 따라 조향합니다.** 제어기는 차선의 위치 오차와 방향을 앞바퀴 서보 조향에 반영합니다. 영상이 오래됐거나 차선을 놓치면 정지합니다. [영상 분석 코드](road_vision.py) · [주행 제어 코드](road_drive_web.py)

### 실물 시험에서 확인한 범위

감독하에 진행한 짧은 시험에서 차량이 커브에 진입하고 트랙 일부를 따라갔습니다. 한쪽 선만 보여 판단이 불확실하거나 차량 앞의 흰 노면 비율이 낮아 정지한 사례도 있습니다. 종이 이음새, 옅은 회색 표시, 낮은 카메라 각도와 진동이 오검출 요인으로 기록됐습니다. 실물 연속 한 바퀴 완주는 확인되지 않았습니다. [시험 기록](HANDOFF.md#evidence-and-limitations) · [회귀 시험용 트랙 사진](test_fixtures/)

### 검정색 트랙으로 전환하면서 바뀐 점

흰색 트랙에서는 **검은 선 양옆에 흰 종이가 보이는지**가 내부 차선을 판별하는 단서였습니다. 이후 검정색 트랙에서는 **노란 경계로 검은 노면을 구획하고 그 안의 흰 점선 중심들을 연결**해 경로를 만듭니다. 트랙이 바뀌면서 노면 색과 함께 경로 계산에 사용하는 표시도 달라졌습니다. [검정색 트랙 설명](../../README.md)

## Project boundaries

- This robot uses two DC motor channels and a separate steering servo. Its
  GPIO mapping is defined in `road_drive_web.py`; do not assume it matches
  `Lee/motor_module.py`, `Driving test`, or `Dataset Project`.
- The camera/OpenCV/P-controller is the live autonomous-driving path.
  Manual-driving datasets and imitation models are experimental analysis
  material; `road_drive_web.py` does **not** load an imitation model.
- `--gesture` adds a display-only recognition tab. It does not command motors.
  The KNN artifact is not copied here; see `Lee/gesture/` for the separately
  maintained gesture model and its provenance.
- No uninterrupted autonomous lap has been established by the saved tests.
  Short physical trials reached curves but also stopped on uncertain vision,
  low road coverage, or course features. Do not describe this as validated
  full-course autonomous driving.

## Code map

| Area | Files | Purpose |
| --- | --- | --- |
| Runtime | `road_drive_web.py`, `road_camera_web.py`, `road_vision.py`, `camera_test.py` | Bounded motor/servo control, Flask UI, road detection, CSI camera. |
| Optional gesture UI | `gesture_recognition_module.py`, `hand_utils.py` | Show MediaPipe + KNN result when `--gesture` is enabled; requires an external model file. |
| Manual-data analysis | `collect_manual_raw.py`, `extract_manual_demo.py`, `build_manual_dataset.py`, `build_raw_session_dataset.py`, `imitation_features.py`, `imitation_runtime.py`, `train_manual_model.py` | Collect, derive, and evaluate manual-control examples; not live motor control. |
| Offline diagnostics | `analyze_label_alignment.py`, `evaluate_hybrid_control.py`, `extract_overhead_path.py`, `replay_road_vision.py`, `replay_trial_models.py`, `shadow_manual_model.py`, `study_curve_heading.py` | Compare predictions and inspect recorded trials without changing the Pi controller. |
| Test support | `overhead_guard.py`, `record_overhead_trial.py`, `capture_boundary_view.py`, `hardware_test.py` | Observed trials, data capture, and explicitly invoked hardware checks. |
| Verification | `test_*.py`, `test_fixtures/*.jpg` | PC-side regression tests and small track-image fixtures. |

## Running and testing

On a Raspberry Pi with the known steering-servo wiring, CSI camera, system
`rpicam-vid` or `libcamera-vid`, and a Python environment with NumPy, OpenCV,
Flask, Werkzeug, and GPIO Zero:

```bash
cd 'Auto Driving'
python road_drive_web.py --forward-speed 0.22 --run-seconds 5
```

The UI is at `http://<pi-ip>:5001/`. Starting the server does not itself
start a drive; a user action is required. The 5-second example is a bounded
test, not a recommended unattended run. Use `--collection-only` for manual
control/recording with autonomous start disabled. Optional `--gesture`
requires MediaPipe and `/home/pi/gesture_knn_model.npz`; its output is
display-only. Do not run two programs against the same CSI camera or GPIO.

For PC-only verification, install NumPy, OpenCV, Flask, and Werkzeug, then:

```bash
python -m unittest discover -s . -p 'test_*.py'
```

The tests mock GPIO or use saved images; a passing suite is **not** a
physical-driving safety certification. `hardware_test.py` is a separate
explicit hardware tool and must not be part of unattended automation.

## Data and publishing

The two small `manual_demo_20261011*.csv` files are extracted observations,
not synchronized motor-command ground truth. Raw camera frames, videos,
session datasets, trained imitation-model artifacts, browser profiles, and
presentation exports are deliberately excluded. The original local
`Steering robot test/manual_dataset/` remains on the PC. Rebuilding a
particular analysis result requires its separately retained source session.
Do not commit raw recordings or credentials without a team review.
