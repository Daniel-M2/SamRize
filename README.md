<div align="center">
  <img src="SamRize_Logo.png" alt="SamRize Logo" width="200">
  <h1>Samsung Review Summarizer</h1>
  <p><i>Samsung Phone Review Summary System Using Unsupervised Machine Learning (Topic Modelling)</i></p>
</div>

---

## 📌 Program Description
**Samsung Review Summarizer (SamRize)** is a system designed to summarize the **strengths** and **weaknesses** of Samsung mobile phone products based on user reviews on Amazon. This system utilizes a **Natural Language Processing (NLP)** approach with **FASTopic** as an **Unsupervised Topic Modelling** method to extract main topics from review texts without the data labeling process.

---

## 📖 Problem Background
Samsung mobile phone products have a very large number of reviews on e-commerce platforms like Amazon. These reviews contain a lot of valuable information related to user experiences, but they are presented in the form of long and unstructured text. This makes it difficult for potential buyers and businesses to quickly understand the main strengths and weaknesses of a product.

Reading each review one by one takes a long time and is inefficient. Therefore, a system is needed that can automatically summarize user opinions by extracting the main topics frequently discussed in the reviews.

---

## 🎯 Project Objective
The goal of this project is:

- Developing a summary system for Samsung phone reviews based on NLP
- Implementing **FASTopic** as a topic modeling method based on **unsupervised learning**
- Generating **strength and weakness** summaries for each type of Samsung phone
- Evaluating topic quality using **Coherence Score (c_v)**

---

## 📊 Dataset Information

The dataset for this project was obtained thru the web scraping process using SimpleScraper from the Samsung smartphone product page on Amazon. The scraped data is stored in CSV format and then goes thru cleaning and preprocessing stages before being used for analysis and modeling.

The dataset contains a combination of product specification information and user text reviews, with main columns such as:

- `model_name` -> mobile phone model name
- `price` -> phone price
- `battery` -> (mAh)  
- `ram` -> capacity in GB
- `storage` -> capacity in GB
- `cpu_model` -> processor type
- `screen_size` -> inch
- `resolution` -> screen resolution (pixels)
- `refresh_rate` -> refresh rate (Hz)
- `reviews` -> user's text reviews
- `ratings` -> rating (1–5)
- `overall_ratings` -> product's overall rating

Due to scraping limitations, the number of reviews between models is not always balanced. In addition, some reviews still contain noise such as discussions regarding shipping process or seller, so additional preprocessing and filtering stages are needed before modeling.

---

## ⚙️ Methodology & Pipeline

### 1. Data Acquisition
- Acquired the product dataset and reviews of Samsung smartphones through webscraping (`BeautifulSoup` & `SimpleScraper`) on the Amazon E-Commerce website
---
### 2. Data Cleaning
- Combining BeautifulSoup scraped datasets with Simplescraper
- Null data imputation
- Changing data types (dtypes)
- Filtering product reviews to English only
- Validating data using Great Expectation

---

### 3. Exploratory Data Analysis (EDA)

The EDA stage was conducted to understand the characteristics of the text data before the modeling process.
Some of the analyses performed included:

- Distribution of the number of reviews for each Samsung phone type
- Distribution of user ratings (strengths vs. weaknesses)
- Analysis of the imbalance in the number of reviews between models
- Sentence count distribution (length of sentences per review)
- Word count distribution (number of words per review)
- Word Cloud before preprocessing to identify common word noise (seller, shipping, return, etc.)
- Word Cloud after preprocessing to identify more relevant technical terms (battery, screen, camera, charge, etc.) 

---

### 4. Data Filtering
- Data is filtered for each Samsung mobile phone product only.
- Reviews are divided by rating:
  - Strengths -> ratings 4 & 5
  - Weaknesses -> ratings 1, 2, & 3

> Ratings are used only as data filters, not as supervised learning labels.

---

### 5. Text Preprocessing
- Case folding
- Removing unnecessary characters (URL, emoji, symbol, numbers)
- Tokenization
- Stopword removal
- Lemmatization

---

### 6. Topic Modelling with FASTopic
- FASTopic is used to perform unsupervised topic modeling.
- The vectorization process is performed implicitly within the FASTopic pipeline through embedding-based text representation.
- Topic modeling is performed separately for:
  - Strength review
  - Weakness review

---

### 7. Model Evaluation
- Topic quality is evaluated using the **Coherence Score (c_v)**
- The coherence score is used to:
  - Measure semantic consistency between words within a topic
  - Determine the optimal number of topics


---

## 🧠 Machine Learning Approach
- **Learning Type**: Unsupervised Machine Learning
- **Method**: Topic Modelling (FASTopic)
- **Vectorization**: Implicit embedding-based vectorization (built-in FASTopic)

---

## 📊 Project Output

[SamRize App](https://huggingface.co/spaces/fluqs1808/Final_Project_Samrize)

---

## 🛠️ Technology Stack & Libraries

| Library | Fungsi |
|---|---|
| SimpleScraper | Data Scraping |
| BeautifulSoup | Data Scraping |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| NLTK | Text preprocessing |
| FASTopic | Topic modelling |
| Gensim | Coherence score (c_v) |
| Matplotlib / Seaborn | Data visualization |
| WordCloud | Text visualization |

---

## 📂 Project Structure

```text
├── Deployment/               # Folder for Model Deployment on Hugging Face
├── Data_Scraped/             # JSON file folder acquired after webscraping and Cleaned csv file
├── GX/                       # Data validation 
├── EDA.ipynb                 # Notebook for Explorayoty Data Analysis
├── modeling.ipynb            # Notebook for FASTopic implementation
└── README.md                 # Project outline
```

---

## 📩 Contact Information

If you have any questions regarding this project or would like to collaborate, please contact our team:

| Name | Contact | GitHub | LinkedIn|
| :--- | :--- | :--- | :--- |
| **Septa Fariza Mahandani** |septafariza@gmail.com | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Septafm15) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/septa-fariza-mahandani-54806b117/) |
| **Daniel Christopher Miarsa** | danielmiarsa@gmail.com | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Daniel-M2) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-cm21/) |
| **Kaydee Havel Gregory** | kaydee.havel.gregory@gmail.com | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/kaydeehg) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaydee-havel-gregory-155420373/) |
