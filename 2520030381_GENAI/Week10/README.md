# Week 10: BERT vs. GPT-2 vs. FLAN-T5 — Transformer Comparison

Welcome to **Week 10**! 👋 In this lab, you will compare the **three major Transformer architectures** side by side on real NLP tasks:

1. **BERT** (`bert-base-uncased`) — **Encoder-only**
2. **GPT-2** (`gpt2`) — **Decoder-only**
3. **FLAN-T5** (`google/flan-t5-small`) — **Encoder-Decoder (Seq2Seq)**

By running all three models on **fill-in-the-blank**, **sentence continuation**, and **summarization**, you will see what each architecture is built for—and where each one excels or falls short.

---

## 📖 Table of Contents
- [What You Will Learn](#-what-you-will-learn)
- [Project Structure](#-project-structure)
- [How the Three Architectures Compare](#-how-the-three-architectures-compare)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Setup & How to Run](#-step-by-step-setup--how-to-run)
- [Understanding the Tasks & Output](#-understanding-the-tasks--output)
- [Key Concepts Explained (Beginner Friendly)](#-key-concepts-explained-beginner-friendly)

---

## 🎯 What You Will Learn
1. **Encoder-Only Models (BERT)**: Great at understanding context from both directions and predicting `[MASK]`ed words (`fill-mask` pipeline), but not built for open-ended text generation.
2. **Decoder-Only Models (GPT-2)**: Great at continuing text from left to right (`text-generation` pipeline), using either greedy decoding (`do_sample=False`) or creative sampling (`temperature`, `top_p`).
3. **Encoder-Decoder Models (FLAN-T5)**: Instruction-tuned Sequence-to-Sequence models (`AutoModelForSeq2SeqLM`) that can follow task prompts like `"Fill in the blank: ..."` or `"Summarize this paragraph: ..."`.

---

## 📂 Project Structure

```text
Week10/
├── Week10.ipynb    # Interactive Jupyter / Colab notebook comparing BERT, GPT-2, and FLAN-T5
└── README.md       # This guide
```

---

## ⚙️ How the Three Architectures Compare

```text
+------------------+-------------------+-----------------------------------+
| Model            | Architecture      | Best Suited For                   |
+------------------+-------------------+-----------------------------------+
| bert-base-uncased| Encoder-only      | Fill-mask, classification, NER    |
| gpt2             | Decoder-only      | Open-ended text continuation      |
| google/flan-t5-  | Encoder-Decoder   | Instruction following,            |
| small            | (Seq2Seq)         | summarization, Q&A, translation   |
+------------------+-------------------+-----------------------------------+
```

---

## 🛠️ Prerequisites
1. **Python 3.10+** (or **Google Colab** / **VS Code Jupyter Extension**)
2. **Internet Connection** (to download `bert-base-uncased`, `gpt2`, and `google/flan-t5-small` from Hugging Face on the first run)
3. **Libraries** *(installed by Cell 1 in the notebook)*:
   - `torch`
   - `transformers`
   - `matplotlib`
   - `seaborn`

---

## 🚀 Step-by-Step Setup & How to Run

### Option A: Run in Google Colab
1. Upload `Week10/Week10.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Run **Cell 1** (`!pip install torch transformers matplotlib seaborn`).
3. Run **Cell 2** to load all three models and view the comparison across Tasks A, B, and C.

### Option B: Run Locally in VS Code or Jupyter
1. Open `2520030381_GENAI/Week10/Week10.ipynb` in VS Code or JupyterLab.
2. Select your Python environment (e.g., `.MyEnv`).
3. Run **Cell 1** to ensure dependencies are installed.
4. Run **Cell 2** to execute the full comparison.

---

## 📊 Understanding the Tasks & Output

### Task A: Fill in the Missing Word
- **BERT** predicts the top 5 candidates for `"The student studied hard for the [MASK]."` (e.g., `exam : 0.1257`, `job : 0.0739`, `exams : 0.051`).
- **GPT-2** continues `"The student studied hard for the"` from left to right.
- **FLAN-T5** answers the instruction `"Fill in the blank: The student studied hard for the ____."`.

### Task B: Continue the Sentence
- **Prompt**: `"Artificial Intelligence is transforming education because"`
- **BERT** notes that it is not designed for open-ended text generation.
- **GPT-2** generates a fluent continuation using sampling (`do_sample=True`, `temperature=0.8`, `top_p=0.9`).
- **FLAN-T5** follows `"Continue this sentence: ..."` with a short response.

### Task C: Summarization
- **BERT** is not a text summarization generator.
- **GPT-2** attempts to complete `"Summarize this paragraph: ... \nSummary:"`.
- **FLAN-T5** directly summarizes the paragraph when prompted with `"Summarize this paragraph: ..."`.

---

## 💡 Key Concepts Explained (Beginner Friendly)

### 1. What is `transformers.pipeline()`?
`pipeline()` is Hugging Face's beginner-friendly shortcut that bundles tokenization, model inference, and post-processing into one call—like `pipeline("fill-mask", model="bert-base-uncased")` or `pipeline("text-generation", model="gpt2")`.

### 2. Why does FLAN-T5 use `AutoModelForSeq2SeqLM`?
Unlike BERT (Encoder-only) or GPT-2 (Decoder-only), **FLAN-T5** has both an **Encoder** (to read your instruction and input text) and a **Decoder** (to generate the answer). In Hugging Face, this family uses `AutoModelForSeq2SeqLM` and `.generate(...)`.

### 3. What do `do_sample`, `temperature`, and `top_p` do in GPT-2?
- `do_sample=False`: **Greedy decoding**—always picks the highest-probability next token (deterministic).
- `do_sample=True` with `temperature=0.8` and `top_p=0.9`: **Nucleus sampling**—introduces controlled randomness from the top 90% probability mass so generations sound more natural and varied.
