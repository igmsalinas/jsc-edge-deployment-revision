# Data and Code Availability

To keep source code lightweight while preserving full target-hardware provenance, the reproducibility package is split into two public repositories:

- **Code repository (`fault-converters-code`):** https://github.com/igmsalinas/fault-converters-code
  Contains the Python framework (`src/`), Jetson Nano optimization and PMLib benchmarking scripts (`scripts/`), the JoS manuscript revision auditor (`scripts/audit_jsc_revision.py`), the unit test suite (`tests/evaluation/test_jsc_revision_audit.py`), and derived publication CSV summaries (`papers/results/`).
- **Data and artifact archive (`fault-converters-data`):** https://github.com/igmsalinas/fault-converters-data
  Contains the archived Jetson Nano campaign (`experiments/dataset_01_run_06_corrected/`, tracked with Git LFS), including frozen FP32 checkpoints, serialized ONNX/TFLite models, compiled TensorRT execution plans, per-repetition PMLib power/memory/latency telemetry JSONs, and per-sample test predictions.

## Reproducing the Manuscript Audit Locally

Clone both repositories as siblings and hydrate the Dataset 01 corrected campaign:

```sh
git clone https://github.com/igmsalinas/fault-converters-code.git
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/igmsalinas/fault-converters-data.git
cd fault-converters-data
git lfs install --local
git lfs pull --include='experiments/dataset_01_run_06_corrected/**'
cd ../fault-converters-code
uv sync --locked
uv run --locked pytest tests/evaluation/test_jsc_revision_audit.py -q
uv run --locked python scripts/audit_jsc_revision.py
```
