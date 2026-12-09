# Telco Customer Churn Machine Learning

An exploratory machine learning project for predicting whether a telecom customer will churn.
The project uses the IBM Telco Customer Churn dataset to study customer behavior and evaluate
classification models.

## Dataset

This project uses the
[Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

Download `WA_Fn-UseC_-Telco-Customer-Churn.csv` and place it in `data/`:

```text
telco-churn-ml/
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── notebooks/
├── figures/
└── README.md
```

## Setup

Create a virtual environment and install the core Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

For reproducible environment setup, install dependencies from `requirements.txt` once that file
has been added to the project:

```bash
pip install -r requirements.txt
```

## Project Workflow

The planned analysis includes:

1. Load and inspect the customer data.
2. Clean invalid or missing values.
3. Perform exploratory data analysis.
4. Engineer features and prepare train/test splits.
5. Train and compare churn classification models.
6. Evaluate models using accuracy, precision, recall, F1 score, and ROC-AUC.
7. Save reusable visualizations and final model artifacts.

## Usage

Start Jupyter after activating the virtual environment:

```bash
jupyter notebook
```

Run the notebooks from the `notebooks/` directory. Exploratory figures can be written to
`figures/`.

## Repository Status

The repository is in its initial setup stage. The dataset, notebooks, source modules, and
dependency manifest will be added as the analysis progresses.

## License

License information has not been added yet.
