# Dhoa

**Satellite screening for brick kilns in Bangladesh.** Dhoa finds kilns in Sentinel-2 imagery, compares each one with siting and technology rules, ranks them by community exposure, and puts the results on a map that inspectors and residents can use. Built for Hack for Humanity Bangladesh 2026.

**[Open the live app](https://hack-for-humanity-dhtqzvofebzbjrsyunlnmz.streamlit.app/?lang=en)**

![Kilns near Savar in the community view](docs/screenshots/s3/en_1280.png)

## Highlights

- **2,150 kiln candidates** across five pilot districts: Chapainawabganj, Gazipur, Rajshahi, Dhaka and Chittagong
- **A YOLOv8 oriented-box detector** scoring 0.752 mAP50 on held-out SentinelKilnDB chips
- **GIS rule signals** from schools, hospitals and other features in OpenStreetMap
- **A bilingual dashboard** in Bangla and English, with an inspector view, a community search, PDF reports and a CSV review queue
- **A mobile prototype** in Expo for nearby kilns and field capture

## How it works

```mermaid
flowchart LR
  A[Sentinel-2 imagery] --> B[YOLOv8s-OBB detector]
  B --> C[Candidate merging]
  C --> D[OpenStreetMap rule signals]
  D --> E[Exposure-weighted priority]
  E --> F[Dashboard and mobile app]
```

### Detector results

Measured on the held-out SentinelKilnDB test split:

| mAP50 | mAP50-95 | Precision | Recall | FCBK AP50 | Zigzag AP50 |
|---:|---:|---:|---:|---:|---:|
| 0.752 | 0.493 | 0.699 | 0.734 | 0.601 | 0.904 |

These figures describe the benchmark dataset. The [architecture notes](docs/ARCHITECTURE.md) cover the pilot audit and preprocessing status.

## Quick start

The processed pilot dataset is included, so the dashboard runs straight away.

```sh
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

[docs/SETUP.md](docs/SETUP.md) covers inference, OpenStreetMap data and GPU training.

### Run the full pipeline

With the trained checkpoint and exported rasters in place:

```sh
python scripts/run_pipeline.py --weights results/run_0002/checkpoints/final/best.pt --imgsz 512 --device cpu
```

| Stage | Command | Result |
|---|---|---|
| 1 | `kilnwatch convert` | SentinelKilnDB as a spatially split YOLO-OBB dataset |
| 2 | `scripts/train_linux.sh` or `scripts/train_windows.ps1` | Trained detector |
| 3 | `kilnwatch export-s2` | Sentinel-2 composites from Earth Engine |
| 4 | `kilnwatch infer` | Kiln candidates |
| 5 | `kilnwatch fetch-osm` | Schools, hospitals and other map features |
| 6 | `kilnwatch check-rules` | Rule signals for each candidate |
| 7 | `kilnwatch score` | Priority ranking |
| 8 | `kilnwatch audit-sample` | Sample for manual validation |

### Run the mobile app

```sh
pip install -r backend/requirements.txt
uvicorn backend.main:app --reload
cd mobile && npm install && npm start
```

Copy `mobile/.env.example` to `mobile/.env` and set `EXPO_PUBLIC_API_URL` to the backend address.

## Layout

```text
app/          Streamlit dashboard
backend/      FastAPI service for the mobile app
mobile/       Expo app
src/          pipeline: data, detection, GIS, rules, scoring, evaluation
config/       areas of interest, rules, training and dashboard settings
scripts/      setup, training and pipeline runners
results/      run manifests and metrics
tests/        pytest suite
docs/         guides and project records
```

## Documentation

[Setup](docs/SETUP.md) · [Dashboard guide](docs/DASHBOARD_GUIDE.md) · [Architecture](docs/ARCHITECTURE.md) · [Training](docs/TRAINING.md) · [Deployment](docs/DEPLOYMENT.md) · [Screening provenance](docs/screening_provenance.md) · [Legal basis](docs/legal_basis.md) · [Progress](docs/PROGRESS.md)

## Responsible use

Dhoa is an advisory screening tool. Each result is a candidate for a person to check against official records and field evidence, and does not establish a kiln's legal status.

## Team

[@sheikh2583](https://github.com/sheikh2583) and [@sssatty](https://github.com/sssatty)

## Licence

Code: MIT. The detector is trained on [SentinelKilnDB](https://huggingface.co/datasets/SustainabilityLabIITGN/SentinelKilnDB) (Mondal et al., [NeurIPS 2025](https://openreview.net/forum?id=efGzsxVSEC)), licensed CC BY-NC 4.0: cite the authors and keep use non-commercial. Map data © OpenStreetMap contributors.
