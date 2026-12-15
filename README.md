# UNC_Method_Conformal

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | uncertainty method on a small classifier |
| Data | Crop36 (Fashion in-distribution, letters OOD) |
| Verdict | **pass** - coverage at target |
| Metric | coverage = **0.9114** (reference: chance / trivial baseline = 0.9) |
| Training loss, first 10 % → last 10 % | 2.39428 → 0.46007 |
| Compute | 0.001 GPU-h on one RTX 4090, seed 777 |

![training loss](results/curve.png)

## Notes

mean set size 1.83 of 10 classes; calibration 925

## Method and Workshop deviations

See the docstring at the top of `code/uncert.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/uncert.py --method conformal
python - <<'EOF'
import json; print(json.load(open("runs/unc_conformal/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
