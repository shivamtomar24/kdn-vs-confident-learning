# kdn-vs-confident-learning
A comparative experiment for detecting mislabeled data using KDN and Confident Learning.

## Overview
This project compares two label-noise detection methods:
- K-Disagreeing Neighbours (KDN)
- Confident Learning (using Cleanlab)

The experiment investigates how both methods perform under symmetric and asymmetric label noise.

## Dataset
- Dataset: UCI Dry Bean
- Original samples: 13,611
- Samples used: 5,000
- Features: 16 numerical features
- Classes: 7

## Methods

### KDN
Uses K=5 nearest neighbours. A sample is flagged when more than 50% of its neighbours disagree with its observed label.

### Confident Learning
Uses a Random Forest classifier, five-fold cross-validation, out-of-fold predicted probabilities, and Cleanlab's `find_label_issues`.

## Experimental Setup
- Noise types: Symmetric and asymmetric
- Noise rates: 10%, 20%, 30%, and 40%
- Random seeds: 10 per configuration
- Total noisy datasets: 80
- Evaluation metrics: Precision, Recall, F1-score, and PON

## Results
The experiment found that:
- Confident Learning achieved higher F1-scores under symmetric noise.
- KDN achieved higher F1-scores under the simulated asymmetric noise.

These findings apply to this experimental setup and should not be generalised to all datasets.

## How to Run

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in order.
4. Use the interactive experiment to change the noise type and noise rate.

## Limitations
- Only one dataset and a 5,000-sample subset were used.
- Noise was artificially generated.
- Only two detection methods were compared.
- No formal statistical significance testing was performed.

## Research Reference
Nazaretyan, L., Leser, U., & Kircher, M. (2025).
Benchmarking machine learning methods for the identification of mislabeled data.
Artificial Intelligence Review, 58, 310.
https://doi.org/10.1007/s10462-025-11293-9
