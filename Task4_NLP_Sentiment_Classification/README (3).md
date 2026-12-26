
<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:EEE5FA,45:D8C5F0,100:9B79C9&height=220&section=header&text=SENTIMENT%20AI&fontSize=52&fontColor=3F2B5B&fontAlignY=38&desc=UNDERSTANDING%20CUSTOMER%20VOICES&descAlignY=60&descSize=17"
    width="100%"
    alt="Sentiment AI - Understanding Customer Voices"
  />
</p>


<h2>📊 Project at a Glance</h2>

<table>
  <tr>
    <td align="center" width="25%">
      <h2>💬</h2>
      <h2>10</h2>
      <sub>Original Reviews</sub>
    </td>
    <td align="center" width="25%">
      <h2>🧾</h2>
      <h2>3</h2>
      <sub>Dataset Columns</sub>
    </td>
    <td align="center" width="25%">
      <h2>🧠</h2>
      <h2>2</h2>
      <sub>ML Classifiers</sub>
    </td>
    <td align="center" width="25%">
      <h2>🔢</h2>
      <h2>66</h2>
      <sub>TF-IDF Features</sub>
    </td>
  </tr>
</table>

---

### 📋 Project Details

| **Category** | **Description** |
|:---|:---|
| **Project** | NLP Sentiment Classification using TF-IDF |
| **Internship** | Datheon — Artificial Intelligence, Machine Learning & Data Science |
| **Task** | Customer Review Sentiment Classification |
| **Dataset** | Datheon-provided `sentiment_reviews.csv` |
| **Approach** | Text Preprocessing → TF-IDF → Model Training → Evaluation → Prediction |
| **Models** | Multinomial Naive Bayes and Logistic Regression |

---


<h2> DATASET DASHBOARD</h2>
<p align="center">
  <i>A quick visual overview of the original Datheon customer review dataset.</i>
</p>

<h3 align="center">📊 Original Dataset Overview</h3>

<table>
  <tr>
    <td align="center" width="20%">
      <h2>10</h2>
      <sub>Total Reviews</sub>
    </td>
    <td align="center" width="20%">
      <h2>3</h2>
      <sub>Columns</sub>
    </td>
    <td align="center" width="20%">
      <h2>🟢 5</h2>
      <sub>Positive</sub>
    </td>
    <td align="center" width="20%">
      <h2>🔴 4</h2>
      <sub>Negative</sub>
    </td>
    <td align="center" width="20%">
      <h2>🟡 1</h2>
      <sub>Neutral</sub>
    </td>
  </tr>
</table>

<h3>🗂️ Dataset Fields</h3>

<table>
  <tr>
    <th>Field</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td><code>review_id</code></td>
    <td>Unique identifier for each review</td>
  </tr>
  <tr>
    <td><code>review_text</code></td>
    <td>Customer's written feedback</td>
  </tr>
  <tr>
    <td><code>sentiment</code></td>
    <td>Original sentiment label</td>
  </tr>
</table>

<h3>📈 Original Sentiment Distribution</h3>

<table>
  <tr>
    <th>Sentiment</th>
    <th>Distribution</th>
    <th>Records</th>
  </tr>
  <tr>
    <td>🟢 Positive</td>
    <td>🟩🟩🟩🟩🟩</td>
    <td align="center">5 (50%)</td>
  </tr>
  <tr>
    <td>🔴 Negative</td>
    <td>🟥🟥🟥🟥</td>
    <td align="center">4 (40%)</td>
  </tr>
  <tr>
    <td>🟡 Neutral</td>
    <td>🟨</td>
    <td align="center">1 (10%)</td>
  </tr>
</table>

<details>
  <summary><b>🔎 Why is the dataset reduced to 9 rows for classification?</b></summary>

  <p>The original dataset contains three sentiment labels: Positive, Negative, and Neutral.</p>

  <p>For the binary classification stage, the notebook excludes the single Neutral record and trains the models using:</p>

  <ul>
    <li>🟢 5 Positive reviews</li>
    <li>🔴 4 Negative reviews</li>
  </ul>

  <p><b>Important:</b> The original Datheon dataset is retained unchanged. Only the classification data is filtered during model preparation.</p>
</details>

---



## 🔄 NLP WORKFLOW

<p align="center">
  <b>From raw customer feedback to intelligent sentiment prediction</b>
</p>

```mermaid
flowchart TD
    A["Customer Reviews<br/>sentiment_reviews.csv"]
    B["Text Preprocessing"]
    C["TF-IDF Vectorization"]
    D["Train / Test Split"]
    E["Multinomial Naive Bayes"]
    F["Logistic Regression"]
    G["Model Evaluation"]
    H["New Review Prediction"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
    F --> G
    G --> H

    style A fill:#EEE5FA,stroke:#8E6BB8,color:#392451
    style B fill:#E4F1FF,stroke:#6095C8,color:#244A70
    style C fill:#E4F6EA,stroke:#5C9B70,color:#245A35
    style D fill:#F3EDFF,stroke:#9B79C9,color:#392451
    style E fill:#FFF0D8,stroke:#D49A43,color:#704A13
    style F fill:#FCE4ED,stroke:#C66D91,color:#79314F
    style G fill:#E9E3FF,stroke:#8A75C7,color:#433477
    style H fill:#EEE5FA,stroke:#8E6BB8,color:#392451
```

<p align="center">
  <sub>END-TO-END NLP SENTIMENT CLASSIFICATION PIPELINE</sub>
</p>


---



<h2>🧹 TEXT PREPROCESSING LAB</h2>
<p align="center">
  <i>Transforming raw customer feedback into clean, meaningful text.</i>
</p>

<h3 align="center">BEFORE → AFTER</h3>

<table>
  <tr>
    <th width="50%" align="center">📝 RAW CUSTOMER REVIEW</th>
    <th width="50%" align="center">✨ CLEANED REVIEW</th>
  </tr>
  <tr>
    <td align="center">
      <i>This product is AMAZING! I really loved it.</i>
    </td>
    <td align="center">
      <b>product amazing really loved</b>
    </td>
  </tr>
</table>

<h3>⚙️ What Happens to the Text?</h3>

<table>
  <tr>
    <th>Processing Stage</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td>🔡 Lowercase Conversion</td>
    <td>Converts all text into a consistent lowercase format.</td>
  </tr>
  <tr>
    <td>🧹 HTML / Punctuation Cleaning</td>
    <td>Removes unwanted markup and punctuation.</td>
  </tr>
  <tr>
    <td>✂️ Tokenization</td>
    <td>Splits text into individual words or tokens.</td>
  </tr>
  <tr>
    <td>🚫 Stopword Removal</td>
    <td>Removes common English stopwords.</td>
  </tr>
  <tr>
    <td>📖 Lemmatization</td>
    <td>Converts words into their dictionary form.</td>
  </tr>
</table>

<details>
  <summary><b>🧪 Explore the cleaned text example</b></summary>

  **Original review**

  `This product is AMAZING! I really loved it.`

  **After preprocessing**

  `product amazing really loved`

  **Result:** The review is converted into a cleaner text representation for the next NLP stage.
</details>

> ⚠️ **NLP Consideration — Negation Handling**
>
> Stopword removal can remove important negation terms such as `not`. Negation can change the meaning of a review, so this is a limitation to consider when interpreting sentiment predictions.
---


<h2>🔢 TF-IDF FEATURE EXTRACTION</h2>

<p align="center">
  <b>Turning words into numerical features</b><br/>
  <sub>Converting cleaned customer reviews into a machine-learning-ready format.</sub>
</p>

<table>
  <tr>
    <td align="center">
      <h3>📝 CLEANED TEXT</h3>
      <code>product · amazing · really · loved</code>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h2>⬇️</h2>
      <h3>⚙️ TF-IDF VECTORIZER</h3>
      <sub>Term frequency and inverse document frequency</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h2>⬇️</h2>
      <h3>🔢 NUMERICAL FEATURE MATRIX</h3>
      <sub>Words represented through numerical weights</sub>
    </td>
  </tr>
</table>

<h3>📊 TF-IDF Transformation Details</h3>

<table>
  <tr>
    <th>Metric</th>
    <th align="center">Value</th>
  </tr>
  <tr>
    <td>Configured <code>max_features</code></td>
    <td align="center"><b>5,000</b></td>
  </tr>
  <tr>
    <td>Actual transformed matrix</td>
    <td align="center"><b>10 × 66</b></td>
  </tr>
  <tr>
    <td>Rows (reviews)</td>
    <td align="center"><b>10</b></td>
  </tr>
  <tr>
    <td>Extracted features (terms)</td>
    <td align="center"><b>66</b></td>
  </tr>
</table>

<p align="center">
  <b>10 Reviews × 66 Features</b>
</p>

> 💡 **Important:** `max_features=5000` is the configured upper limit, not the actual feature count. The original dataset transformation produced 66 features.

<details>
  <summary><b>📘 What does TF-IDF do?</b></summary>

  **TF-IDF** stands for Term Frequency–Inverse Document Frequency.

  It assigns numerical weights to words based on:
  - **Term Frequency (TF):** How frequently a word appears in a document.
  - **Inverse Document Frequency (IDF):** How informative or uncommon that word is across the document collection.

  These numerical representations allow machine-learning algorithms to process text data.

</details>
---


<h2>🤖 MODEL LAB</h2>

<p align="center">
  <b>TWO MODELS · ONE CLASSIFICATION TASK</b><br/>
  <sub>Comparing two machine-learning approaches for customer review sentiment classification.</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <h2>🟠</h2>
      <h3>Multinomial Naive Bayes</h3>
      <p>A probabilistic classification algorithm commonly used for text classification.</p>
      <hr/>
      <b>In this project</b>
      <p>Learns patterns from TF-IDF features to classify customer reviews.</p>
      <p><code>MultinomialNB()</code></p>
    </td>
    <td width="50%" valign="top" align="center">
      <h2>🔵</h2>
      <h3>Logistic Regression</h3>
      <p>A supervised learning algorithm that estimates class probabilities for classification.</p>
      <hr/>
      <b>In this project</b>
      <p>Provides a second classifier for comparison using the same text features.</p>
      <p><code>LogisticRegression()</code></p>
    </td>
  </tr>
</table>


<h3>📊 Model Evaluation Dashboard</h3>

<p align="center">
  <sub>The notebook evaluates both classifiers using these metrics and visual tools.</sub>
</p>

<table>
  <tr>
    <th>Evaluation Metric</th>
    <th>What It Tells Us</th>
  </tr>
  <tr>
    <td>🎯 <b>Accuracy</b></td>
    <td>Overall proportion of correct predictions.</td>
  </tr>
  <tr>
    <td>🔍 <b>Precision</b></td>
    <td>How many predicted positive reviews are actually positive.</td>
  </tr>
  <tr>
    <td>📡 <b>Recall</b></td>
    <td>How many actual positive reviews are correctly identified.</td>
  </tr>
  <tr>
    <td>⚖️ <b>F1-score</b></td>
    <td>Balance between precision and recall.</td>
  </tr>
  <tr>
    <td>🧩 <b>Confusion Matrix</b></td>
    <td>Displays correct and incorrect predictions by class.</td>
  </tr>
  <tr>
    <td>📋 <b>Classification Report</b></td>
    <td>Provides detailed class-wise evaluation metrics.</td>
  </tr>
</table>

<details>
  <summary><b>🔬 How are the two models compared?</b></summary>

  Both classifiers are trained using the TF-IDF text features. Their predictions are evaluated using the same test data and evaluation metrics.

  This makes it possible to compare their classification behaviour.
</details>

> ⚠️ **Dataset limitation:** The binary classification dataset contains only 9 reviews. Evaluation results demonstrate the machine-learning workflow but are not reliable estimates of real-world performance. Add the exact scores from your executed notebook before publishing.
---


<h2 align="center">🧰 TECHNOLOGY STACK</h2>

<p align="center">
  <i>Tools and libraries used to build the NLP sentiment classification pipeline.</i>
</p>

<table>
  <tr>
    <td align="center" bgcolor="#DCEBFF" width="33%">
      <h2>🐍</h2>
      <b>Python</b>
    </td>
    <td align="center" bgcolor="#D9F3E5" width="33%">
      <h2>📚</h2>
      <b>NLTK</b>
    </td>
    <td align="center" bgcolor="#FCE4D5" width="33%">
      <h2>🧠</h2>
      <b>Scikit-learn</b>
    </td>
  </tr>
  <tr>
    <td align="center" bgcolor="#FFF0C9">
      <h2>🐼</h2>
      <b>Pandas</b>
    </td>
    <td align="center" bgcolor="#FBE0EB">
      <h2>🔢</h2>
      <b>NumPy</b>
    </td>
    <td align="center" bgcolor="#E5E0FF">
      <h2>📊</h2>
      <b>Matplotlib</b>
    </td>
  </tr>
</table>

<h3>⚙️ Tools & Their Roles</h3>

<table>
  <tr>
    <th>Technology</th>
    <th>Role in the Project</th>
  </tr>
  <tr>
    <td>🐍 <b>Python</b></td>
    <td>Main programming language.</td>
  </tr>
  <tr>
    <td>📚 <b>NLTK</b></td>
    <td>Stopword removal and WordNet lemmatization.</td>
  </tr>
  <tr>
    <td>🧠 <b>Scikit-learn</b></td>
    <td>TF-IDF vectorization, model training and evaluation.</td>
  </tr>
  <tr>
    <td>🐼 <b>Pandas</b></td>
    <td>Dataset loading and manipulation.</td>
  </tr>
  <tr>
    <td>🔢 <b>NumPy</b></td>
    <td>Numerical operations.</td>
  </tr>
  <tr>
    <td>📊 <b>Matplotlib</b></td>
    <td>Data and evaluation visualizations.</td>
  </tr>
</table>



<h2 align="center">🌟 PROJECT HIGHLIGHTS</h2>

<p align="center">
  <i>Key concepts and practical skills demonstrated through this project.</i>
</p>

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <h2>🧹</h2>
      <h3>Text Understanding</h3>
      <p>Applied text cleaning, tokenization, stopword removal and lemmatization to prepare customer reviews.</p>
    </td>
    <td width="50%" valign="top" align="center">
      <h2>🔢</h2>
      <h3>Feature Engineering</h3>
      <p>Transformed customer reviews into numerical TF-IDF features for machine-learning models.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <h2>🤖</h2>
      <h3>Machine Learning</h3>
      <p>Trained and compared Multinomial Naive Bayes and Logistic Regression classifiers.</p>
    </td>
    <td width="50%" valign="top" align="center">
      <h2>📈</h2>
      <h3>Model Evaluation</h3>
      <p>Used classification metrics and confusion matrices to inspect model behaviour.</p>
    </td>
  </tr>
</table>

<h3 align="center">💡 What I Practised</h3>

<table>
  <tr>
    <td align="center">📝<br/><b>NLP Fundamentals</b></td>
    <td align="center">🧹<br/><b>Text Preprocessing</b></td>
    <td align="center">🔢<br/><b>Feature Extraction</b></td>
  </tr>
  <tr>
    <td align="center">🤖<br/><b>Supervised Learning</b></td>
    <td align="center">📊<br/><b>Model Evaluation</b></td>
    <td align="center">✨<br/><b>Text Prediction</b></td>
  </tr>
</table>


<hr/>

<h2 align="center">💜 INTERNSHIP ACKNOWLEDGEMENT</h2>

<p align="center">
  <b>DATHEON</b><br/>
  Artificial Intelligence, Machine Learning &amp; Data Science Internship
</p>

<p align="center">
  <b>Project:</b> NLP Sentiment Classification using TF-IDF<br/>
  <i>Built as part of my internship learning journey.</i>
</p>

<br/>

<p align="center">
  <b>👩‍💻 Hiteshri Gondane</b><br/>
  B.Tech Student · Data Science
</p>

<p align="center">
  <a href="https://github.com/HiteshriGondane">
    <img src="https://img.shields.io/badge/GitHub-HiteshriGondane-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/hiteshri-gondane-330a06342/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
</p>

<p align="center">
  <sub>THANK YOU FOR VISITING MY PROJECT 💜</sub>
</p>

<hr/>
