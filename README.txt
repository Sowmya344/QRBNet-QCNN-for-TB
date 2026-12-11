QTB Scan v6 — QRBNet (Quantum Residual Bottleneck Network) and controlled test of its quantum branch
Generated: 2026-11-27 14:21   QUICK_RUN=False   wall-clock 120 min

advantage_report.md   the mechanically computed verdict + primary / control / ablation tables (READ THIS FIRST)
figures/   12 PNG (300 dpi)       tables/   every table as CSV, Markdown and LaTeX (ALL_TABLES.md = everything)
runs/      result cache (pickle) keyed by data/config signature        demo/   unlabelled Uganda demo: scores, BLIND clinician review sheet
qrbnet_model.pt   QRBNet (seed 42) + the feature scaler

Protocol: 4 public sources, hash de-duplication (exact + Hamming<=6), group-aware 70/10/20 split (seed 42); external protocol = a source removed from training (hash-verified).
Models: frozen ResNet18 512-d → classical branch (64) + 3 quantum filters (6 qubits, 3 layers) → MLP; distilled from Model D; controls CRB, C-only, QRB-noent, QRB-frozen; 8 seeds.
All quantum results are exact classical simulation of an ideal device (own batched simulator, verified against PennyLane).  Pre-registered rule: section 5; minimum practical difference 0.005 AUC.
Privacy: no patient identifiers are read from DICOM headers or written to any output.

Figures:
  fig_advantage_heatmap.png
  fig_data_efficiency.png
  fig_dataset_composition.png
  fig_dicom_preprocessing.png
  fig_duplicate_examples.png
  fig_duplicate_matrix.png
  fig_parameter_efficiency.png
  fig_qrbnet_architecture.png
  fig_quantum_filter_circuit.png
  fig_results.png
  fig_sample_grid.png
  fig_shot_noise.png