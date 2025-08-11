Sentiment Analysis of MyPertamina App Reviews
📌 Project Overview
This project analyzes Google Play Store reviews of the MyPertamina Android application to understand public sentiment and feedback.
Data was collected and processed in November 2022, focusing on sentiment classification (positive, negative, neutral) and visualization of results.

The analysis leverages Natural Language Processing (NLP) techniques to perform sentiment analysis and present the findings in various visual formats.

🗂 Features
Data Collection: Scraped Google Play Store reviews of the MyPertamina app.

Data Preprocessing: Cleaning, tokenization, stopword removal, and text normalization.

Sentiment Classification: Analyzed sentiment polarity (Positive, Negative, Neutral).

Data Visualization:

Polarity Distribution

Bar Chart showing sentiment counts

Pie Chart showing sentiment proportion

📊 Visualizations
1. Polarity Distribution

2. Sentiment Bar Chart

3. Sentiment Pie Chart

🛠 Tech Stack
Python

Pandas – Data manipulation

NumPy – Numerical operations

Matplotlib & Seaborn – Data visualization

NLTK / Sastrawi – Text preprocessing

TextBlob / Custom Model – Sentiment analysis

📅 Project Timeline
Data Collection & Cleaning: November 2022

Model Training & Sentiment Analysis: November 2022

Visualization & Reporting: November 2022

📈 Results Summary
Successfully processed all collected reviews from the Google Play Store.

Identified and classified sentiments into Positive, Negative, Neutral.

Generated visual insights to help understand user feedback patterns for MyPertamina.

📂 Repository Structure
css
Copy
Edit
📦 mypertamina-sentiment-analysis
 ┣ 📜 README.md
 ┣ 📜 sentiment_analysis.ipynb
 ┣ 📂 data
 ┃ ┗ 📜 mypertamina_reviews.csv
 ┣ 📂 images
 ┃ ┣ 📜 polarity_image.png
 ┃ ┣ 📜 bar_chart_image.png
 ┃ ┗ 📜 pie_chart_image.png
 ┗ 📂 src
    ┗ 📜 preprocessing.py
🚀 How to Run
Clone this repository:

bash
Copy
Edit
git clone https://github.com/username/mypertamina-sentiment-analysis.git
Install required dependencies:

bash
Copy
Edit
pip install -r requirements.txt
Run the Jupyter Notebook:

bash
Copy
Edit
jupyter notebook sentiment_analysis.ipynb
📜 License
This project is licensed under the MIT License.
