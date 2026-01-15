# Twitter Sentiment Analysis

## How to set up a project:

python3 -m venv .venv

pip install --upgrade pip

pip install -r requirements.txt

.venv/bin/activate

kaggle datasets download -d jp797498e/twitter-entity-sentiment-analysis -p data --unzip

## Project structure



To upload the remianing folders download from [GDrive](https://drive.google.com/drive/folders/1SnDzZLfS2PJc4-ASSF78RkC7gXJAuZuW?usp=share_link)
SENTIMENT_ANALYSIS/
├── .venv/                     # Primary Python virtual environment
├── venv/                      # Secondary/redundant virtual environment
├── data/                      # Raw and processed datasets (CSV files)
├── mlruns/                    # MLflow tracking database (logs, parameters, metrics)
├── models/                    # Exported model artifacts for deployment
│   ├── bert_sentiment_model/  # BERT weights, configuration, and tokenizer
│   ├── evalml_sentiment_model/# Serialized EvalML pipeline (.pkl)
│   ├── robert_sentiment_model/# RoBERTa weights and tokenizer files
│   └── tfidf_sentiment_model/ # Baseline TF-IDF + Naive Bayes pipeline (.pkl/.joblib)
├── results/                   # Output directory for plots, matrices, and reports
├── .gitignore                 # Specifies intentionally untracked files (mlruns, venv, etc.)
├── config_mlflow.yaml         # Configuration file for MLflow tracking URI and experiments
├── eda.ipynb                  # Notebook for Exploratory Data Analysis
├── sentiment.ipynb            # Main notebook for training, evaluation, and comparison
├── README.md                  # Project documentation and summary of findings
└── requirements.txt           # Project dependencies (transformers, evalml, mlflow, etc.)
