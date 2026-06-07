# Experiments 3 & 4 — Zero-Shot Transfer and Fine-Tuning to BTSD

## Setup
- Source model: Weather-augmented EfficientNetB3 from Exp2
- Target dataset: BTSD — 62 classes (28 shared with GTSRB)
- Evaluation on 28 shared classes only

## Exp3 — Zero-Shot Evaluation

| Metric     | Clean Model | Weather Model |
|------------|-------------|---------------|
| Top-1      | 1.38%       | 2.28%         |
| Top-3      | 9.90%       | 11.63%        |

Zero-shot performance is near-random due to domain shift.

## Exp4 — Transfer Learning vs Scratch

| Model    | Top-1  | Top-3  |
|----------|--------|--------|
| Scratch  | 0.67%  | 9.48%  |
| Transfer | 94.80% | 99.09% |

Transfer learning advantage: **+94.13pp Top-1**, **+88.1pp Top-3**

## Key Finding
Fine-tuning the pre-trained GTSRB model on BTSD achieves near-perfect accuracy,
demonstrating strong cross-dataset transfer for traffic sign recognition.
