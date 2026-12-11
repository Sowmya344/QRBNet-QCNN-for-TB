**Table — Parameter counts. The CRB control matches the quantum branch to within 0.3 % (3 filters × 6 qubits)**

| Model | Trainable parameters | of which extra branch | circuit angles / generator |
|---|---|---|---|
| C-only | 34,945 | — | — |
| CRB | 44,929 | 9,408 | 174 (classical MLPs) |
| QRB | 44,953 | 9,432 | 162 |
| QRB-noent | 44,953 | 9,432 | 162 |
| QRB-frozen | 44,791 | 9,270 | 162 |
| D (teacher) | 32,897 | — | — |
