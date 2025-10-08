# Customer Satisfaction Analysis using Text Analytics

This project was developed as part of **Assignment** for the Innovation and Marketing Analytics course.  
It focuses on analyzing customer satisfaction using **text analytics**, **sentiment modeling**, and **machine learning** techniques.

> ⚠️ **Note:**  
> The dataset used in this project contains sensitive information and **is not publicly shared**.  
> This repository includes only the **Jupyter Notebook** with analytical workflow and documentation.

---

## 🎯 Project Objective

To explore customer satisfaction and feedback trends through data-driven text analysis.  
The project aims to identify key factors affecting satisfaction and provide insights for improving customer experience.

---

## 🧠 Methodology Overview

1. **Data Cleaning & Preprocessing**  
   - Handling missing values, duplicates, and text normalization  
   - Tokenization, stopword removal, and lemmatization  

2. **Exploratory Data Analysis (EDA)**  
   - Visualization of rating distributions, keyword frequencies, and sentiment patterns  
   - Identification of customer feedback trends  

3. **Sentiment Analysis**  
   - Application of NLP sentiment scoring (e.g., VADER / TextBlob)  
   - Comparison between sentiment polarity and actual satisfaction ratings  

4. **Topic Modeling (NLP)**  
   - Extracting common themes using Latent Dirichlet Allocation (LDA)  
   - Identifying major topics that influence positive or negative sentiment  

5. **Predictive Modeling**  
   - Building classification models to predict customer satisfaction levels  
   - Algorithms tested: Logistic Regression, Random Forest, Gradient Boosting  
   - Evaluation metrics: Accuracy, Precision, Recall, F1-score  

6. **Insights & Recommendations**  
   - Summary of key satisfaction drivers  
   - Suggestions for improving communication and service quality  

---

## ⚙️ Environment Setup

**Recommended Python version:** 3.10 or later

**Install dependencies:**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk spacy textblob
