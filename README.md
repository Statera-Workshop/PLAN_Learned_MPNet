# PLAN_Learned_MPNet

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | generated grid / rectangle maps (seed 777 / 778) |
| Verdict | **pass** - converged, beats the straight segment |
| Metric | rollout success = **0.385** (reference: chance / trivial baseline = 0.355) |
| Training loss, first 10 % → last 10 % | 0.50553 → 0.06174 |
| Compute | 0.006 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

1500 train / 200 test maps; greedy rollout, no replanning; steps 6000

## Method and Workshop deviations

See the docstring at the top of `code/plan_learn.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/plan_learn.py --model mpnet
python - <<'EOF'
import json; print(json.load(open("runs/plan_mpnet/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
