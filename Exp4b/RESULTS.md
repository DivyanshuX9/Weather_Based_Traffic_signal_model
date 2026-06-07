# Experiment 4b — Scratch Training with Fixed Hyperparameters

## Bug Fixes Applied
1. Stale dataset arrays — reloaded fresh from disk
2. Learning rate: 1e-3 → 1e-4 with warmup + cosine decay schedule
3. EarlyStopping patience: 8 → 12
4. Epochs: 35 → 60

## Results

| Model            | Top-1  | Top-3  |
|------------------|--------|--------|
| Scratch (fixed)  | 8.61%  | 10.99% |
| Transfer (ref)   | 94.80% | 99.09% |
| Transfer Advantage | +86.19pp | +88.10pp |

## Key Finding
Even after fixing training bugs, scratch training on BTSD significantly underperforms transfer learning,
confirming the value of pre-training on GTSRB for Belgian traffic sign recognition.
