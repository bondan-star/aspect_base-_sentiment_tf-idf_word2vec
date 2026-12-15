# Aspect-Based Sentiment Analysis (ABSA) of BRImo and Livin' by Mandiri Using TF-IDF, Word2Vec, and SVM

## Overview

This repository contains a Natural Language Processing (NLP) and Machine Learning project focused on **Aspect-Based Sentiment Analysis (ABSA)** of user reviews from two Indonesian mobile banking applications: **BRImo** and **Livin' by Mandiri**.

The project explores text representation techniques using **TF-IDF** and **Word2Vec**, combined with a **Support Vector Machine (SVM)** classifier to analyze sentiment in user reviews.

The primary objective is to investigate user opinions and identify sentiment patterns associated with different aspects of mobile banking applications.

## Project Objectives

- Analyze user reviews of BRImo and Livin' by Mandiri.
- Apply Natural Language Processing techniques to process Indonesian text.
- Explore TF-IDF and Word2Vec for text representation.
- Implement Support Vector Machine (SVM) for sentiment classification.
- Examine sentiment patterns related to mobile banking application experiences.
- Provide insights into user perceptions and application performance based on review data.

## Applications Analyzed

| Application | Description |
|---|---|
| BRImo | Mobile banking application developed by Bank Rakyat Indonesia (BRI). |
| Livin' by Mandiri | Mobile banking application developed by Bank Mandiri. |

## Methodology

The project focuses on the following methodological components:

### 1. Data Collection
Collect user reviews from the Google Play Store for the BRImo and Livin' by Mandiri applications.

### 2. Data Preprocessing
Prepare textual data for further analysis through text preprocessing techniques, such as:

- Case folding
- Text cleaning
- Tokenization
- Stopword removal
- Stemming
- Duplicate removal

### 3. Feature Extraction

Two text representation approaches are explored:

**TF-IDF (Term Frequency–Inverse Document Frequency)**

Transforms textual data into numerical feature vectors based on the importance of words within documents.

**Word2Vec**

Uses word embeddings to represent words as dense numerical vectors, capturing semantic relationships between words.

### 4. Sentiment Classification

**Support Vector Machine (SVM)**

SVM is used as the machine learning classification algorithm to identify sentiment categories based on the extracted textual features.

### 5. Aspect-Based Sentiment Analysis

The project focuses on examining sentiment associated with different aspects of mobile banking applications, providing more detailed insights than conventional document-level sentiment analysis.

## Repository Structure

```text
aspect_base-_sentiment_tf-idf_word2vec/
│
├── output/
│   └──                 # Generated project outputs
│
├── ABSA_BRImo_Livin_TFIDF_Word2Vec_SVM.ipynb
│                       # Main Jupyter Notebook
│
└── README.md
                        # Project documentation
```

## Technologies & Libraries

The project uses Python and several data science and machine learning libraries.

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Interactive development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| Scikit-learn | Feature extraction and machine learning |
| Gensim | Word2Vec implementation |
| NLTK | Natural Language Processing |
| Sastrawi | Indonesian text stemming |
| Google Play Scraper | Google Play Store review collection |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| WordCloud | Text visualization |

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/bondan-star/aspect_base-_sentiment_tf-idf_word2vec.git
```

### 2. Navigate to the Project Directory

```bash
cd aspect_base-_sentiment_tf-idf_word2vec
```

### 3. Create a Python Environment (Optional)

Using Conda:

```bash
conda create -n absa-project python=3.11
conda activate absa-project
```

### 4. Install Dependencies

```bash
pip install pandas numpy scikit-learn gensim nltk Sastrawi google-play-scraper matplotlib seaborn wordcloud tqdm
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

`ABSA_BRImo_Livin_TFIDF_Word2Vec_SVM.ipynb`

Run the notebook cells sequentially to execute the analysis.

**Note:** The dependencies listed above are the main libraries associated with the project. Additional dependencies may be required depending on the notebook implementation.

## Results & Outputs

Generated files and analysis outputs are organized in the `output/` directory.

The project is intended to provide insights into:

- Sentiment distribution across user reviews.
- Differences in user sentiment between BRImo and Livin' by Mandiri.
- Text representation using TF-IDF and Word2Vec.
- Sentiment classification performance using SVM.
- Aspect-level sentiment patterns.

Detailed experimental results and visualizations can be explored in the Jupyter Notebook.

## Project Type

- Natural Language Processing (NLP)
- Aspect-Based Sentiment Analysis (ABSA)
- Text Mining
- Machine Learning
- Sentiment Classification

## Author

**bondan-star**

GitHub: [https://github.com/bondan-star](https://github.com/bondan-star)

## License

This project is intended for educational, research, and academic purposes.

Please provide appropriate attribution when referencing or reusing this work.
