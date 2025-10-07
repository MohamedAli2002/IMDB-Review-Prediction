# IMDB Review Prediction

This is a Machine Learning project that predicts the **sentiment** (positive or negative) of movie reviews from the **IMDB dataset**.


## Requirements

- Python 3.12 or later


## Install the required packages

```bash
$ pip install -r requirements.txt
```


## Dataset Description

- The dataset used is the IMDB Dataset of 50K Movie Reviews, which contains 50,000 rows and 2 columns (review text and sentiment). You can download it from [Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews/data)

## Data Preprocessing

- Removed all non-alphabetic characters (keeping only **a-z** and **A-Z**).
- Converted all text to lowercase.
- Tokenized reviews into individual words.
- Removed stopwords and lemmatized each word to its base form.
- Converted a collection of text documents to a matrix of token counts.

## Classification Models

- Random ForestAn ensemble learning method that combines multiple decision trees and reduce overfitting. Capable of handling complex, non-linear patterns in data. 

- XGBoost : An optimized gradient boosting algorithm that builds trees sequentially to minimize errors. Known for its speed and strong predictive performance. Achieved competitive performance but didn’t surpass Logistic Regression

- Logistic Regression: A linear model commonly used for binary classification tasks. It’s simple, interpretable, and often performs surprisingly well on high-dimensional text data. Achieved the highest accuracy among all models, showing that linear decision boundaries were sufficient to separate positive and negative reviews effectively.

## Cross-Validation

- Used **k-fold cross-validation** to ensure that the model generalizes well to unseen data and to reduce the risk of overfitting.


## Evaluation

|Metric      | Random Forest   | XGBoost    |   Logistic Regression      |
| :-------:  | :------:        | :-------:   |:-------:                    |
| Accuracy  | 0.84            | 0.85       |0.87                        |
| Precision | 0.84            | 0.84       |0.86                        |
| Recall    | 0.83            | 0.87       |0.88                        |
| F1 Score  | 0.83            | 0.85       |0.87                        |


## Conclusion
Based on the results, **Logistic Regression** achieved the best overall performance, slightly outperforming both **Random Forest** and **XGBoost**.
This indicates that simple linear models can be highly effective for text-based sentiment analysis.

In future work, I plan to experiment with **Deep Learning** models such as **LSTMs** or **Transformers** to further improve performance.
