📊 Sentiment Analysis & Topic Modeling Analysis

This project performs text preprocessing, sentiment analysis, topic detection, and visualization on user reviews or other text datasets. It includes steps for cleaning, analyzing, and visualizing text data with Python.

🚀 Features

✅ Load and clean raw text data (.csv or .xlsx)

✅ Preprocess text: tokenization, lowercasing, stopword removal, special character removal

✅ Sentiment analysis with TextBlob (Positive / Negative / Neutral classification)

✅ Save results to Excel (processed_output.xlsx, sentiment.xlsx)

✅ Generate visualizations:

Pie chart of sentiment distribution

Bar charts of sentiment per topic

WordClouds per topic

✅ Topic detection (UI/UX, Performance, Features, Pricing, Support) using keyword matching

✅ Basic topic modeling with TF-IDF + NMF

📂 Project Structure
.
├── GBA.xlsx                        # Example dataset (optional)
├── dataset_google-play-scraper.csv # Raw input dataset (example)
├── processed_output.xlsx            # Cleaned text data
├── processed_with_sentiment.xlsx    # Sentiment scores & categories
├── sentiment.xlsx                   # Final dataset with sentiments
├── main_notebook.ipynb              # Jupyter notebook (if you used one)
├── sentiment_analysis.py            # Python script version (optional)
└── README.md                        # Project documentation

⚙️ Installation

Clone this repository:

git clone https://github.com/your-username/sentiment-pipeline.git
cd sentiment-pipeline


Install dependencies:

pip install -r requirements.txt

Requirements

pandas

numpy

nltk

textblob

matplotlib

scikit-learn

wordcloud

openpyxl

(You can generate a requirements.txt by running:

pip freeze > requirements.txt
```)

---

## 🛠️ Usage

1. Place your dataset (`.csv` or `.xlsx`) inside the project folder.  
2. Run the script:
   ```bash
   python sentiment_analysis.py


or use the Jupyter notebook:

jupyter notebook


Processed files (processed_output.xlsx, sentiment.xlsx) will be generated.

📊 Visualizations

Sentiment Distribution Pie Chart

Bar Charts per Topic (UI/UX, Performance, Features, Pricing, Support)

Combined Sentiment by Topic Bar Chart

WordCloud per Topic

📑 Example Workflow

Load dataset → dataset_google-play-scraper.csv

Clean text → remove stopwords, lowercase, strip special chars

Perform sentiment analysis → Positive / Negative / Neutral

Detect topics → UI/UX, Performance, Features, Pricing, Support

Generate visualizations

🔮 Future Improvements

Add deep learning sentiment models (e.g., BERT)

Automate topic modeling with LDA

Deploy as a web app with Streamlit or Flask
