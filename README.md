# Twitter Sentiment Analysis

## How to set up a project:

python3.10.19 -m venv .venv

pip install --upgrade pip

pip install -r requirements.txt

source .venv/bin/activate

kaggle datasets download -d jp797498e/twitter-entity-sentiment-analysis -p data --unzip

## Project structure



To upload the remianing folders download from [GDrive](https://drive.google.com/drive/folders/1SnDzZLfS2PJc4-ASSF78RkC7gXJAuZuW?usp=share_link)



```text
SENTIMENT_ANALYSIS/
├── data/
├── mlruns/
├── models/
│   ├── bert_sentiment_model/
│   ├── evalml_sentiment_model/
│   ├── robert_sentiment_model/
│   └── tfidf_sentiment_model/
├── results/
├── .gitignore
├── config_mlflow.yaml
├── eda.ipynb
├── README.md
├── requirements.txt
└── sentiment.ipynb
