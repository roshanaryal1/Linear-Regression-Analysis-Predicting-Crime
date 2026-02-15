# Linear Regression Analysis: Predicting Crime

A complete **Multiple Linear Regression** analysis that models and predicts regional crime rates from socio-economic indicators using Python.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-green?logo=scikit-learn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📋 Overview

This project investigates how **Education**, **Police presence**, **Income**, and **Inequality** influence regional crime rates. A multiple linear regression model is trained, evaluated, and interpreted using both **scikit-learn** and **statsmodels**.

### Dataset

| Variable       | Role              | Description                    |
|----------------|-------------------|--------------------------------|
| **Education**  | Independent (X₁)  | Average years of education     |
| **Police**     | Independent (X₂)  | Police presence per capita     |
| **Income**     | Independent (X₃)  | Average household income       |
| **Inequality** | Independent (X₄)  | Income inequality index        |
| **Crime**      | Dependent (Y)     | Crime rate (target variable)   |

- **47 observations** across different regions/communities
- **4 predictors** + **1 target** variable

---

## 🔬 Analysis Pipeline

| Step | Description |
|------|-------------|
| 1    | Load and explore the crime dataset using Pandas |
| 2    | Identify and separate independent (X) and dependent (Y) variables |
| 3    | Check linearity assumptions with scatter plots and correlation heatmap |
| 4    | Split data into training (70%) and testing (30%) sets |
| 5    | Fit Multiple Linear Regression and extract model parameters |
| 6    | Evaluate and discuss results (R², RMSE, p-values, regression equation) |

---

## 📊 Key Visualizations

- **Scatter plots** with regression lines for each predictor vs Crime
- **Correlation heatmap** showing inter-variable relationships
- **Actual vs Predicted** plot for test-set evaluation

---

## 🛠️ Tech Stack

| Library          | Purpose                                          |
|------------------|--------------------------------------------------|
| `pandas`         | Data manipulation and exploration                |
| `numpy`          | Numerical operations                             |
| `matplotlib`     | Static plotting                                  |
| `seaborn`        | Statistical visualizations                       |
| `scikit-learn`   | Train/test split, Linear Regression, R², RMSE    |
| `statsmodels`    | OLS regression with detailed statistical output  |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or VS Code with Jupyter extension

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/roshanaryal1/Linear-Regression-Analysis-Predicting-Crime.git
   cd Linear-Regression-Analysis-Predicting-Crime
   ```

2. **Create a virtual environment** (recommended)

   ```bash
   python -m venv venv
   source venv/bin/activate        # macOS / Linux
   # venv\Scripts\activate          # Windows
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Launch the notebook**

   ```bash
   jupyter notebook "pridicting crime.ipynb"
   ```

   Or open directly in **VS Code** with the Jupyter extension.

---

## 📈 Results Summary

The model produces:

- **Regression coefficients** for each predictor with direction and magnitude of effect
- **R² score** on both training and testing sets to assess explanatory power
- **RMSE** to quantify average prediction error
- **OLS summary** (statsmodels) including p-values, t-statistics, F-statistic, and Adjusted R²

### Regression Equation

$$\text{Crime} = \beta_0 + \beta_1 \times \text{Education} + \beta_2 \times \text{Police} + \beta_3 \times \text{Income} + \beta_4 \times \text{Inequality}$$

> Run the notebook to see the fitted coefficients and full statistical output.

---

## 📂 Project Structure

```
Linear-Regression-Analysis-Predicting-Crime/
├── pridicting crime.ipynb   # Main analysis notebook
├── requirements.txt         # Python dependencies
├── LICENSE                  # MIT License
└── README.md                # Project documentation (this file)
```

---

## 🔍 Interpretation Guide

| Metric               | Meaning |
|-----------------------|---------|
| **R²**               | Proportion of variance in Crime explained by the model (0–1) |
| **Adjusted R²**      | R² adjusted for number of predictors — penalises overfitting |
| **F-statistic**      | Overall model significance (p < 0.05 → significant) |
| **Coefficients**     | Change in Crime per one-unit increase in that predictor |
| **p-value (P>\|t\|)**| Significance of each predictor (< 0.05 → significant) |
| **RMSE**             | Average prediction error in the same units as Crime |

---

## ⚠️ Limitations

- Small sample size (n = 47) — interpret statistical tests with caution
- No feature scaling or regularisation applied
- Assumes linear relationships between predictors and target
- For causal inference, additional domain knowledge and data are required

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Roshan Aryal**
- GitHub: [@roshanaryal1](https://github.com/roshanaryal1)
