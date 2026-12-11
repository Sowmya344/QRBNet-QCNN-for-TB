**Table — All regimes. n=… : balanced training subsample; full / main: whole training split; full / held-out: a source removed from training (hash-verified). AUC on a fixed test set**

| Regime | Model | Params | Test AUC (mean ± SD, 8 seeds) | Sens % (τ: val sens ≥ 90 %) | Spec % | ICMR DICOM sens % |
|---|---|---|---|---|---|---|
| n=256 | Model D (teacher, 512→64→1) | 32,897 | 0.9321 ± 0.0108 | — | — | — |
| n=256 | Logistic regression, 512 features | 513 | 0.9288 ± 0.0113 | — | — | — |
| n=256 | C-only (classical branch + head) | 34,945 | 0.9304 ± 0.0111 | — | — | — |
| n=256 | CRB (matched classical extra branch) | 44,929 | 0.9299 ± 0.0116 | — | — | — |
| n=256 | QRBNet (quantum branch) — primary | 44,953 | 0.9304 ± 0.0110 | — | — | — |
| n=256 | QRB, no entanglement | 44,953 | 0.9309 ± 0.0112 | — | — | — |
| n=256 | QRB, frozen random circuits | 44,791 | 0.9302 ± 0.0112 | — | — | — |
| n=1024 | Model D (teacher, 512→64→1) | 32,897 | 0.9657 ± 0.0015 | — | — | — |
| n=1024 | Logistic regression, 512 features | 513 | 0.9593 ± 0.0029 | — | — | — |
| n=1024 | C-only (classical branch + head) | 34,945 | 0.9642 ± 0.0019 | — | — | — |
| n=1024 | CRB (matched classical extra branch) | 44,929 | 0.9643 ± 0.0022 | — | — | — |
| n=1024 | QRBNet (quantum branch) — primary | 44,953 | 0.9644 ± 0.0016 | — | — | — |
| n=1024 | QRB, no entanglement | 44,953 | 0.9644 ± 0.0017 | — | — | — |
| n=1024 | QRB, frozen random circuits | 44,791 | 0.9644 ± 0.0017 | — | — | — |
| full / main | Model D (teacher, 512→64→1) | 32,897 | 0.9832 ± 0.0005 | 90.5 ± 0.4 | 96.3 ± 0.5 | 18.7 ± 1.8 |
| full / main | Logistic regression, 512 features | 513 | 0.9738 ± 0.0000 | 91.3 ± 0.0 | 92.8 ± 0.0 | 24.7 ± 0.0 |
| full / main | C-only (classical branch + head) | 34,945 | 0.9822 ± 0.0008 | 90.7 ± 0.3 | 95.7 ± 0.5 | 20.1 ± 1.2 |
| full / main | CRB (matched classical extra branch) | 44,929 | 0.9823 ± 0.0006 | 90.8 ± 0.5 | 95.8 ± 0.7 | 19.6 ± 1.8 |
| full / main | QRBNet (quantum branch) — primary | 44,953 | 0.9822 ± 0.0007 | 90.6 ± 0.6 | 96.0 ± 0.5 | 19.3 ± 1.1 |
| full / main | QRB, no entanglement | 44,953 | 0.9823 ± 0.0007 | 90.7 ± 0.4 | 96.0 ± 0.3 | 19.8 ± 0.9 |
| full / main | QRB, frozen random circuits | 44,791 | 0.9822 ± 0.0007 | 90.6 ± 0.3 | 96.0 ± 0.3 | 19.6 ± 1.0 |
| full / main | C-only, no distillation | 34,945 | 0.9815 ± 0.0009 | 91.0 ± 0.5 | 95.2 ± 0.6 | 20.0 ± 0.9 |
| full / main | QRBNet, no distillation | 44,953 | 0.9814 ± 0.0008 | 90.4 ± 0.5 | 95.8 ± 0.4 | 19.5 ± 1.3 |
| full / main | QRBNet, no mimic stage | 44,953 | 0.9821 ± 0.0006 | 90.7 ± 0.7 | 95.9 ± 0.5 | 18.8 ± 2.0 |
| full / held-out DB4_Pakistan | Model D (teacher, 512→64→1) | 32,897 | 0.7200 ± 0.0206 | 92.4 ± 1.0 | 24.6 ± 3.6 | 27.2 ± 3.4 |
| full / held-out DB4_Pakistan | Logistic regression, 512 features | 513 | 0.7502 ± 0.0000 | 94.0 ± 0.0 | 22.4 ± 0.0 | 24.7 ± 0.0 |
| full / held-out DB4_Pakistan | C-only (classical branch + head) | 34,945 | 0.7239 ± 0.0262 | 90.6 ± 1.1 | 32.3 ± 4.1 | 23.8 ± 1.8 |
| full / held-out DB4_Pakistan | CRB (matched classical extra branch) | 44,929 | 0.7215 ± 0.0315 | 90.8 ± 1.4 | 30.4 ± 5.9 | 24.3 ± 1.9 |
| full / held-out DB4_Pakistan | QRBNet (quantum branch) — primary | 44,953 | 0.7222 ± 0.0204 | 90.8 ± 1.8 | 30.4 ± 4.4 | 25.5 ± 4.4 |
| full / held-out DB4_Pakistan | QRB, no entanglement | 44,953 | 0.7223 ± 0.0219 | 90.9 ± 1.8 | 29.9 ± 5.0 | 26.0 ± 4.4 |
| full / held-out DB4_Pakistan | QRB, frozen random circuits | 44,791 | 0.7211 ± 0.0193 | 90.9 ± 1.6 | 30.3 ± 4.5 | 26.3 ± 3.7 |
