# Weather-Based Traffic Signal Recognition Model

A deep learning research project exploring weather-robust traffic sign classification using EfficientNetB3 on the GTSRB and BTSD datasets.

## Project Overview

This project investigates how synthetic weather augmentations affect traffic sign recognition accuracy and transfer learning capability across datasets.

## Experiments

| Experiment | Description |
|------------|-------------|
| Exp1 | Baseline EfficientNetB3 on GTSRB (43 classes) |
| Exp2 | Weather robustness evaluation with augmented fine-tuning |
| Exp2_improved | Fixed weather augmentation pipeline |
| Exp3_4 | Zero-shot + transfer learning to BTSD (62 classes) |
| Exp4b | Scratch training baseline with fixed hyperparameters |

## Key Results

- **Exp1 Baseline**: EfficientNetB3 trained on clean GTSRB data
- **Exp2 Weather Model**: Gaussian Noise robustness improved by ~19.8pp over clean model
- **Exp4 Transfer Learning**: Top-1 accuracy 94.8% vs 0.67% scratch baseline (+94.1pp)
- **Exp4b Scratch Fixed**: Top-1 accuracy 8.61% after hyperparameter fixes

## Weather Conditions Evaluated

- Motion Blur, Fog, Rain, Gaussian Noise, Brightness, Low Light

## Model Architecture

- **Backbone**: EfficientNetB3 (ImageNet pretrained)
- **Input size**: 64×64
- **Framework**: TensorFlow / Keras

## Dataset

- **GTSRB**: German Traffic Sign Recognition Benchmark (43 classes)
- **BTSD**: Belgian Traffic Sign Dataset (62 classes, 28 shared with GTSRB)

## Repository Structure

```
Exp1/          - Baseline GTSRB training & results
Exp2/          - Weather robustness experiment
Exp2_improved/ - Improved weather augmentation
Exp3_4/        - Zero-shot transfer & fine-tuning
Exp4b/         - Scratch training with fixed config
```
