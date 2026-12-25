# Training guide

How to prepare a GPU machine and run the numbered training workflow. For recorded results, see [TRAINING_RUN_HISTORY.md](TRAINING_RUN_HISTORY.md).

## Initialize a training machine

After cloning, use the initializer for that OS. It creates `.venv`, installs
the shared pinned GPU stack, development tools, and Jupyter runtime, then
downloads and prepares the SentinelKilnDB dataset, Bangladesh boundary, and
pretrained YOLOv8 OBB weights. The raw dataset download is about 3.74 GB. It
does not run a CUDA probe, smoke test, or training job.

Linux (RTX 3090 lab PC):

```bash
bash scripts/init_linux.sh --dataset-archive yolo_obb_1300m.zip
```

Windows:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\init_windows.ps1 -DatasetArchive .\yolo_obb_1300m.zip
```

Both use `requirements-gpu-cu130.txt` with Python 3.11 or 3.12. The initializer
automatically downloads the pinned SentinelKilnDB source files and obtains the
Bangladesh ADM0 GeoJSON from the geoBoundaries current gbOpen API when those
assets are absent. It validates the boundary CRS and geometries before use.
Pretrained OBB weights are downloaded by Ultralytics. If you already have a
current converted dataset archive (including the 1,300 m leakage filter), pass
it with `--dataset-archive` on Linux or `-DatasetArchive` on Windows to skip
the raw dataset conversion. The existing root `yolo_obb_bd.zip` is stale and
will be rejected. See
[TRAINING_READINESS.md](TRAINING_READINESS.md) for the handoff steps.

To create the Python environment without downloading the training assets, pass
`--skip-assets` on Linux or `-SkipAssetSetup` on Windows. Rerun the initializer
without that option to fetch them. Empty `data/raw/`, `data/interim/`, and `data/processed/`
folders are tracked with placeholders; downloaded datasets, generated outputs,
archives, model weights, and `.venv/` stay local and must be supplied or created
on each machine.

To build or refresh `yolo_obb_1300m.zip` from this checkout's current converted
dataset, run:

```powershell
.\.venv\Scripts\python.exe scripts\prepare_training_assets.py --make-dataset-archive yolo_obb_1300m.zip
```

On Linux use `.venv/bin/python` with the same script and arguments. Copy that
ignored archive alongside the clone, then pass it explicitly to the
initializer.

## Run training

The shared runner is `scripts/train.py`, configured by `config/training.yaml`.
After environment and assets are prepared, one command starts smoke and then
the staged full run. It continues the active numbered run after interruption.
Each `results/run_NNNN/` folder contains a Git-staged run manifest with the
dataset fingerprint and per-stage GPU/host identity, metric CSV chunks, and
an ignored `checkpoints/` directory. Transfer the dataset archive separately
to each machine.

Linux (RTX 3090), one command:

```bash
bash scripts/train_linux.sh
```

Windows (RTX 4070), one command:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\train_windows.ps1
```

The one-command launcher runs the 3-epoch smoke gate, proceeds to full training
only when it passes, and resumes incomplete stages from `last.pt` on the next
invocation. To run one step manually use `bash scripts/train_linux.sh smoke`
or `bash scripts/train_linux.sh full` on Linux. On Windows, pass `smoke` or
`full` to `powershell -ExecutionPolicy Bypass -File .\scripts\train_windows.ps1`.
Use `start` or `continue` to resume the active run.
The workflow selects candidates on validation
mAP50 and tests the selected model once. Numbered runs are never overwritten.
The default device is CUDA index `0`; choose another GPU with `--device 1`, or
use `--device cpu` on Linux or `-Device cpu` on Windows. The selected
accelerator details are saved in `run.json` when each stage starts.

To continue on another machine, copy `results/run_NNNN/` and the same dataset,
then invoke `bash scripts/train_linux.sh continue --run-id run_NNNN` or
`powershell -ExecutionPolicy Bypass -File .\scripts\train_windows.ps1 continue -RunId run_NNNN`.
The dataset fingerprint must match. `run.json` records GPU
model, VRAM, host, runtime, and stage. Metric chunks and the manifest are
automatically staged in Git; inspect and commit them manually. Checkpoints and
plots remain out of Git.

An earlier partial Windows training attempt is archived under
`results/legacy_windows_rtx4070_20260929/`; it was not imported into the numbered runner. New runs start from the
configured pretrained weights; numbered runs created by this runner resume
from their own checkpoints.

The notebook in `notebooks/train.ipynb` is an optional UI for these same
commands; it does not define a separate training pipeline.
