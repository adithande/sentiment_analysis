# Sentiment Analysis & Review Intelligence using NLP

## Project Overview

Customer reviews contain valuable insights about products, services, and customer satisfaction.

Companies such as Amazon, Flipkart, Zomato, Netflix, and Swiggy analyze customer reviews to understand sentiment, improve products, and enhance customer experience.

In this project, Natural Language Processing (NLP) techniques were used to classify movie reviews as positive or negative using TF-IDF vectorization and machine learning models.

The project compares:

- Multinomial Naive Bayes
- Logistic Regression

and identifies the most influential positive and negative words driving customer sentiment.

---

## Business Problem

Organizations receive thousands of customer reviews daily.

Manually reading and categorizing reviews is not scalable.

The objective is to build a machine learning model that can:

- Automatically classify reviews as Positive or Negative
- Identify customer satisfaction trends
- Detect common complaints
- Support product improvement decisions
- Generate business insights from textual data

---

## Dataset

### IMDb Movie Reviews Dataset

Dataset Source:

[:contentReference\[oaicite:0\]{index=0}](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews?)

### Dataset Summary

| Metric | Value |
|----------|----------:|
| Total Reviews | 50,000 |
| Positive Reviews | 25,000 |
| Negative Reviews | 25,000 |
| Features after TF-IDF | 5,000 |

The dataset is perfectly balanced, making it suitable for sentiment classification.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Regular Expressions (Regex)
- TF-IDF Vectorization
- Jupyter Notebook

---

# Project Workflow

Data Loading

↓

Exploratory Data Analysis

↓

Text Cleaning

↓

TF-IDF Vectorization

↓

Train-Test Split

↓

Naive Bayes Model

↓

Logistic Regression Model

↓

Model Comparison

↓

Word Importance Analysis

↓

Business Insights

---

# Exploratory Data Analysis

## Class Distribution

| Sentiment | Count |
|------------|----------:|
| Positive | 25,000 |
| Negative | 25,000 |

### Insight

The dataset is balanced, eliminating the need for resampling techniques.

---

## Review Length Analysis

| Metric | Value |
|----------|----------:|
| Average Length | 1,309 Characters |
| Median Length | 970 Characters |
| Maximum Length | 13,704 Characters |

### Insight

Reviews are detailed and contain sufficient information for sentiment prediction.

---

# Text Preprocessing

The following cleaning steps were applied:

### Text Cleaning

- Converted text to lowercase
- Removed HTML tags
- Removed special characters
- Removed punctuation
- Removed numerical values

### Example

Original Review:

```text
Amazing movie! <br /> One of the best films ever.
```

Cleaned Review:

```text
amazing movie one of the best films ever
```

---

# Feature Engineering

## TF-IDF Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) converts text into numerical features.

Parameters:

```python
TfidfVectorizer(
    stop_words='english',
    max_features=5000
)
```

Output Shape:

```text
(50000, 5000)
```

Meaning:

- 50,000 reviews
- 5,000 most important words

---

# Model 1: Multinomial Naive Bayes

## Results

### Confusion Matrix

```text
[[4181  780]
 [ 763 4276]]
```

### Accuracy

```text
84.57%
```

### Interpretation

- Correctly classified 8,457 reviews
- Fast and efficient baseline NLP model
- Performs well on text classification tasks

---

# Model 2: Logistic Regression

## Results

### Confusion Matrix

```text
[[4294  667]
 [ 503 4536]]
```

### Accuracy

```text
88.30%
```

### Interpretation

- Correctly classified 8,830 reviews
- Outperformed Naive Bayes
- Better separation between positive and negative sentiment

---

# Model Comparison

| Model | Accuracy |
|----------|----------:|
| Multinomial Naive Bayes | 84.57% |
| Logistic Regression | **88.30%** |

### Best Model

✅ Logistic Regression

Reasons:

- Higher accuracy
- Better overall classification performance
- Stronger sentiment separation

---

# Most Positive Words

The model identified the following words as strong indicators of positive sentiment:

| Word | Coefficient |
|----------|----------:|
| great | 7.08 |
| excellent | 6.66 |
| best | 5.12 |
| wonderful | 4.96 |
| perfect | 4.86 |
| amazing | 4.82 |
| favorite | 4.52 |
| brilliant | 4.46 |
| loved | 4.36 |
| hilarious | 4.15 |

---

# Most Negative Words

The model identified the following words as strong indicators of negative sentiment:

| Word | Coefficient |
|----------|----------:|
| worst | -9.87 |
| waste | -8.12 |
| awful | -7.32 |
| bad | -7.03 |
| boring | -6.47 |
| poor | -5.73 |
| terrible | -5.64 |
| poorly | -5.30 |
| dull | -5.21 |
| worse | -5.15 |

---

# Visualizations

## Top Positive Words

![Top Positive Words](assets/top_positive.png)

---

## Top Negative Words

![Top Negative Words](assets/top_negative.png)

---

# Business Insights

## Positive Reviews

Frequently associated with:

- Great
- Excellent
- Amazing
- Perfect
- Favorite

These words indicate strong customer satisfaction.

---

## Negative Reviews

Frequently associated with:

- Worst
- Waste
- Awful
- Boring
- Terrible

These words highlight dissatisfaction and potential improvement areas.

---

# Real-World Applications

This type of sentiment analysis can be used by:

### E-commerce

- Amazon
- Flipkart

To analyze product reviews.

### Food Delivery

- Swiggy
- Zomato

To analyze restaurant feedback.

### Entertainment

- Netflix
- Prime Video

To analyze viewer opinions.

### Customer Support

To classify customer complaints automatically.

---

# Key Findings

## Logistic Regression Outperformed Naive Bayes

Accuracy improved from:

```text
84.57% → 88.30%
```

---

## TF-IDF is Highly Effective

Simple TF-IDF features provided strong predictive performance.

---

## Word Importance Provides Explainability

Businesses can understand why reviews are classified as positive or negative.

---

## Customer Feedback Can Be Automated

Thousands of reviews can be analyzed in seconds.

---

# Future Improvements

Potential enhancements:

- Word Clouds
- N-grams (Bi-grams and Tri-grams)
- Hyperparameter Tuning
- Random Forest Classification
- XGBoost Classification
- BERT Transformer Models
- Aspect-Based Sentiment Analysis
- Real-Time Review Monitoring Dashboard

---


# Skills Demonstrated

- Natural Language Processing (NLP)
- Text Cleaning
- Regular Expressions
- TF-IDF Vectorization
- Sentiment Analysis
- Naive Bayes
- Logistic Regression
- Feature Importance Analysis
- Business Intelligence
- Customer Review Analytics

---

## Author

**Aditya Hande**

Machine Learning & Data Science Portfolio Project