# Underwater Marine Object Detection & Analysis System

**English** | [简体中文](README.zh-CN.md)

A web platform for detecting and analysing marine organisms in underwater imagery. Upload images or
video → run inference → draw bounding boxes with confidence → collect detection and tracking
statistics → save records → render charts.

- **Backend**: FastAPI + SQLite
- **Frontend**: vanilla HTML / CSS / JavaScript + Chart.js — no build step, works offline
- **Video**: frame-by-frame inference streamed to the browser over WebSocket
- **Model**: any Ultralytics-compatible YOLO detection weight; **this repository ships no weights**

> Per-image class distribution is taken from each source image's most recent successful detection.
> A video reports a *unique-object* count when tracking is complete, and a *cumulative detection
> count* when it is not.

---

## Screenshots

> Captured from the system running locally (CPU inference, developer's own weights). The repository
> does **not** include weights — see [Training your own weights](#training-your-own-weights).

### Batch image detection

Drop in several images at once; every result card is annotated with boxes and confidence. The top row
summarises image count, total objects, success/failure and elapsed time, and boxes can be filtered by
class in real time (display only — saved data is untouched).

![Batch image detection](docs/screenshots/01_batch_detection.png)

### Video detection and tracking

Each frame is inferred and streamed with live boxes. ByteTrack keeps identities across frames, so the
panel shows the current frame's object count, the cumulative unique-object count, throughput and the
single-frame peak. The confidence threshold can be dragged while running, and the annotated video can
be exported as MP4 when the run finishes.

![Video detection and tracking](docs/screenshots/03_video_tracking.png)

### Statistics

Overview cards, trend bars and lines, a multi-line chart of detections per class over time, a
24-hour activity histogram, and class-share pie and doughnut charts — switchable between daily and
weekly granularity.

![Statistics](docs/screenshots/05_stats_enhanced.png)

### Ecological diversity dashboard

Shannon, Simpson, Pielou and Margalef indices computed from detected classes and box counts, with a
Pareto chart of class abundance and a diversity trend line.

![Ecological diversity](docs/screenshots/09_ecology_panel.png)

### System status and operations

Service and runtime metrics, disk and storage water level, the video task centre, and six disk
governance actions including orphan cleanup, duplicate cleanup and trash restore.

![System status](docs/screenshots/07_system_panel.png)

---

## Measured performance (CPU inference)

| Scenario | Measured |
| --- | --- |
| Model load | 8.0 s (warmed up in the background; the page is not blocked) |
| Single image, 720×405 | 33–47 ms |
| Single large image | ≈150 ms |
| Video 1920×1080 (scaled to 960, `frame_skip=2`) | 151 frames in 19.9 s ≈ 7.6 FPS, 146 frames pushed live |
| Video statistics (tracking de-duplicated) | **5 unique objects** (80-frame sample: 92 raw boxes → 5 after de-duplication) |
| Video statistics (legacy, per-frame) | Peak 4 per frame, 2.1 per frame on average — inflated by the same object counted across frames |
| Result video export | 120 frames 720×404 source → 569 KB MP4 (60 annotated frames @5fps, same duration as the source) |

Measured on the developer's machine with the developer's own weights. Numbers are reference values,
not guarantees — everything runs on CPU by default and uses CUDA automatically when available.

---

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Windows 10 / 11 (Linux and macOS work too) |
| Python | 3.9 – 3.13 (3.11 recommended; tested on 3.13.15) |
| GPU | Not required — CPU inference by default, CUDA used automatically when present |
| Disk | ~4 GB (PyTorch CPU build is ~2 GB) |
| Browser | Any modern Chromium/Firefox browser |

## Installation

### 1. Create and activate a virtual environment

```bat
python -m venv .venv
.venv\Scripts\activate
```

> The launcher locates code and assets relative to the project directory. After cloning, create the
> virtual environment as shown; if you move the project later, recreate `.venv` in the new location.

### 2. Install PyTorch (CPU build)

```bat
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

> Without an NVIDIA GPU you must use the CPU index above, otherwise pip pulls the 2 GB+ CUDA build.
> `torch` should still come from the official index; other packages can come from any PyPI mirror.

### 3. Install the remaining dependencies

```bat
pip install -r requirements.txt
```

### 4. Add model weights

This repository contains **no `.pt` weights**. Put your own weight file into `models/`
(e.g. `models/best.pt`), or point `model_path` in `config.yaml` at a path relative to the project
root. The application scans `models/` and uses the first `.pt` file it finds.
See [`models/README.md`](models/README.md) for details.

> No weights yet? See [Training your own weights](#training-your-own-weights).

## Running

**Option A — double-click `start.bat`.** It prefers the project's `.venv`, checks dependencies, starts
the server and opens **http://127.0.0.1:8000**.

**Option B — command line.**

```bat
:: existing virtual environment (recommended; dependencies already installed)
.venv\Scripts\python.exe run.py

:: or with your own interpreter
python run.py
```

Common flags:

```bat
python run.py --port 8080        :: next free port is used automatically if busy
python run.py --host 0.0.0.0     :: rejected by this release (administration API has no auth)
python run.py --reload           :: development mode, restart on code changes
```

The server binds to localhost only: the administration API has no accounts, so do not expose the port
to a LAN or to the internet, and do not put it behind an unconfigured reverse proxy.

---

## Pages and features

| Page | URL | What it does |
| --- | --- | --- |
| Home | `/` | System overview, model information, recent records |
| Image detection | `/detect_image.html` | Batch upload (multi-select or drag & drop), grid of annotated cards, per-class box filtering, click a card for a large view and per-object details |
| Video detection | `/detect_video.html` | Upload, offline analysis with live preview, pause/resume, live threshold and class filters, H.264 MP4 export |
| Records | `/records.html` | History table with result thumbnails, in-page playback of the result video, class and per-frame charts, export pre-flight, 2–4 record comparison, batch PDF reports and label export |
| Gallery | `/gallery.html` | Browse historical detection targets by class, source type, minimum confidence and filename; jump back to the source record |
| Statistics | `/stats.html` | Overview cards, bar/line charts, per-class trends, 24-hour distribution, pie/doughnut charts, diversity dashboard |
| System | `/system.html` | Runtime metrics, disk water level, task centre, six disk governance actions, trash restore, audit log |
| API docs | `/api_docs.html` | API reference read live from `/openapi.json`, grouped by tag, with copyable cURL examples |

All pages support light and dark themes (saved per browser). When the assistant is enabled, the whale
icon opens a chat panel that can be dragged around.

### Image queue and background video

- Images are processed one at a time from a queue, with waiting / uploading / inferring / success /
  failure / cancelled states.
- Pending images can be cancelled individually or all at once; the image currently in flight finishes
  and is saved.
- "Retry failed only" reuses the same threshold and survey site; successful images are not resubmitted.
- An uploaded video keeps processing in the background: switching pages, refreshing or closing the
  preview does not stop it, and returning to the page restores the last task.
- Several pages share one video task — pause, resume, threshold changes and stop stay in sync; the
  preview reconnects automatically when the socket drops.
- Video concurrency is not supported by design (see
  [why concurrent video runs are rejected](#why-concurrent-video-runs-are-rejected)).

### Typical workflows

**Batch image detection** — add and enable a survey station on the survey map → open *Image detection*
and pick that station → choose one or more images (20 by default) → adjust the confidence threshold →
*Start* → results appear as annotated cards with a summary bar → click any card for the large view and
per-object details.

**Video detection** — open *Video detection* → upload a video → drag the confidence slider
(0.05–0.95) → *Start*. Frames stream with boxes and the counters update live (current frame, cumulative
unique objects, per-class counts, FPS, playback time, single-frame peak). When the run finishes, download
the annotated MP4.

While a video is running you can pause (frames stop, position kept), resume, move the threshold slider
(applies to following frames) or click a class chip to hide/show its boxes (display only). Stopping a
run discards the record and releases the tracker.

**Reviewing history** — *Records* shows thumbnails, filters by type / filename / date and opens a
detail view with the result image, the exported video, class distribution and per-frame charts.
Selecting 2–4 records opens a side-by-side comparison (counts, counting mode, MaxN, confidence
distribution, threshold sensitivity) that can be exported as CSV. Selected image records can be turned
into a multi-page PDF report (50 images per request) or exported as CSV / COCO / YOLO labels; video
records are excluded from label export because their detail spans frames.

---

## Configuration

Everything lives in `config.py` plus an optional `config.yaml` at the project root — no hard-coded
paths or thresholds. Priority: **environment variables > `config.yaml` > defaults**.

Copy `config.example.yaml` to `config.yaml` to override:

| Key | Default | Meaning |
| --- | --- | --- |
| `model_path` | first `.pt` in `models/` | Weight file path |
| `conf_threshold` | 0.25 | Confidence threshold |
| `iou_threshold` | 0.45 | NMS IoU threshold |
| `imgsz` | 640 | Model input size |
| `device` | auto | `auto` / `cpu` / `cuda` / `0` |
| `frame_skip` | 2 | Detect every Nth frame (the main CPU speed lever) |
| `video_max_side` | 960 | Longest side a video frame is scaled to |
| `jpeg_quality` | 70 | Quality of streamed WebSocket frames |
| `push_fps_limit` | 20 | Cap on pushed frames per second (0 = unlimited) |
| `max_upload_mb` | 300 | Maximum upload size |
| `max_batch_images` | 20 | Maximum images per batch |
| `tracker` | `bytetrack.yaml` | Tracker configuration (`bytetrack.yaml` / `botsort.yaml`) |
| `track_enabled` | `true` | Track objects in video; turn off to fall back to per-frame counting |
| `save_result_video` | `true` | Export the annotated MP4 alongside the run (costs CPU and disk) |
| `class_name_map` | `{}` | Optional display-name mapping for classes |

### Resource governance

Four safeguards keep disk and memory from growing without bound during long runs:

| Key | Default | Meaning |
| --- | --- | --- |
| `max_active_video_tasks` | 3 | Resident video tasks; the least recently started one is evicted beyond this |
| `video_task_ttl_sec` | 600 | Seconds a video task may live without a WebSocket (minimum 30 s) |
| `auto_cleanup` | `true` | Run retention cleanup once at startup |
| `file_retention_days` | 365 | Retention window (`0` keeps everything) |
| `dedupe_upload` | `true` | De-duplicate uploads by SHA-256 of the file content |

### Why concurrent video runs are rejected

ByteTrack's track state lives on the shared model instance. Two videos running at once let the second
reset the first one's track IDs, which silently inflates the "unique object" count and is invisible on
the page. The engine therefore holds an exclusive slot and rejects a second run with an explicit
message instead of failing quietly:

```json
{"success": false, "code": "TRACK_BUSY",
 "message": "A video detection task is already running. ...wait for it to finish before starting another."}
```

### Class display names

Class names are always read from the model itself (`model.names`); nothing about the classes is
hard-coded. To change how they are displayed, map them in `config.yaml` (values may be in any
language, English or otherwise):

```yaml
class_name_map:
  hd: sea urchin
  hx: starfish
  hs: sea cucumber
  sb: scallop
  other: other
```

Leave it out to show the model's own names. Environment variable equivalents exist for the main keys:
`MODEL_PATH`, `CONF_THRESHOLD`, `IMGSZ`, `DEVICE`, `FRAME_SKIP`, `PORT`.

---

## Training your own weights

This repository publishes the application, frontend assets and documentation — **no model weights**.
Detection runs on your own model. A minimal, working path:

**1. Install the training dependencies** (separate from the inference environment is fine)

```bat
pip install ultralytics
```

**2. Prepare a YOLO-format dataset**

Layout: `images/train`, `images/val`, `labels/train`, `labels/val`, plus a `data.yaml`:

```yaml
path: datasets/underwater      # dataset root
train: images/train
val: images/val
names:
  0: hd        # class names come from your own annotations
  1: hx
  2: hs
  3: sb
  4: other
```

**3. Train**

```bat
:: 100 epochs; replace the model name with your own pretrained weights;
:: tune epochs / imgsz / batch to your GPU and schedule
yolo detect train model=<your-pretrained-weights>.pt data=datasets/underwater/data.yaml epochs=100 imgsz=640 batch=16
```

> Any Ultralytics-compatible pretrained YOLO detection weight works. If you leave `model=` out, most
> versions download a generic small model whose classes have nothing to do with marine life — do not
> reuse it as-is.

**4. Copy the best weight into the project**

```bat
copy runs\detect\train\weights\best.pt models\best.pt
```

**5. Check it**

Start the application; the home page's model panel shows the weight actually loaded and its class
names. If the names are abbreviations, map them with `class_name_map` (previous section).

> CPU training is very slow — use an NVIDIA GPU or a cloud GPU. To evaluate the application itself,
> any public underwater detection weight can be dropped into `models/` as well.

---

## Project structure

```
underwater-detection/
├── config.py                 # central configuration (paths, thresholds, server options)
├── config.example.yaml       # configuration override template
├── run.py                    # entry point
├── start.bat                 # one-click start for Windows
├── requirements.txt
├── models/                   # put your own weights here (repository ships instructions only)
├── data/                     # runtime data, created automatically
│   ├── uploads/              # uploaded images and videos
│   ├── results/              # annotated result images
│   └── app.db                # SQLite database
├── app/
│   ├── main.py               # FastAPI app, exception handlers, static mounts
│   ├── api/                  # detect / records / stats / model / system
│   ├── core/                 # yolo_engine, detection_service, video_task, storage,
│   │                         # cleaner, sysinfo, ecology, report
│   ├── db/                   # connection, DAO, schema
│   └── utils/                # files, images, exceptions, responses
└── web/
    ├── index.html detect_image.html detect_video.html records.html
    ├── gallery.html stats.html system.html api_docs.html
    ├── css/style.css
    ├── js/*.js
    └── vendor/chart.js       # Chart.js bundled locally, offline capable
```

Database tables: `detections`, `detection_items`, `detection_class_stats`, `video_frame_stats`.

---

## HTTP API (summary)

The complete, always-current list is served at `/openapi.json` and rendered by `/api_docs.html`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Health check plus storage usage, resident tasks and tracking-slot state |
| GET | `/api/model/info` | Model information and class list |
| POST | `/api/model/reload` | Reload the model |
| GET / PUT | `/api/config` | Read / update runtime configuration |
| POST | `/api/detect/image` | Single-image detection (`file`, `site_id`, optional `conf`) |
| POST | `/api/detect/images` | Batch image detection (repeated `files`) |
| POST | `/api/detect/video` | Upload a video, returns a `task_id` |
| POST | `/api/detect/video/{task_id}/control` | Pause / resume / change threshold while running |
| WS | `/ws/video/{task_id}` | Live annotated frames and progress |
| GET | `/api/records` | Paginated history (type / keyword / date filters) |
| GET / DELETE | `/api/records/{id}` | Record detail (items, class stats, frame stats) / delete |
| POST | `/api/report/images` | Multi-page PDF report for a batch of image records |
| POST | `/api/report/export` | Export labels as CSV / COCO / YOLO (image records only) |
| GET | `/api/report/preflight/{id}` | Read-only export pre-check |
| GET | `/api/report/repro/{id}` | Reproducible experiment bundle (zip with manifest and hashes) |
| POST | `/api/compare` | Compare 2–4 records side by side |
| GET | `/api/stats/overview` · `/trend` · `/class-trend` · `/hourly` · `/classes` | Statistics endpoints |
| GET | `/api/stats/ecology` · `/ecology-trend` | Diversity indices and their trend |
| GET | `/api/stats/sites` · `/today` · `/confidence` | Per-station aggregation, today's summary, confidence histogram |
| GET/POST/PUT/DELETE | `/api/stations` … | Survey stations bound to the survey map |
| GET | `/api/system/status` · `/audit-log` · `/trash` | Operations panel data sources |
| POST | `/api/system/cleanup` · `/orphans/cleanup` · `/duplicates/cleanup` · `/tmp/cleanup` · `/checkpoint` · `/stale-tasks/reap` · `/trash/restore` · `/trash/purge` | Disk governance actions (all destructive ones support a dry run) |
| GET / POST | `/api/chat/status` · `/api/chat/stream` | Optional assistant bridge (SSE) |

---

## Resource governance and disk maintenance

Long-running deployments get four leak protections, all verified in practice:

| Mechanism | Problem it solves | Trigger |
| --- | --- | --- |
| Exclusive tracking slot | Concurrent videos mix up `track_id`s and silently skew unique counts | Engine rejects the second task with `TRACK_BUSY` |
| Zombie task reaping | Upload a video, close the page, task and files leak forever | TTL and resident-task caps |
| WAL checkpoint | `app.db-wal` only grows (observed at 3.4 MB against a 4 KB main DB) | Automatic while running, plus at startup and shutdown |
| Upload de-duplication | The same image re-uploaded creates full copies | SHA-256 based reuse |
| Reference counting + trash | Deleting a record would either leak disk or break a shared file | References checked before deletion; files go to trash first |

Disk governance from `/system.html` (all destructive actions are confirmed first, and file-touching
actions are refused while a video task is running):

| Action | Effect | Safety |
| --- | --- | --- |
| Orphan file cleanup | Deletes files no record references | Dry run available; recoverable from trash |
| Duplicate cleanup | Removes duplicated copies | Dry run available; referenced files never deleted |
| Temp residue cleanup | Removes `.tmp_` uploads and 0-byte leftovers | Skips referenced files |
| Expired record cleanup | Deletes records past the retention window | Dry run available |
| Database WAL merge | Merges and truncates the WAL | Read-only merge |
| Trash purge / restore | Empties trash or restores individual files | Purge-all needs explicit confirmation |

Manual cleanup from the command line:

```bat
:: dry run first
curl -X POST "http://127.0.0.1:8000/api/system/cleanup?dry_run=true"
:: then for real
curl -X POST "http://127.0.0.1:8000/api/system/cleanup"
```

Files and records are deleted in the same operation, so record details never end up with 404 images.

## PDF reports

Pick image records and press *Download report (PDF)* in the result area: one page of batch summary
(counts, average confidence, model, threshold, device), one page per image (annotated result, class
statistics, analysis, detection details) and a final summary page. The PDF is generated in memory on
demand (`io.BytesIO`) and streamed to the browser — nothing is written to disk, nothing is cached.
Chinese text needs a Chinese system font (Microsoft YaHei / SimHei / DengXian / SimSun), otherwise the
report falls back to Helvetica and renders boxes.

## Diversity metrics

Computed from detected classes and box counts (image records only; videos are excluded). Let S be the
number of detected classes, N the number of boxes and pᵢ = nᵢ / N:

| Metric | Formula | Meaning |
| --- | --- | --- |
| Shannon H' | −Σ pᵢ·ln(pᵢ) | How evenly detections spread across classes; upper bound ln(S) |
| Simpson D | 1 − Σ pᵢ² | Probability that two random boxes belong to different classes |
| Pielou J' | H' / ln(S) | Evenness given S classes, 0–1 |
| Margalef d | (S − 1) / ln(N) | Class richness relative to the number of boxes |

Degenerate cases return `null` rather than 0 (shown as "—"): no classes or no boxes (all indices),
a single class (J'), and a single box (Margalef). Proportions are renormalised before computation.
These numbers describe model output, not species, individuals, or ecological quality.

## Interactive API docs

`/api_docs.html` reads `/openapi.json` at load time, so it never drifts from the code. It groups
endpoints by tag, lists parameters with type/required/default, and generates a copyable cURL example
per endpoint (plus Swagger UI and ReDoc entry points).

---

## FAQ

| Symptom | Cause and fix |
| --- | --- |
| "No model weights found" | Put a `.pt` in `models/`, or set `MODEL_PATH`, then restart |
| "Encoding may not be supported" after upload | Convert the video to MP4 / H.264 |
| Port already in use | The app picks the next free port automatically, or pass `--port` |
| Detections are empty | Lower the confidence threshold; make sure the weights match your classes |
| Class names are numbers or `class_x` | The exported model carries no names |
| Want to wipe all history | Stop the service, delete `data/app.db`, restart |
| Disk keeps filling up | `POST /api/system/cleanup?dry_run=true`, then without `dry_run` |
| Second video tab is rejected | Tracking is a global exclusive resource — wait for the first run |
| Chinese in the PDF shows as boxes | Install a Chinese font (YaHei / SimHei / DengXian / SimSun) |
| "Download report" is greyed out | At least one image detection must have succeeded |
| Frontend changes do not appear | HTML/JS/CSS are sent with `no-cache`; force-reload (Ctrl+F5) |
| `pip install torch` is slow | Use the official CPU index, or a domestic mirror for other packages |

## Repository scope

The repository contains source code, frontend assets, example configuration, documentation, UI
screenshots (`docs/screenshots/`) and automated tests. Model weights, local configuration and API
keys, sample footage and screen recordings, the database and detection artefacts stay on the
developer's machine. After cloning, create the virtual environment, install dependencies, then train
or supply your own weights as described in [Training your own weights](#training-your-own-weights),
or point `MODEL_PATH` at them.

## Development checks

From the project root, with dependencies installed:

```powershell
.\.venv\Scripts\python.exe -m pytest
node tests\frontend_contracts.cjs
```

The frontend contract check needs Node.js; browser interaction tests need the local server plus
Playwright with Edge/Chrome. Tests use temporary directories or a test database — point `config.yaml`
at test data before running the full suite.
