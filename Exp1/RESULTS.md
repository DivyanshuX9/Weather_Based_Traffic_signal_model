# Experiment 1 — Baseline GTSRB Training

## Setup
- Model: EfficientNetB3 (ImageNet pretrained)
- Dataset: GTSRB — 43 traffic sign classes
- Input size: 64×64
- Training: Two-phase (frozen backbone → full fine-tune)

## Training History
- Phase 1 history: `history_phase1.csv`
- Phase 2 history: `history_phase2.csv`

## Outputs
- `confusion_matrix.png` — per-class confusion on test set
- `training_curves.png` — loss & accuracy over epochs
- `class_names.json` — index-to-label mapping (43 classes)

## Notes
Baseline model achieves ~89.5% accuracy on clean test data.
Weather robustness is evaluated in Exp2.
