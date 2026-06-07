# Experiment 2 — Weather Robustness Evaluation

## Setup
- Base model from Exp1 fine-tuned with synthetic weather augmentations
- Weather severity level: 3
- Augmentations: Motion Blur, Fog, Rain, Gaussian Noise, Brightness, Low Light

## Results (Top-1 Accuracy)

| Condition       | Clean Model | Weather Model | Δ (pp) |
|-----------------|-------------|---------------|--------|
| Clean           | 89.52%      | 91.56%        | +2.03  |
| Motion Blur     | 61.16%      | 65.68%        | +4.53  |
| Fog             | 89.59%      | 91.92%        | +2.33  |
| Rain            | 16.82%      | 22.38%        | +5.56  |
| Gaussian Noise  | 41.00%      | 60.82%        | +19.83 |
| Brightness      | 86.99%      | 89.29%        | +2.30  |
| Low Light       | 88.96%      | 91.73%        | +2.76  |

## Key Finding
Gaussian Noise robustness improved the most (+19.83pp). Rain remains the hardest condition.
See `exp2_improved` for the fixed augmentation pipeline.
