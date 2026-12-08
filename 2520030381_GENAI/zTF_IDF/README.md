# TF-IDF: Converting Text into Numerical Vectors

Welcome to the **TF-IDF** lab! 👋 Before neural embeddings and Transformers, **TF-IDF (Term Frequency–Inverse Document Frequency)** was—and still is—one of the most important ways to turn raw text into numbers that computers can compare and search.

In this notebook (`TF_IDF.ipynb`), you will take a small collection of AI/ML sentences, build a vocabulary, and inspect the resulting **TF-IDF matrix** using `scikit-learn`.

---

## 📖 Table of Contents
- [What You Will Learn](#-what-you-will-learn)
- [Project Structure](#-project-structure)
- [How TF-IDF Works](#-how-tf-idf-works)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Setup & How to Run](#-step-by-step-setup--how-to-run)
- [Understanding the Output](#-understanding-the-output)
- [Key Concepts Explained (Beginner Friendly)](#-key-concepts-explained-beginner-friendly)

---

## 🎯 What You Will Learn
1. **Text Vectorization**: How to convert a list of text documents into numerical feature vectors using `TfidfVectorizer`.
2. **Vocabulary Extraction**: Viewing every unique word (`get_feature_names_out()`) discovered across your documents.
3. **Word Importance Weighting**: Seeing why common words across all documents (like `"learning"`) get lower scores than rare, distinctive words (like `"python"` or `"branch"`).

---

## 📂 Project Structure

```text
zTF_IDF/
├── TF_IDF.ipynb    # Interactive notebook demonstrating TfidfVectorizer on sample documents
└── README.md       # This guide
```

---

## ⚙️ How TF-IDF Works

```text
5 Sample Documents
       |
       v  TfidfVectorizer().fit_transform(documents)
1. Build Vocabulary (18 unique words, sorted alphabetically)
2. Count Term Frequency (TF) in each document
3. Down-weight words that appear in many documents (IDF)
       |
       v
TF-IDF Matrix: 5 rows (documents) x 18 columns (words)
```

---

## 🛠️ Prerequisites
1. **Python 3.10+** (or **Google Colab** / **VS Code Jupyter Extension**)
2. **Libraries** *(installed by Cell 1 in the notebook)*:
   - `numpy`
   - `scikit-learn`
   - `sentence-transformers`
   - `rank-bm25`
   - `faiss-cpu`

---

## 🚀 Step-by-Step Setup & How to Run

### Option A: Run in Google Colab
1. Upload `zTF_IDF/TF_IDF.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Run **Cell 1** (`pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu`).
3. Run **Cell 2** to compute and print the vocabulary, TF-IDF matrix, and per-document vectors.

### Option B: Run Locally in VS Code or Jupyter
1. Open `2520030381_GENAI/zTF_IDF/TF_IDF.ipynb` in VS Code or JupyterLab.
2. Select your Python environment (e.g., `.MyEnv`).
3. Run **Cell 1** and **Cell 2** in order.

---

## 📊 Understanding the Output

### Example Output:
```text
Vocabulary:
['are' 'artificial' 'branch' 'deep' 'for' 'in' 'includes' 'intelligence'
 'is' 'learning' 'machine' 'networks' 'neural' 'of' 'python' 'used'
 'useful' 'uses']

TF-IDF Matrix:
[[0.         0.3750169  0.46482379 0.         ... 0.        ]
 [0.         0.         0.         0.45244127 ... 0.5607893 ]
 ...]

Document: Machine learning is a branch of artificial intelligence
Vector: [0.         0.3750169  0.46482379 0.         ...]
```

- **Vocabulary**: An alphabetically sorted list of all 18 unique words found across the 5 documents.
- **TF-IDF Matrix**: A 2D table of shape `(5, 18)` where each row is one document and each column corresponds to a word in the vocabulary.
- **`0.` entries**: Indicate that the word does not appear in that document.

---

## 💡 Key Concepts Explained (Beginner Friendly)

### 1. What is TF (Term Frequency)?
**Term Frequency** measures how often a word appears in a single document. If a word appears more times in a document, its TF score goes up.

### 2. What is IDF (Inverse Document Frequency)?
**Inverse Document Frequency** measures how rare a word is across the *entire* collection of documents:
- `"learning"` appears in **all 5 documents**, so it gets a lower weight (`0.2215` in Document 1).
- `"branch"` appears in **only 1 document**, so it gets a higher weight (`0.4648` in Document 1) because it is much more specific to that document!

### 3. Why is TF-IDF useful in GenAI & RAG?
In **Retrieval-Augmented Generation (RAG)** and search engines, TF-IDF (and its close cousin **BM25**) provides fast, keyword-based document matching—often combined with dense vector embeddings (`sentence-transformers` + `faiss`) for hybrid search.
