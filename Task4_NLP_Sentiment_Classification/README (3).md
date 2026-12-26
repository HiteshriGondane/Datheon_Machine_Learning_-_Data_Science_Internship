::: {align="center"}
`<img src="https://capsule-render.vercel.app/api?type=waving&color=0:EEE5FA,45:D8C5F0,100:9B79C9&height=220&section=header&text=SENTIMENT%20AI&fontSize=52&fontColor=3F2B5B&fontAlignY=38&desc=UNDERSTANDING%20CUSTOMER%20VOICES&descAlignY=60&descSize=17" width="100%" />`{=html}

### 💜 From customer reviews to intelligent sentiment predictions

![Datheon](https://img.shields.io/badge/DATHEON-INTERNSHIP-7956A8?style=for-the-badge)
![NLP](https://img.shields.io/badge/NLP-TEXT%20CLASSIFICATION-8064B3?style=for-the-badge)
![Python](https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/SCIKIT--LEARN-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**An end-to-end Natural Language Processing project using TF-IDF and
machine learning.**
:::

------------------------------------------------------------------------

## ✨ 01 / Project at a glance

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td align="center" width="25%">
```
### 💬

**10** `<br/>`{=html}Original reviews

```{=html}
</td>
```
```{=html}
<td align="center" width="25%">
```
### 🧾

**3** `<br/>`{=html}Dataset columns

```{=html}
</td>
```
```{=html}
<td align="center" width="25%">
```
### 🧠

**2** `<br/>`{=html}ML classifiers

```{=html}
</td>
```
```{=html}
<td align="center" width="25%">
```
### 🔢

**66** `<br/>`{=html}TF-IDF features

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
  -----------------------------------------------------------------------
  Project detail                      Description
  ----------------------------------- -----------------------------------
  **Project**                         NLP Sentiment Classification using
                                      TF-IDF

  **Internship**                      Datheon --- Artificial
                                      Intelligence, Machine Learning &
                                      Data Science

  **Task**                            Customer review sentiment
                                      classification

  **Dataset**                         Datheon-provided
                                      `sentiment_reviews.csv`

  **Approach**                        Text preprocessing → TF-IDF → model
                                      training → evaluation → prediction

  **Models**                          Multinomial Naive Bayes and
                                      Logistic Regression
  -----------------------------------------------------------------------

> **Dataset note:** The original dataset contains 10 reviews and the
> labels Positive (5), Negative (4), and Neutral (1). Neutral reviews
> are excluded for the binary classification stage, leaving 9 reviews: 5
> Positive and 4 Negative. The dataset supplied for the internship is
> retained unchanged.

------------------------------------------------------------------------

## 🗂️ 02 / Dataset dashboard

::: {align="center"}
   Original dataset    Value
  ------------------ ----------
    Total records      **10**
       Columns         **3**
       Positive       🟢 **5**
       Negative       🔴 **4**
       Neutral        🟡 **1**
:::

### Dataset fields

  Field           Meaning
  --------------- -----------------------------------
  `review_id`     Unique identifier for each review
  `review_text`   Customer's written feedback
  `sentiment`     Original sentiment label

### Sentiment distribution

``` mermaid
pie showData
    title Original dataset sentiment distribution
    "Positive — 5" : 5
    "Negative — 4" : 4
    "Neutral — 1" : 1
```

```{=html}
<details>
```
```{=html}
<summary>
```
🔎 Why is the dataset reduced to 9 rows for classification?
```{=html}
</summary>
```
The original dataset contains three sentiment labels. The notebook
filters out the single Neutral record to perform binary classification
between Positive and Negative. The original source dataset itself is not
replaced or modified.

```{=html}
</details>
```

------------------------------------------------------------------------

## 🔄 03 / NLP workflow

::: {align="center"}
**RAW CUSTOMER REVIEWS**\
⬇️\
**TEXT PREPROCESSING**\
⬇️\
**TF-IDF VECTORIZATION**\
⬇️\
**TRAIN / TEST SPLIT**\
⬇️\
**MODEL TRAINING**\
⬇️\
**MODEL EVALUATION**\
⬇️\
**SENTIMENT PREDICTION**
:::

``` mermaid
flowchart TD
    A["Customer Reviews<br/>sentiment_reviews.csv"] --> B["Text Preprocessing"]
    B --> C["TF-IDF Vectorization"]
    C --> D["Train / Test Data"]
    D --> E["Multinomial Naive Bayes"]
    D --> F["Logistic Regression"]
    E --> G["Evaluation"]
    F --> G
    G --> H["New Review Prediction"]
    style A fill:#EEE5FA,stroke:#8E6BB8,color:#392451
    style B fill:#E4F1FF,stroke:#6095C8,color:#244A70
    style C fill:#E4F6EA,stroke:#5C9B70,color:#245A35
    style E fill:#FFF0D8,stroke:#D49A43,color:#704A13
    style F fill:#FCE4ED,stroke:#C66D91,color:#79314F
    style G fill:#E9E3FF,stroke:#8A75C7,color:#433477
    style H fill:#EEE5FA,stroke:#8E6BB8,color:#392451
```

------------------------------------------------------------------------

## 🧹 04 / Text preprocessing lab

### Before → After

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<th width="50%">
```
RAW CUSTOMER REVIEW
```{=html}
</th>
```
```{=html}
<th width="50%">
```
CLEANED REVIEW
```{=html}
</th>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
`This product is AMAZING! I really loved it.`

```{=html}
</td>
```
```{=html}
<td>
```
**`product amazing really loved`**

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
### What happens to the text?

  -----------------------------------------------------------------------
  Stage                               Purpose
  ----------------------------------- -----------------------------------
  **Lowercase conversion**            Converts text to a consistent
                                      lowercase format

  **HTML / punctuation cleaning**     Removes unwanted markup and
                                      punctuation

  **Tokenization**                    Splits text into individual tokens

  **Stopword removal**                Removes common English stopwords

  **Lemmatization**                   Converts words to their dictionary
                                      form
  -----------------------------------------------------------------------

```{=html}
<details>
```
```{=html}
<summary>
```
🧪 Example: cleaned text output
```{=html}
</summary>
```
``` text
Original:
This product is AMAZING! I really loved it.

Cleaned:
product amazing really loved
```

```{=html}
</details>
```
> **NLP consideration:** Stopword removal can remove negation terms such
> as "not". Negation can change the meaning of a review, so this is an
> important limitation to consider when interpreting predictions.

------------------------------------------------------------------------

## 🔢 05 / TF-IDF feature extraction

### Turning words into numerical features

``` text
CLEANED TEXT
product | amazing | really | loved
             │
             ▼
       TF-IDF VECTORIZER
             │
             ▼
     NUMERICAL FEATURE MATRIX
```

  TF-IDF detail                       Value
  --------------------------- -------------
  Configured `max_features`           5,000
  Actual transformed matrix     **10 × 66**
  Rows                           10 reviews
  Extracted features               66 terms

> `max_features=5000` is the configured upper limit. The actual dataset
> transformation produced 66 features.

```{=html}
<details>
```
```{=html}
<summary>
```
📘 What does TF-IDF do?
```{=html}
</summary>
```
TF-IDF stands for **Term Frequency--Inverse Document Frequency**. It
assigns a numerical weight to words based on their frequency in a
document and how common they are across the document collection. This
representation allows machine-learning models to work with text.

```{=html}
</details>
```

------------------------------------------------------------------------

## 🤖 06 / Model lab

### TWO MODELS · ONE CLASSIFICATION TASK

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td width="50%" valign="top">
```
### 🟠 Multinomial Naive Bayes

A probabilistic classification algorithm often used for text
classification.

**In this project:** Learns patterns from the TF-IDF features to
classify reviews.

```{=html}
</td>
```
```{=html}
<td width="50%" valign="top">
```
### 🔵 Logistic Regression

A supervised learning algorithm that estimates class probabilities for
classification.

**In this project:** Provides a second classifier for comparison.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
### Model evaluation

The notebook evaluates the classifiers using:

  Metric / visual             What it tells us
  --------------------------- --------------------------------------------
  **Accuracy**                Overall proportion of correct predictions
  **Precision**               How many predicted positives are correct
  **Recall**                  How many actual positives are identified
  **F1-score**                Balance between precision and recall
  **Confusion matrix**        Correct and incorrect predictions by class
  **Classification report**   Detailed class-wise metrics

> **Important:** This is a very small dataset. Its evaluation results
> are useful for demonstrating the workflow, but they should not be
> interpreted as reliable real-world performance estimates. Add the
> exact scores from your executed notebook output before publishing this
> README.

------------------------------------------------------------------------

## 💬 07 / Live sentiment prediction

The notebook includes a custom `predict_sentiment()` function.

``` text
       ENTER A CUSTOMER REVIEW
                  │
                  ▼
        TF-IDF TRANSFORMATION
                  │
          ┌───────┴────────┐
          ▼                ▼
     NAIVE BAYES      LOGISTIC REGRESSION
          │                │
          ▼                ▼
      PREDICTION        PREDICTION
          └───────┬────────┘
                  ▼
          POSITIVE / NEGATIVE
```

**Example input**

> "This product is amazing and I love it!"

The function transforms the review using the fitted TF-IDF vectorizer
and returns the model's predicted sentiment. Run the notebook to test
your own review text.

------------------------------------------------------------------------

## 🧰 08 / Technology stack

::: {align="center"}
```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td align="center" bgcolor="#DCEBFF">
```
🐍 **Python**

```{=html}
</td>
```
```{=html}
<td align="center" bgcolor="#D9F3E5">
```
📚 **NLTK**

```{=html}
</td>
```
```{=html}
<td align="center" bgcolor="#FCE4D5">
```
🧠 **Scikit-learn**

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td align="center" bgcolor="#FFF0C9">
```
🐼 **Pandas**

```{=html}
</td>
```
```{=html}
<td align="center" bgcolor="#FBE0EB">
```
🔢 **NumPy**

```{=html}
</td>
```
```{=html}
<td align="center" bgcolor="#E5E0FF">
```
📊 **Matplotlib**

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
:::

  Tool               Role in the project
  ------------------ ---------------------------------------
  **Python**         Main programming language
  **NLTK**           Stopwords and WordNet lemmatization
  **Scikit-learn**   TF-IDF, model training and evaluation
  **Pandas**         Dataset loading and manipulation
  **NumPy**          Numerical operations
  **Matplotlib**     Data and evaluation visualizations

------------------------------------------------------------------------

## 🗃️ 09 / Repository structure

``` text
Datheon_NLP_Sentiment_Classification/
│
├── NLP_Sentiment_Classification_TFIDF.ipynb
├── sentiment_reviews.csv        # Include only if redistribution is permitted
└── README.md
```

If the company-provided CSV cannot be redistributed, keep it out of the
public repository and follow the authorized dataset access instructions.

------------------------------------------------------------------------

## 🚀 10 / Run the project

### 1. Clone the repository

``` bash
git clone https://github.com/HiteshriGondane/Datheon_NLP_Sentiment_Classification.git
```

### 2. Install dependencies

``` bash
pip install pandas numpy nltk scikit-learn matplotlib seaborn jupyter
```

### 3. Launch Jupyter Notebook

``` bash
jupyter notebook
```

### 4. Open the notebook

Open `NLP_Sentiment_Classification_TFIDF.ipynb` and execute the cells in
order. Make sure the dataset is available at the file path expected by
the notebook.

------------------------------------------------------------------------

## 🌟 11 / Project highlights

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td width="50%" valign="top">
```
### 🧹 Text understanding

Applied text cleaning, tokenization, stopword removal and lemmatization.

```{=html}
</td>
```
```{=html}
<td width="50%" valign="top">
```
### 🔢 Feature engineering

Transformed customer reviews into TF-IDF numerical features.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td width="50%" valign="top">
```
### 🤖 Machine learning

Trained and compared two classification algorithms.

```{=html}
</td>
```
```{=html}
<td width="50%" valign="top">
```
### 📈 Evaluation

Used classification metrics and confusion matrices to inspect model
behaviour.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
### What I practised

-   Natural Language Processing fundamentals
-   Text preprocessing and feature extraction
-   Supervised machine-learning classification
-   Model evaluation and comparison
-   Prediction on new text input

------------------------------------------------------------------------

## 💜 12 / Internship acknowledgement

::: {align="center"}
### DATHEON

**Artificial Intelligence, Machine Learning & Data Science Internship**

Project: **NLP Sentiment Classification using TF-IDF**

Built as part of my internship learning journey.

------------------------------------------------------------------------

### 👩‍💻 Hiteshri Gondane

**B.Tech Student · Data Science**

[![GitHub](https://img.shields.io/badge/GitHub-HiteshriGondane-181717?style=for-the-badge&logo=github)](https://github.com/HiteshriGondane)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/hiteshri-gondane-330a06342/)

### 💜 THANK YOU FOR VISITING!

*Keep learning · Keep building · Keep growing*
:::
