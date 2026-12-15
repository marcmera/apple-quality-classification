# Apple Quality Classification

A Machine Learning project focused on classifying apple quality and identifying the most relevant apple attributes using Python and Scikit-learn.

The goal is to predict whether an apple is good or bad, compare different classification algorithms and check whether feature selection improves their performance.

## Project Overview

The dataset contains 3999 apple samples, each classified as **good** or **bad**.

Each sample includes seven numerical features:

- Size
- Weight
- Sweetness
- Crunchiness
- Juiciness
- Ripeness
- Acidity

## Technologies Used

- **Python** – Programming language.
- **NumPy** – Data loading and manipulation.
- **Matplotlib** – Data visualization.
- **Scikit-learn** – Feature selection, classification algorithms and model evaluation.
- **Jupyter Notebook** – Interactive development and analysis.

## Project Structure

```text
apple-quality-classification/
│
├── data/
│   └── apple_quality.csv
│
├── notebooks/
│   └── apple_quality_classification.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Project Workflow

### 1. Data Loading and Preparation

- Load the dataset from a CSV file with NumPy.
- Separate the features and the target variable (quality).
- Split the dataset into training (70%) and testing (30%) sets.

### 2. Model Training

Train and compare four classification algorithms:

- Decision Tree
- Support Vector Machine (SVM)
- Random Forest
- Logistic Regression

### 3. Feature Selection

- Score the features with SelectKBest (ANOVA F-test).
- Keep the four best features.
- Train the four models again using only the selected features.

### 4. Model Evaluation

Evaluate and compare the models using:

- **Classification Reports** – Precision, recall, F1-score and support for each class.
- **Confusion Matrices** – Correct and incorrect predictions for each model.
- **Comparison Table** – Performance with all features versus SelectKBest.

## Model Performance

Results obtained on the test set (1200 samples) using all seven features:

| Model                  |  Accuracy | Precision |    Recall |  F1-score |
| ---------------------- | --------: | --------: | --------: | --------: |
| Decision Tree          |     79.6% |     79.6% |     79.6% |     79.6% |
| Support Vector Machine | **88.3%** | **88.3%** | **88.3%** | **88.3%** |
| Random Forest          |     88.2% |     88.2% |     88.2% |     88.2% |
| Logistic Regression    |     73.8% |     73.7% |     73.8% |     73.7% |

*Precision, recall and F1-score correspond to the weighted averages from the classification reports.*

### Feature Selection Comparison

| Model                  | F1-score (all features) | F1-score (SelectKBest) | Difference |
| ---------------------- | ----------------------: | ---------------------: | ---------: |
| Decision Tree          |                   79.6% |                  74.0% |    -5.6 pp |
| Support Vector Machine |                   88.3% |                  79.6% |    -8.8 pp |
| Random Forest          |                   88.2% |                  79.7% |    -8.4 pp |
| Logistic Regression    |                   73.7% |                  70.3% |    -3.4 pp |

### Results and Conclusions

Support Vector Machine and Random Forest achieved the best performance, with very similar results.

Keeping only four features lowered the performance of all four models, so the discarded features also carry useful information.

## Installation

Clone the repository:

```bash
git clone https://github.com/marcmera/apple-quality-classification.git
cd apple-quality-classification
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

The project uses an apple quality dataset.

Place the CSV file inside the `data/` directory:

```text
data/apple_quality.csv
```

The dataset must be available before running the notebook.

## Running the Project

Open the notebook:

```text
notebooks/apple_quality_classification.ipynb
```

Run it using Jupyter Notebook or Visual Studio Code with the appropriate Python environment and Jupyter kernel selected.

## Future Improvements

- Fix `random_state` to make the results reproducible.
- Use stratified train-test splitting.
- Apply cross-validation.
- Scale the features if their ranges differ.
- Try different values of `k` in SelectKBest.
- Optimize model hyperparameters.
- Perform feature importance analysis.

## Author

**Marc Mera**

A Machine Learning project focused on exploring classification algorithms and feature selection using Python and Scikit-learn.
