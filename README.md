# Classification with Scikit-Learn

A comprehensive practical learning project exploring classification algorithms using Scikit-Learn. This project demonstrates fundamental and advanced classification concepts through hands-on Jupyter notebook exercises.

## Project Overview

This repository contains six Jupyter notebooks that progressively introduce classification concepts, from basic logistic regression to multi-class classification problems. Each notebook focuses on specific aspects of machine learning classification with practical implementations.

## Learning Objectives

- Understand logistic regression fundamentals and implementation
- Master the sigmoid function and decision boundaries
- Learn proper train-test splitting and model evaluation
- Apply classification to real-world datasets
- Implement multi-class classification strategies

## Notebooks Structure

### [Notebook 01: Logistic Regression in Scikit-learn](Notebook_01.ipynb)
**Topics Covered:**
- Basic logistic regression implementation
- Model fitting and prediction
- Understanding coefficients and intercepts
- Probability predictions vs class predictions

**Key Concepts:**
- `LogisticRegression()` class
- `fit()`, `predict()`, and `predict_proba()` methods
- Model scoring and evaluation

### [Notebook 02: Sigmoid Function](Notebook_02.ipynb)
**Topics Covered:**
- Mathematical foundation of the sigmoid function
- Visualizing different sigmoid curves
- Understanding how coefficients affect curve shape
- Relationship between linear combinations and probabilities

**Key Concepts:**
- Sigmoid function: `1/(1 + exp(-x))`
- Effect of coefficients on curve steepness and position
- Matplotlib visualization techniques

### [Notebook 03: Decision Boundaries](Notebook_03.ipynb)
**Topics Covered:**
- Implementing custom prediction functions
- Visualizing decision boundaries in 1D and 2D
- Understanding the 0.5 probability threshold
- Manual implementation vs Scikit-learn comparison

**Key Concepts:**
- Decision boundary visualization
- Custom `predict_probability()` and `predict_class()` functions
- 2D classification with contour plots
- Model verification techniques

### [Notebook 04: Train-Test Split](Notebook_04.ipynb)
**Topics Covered:**
- Proper data splitting methodologies
- Avoiding data leakage
- Model validation techniques
- Performance evaluation metrics

**Key Concepts:**
- `train_test_split()` function
- Random state for reproducibility
- Stratified splitting for balanced datasets

### [Notebook 05: Breast Cancer Prediction](Notebook_05.ipynb)
**Topics Covered:**
- Real-world dataset application
- Data preprocessing and cleaning
- Handling missing values
- Feature analysis and selection
- Model performance evaluation

**Key Concepts:**
- Medical diagnosis classification
- Data quality assessment
- Feature importance analysis
- Practical model deployment considerations

### [Notebook 06: Multi-class Classification](Notebook_06.ipynb)
**Topics Covered:**
- Extending binary classification to multiple classes
- One-vs-Rest (OvR) strategy implementation
- Custom multi-class classifier development
- Performance evaluation for multi-class problems

**Key Concepts:**
- One-vs-Rest classification strategy
- Iris dataset classification
- Multi-class performance metrics
- Custom implementation vs Scikit-learn comparison

## Prerequisites

### Required Libraries
```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.datasets import make_classification, load_breast_cancer, load_iris
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, accuracy_score
```

### Python Environment
- Python 3.7+
- Jupyter Notebook or JupyterLab
- NumPy
- Matplotlib
- Pandas
- Scikit-learn

## Installation

1. **Clone the repository:**
```bash
git clone https://learn.zone01kisumu.ke/git/barraotieno/classification.git
cd classification
```

2. **Install required packages:**
```bash
pip install numpy matplotlib pandas scikit-learn jupyter
```

3. **Launch Jupyter:**
```bash
jupyter notebook
```

## Usage

1. **Sequential Learning:** Work through notebooks in order (01-06) for structured learning progression
2. **Individual Topics:** Jump to specific notebooks for targeted learning
3. **Experimentation:** Modify parameters and datasets to deepen understanding

## Key Learning Outcomes

By completing this project, you will:

- **Understand Classification Fundamentals:** Grasp the mathematical foundation of logistic regression and sigmoid functions
- **Master Scikit-learn:** Become proficient with essential classification tools and methods
- **Visualize Decision Boundaries:** Create compelling visualizations to understand model behavior
- **Handle Real Data:** Work with actual datasets including preprocessing and evaluation
- **Implement Multi-class Solutions:** Extend binary classification to complex multi-class problems
- **Best Practices:** Learn proper model validation, evaluation, and deployment considerations

## Advanced Topics Explored

- Custom algorithm implementation from scratch
- Comparison between manual and library implementations
- Performance visualization and interpretation
- Real-world dataset challenges and solutions
- Multi-class classification strategies

## Project Structure

```
classification/
├── README.md                 # This documentation
├── Notebook_01.ipynb        # Logistic regression basics
├── Notebook_02.ipynb        # Sigmoid function exploration
├── Notebook_03.ipynb        # Decision boundary visualization
├── Notebook_04.ipynb        # Train-test splitting
├── Notebook_05.ipynb        # Breast cancer prediction
└── Notebook_06.ipynb        # Multi-class classification
```

## Contributing

This is a learning project. Feel free to:
- Experiment with different parameters
- Try additional datasets
- Implement variations of the algorithms
- Add new visualization techniques

## Resources

- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Logistic Regression Theory](https://en.wikipedia.org/wiki/Logistic_regression)
- [Machine Learning Course Materials](https://www.coursera.org/learn/machine-learning)

## License

This project is for educational purposes. Feel free to use and modify for learning.

---

**Happy Learning!** 🚀

*This project demonstrates practical machine learning classification concepts using Python and Scikit-learn. Each notebook builds upon previous concepts while introducing new techniques and real-world applications.*
