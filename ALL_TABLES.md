# All tables

**Table — Training ablations at full main: QRBNet minus the same model without distillation / without the mimic stage (positive = the component helps)**

| regime | versus | ΔAUC [95% CI] | p (Holm) | verdict |
|---|---|---|---|---|
| full / main | QRB/noKD | +0.0008 [+0.0003, +0.0013] | 0.002 | equivalent |
| full / main | QRB/nomimic | +0.0001 [-0.0004, +0.0005] | 0.649 | equivalent |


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


**Table — Data sources used (an image present in several sources is kept once, under the first source in priority order)**

| ID | Source | Format | Raw images | Kept under this source (after de-dup) | Normal | TB | TB % | Distinct images in source incl. copies kept elsewhere (N / TB) | Modal size (px) | Licence / note |
|---|---|---|---|---|---|---|---|---|---|---|
| DB1_Rahman | Rahman et al. public compilation (Kaggle: tawsifurrahman) | PNG/JPG | 4,200 | 4,197 | 3,500 | 697 | 17 | 4,197 (3,500 / 697) | 512×512 | public, see Kaggle page |
| DB2_Chhetri | Kaggle: tirthachhetri/tuberclosis-dataset (pre-split) | PNG/JPG | 12,761 | 8,382 | 4,715 | 3,667 | 44 | 12,579 (8,215 / 4,364) | 512×512 | provenance not stated on the page |
| DB3_TBData | Kaggle: legrande/tbdata “TB Dataset” | PNG/JPG | 5,008 | 0 | 0 | 0 | 0 | 4,197 (3,500 / 697) | — | provenance not stated on the page |
| DB4_Pakistan | Mendeley Data 10.17632/8j2g3csprk.2 — local hospital, Pakistan | PNG/JPG | 3,008 | 0 | 0 | 0 | 0 | 2,982 (509 / 2,473) | — | CC BY 4.0 |
| ICMR_DICOM | ICMR chest X-ray DICOM (TB-only, own upload) | DICOM | 162 | 162 | 0 | 162 | 100 | — | 1994×2430 | project data; de-identified; ethics approval per manuscript |


**Table — ICMR DICOM acquisition summary (technical tags only)**

| Property | Value |
|---|---|
| DICOM files read | 162 |
| Modality | CR: 97, DX: 65 |
| PhotometricInterpretation | MONOCHROME1: 162 |
| Bits stored | 12: 162 |
| Rows × Columns (min / median / max of rows) | 1430 / 2010 / 2446  ×  1994 (median cols) |
| View position | : 162 |
| Pixel spacing (mm, median) | 0.175 |
| Rescale slope / intercept present | 0 of 162 non-identity |
| Raw intensity range (median min – median max) | 64 – 4095 |
| Multi-frame files | 0 |


**Table — Duplicate / leakage analysis of the pooled public sources**

| Item | Value |
|---|---|
| images scanned (readable, labelled) | 24,977 |
| exact duplicates (MD5) removed | 12,398 |
| images in label-conflict groups removed | 0 |
| near-duplicate groups kept together (Hamming ≤ 6) | 30 groups / 63 images |
| cross-source duplicate groups | 7,166 |
| final pool | 12,579  (Normal 8,215 / TB 4,364) |


**Table — Images of the row source that also exist in the column source (diagonal: extra copies within the source)**

| source | DB1_Rahman | DB2_Chhetri | DB3_TBData | DB4_Pakistan |
|---|---|---|---|---|
| DB1_Rahman | 13 | 4200 | 4200 | 0 |
| DB2_Chhetri | 4200 | 215 | 4200 | 3008 |
| DB3_TBData | 5008 | 5008 | 821 | 0 |
| DB4_Pakistan | 0 | 3008 | 0 | 29 |


**Table — External protocols: held-out sets and the hash-level leakage check (both leakage columns must be 0)**

| Held-out source | External images | Normal | TB | …of which kept under another source | Training images | Validation images | Exact copies left in training/val | Near copies left in training/val |
|---|---|---|---|---|---|---|---|---|
| DB1_Rahman | 4,197 | 3,500 | 697 | 0 | 7,542 | 840 | 0 | 0 |
| DB3_TBData | 4,197 | 3,500 | 697 | 4,197 | 7,542 | 840 | 0 | 0 |
| DB4_Pakistan | 2,982 | 509 | 2,473 | 2,982 | 8,635 | 962 | 0 | 0 |


**Table — Parameter counts. The CRB control matches the quantum branch to within 0.3 % (3 filters × 6 qubits)**

| Model | Trainable parameters | of which extra branch | circuit angles / generator |
|---|---|---|---|
| C-only | 34,945 | — | — |
| CRB | 44,929 | 9,408 | 174 (classical MLPs) |
| QRB | 44,953 | 9,432 | 162 |
| QRB-noent | 44,953 | 9,432 | 162 |
| QRB-frozen | 44,791 | 9,270 | 162 |
| D (teacher) | 32,897 | — | — |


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


**Table — AUC of the trained QRBNet when every ⟨Z⟩ is estimated from a finite number of shots (1 500 random test images)**

| Measurement | Test AUC (mean of 10 draws) | SD |
|---|---|---|
| exact (∞ shots) | 0.9793 | — |
| 10 shots per circuit and image | 0.9793 | 0.0002 |
| 30 shots per circuit and image | 0.9793 | 0.0001 |
| 100 shots per circuit and image | 0.9794 | 0.0001 |
| 300 shots per circuit and image | 0.9793 | 0.0000 |
| 1,000 shots per circuit and image | 0.9793 | 0.0000 |
| 10,000 shots per circuit and image | 0.9793 | 0.0000 |


**Table — Own batched state-vector simulator vs PennyLane `default.qubit` (random angles and inputs)**

| Circuit | Qubits | Layers | Circuit angles | max |Δ⟨Z⟩| vs PennyLane |
|---|---|---|---|---|
| entangling (CNOT ring) | 6 | 3 | 54 | 1.8e-07 |
| separable control | 6 | 3 | 54 | 4.6e-07 |


**Table — % of the row source's distinct images (exact or near copies) that also exist in the column source**

| source | DB1_Rahman | DB2_Chhetri | DB3_TBData | DB4_Pakistan |
|---|---|---|---|---|
| DB1_Rahman | 100 | 100 | 100 | 0 |
| DB2_Chhetri | 33 | 100 | 33 | 24 |
| DB3_TBData | 100 | 100 | 100 | 0 |
| DB4_Pakistan | 0 | 100 | 0 | 100 |


**Table — Group-aware stratified split of the de-duplicated pool (no group crosses a split)**

| Split | Normal | Tuberculosis | Total | TB % |
|---|---|---|---|---|
| train | 5748 | 3060 | 8808 | 34.7 |
| val | 826 | 433 | 1259 | 34.4 |
| test | 1641 | 871 | 2512 | 34.7 |


**Table — Split composition per data source**

| source | train | val | test | TB % |
|---|---|---|---|---|
| DB1_Rahman | 2940 | 419 | 838 | 16.6 |
| DB2_Chhetri | 5868 | 840 | 1674 | 43.7 |
