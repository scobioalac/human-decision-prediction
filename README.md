# Human Decision Prediction

Predicting human decision-making behavior under uncertainty using machine learning.

## Overview

This project analyzes the [choices13k dataset](https://github.com/jcpeterson/choices13k) to understand and predict how humans make decisions when faced with risky choices between gambles.

## Dataset

The choices13k dataset contains human decision rates on 13,006 risky choice problems. Each problem presents participants with two gambles (A and B), and we predict the rate at which participants choose Gamble B.

## Methods

- Feature engineering based on behavioral economics principles
- Multiple ML models: Ridge Regression, Random Forest, XGBoost, Neural Networks
- Hyperparameter optimization with cross-validation

## References

Peterson, J. C., Bourgin, D. D., Agrawal, M., Reichman, D., & Griffiths, T. L. (2021). Using large-scale experiments and machine learning to discover theories of human decision-making. *Science* 372:1209-1214.
