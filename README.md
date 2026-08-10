# Text Cleaning Pipeline Project

## 📌 Project Overview

The **Text Cleaning Pipeline Project** demonstrates important Natural Language Processing (NLP) text preprocessing techniques using Python.

The project focuses on cleaning and preprocessing different types of textual data, including:

* Customer/product reviews
* Social media posts
* Customer review datasets
* News articles

The notebook implements multiple text-cleaning operations such as **case folding, contraction expansion, hashtag removal, mention removal, special-character removal, stopword removal, and extra-space removal**. The cleaned text is then analyzed using word counts, word-frequency analysis, and text-size reduction.

---

## 🎯 Objectives

The main objectives of this project are:

1. Understand the importance of text preprocessing in NLP.
2. Convert text into a consistent format using case folding.
3. Expand common English contractions.
4. Remove hashtags and social-media mentions.
5. Remove unnecessary special characters.
6. Remove common English stopwords.
7. Remove unnecessary spaces.
8. Compare original and cleaned text.
9. Calculate word-count reduction after preprocessing.
10. Identify frequently occurring words.
11. Identify frequently occurring stopwords.
12. Measure text-size reduction after cleaning.
13. Visualize word-count reduction across different practical tasks.

---

## 🛠️ Technologies Used

| Technology                 | Purpose                                     |
| -------------------------- | ------------------------------------------- |
| Python                     | Main programming language                   |
| Pandas                     | Data manipulation and analysis              |
| NumPy                      | Numerical operations                        |
| NLTK                       | NLP preprocessing                           |
| Faker                      | Generating sample reviews and news articles |
| Regular Expressions (`re`) | Text pattern matching and cleaning          |
| Collections                | Word-frequency calculation                  |
| Matplotlib                 | Data visualization                          |
| Seaborn                    | Visualization                               |

---

## 📂 Project Structure

```text
Text-Cleaning-Pipeline/
│
├── Text_Cleaning_Pipeline.ipynb
├── README.md
└── requirements.txt
```

---

# 🔄 Text Cleaning Pipeline

The main preprocessing pipeline used in the project is:

```text
Original Text
      ↓
Case Folding
      ↓
Contraction Expansion
      ↓
Hashtag Removal
      ↓
Mention Removal
      ↓
Special Character Removal
      ↓
Stopword Removal
      ↓
Extra Space Removal
      ↓
Cleaned Text
```

The notebook combines these operations into a reusable `clean_text_pipeline()` function.

---

# 📚 Practical Tasks

## Task 1: Text Cleaning Pipeline

The first task demonstrates basic text cleaning using five sample product/customer reviews.

### Preprocessing Steps

* Case folding
* Contraction expansion
* Special-character removal
* Stopword removal
* Extra-space removal

The notebook also displays the original and cleaned reviews side by side.

### Result

The sample reviews contained:

* **54 words before preprocessing**
* **28 words after preprocessing**

This demonstrates how preprocessing can significantly reduce unnecessary textual content.

---

# 📱 Task 2: Social Media Text Cleaning

The second task focuses on text commonly found in social-media posts.

Example input contains:

```text
#hashtags
@mentions
special characters
```

### Cleaning Operations

1. Remove hashtags
2. Remove mentions

For example:

```text
Loving this #newproduct! Thanks @company_name
```

is processed by removing the hashtag and user mention.

The notebook compares the original social-media text with the cleaned version.

---

# 🛍️ Task 3: Customer Review Preprocessing

The third task generates **100 sample customer reviews** using the Faker library.

A complete cleaning pipeline is then applied to the generated reviews.

### Pipeline

```text
Case Folding
      ↓
Contraction Expansion
      ↓
Hashtag Removal
      ↓
Mention Removal
      ↓
Special Character Removal
      ↓
Stopword Removal
      ↓
Extra Space Removal
```

The cleaned reviews are stored in a new:

```python
cleaned_review
```

column.

### Word Count Result

The notebook calculated:

| Measurement                   | Result |
| ----------------------------- | -----: |
| Average words before cleaning |   9.64 |
| Average words after cleaning  |   4.56 |

### Top 10 Frequent Words

The notebook identified the following frequently occurring words:

| Word       | Frequency |
| ---------- | --------: |
| definitely |        30 |
| recommend  |        27 |
| shipping   |        27 |
| item       |        24 |
| customer   |        24 |
| service    |        24 |
| purchase   |        19 |
| value      |        19 |
| money      |        19 |
| tried      |        16 |

---

# 📰 Task 4: News Article Text Cleaning

The fourth task generates **20 sample news articles** using Faker and applies the same text-cleaning pipeline.

### Analysis Performed

The task includes:

* Original vs. cleaned articles
* Word-count comparison
* Top 10 frequent words
* Top 10 frequent stopwords
* Text-size reduction

### Word Count

The notebook obtained:

| Stage                | Total Words |
| -------------------- | ----------: |
| Before preprocessing |         939 |
| After preprocessing  |         853 |

### Top 10 Frequent Words

| Word      | Frequency |
| --------- | --------: |
| attention |         6 |
| issue     |         6 |
| place     |         5 |
| oil       |         5 |
| trial     |         5 |
| service   |         4 |
| better    |         4 |
| operation |         4 |
| enter     |         4 |
| behavior  |         4 |

### Top 10 Frequent Stopwords

| Stopword | Frequency |
| -------- | --------: |
| yourself |         5 |
| it       |         3 |
| out      |         3 |
| do       |         3 |
| we       |         3 |
| you      |         2 |
| more     |         2 |
| where    |         2 |
| me       |         2 |
| not      |         2 |

### Text Size Reduction

The notebook calculated:

```text
Original text size: 6382 bytes
Cleaned text size: 5800 bytes
Text size reduction: 9.12%
```

---

# 📊 Visualization

The project also visualizes the reduction in word count before and after cleaning across the practical tasks.

The notebook uses **Matplotlib, Seaborn, and Pandas** to create the visualization.

---

# 🧹 Important Functions

The project defines reusable functions for preprocessing:

```python
case_folding()
expand_contractions()
remove_hashtags()
remove_mentions()
remove_special_characters()
remove_stopwords()
remove_extra_spaces()
clean_text_pipeline()
```

This modular approach makes the preprocessing pipeline reusable for different types of text.

---

# 📦 Installation

Install the required Python libraries:

```bash
pip install pandas numpy nltk Faker matplotlib seaborn
```

---

# ▶️ How to Run

### Option 1: Google Colab

1. Open Google Colab.
2. Upload the `.ipynb` notebook.
3. Run the cells sequentially.
4. Install required packages when prompted.
5. View the preprocessing results and visualizations.

### Option 2: Jupyter Notebook

Install Jupyter:

```bash
pip install notebook
```

Start Jupyter:

```bash
jupyter notebook
```

Open:

```text
Text_Cleaning_Pipeline.ipynb
```

and execute the cells.

---

# 📌 Applications

Text-cleaning techniques demonstrated in this project can be used in:

* Sentiment analysis
* Text classification
* Spam detection
* Social-media analysis
* Customer-review analysis
* News classification
* Chatbots
* Search engines
* Recommendation systems
* Machine learning and NLP pipelines

---

# 📈 Key Findings

The project demonstrates that text preprocessing can:

* Reduce unnecessary words.
* Remove noise from textual data.
* Standardize text representation.
* Remove social-media-specific elements such as hashtags and mentions.
* Reduce text size.
* Make text more suitable for further NLP analysis.
* Help identify important and frequently occurring terms.

For the sample news-article dataset, preprocessing reduced the measured text size by **9.12%**.

---

# 🔮 Future Improvements

The project can be extended by adding:

* Tokenization analysis
* Stemming
* Lemmatization
* Part-of-speech tagging
* Named Entity Recognition (NER)
* TF-IDF vectorization
* Bag-of-Words representation
* Word embeddings
* Sentiment analysis
* Text classification using machine learning
* Transformer-based NLP models

---

# 👩‍💻 Author

**Punyashree S Y**

CSE (Artificial Intelligence)

---

# ⭐ Conclusion

The **Text Cleaning Pipeline Project** provides a practical implementation of fundamental NLP preprocessing techniques. By applying systematic cleaning operations to customer reviews, social-media posts, and news articles, the project demonstrates how raw text can be transformed into cleaner and more manageable data for subsequent NLP and machine-learning tasks.
