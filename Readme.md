
# Self-Supervised Learning for Visual Representation Learning

## Overview

This project was conducted as part of the Deep Learning for Computer Vision course of the MSc Vision and Machine Intelligence (VMI) at Université Paris Cité (2026–2027).

The objective is to investigate self-supervised learning (SSL) strategies for learning visual representations from unlabeled images and evaluate their effectiveness on downstream classification tasks.

## Methods

Four self-supervised learning approaches are investigated:

- **Context Encoder:** image reconstruction from partially masked inputs.
- **Rotation Prediction:** learning representations by predicting image rotations.
- **SimCLR:** contrastive learning using augmented views of images.
- **Relative Patch Position Prediction:** learning spatial relationships between image patches.

## Experimental Protocol

Experiments are conducted on two datasets:

- CIFAR-10
- STL-10

The evaluation follows a linear probing protocol:

1. Self-supervised pre-training of a visual encoder.
2. Freezing the encoder parameters.
3. Extracting visual representations.
4. Training a linear classifier on labeled data.
5. Evaluating classification performance on the test set.

The experiments also investigate the impact of labeled data availability and computational constraints on representation quality.

## Implementation and Contributions

- Comparative evaluation of different self-supervised learning strategies.
- Implementation of a relative patch position prediction task inspired by Doersch et al. (2015).
- Adaptation of SimCLR training to a single NVIDIA T4 GPU with a reduced batch size.
- Analysis of representation quality, classification accuracy and computational efficiency.

## Results

Top-1 test accuracy (%) using linear evaluation:

| SSL Method | CIFAR-10 | STL-10 |
|---|---:|---:|
| SimCLR | 92.8 | 52.8 |
| Rotation Prediction | 79.9 | 71.8 |
| Relative Patch Position | 74.2 | 65.3 |
| Context Encoder | 45.8 | 47.2 |

### Key Findings

- Relative patch position prediction improves STL-10 classification accuracy by **15.4 percentage points** compared to an untrained encoder (49.9%).
- The relative patch position task is approximately **5.6 times faster per epoch** than rotation prediction in the reported experiments.
- SimCLR performance is sensitive to the computational budget and training configuration.
- The availability of labeled data affects downstream linear evaluation performance.

Note: CIFAR-10 experiments for SimCLR, Rotation Prediction and Context Encoder use provided pre-trained models. STL-10 pre-training is performed under a substantially smaller computational budget. The results should therefore not be interpreted as a strictly controlled comparison across datasets.

## Technologies

- Python
- PyTorch
- Hugging Face Datasets
- NumPy
- Pandas
- Matplotlib
- Google Colab (NVIDIA T4 GPU)

## Notebook

The implementations, experiments, visualizations and analysis are available in:

[selfsupervised_demos.ipynb](selfsupervised_demos.ipynb)

## References

- Doersch et al. (2015). *Unsupervised Visual Representation Learning by Context Prediction.*
- Pathak et al. (2016). *Context Encoders: Feature Learning by Inpainting.*
- Gidaris et al. (2018). *Unsupervised Representation Learning by Predicting Image Rotations.*
- Chen et al. (2020). *A Simple Framework for Contrastive Learning of Visual Representations.*

