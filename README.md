# 🤖 AI Research Paper Recommendation System

A simple Machine Learning project that recommends similar AI/ML research papers based on the abstract of a paper.

This project was built using NLP + KNN + TF-IDF and helped me understand how recommendation systems actually work behind the scenes.

---

## 📚 About the Project

The idea is simple :

Give one research paper → the model recommends similar research papers based on textual similarity between abstracts.

While building this project, I learned:

* How text is converted into numerical vectors
* How TF-IDF works
* How KNN finds similar documents
* Why cosine similarity is important in NLP
* How recommendation systems work internally

And honestly...
this project was a complete mix of debugging, frustration, learning, fixing indexing mistakes, understanding sklearn outputs, and finally getting the model to run 😭

---

## ⚙️ Technologies Used

* Python
* Pandas
* Scikit-learn
* NLTK
* TF-IDF Vectorizer
* KNN (Nearest Neighbors)
* Cosine Similarity

---

## 🧠 Concepts Used

### TF-IDF Vectorization

Converts research paper abstracts into numerical vectors based on word importance.

### KNN (Nearest Neighbors)

Finds papers that are most similar to the selected paper.

### Cosine Similarity

Measures similarity between document vectors.

### NLP Preprocessing

* Lowercasing
* Removing stopwords
* Removing special characters
* Text cleaning

---

## 📂 Dataset

Dataset used:
AI/ML research papers dataset from arXiv from Kaggle

Columns used:

* Authors
* Abstract
* Categories
* arXiv URL

---

## 🚀 Features

* Research paper recommendation
* NLP preprocessing
* Similarity-based recommendations
* KNN model training
* TF-IDF vectorization

---

## 📸 Example Workflow

Input Research Paper
⬇
Text Preprocessing
⬇
TF-IDF Vectorization
⬇
KNN Similarity Search
⬇
Recommended Research Papers

---

## ▶️ How to Run

```bash
pip install pandas numpy scikit-learn nltk
```

Run the notebook:

```bash
jupyter notebook
```

Open:

```bash
Research recommendation system using tfidf and knn.ipynb
```

---

## ✨ Final Thoughts

Though this was my first ML project...
it genuinely helped me understand how concepts start connecting while building something practically.

And I think that's the most satisfying part of learning AI/ML 🚀
I will continuosly work on projects like this to improve myself.
