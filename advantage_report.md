# QRBNet — computed verdict

- VERDICT: NO QUANTUM BENEFIT DEMONSTRATED in this setting
- wins vs CRB (matched classical): none
- wins vs C-only: none
- wins vs D (teacher): none
- significant LOSSES vs CRB / C-only / D: 0 / 0 / 0 of 4 regimes
- equivalent (|Δ| < 0.005, CI inside) vs CRB in 3 of 4 regimes
- distillation helps QRBNet (full / main): equivalent;  mimic stage helps: equivalent

**Table — PRIMARY TEST: QRBNet minus CRB / C-only / teacher D (positive = quantum model better). WIN = ΔAUC ≥ 0.005, 95 % CI > 0 and Holm p < 0.05**

| regime | versus | ΔAUC [95% CI] | p (Holm) | verdict |
|---|---|---|---|---|
| n=256 | CRB | +0.0006 [-0.0005, +0.0016] | 1 | equivalent |
| n=256 | C-only | +0.0001 [-0.0009, +0.0008] | 1 | equivalent |
| n=256 | D | -0.0017 [-0.0031, -0.0004] | 0.15 | equivalent |
| n=1024 | CRB | +0.0001 [-0.0005, +0.0008] | 1 | equivalent |
| n=1024 | C-only | +0.0002 [-0.0004, +0.0009] | 1 | equivalent |
| n=1024 | D | -0.0013 [-0.0021, -0.0006] | 0.006 | equivalent |
| full / main | CRB | -0.0001 [-0.0006, +0.0005] | 1 | equivalent |
| full / main | C-only | -0.0000 [-0.0004, +0.0004] | 1 | equivalent |
| full / main | D | -0.0009 [-0.0016, -0.0004] | 0.011 | equivalent |
| full / held-out DB4_Pakistan | CRB | +0.0007 [-0.0135, +0.0148] | 1 | inconclusive |
| full / held-out DB4_Pakistan | C-only | -0.0016 [-0.0169, +0.0134] | 1 | inconclusive |
| full / held-out DB4_Pakistan | D | +0.0022 [-0.0091, +0.0126] | 1 | inconclusive |


**Table — Attribution controls: QRBNet minus its own no-entanglement and frozen-circuit versions (a win is only 'quantum' if it also beats the no-entanglement control)**

| regime | versus | ΔAUC [95% CI] | p (Holm) | verdict |
|---|---|---|---|---|
| n=256 | QRB-noent | -0.0004 [-0.0010, +0.0003] | 1 | equivalent |
| n=256 | QRB-frozen | +0.0002 [-0.0002, +0.0006] | 1 | equivalent |
| n=1024 | QRB-noent | -0.0000 [-0.0003, +0.0003] | 1 | equivalent |
| n=1024 | QRB-frozen | -0.0000 [-0.0003, +0.0002] | 1 | equivalent |
| full / main | QRB-noent | -0.0001 [-0.0002, +0.0001] | 1 | equivalent |
| full / main | QRB-frozen | -0.0000 [-0.0001, +0.0001] | 1 | equivalent |
| full / held-out DB4_Pakistan | QRB-noent | -0.0001 [-0.0033, +0.0031] | 1 | equivalent |
| full / held-out DB4_Pakistan | QRB-frozen | +0.0011 [-0.0010, +0.0035] | 1 | equivalent |


**Table — Training ablations at full main: QRBNet minus the same model without distillation / without the mimic stage (positive = the component helps)**

| regime | versus | ΔAUC [95% CI] | p (Holm) | verdict |
|---|---|---|---|---|
| full / main | QRB/noKD | +0.0008 [+0.0003, +0.0013] | 0.002 | equivalent |
| full / main | QRB/nomimic | +0.0001 [-0.0004, +0.0005] | 0.649 | equivalent |
