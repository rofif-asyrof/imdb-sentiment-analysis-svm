# Sentiment Analysis on IMDb Movie Reviews using SVM

## Background
The context of this research is part of an undergraduate thesis (Tulisan Ilmiah/Skripsi) for the Informatics Engineering (S1 Informatika) program at Universitas Gunadarma. This project implements a machine learning pipeline to perform sentiment analysis on movie reviews.

## Dataset
The dataset used in this project is sourced from Kaggle:
[IMDb Dataset Sentiment Analysis in CSV Format](https://www.kaggle.com/datasets/columbine/imdb-dataset-sentiment-analysis-in-csv-format)

**Important Note for Users:**
The dataset is **NOT** included in this repository. To run the notebook, please download the `Train.csv` file manually from the link above and place it in the root folder of this project before executing the code.

## Methodology
The pipeline consists of several key steps executed sequentially:

1. **Preprocessing:** Includes data cleaning (lowercasing, removing special characters/URLs), tokenization, stopword removal, and stemming using the Porter Stemmer.
2. **Labelling:** The sentiment label for each review is generated using the AFINN Lexicon (rule-based), rather than relying on the default labels provided by the dataset. This is a deliberate research design decision to evaluate the performance of lexicon-based labelling combined with supervised learning models.
3. **Feature Extraction:** Term Frequency-Inverse Document Frequency (TF-IDF) is utilized to convert the textual data into numerical vectors.
4. **Model:** A Support Vector Machine (SVM) with a linear kernel is employed as the classifier for the sentiment analysis.

## Known Limitation
**Future Improvement:** The stemming process in this notebook was verified on a sample basis but has not been fully integrated into the TF-IDF vectorization pipeline. Consequently, the TF-IDF feature extraction is executed on text that has undergone cleaning and stopword removal, but has not yet undergone full stemming. Integrating the stemming process seamlessly into the final pipeline is an area for future improvement, which aligns with the recommendations at the end of the Tulisan Ilmiah.

## Installation & Running the Project
Follow these steps to set up the environment and run the project:

1. **Setup Virtual Environment:**
   Create a virtual environment in the project directory:
   ```bash
   python -m venv venv
   ```
   Activate the virtual environment:
   - On Windows: `.\venv\Scripts\activate`
   - On Linux/macOS: `source venv/bin/activate`

2. **Install Dependencies:**
   Install the required libraries listed in `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

3. **Download Dataset:**
   Download `Train.csv` from the Kaggle link provided above and place it in the root folder.

4. **Run the Notebook:**
   Open the notebook using Jupyter and run the cells sequentially:
   ```bash
   jupyter notebook Sentiment_Analysis_SVM.ipynb
   ```

## Evaluation Results
The Support Vector Machine model achieved the following performance metrics:
- **Accuracy:** 87.67%
- **Precision (Positive):** 88.57%
- **Recall (Positive):** 93.05%
- **F1-score (Positive):** 90.76%

*Negative Class Metrics (from classification report):*
- **Precision (Negative):** 86.41%
- **Recall (Negative):** 80.37%
- **F1-score (Negative):** 83.28%
