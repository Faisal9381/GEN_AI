# SentenceTransformers: Dense Text Embeddings

Welcome to the **SentenceTransformers** lab! 👋 In the TF-IDF lab, you represented sentences as sparse keyword-count vectors. Here, you will take the next big step in modern GenAI and RAG: converting sentences into **dense semantic embeddings** using a pretrained **SentenceTransformer** model (`all-MiniLM-L6-v2`).

Unlike TF-IDF (which only checks exact word overlap), dense embeddings capture **meaning**—so sentences about similar topics sit close together in vector space even if they use different words.

---

## 📖 Table of Contents
- [What You Will Learn](#-what-you-will-learn)
- [Project Structure](#-project-structure)
- [How Sentence Embeddings Work](#-how-sentence-embeddings-work)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Setup & How to Run](#-step-by-step-setup--how-to-run)
- [Understanding the Output](#-understanding-the-output)
- [Key Concepts Explained (Beginner Friendly)](#-key-concepts-explained-beginner-friendly)

---

## 🎯 What You Will Learn
1. **Loading an Embedding Model**: Using `SentenceTransformer("all-MiniLM-L6-v2")` from the `sentence-transformers` library.
2. **Encoding Text into Vectors**: Calling `model.encode(sentences)` to turn a list of 5 sentences into a 2D NumPy array of shape `(5, 384)`.
3. **Inspecting Embedding Dimensions**: Understanding why every sentence—regardless of length—becomes a fixed-size **384-dimensional** vector.

---

## 📂 Project Structure

```text
ztfidfsentencetransformers/
├── tfidfsentencetransformers.ipynb    # Interactive notebook generating 384-D sentence embeddings
└── README.md                          # This guide
```

---

## ⚙️ How Sentence Embeddings Work

```text
5 Sample Sentences (varying lengths)
       |
       v  SentenceTransformer("all-MiniLM-L6-v2")
1. Tokenize & pass through MiniLM Transformer
2. Mean pooling into a fixed-size semantic vector
       |
       v
Embeddings Array: (5, 384)
  ├── Sentence 1 -> [ -0.0037, -0.0709,  0.0291, ... ] (384 numbers)
  ├── Sentence 2 -> [ ... ]                            (384 numbers)
  └── ...
```

---

## 🛠️ Prerequisites
1. **Python 3.10+** (or **Google Colab** / **VS Code Jupyter Extension**)
2. **Internet Connection** (to download `all-MiniLM-L6-v2` from Hugging Face on the first run)
3. **Library** *(installed by Cell 1 in the notebook)*:
   - `sentence-transformers`

---

## 🚀 Step-by-Step Setup & How to Run

### Option A: Run in Google Colab
1. Upload `ztfidfsentencetransformers/tfidfsentencetransformers.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Run **Cell 1** (`pip install sentence-transformers`).
3. Run **Cell 2** to download `all-MiniLM-L6-v2`, encode the 5 sentences, and inspect the embedding shapes and values.

### Option B: Run Locally in VS Code or Jupyter
1. Open `2520030381_GENAI/ztfidfsentencetransformers/tfidfsentencetransformers.ipynb` in VS Code or JupyterLab.
2. Select your Python environment (e.g., `.MyEnv`).
3. Run **Cell 1** and **Cell 2** in order.

---

## 📊 Understanding the Output

### Example Output:
```text
Number of sentences: 5
Embedding dimensions: (5, 384)

Sentence: Machine learning is a branch of artificial intelligence
Embedding:
[-3.69715272e-03 -7.09490255e-02  2.91141141e-02  1.75406958e-03 ...]

...

First five embedding values:
Sentence 1: [-0.00369715 -0.07094903  0.02911411  0.00175407  0.02938098]
...
```

- **`Number of sentences: 5`**: We passed 5 strings into `model.encode(sentences)`.
- **`Embedding dimensions: (5, 384)`**: Each of the 5 sentences is represented as a vector of **384 floating-point numbers**.

---

## 💡 Key Concepts Explained (Beginner Friendly)

### 1. What is `all-MiniLM-L6-v2`?
`all-MiniLM-L6-v2` is a lightweight, fast, pretrained sentence-embedding model. It takes sentences or short paragraphs and maps them into a **384-dimensional dense vector space** optimized for semantic similarity and search.

### 2. TF-IDF vs. SentenceTransformers
- **TF-IDF**: Vectors are **sparse** (mostly zeros), have one column per vocabulary word, and only match exact keywords.
- **SentenceTransformers**: Vectors are **dense** (every dimension is a meaningful floating-point number), always have a fixed size (`384` here), and capture **semantic meaning**—so `"Machine learning is a branch of AI"` and `"AI makes machines intelligent"` are recognized as related even when exact words differ.

### 3. Where are these embeddings used?
Sentence embeddings are the foundation of **semantic search**, **document clustering**, and **Retrieval-Augmented Generation (RAG)**—where embeddings are stored in vector databases like **FAISS** or **Chroma** to find the most relevant context for an LLM.
