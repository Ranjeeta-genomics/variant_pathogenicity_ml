# Machine Learning for Variant Pathogenicity Prediction

## Overview
A machine learning pipeline for predicting whether genetic variants are pathogenic or benign using a Random Forest classifier.

## Dataset
- Total variants: 20
- Features: 8 genomic features
- Target: Pathogenic status (0 = benign, 1 = pathogenic)

## Model
Random Forest Classifier with 100 trees and 80/20 train/test split.

## Results
- Training Accuracy: 100%
- Test Accuracy: 100%
- Sensitivity: 1.0
- Specificity: 1.0
- Precision: 1.0

## Quick Start
Rscript analysis/ml_pathogenicity_model.R

## Output Files
- results/figures/feature_importance.png
- results/figures/prediction_distribution.png
- results/tables/model_summary.csv
- results/tables/feature_importance.csv
- results/tables/test_predictions.csv

## Author
Ranjeeta Gupta
MSc Genomics, University of Southampton
Email: gupta04ranjeeta@gmail.com

## License
MIT License
