# ElderGuard — AI Elderly Fall Detection & Emergency Alert System

> ⚠️ **Experimental prototype — NOT a certified medical device.** It can miss
> falls and raise false alarms. Never use it as the only safety measure.

ESP32-CAM streams video over Wi-Fi → a Mac runs YOLO11n-Pose locally →
a temporal state machine detects falls → caregivers get a LINE message →
a bilingual (Thai/English) dashboard shows the live skeleton feed and incidents.

## What it detects

| Event | How | LINE message |
|---|---|---|
| **Fall** | fast transition from upright to lying, still lying after 3 s | 🚨 แจ้งเตือนเหตุฉุกเฉิน – ตรวจพบผู้สูงอายุอาจล้ม |
| **Possibly unconscious** | lying flat on the floor and motionless for 5 s (also after a slow collapse) | 🆘 อาจหมดสติ |
| **Help request** | both wrists held above the head for 2 s | 🙋 ขอความช่วยเหลือ |
| **Manual alarm** | dashboard emergency button | 🚨 มีการกดปุ่มแจ้งเหตุฉุกเฉิน |
| **Camera offline** | no frames for 60 s | camera offline notice |

Alerts can carry the incident photo (optional, see [docs/line_setup.md](docs/line_setup.md#incident-photos-optional)).
Each kind has its own duplicate-alert cooldown (120 s), which survives restarts.

```
Elderly person → ESP32-CAM → Wi-Fi → OpenCV → YOLO11n-Pose (MPS) → Fall state machine
              → SQLite incident → LINE Messaging API → Caregiver
                                → React dashboard (ack / resolve)
```

## Verification status

| Component | Status |
|---|---|
| Fall-detection state machine | ✅ unit-tested with synthetic skeletons (fall, recover, sit, lie down, bend, walk, multi-person, occlusion). One real false alarm (person close to the camera) fixed by cancelling when visibly sitting/bending |
| Help gesture (both hands up) | ✅ unit-tested; ✅ **real person on the Mac webcam** triggered two alerts with photo (2026-12-09), received on the user's phone |
| Unconscious (motionless lying) | ✅ unit-tested (slow collapse, fall then still, moving on the floor, lying in bed). ❌ **not yet tested with a real person** – the motion threshold may need tuning |
| Incident photo via LINE | ✅ real LINE API accepted image messages; public link checked to serve only the photo (dashboard/API return 404) |
| YOLO11n-Pose inference | ✅ tested on a sample photo; MPS ≈ 10 ms/frame on Apple Silicon (M5), CPU ≈ 21 ms |
| Backend API + SQLite | ✅ tested (incidents, ack/resolve, cooldown, settings, secrets never returned) |
| LINE client | ✅ unit-tested against a **mock** server (retry, 4xx, 409, broadcast, invalid token). ✅ **real LINE API tested 2026-12-09**: token verify, test message, simulated fall alerts, camera-offline alert – receipt confirmed by the user on their phone. Duplicate suppression and cooldown after restart verified on the real backend |
| ESP32-CAM firmware | ✅ compiled and flashed to an AI Thinker board. ❌ Wi-Fi join via the WiFiManager portal not yet successful, so streaming from the real board is untested (tested with `scripts/fake_esp32cam.py`) |
| Webcam mode | ✅ tested with the Mac webcam (≈15 FPS on MPS). Start `./start.sh` from Terminal.app so macOS camera permission applies |
| Detection accuracy on real people falling | ❌ not validated — thresholds need tuning with real recordings |

## Project structure

```
firmware/esp32cam_stream/   Arduino firmware (MJPEG stream, preview page, auto-reconnect)
ai/                         pose estimator, tracker, features, fall state machine, simulator, drawing
backend/app/                FastAPI app, SQLite layer, camera reader, monitor loop, LINE, incidents
frontend/                   React 19 + Tailwind CSS 4 dashboard (Vite)
database/                   schema.sql (+ runtime elderguard.db, git-ignored)
tests/                      pytest suite
docs/                       firmware, fall-detection, LINE setup guides
scripts/                    model download, Node.js installer, LINE credential setup, ESP32 flashing
setup.sh / start.sh         one-time setup / launcher (start.command = double-click on macOS)
```

## Requirements

* macOS on Apple Silicon (Intel/Linux work on CPU)
* Python 3.10+ (tested with 3.15)
* Node.js 20+ — if missing, `setup.sh` installs a private copy into `.tools/`
* Optional: AI Thinker ESP32-CAM, LINE Official Account

## Quick start

```bash
./setup.sh        # venv, Python deps, YOLO weights, frontend build, tests
./start.sh        # http://127.0.0.1:8000
```

The default video source is the **Simulator** (synthetic skeletons, clearly
labelled), so the whole system can be tried without hardware:

1. Open the dashboard → **Simulate fall** (scenario `fall`).
2. After ~3 s of lying, the detector raises a **Fall alert** (red) and an
   incident flagged *Simulated* appears; a LINE message is attempted.
3. **Acknowledge** / **Resolve** it (confirmed fall or false alarm).

Other scenarios: `fall_recover`, `sit`, `lie_down`, `bend`, `walk`, `help`,
`collapse`, `multi`. `fall` alerts (then escalates to *unconscious* while still),
`collapse` raises *unconscious*, `help` raises a help request; the rest must not alert.

### Webcam test mode
Settings → Video source → *Mac webcam*. macOS grants camera access to the app
that starts the server, so start it yourself from **Terminal.app** (or
double-click `start.command` in Finder). If the camera stays offline, check
System Settings → Privacy & Security → Camera → Terminal.

### ESP32-CAM
Flash the firmware (see [docs/firmware.md](docs/firmware.md)), then Settings →
Video source → *ESP32-CAM*, enter its IP. The backend reads `http://<ip>:81/stream`.

### LINE
See [docs/line_setup.md](docs/line_setup.md). Enter credentials locally with
`./.venv/bin/python scripts/set_line_credentials.py` (hidden input) or the Settings
page, press **Check connection**, then **Test LINE**. Never commit `.env`.

### Development mode
```bash
./start.sh --dev   # API on :8000, hot-reload dashboard on http://localhost:5173
./.venv/bin/python -m pytest -q
```

## Configuration

* Secrets: `.env` only (`LINE_CHANNEL_ACCESS_TOKEN`, `LINE_TARGET_IDS`, `LINE_SEND_MODE`).
  They are never returned by the API; the dashboard only sees "configured" + last 4 chars.
* Everything else (camera, thresholds, notification preferences, privacy) is
  edited in **Settings** and stored in SQLite.

| Setting | Default | Meaning |
|---|---|---|
| Fall confirmation time | 3 s | horizontal posture must persist this long |
| AI confidence threshold | 0.45 | min person-detection score |
| Body angle threshold | 60° | torso angle that counts as horizontal |
| Vertical speed threshold | 0.6 body/s | minimum drop speed for a "rapid" transition |
| Alert cooldown | 120 s | suppress repeated alerts per location and event kind |
| Unconscious after | 5 s | motionless lying (on the floor) before the unconscious alert |
| Help gesture hold | 2 s | both hands above the head before a help request |
| Attach photo to LINE | off | send the incident photo through a temporary Cloudflare link |

See [docs/fall_detection.md](docs/fall_detection.md) for the algorithm.

## API (FastAPI, docs at `/docs`)

| Method | Path | |
|---|---|---|
| GET | `/api/status` | activity, level, confidence, persons, camera, AI fps/device, LINE, uptime |
| GET | `/api/stream.mjpg` | annotated MJPEG (skeleton + boxes) |
| GET | `/api/health` | health checks |
| GET | `/api/incidents` · `/api/incidents/{id}` | history |
| POST | `/api/incidents/{id}/acknowledge` · `/resolve` | caregiver actions |
| POST | `/api/alarm` | manual emergency alarm |
| POST | `/api/simulate/fall` | play a scenario (simulator) or inject a flagged test incident (real camera) |
| POST | `/api/line/test` | send a test LINE message |
| GET | `/api/line/verify` | check token, bot, friend status, quota (sends nothing) |
| POST | `/api/notifications/{id}/retry` | re-send a failed notification |
| GET | `/api/notifications` · `/api/logs` · `/api/stats/daily` | logs & stats |
| GET/PUT | `/api/settings` · PUT `/api/settings/line` | settings (LINE write-only) |

## Safety & privacy design

* All AI runs locally; live video never leaves the computer. No continuous recording.
* Only if *Attach photo to LINE* is on: the single incident photo is shared through a
  random, 24-hour link (Cloudflare quick tunnel) that serves nothing else.
* Optional *privacy mode* streams only the skeleton on a black background.
* Incident snapshots are **off** by default.
* Camera disconnection → automatic reconnect with back-off, dashboard turns gray,
  optional LINE "camera offline" alert after 60 s.
* Manual emergency button always works, even if the camera/AI is down.
* Simulated data is flagged in the DB, the video banner, the incident list and LINE messages.
* The server binds to `127.0.0.1` by default. To open it on your LAN set
  `HOST=0.0.0.0` in `.env` — there is no login, so **never expose it to the internet**.
