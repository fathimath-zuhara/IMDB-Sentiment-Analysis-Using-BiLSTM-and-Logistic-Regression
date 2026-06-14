# IMDB Sentiment Analysis Using Logistic Regression and BiLSTM

## Project Overview

This project performs sentiment analysis on IMDB movie reviews using Natural Language Processing (NLP) and Deep Learning techniques. The objective is to classify movie reviews as **Positive** or **Negative**.

The project includes:

* Data preprocessing and text cleaning
* Exploratory Data Analysis (EDA)
* TF-IDF Vectorization
* Logistic Regression Model
* BiLSTM Deep Learning Model
* Model Evaluation and Comparison
* Gradio-based Deployment Interface


## Dataset

**Dataset:** IMDB Movie Reviews Dataset

* Total Reviews: 50,000
* Classes:

  * Positive
  * Negative


## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* NLTK
* Scikit-learn
* TensorFlow / Keras
* Gradio
* WordCloud


## Project Workflow

### 1. Data Understanding & Preparation

* Dataset Loading
* Missing Value Check
* Class Distribution Analysis
* Text Length Analysis
* Word Cloud Visualization
* N-Gram Analysis
* Text Cleaning and Preprocessing
* Train / Validation / Test Split

### 2. Model Development & Training

#### Logistic Regression

* TF-IDF Vectorization
* Logistic Regression Training

#### BiLSTM Model

* Tokenization
* Sequence Padding
* Embedding Layer
* Bidirectional LSTM
* Dropout Regularization
* Early Stopping

### 3. Evaluation & Analysis

* Accuracy
* Precision
* Recall
* F1 Score
* Classification Report
* Confusion Matrix
* ROC-AUC Score
* ROC Curve
* Learning Curves
* Error Analysis
* Model Comparison

### 4. Optimization & Deployment

* Model Saving (.h5)
* Tokenizer Saving (.pkl)
* Model Size Analysis
* Gradio Deployment


## Model Performance

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 89.75%   |
| BiLSTM              | 88.53%   |


## Project Structure

IMDB-Sentiment-Analysis/

├── IMDB_Sentiment_Analysis.ipynb

├── requirements.txt

├── README.md

└── screenshots/

## Screenshots

### Class Distribution

![Class Distribution](screenshots/class_distribution.png)

### Word Cloud

![Word Cloud](screenshots/wordcloud.png)

### N-Gram Analysis

![N-Gram Analysis](screenshots/ngram_analysis.png)

### Confusion Matrix

![Confusion Matrix](screenshots/confusion_matrix.png)

### Learning Curve

![Learning Curve](screenshots/learning_curve.png)

### Model Comparison

![Model Comparison](screenshots/model_comparison.png)

### Gradio Deployment

![Gradio App](screenshots/gradio_app.png)


## How to Run

1. Clone the repository.
2. Install dependencies from requirements.txt.
3. Open the Jupyter Notebook.
4. Run all cells sequentially.
5. Launch the Gradio interface for predictions.


## Future Improvements

* Experiment with GRU and Transformer models.
* Hyperparameter tuning.
* Deploy using Streamlit or Flask.
* Improve model optimization for mobile deployment.


## Author
**Fathimath Zuhara**
