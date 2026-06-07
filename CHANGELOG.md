# Changelog

## [1.0.0]
- Exp1: EfficientNetB3 baseline on GTSRB — 89.5% clean accuracy
- Exp2: Weather-augmented fine-tuning — +19.83pp Gaussian Noise robustness
- Exp2_improved: Fixed augmentation pipeline with corrected severity sampling
- Exp3: Zero-shot BTSD evaluation — 1.38% Top-1 (domain gap confirmed)
- Exp4: Transfer learning to BTSD — 94.8% Top-1 (+94.1pp over scratch)
- Exp4b: Scratch training with fixed LR schedule, patience, and epochs — 8.61% Top-1
- Added per-experiment RESULTS.md documentation
- Added requirements.txt and project README
