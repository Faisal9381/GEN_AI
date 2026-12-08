# Week 9: BERT vs. GPT-2 — Real Self-Attention Visualization

Welcome to **Week 9**! 👋 In Week 8, you built attention from scratch using random tensors. In **Week 9**, you will extract and visualize **real post-softmax attention weights** from two iconic pretrained Transformer models: **BERT** and **GPT-2**!

By plotting side-by-side **attention heatmaps**, you will see with your own eyes why BERT is **bidirectional** (looks left and right) while GPT-2 is **causal** (looks only backward).

---

## 📖 Table of Contents
- [What You Will Learn](#-what-you-will-learn)
- [Project Structure](#-project-structure)
- [How BERT and GPT-2 Attention Differ](#-how-bert-and-gpt-2-attention-differ)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Setup & How to Run](#-step-by-step-setup--how-to-run)
- [Understanding the Output & Heatmaps](#-understanding-the-output--heatmaps)
- [Key Concepts Explained (Beginner Friendly)](#-key-concepts-explained-beginner-friendly)

---

## 🎯 What You Will Learn
1. **Encoder vs. Decoder Architectures**: Observing the real difference between **BERT** (`bert-base-uncased`) and **GPT-2** (`gpt2`).
2. **Extracting Attention Tensors**: Loading Hugging Face models with `attn_implementation="eager"` and `output_attentions=True` to inspect internal attention matrices.
3. **Tokenization Differences**: Seeing how BERT adds special tokens (`[CLS]`, `[SEP]`) while GPT-2 marks word boundaries with `Ġ` (leading spaces).
4. **Heatmap Visualization**: Plotting attention weights with `matplotlib` and `seaborn` to interpret what a specific layer and head focus on.

---

## 📂 Project Structure

```text
Week9/
├── Week9.ipynb    # Interactive Jupyter / Colab notebook for BERT vs. GPT-2 attention heatmaps
└── README.md      # This guide
```

---

## ⚙️ How BERT and GPT-2 Attention Differ

```text
BERT (Bidirectional Encoder)             GPT-2 (Causal Decoder)
Every token attends to ALL tokens        Each token attends ONLY to itself
(past, present, and future).             and previous tokens (lower triangle).

      K1  K2  K3  K4                           K1  K2  K3  K4
  Q1 [ * | * | * | * ]                     Q1 [ * | 0 | 0 | 0 ]
  Q2 [ * | * | * | * ]                     Q2 [ * | * | 0 | 0 ]
  Q3 [ * | * | * | * ]                     Q3 [ * | * | * | 0 ]
  Q4 [ * | * | * | * ]                     Q4 [ * | * | * | * ]
```

---

## 🛠️ Prerequisites
1. **Python 3.10+** (or **Google Colab** / **VS Code Jupyter Extension**)
2. **Internet Connection** (to download `bert-base-uncased` and `gpt2` from Hugging Face on the first run)
3. **Libraries** *(installed automatically by Cell 1 in the notebook)*:
   - `torch`
   - `transformers`
   - `matplotlib`
   - `seaborn`

---

## 🚀 Step-by-Step Setup & How to Run

### Option A: Run in Google Colab
1. Upload `Week9/Week9.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Run **Cell 1** (`!pip install torch transformers matplotlib seaborn`).
3. Run **Cell 2** and type a sentence when prompted (for example: `What does this cat like to have`).

### Option B: Run Locally in VS Code or Jupyter
1. Open `2520030381_GENAI/Week9/Week9.ipynb` in VS Code or JupyterLab.
2. Select your Python environment (e.g., `.MyEnv`).
3. Run **Cell 1** to ensure dependencies are installed.
4. Run **Cell 2** and enter a sentence in the input prompt.

> **Tip:** Make sure to type a non-empty sentence when prompted (e.g., `What does this cat like to have`) rather than pressing Enter on an empty line.

---

## 📊 Understanding the Output & Heatmaps

### Example Text Output:
```text
=================================================================
       BERT vs GPT-2: REAL ATTENTION VISUALIZATION
=================================================================

Enter a sentence (press Enter for the default):
> What does this cat like to have

BERT tokens:
['[CLS]', 'what', 'does', 'this', 'cat', 'like', 'to', 'have', '[SEP]']

GPT-2 tokens:
['What', 'Ġdoes', 'Ġthis', 'Ġcat', 'Ġlike', 'Ġto', 'Ġhave']

Attention tensor shapes:
BERT: (12, 9, 9)
GPT-2: (12, 7, 7)
```

### Reading the Heatmaps:
- **Y-axis (Query tokens)**: The token doing the attending.
- **X-axis (Key tokens)**: The token being attended to.
- **Numbers in each cell**: The post-softmax attention weight (between `0.00` and `1.00`).
- **BERT heatmap**: Values can appear anywhere in the grid because BERT reads the whole sentence at once.
- **GPT-2 heatmap**: Everything above the main diagonal is **`0.00`** because GPT-2 uses a **causal mask** and cannot see future tokens.

---

## 💡 Key Concepts Explained (Beginner Friendly)

### 1. Why is `attn_implementation="eager"` used?
Modern PyTorch/Transformers often use optimized attention kernels (like SDPA or FlashAttention) that don't store the full attention matrix in memory. Setting `attn_implementation="eager"` tells Transformers to compute the standard attention matrix so `output_attentions=True` can return it for visualization.

### 2. What do `LAYER_INDEX = -1` and `HEAD_INDEX = 0` mean?
- `LAYER_INDEX = -1` selects the **last Transformer layer** (closest to the model's final output).
- `HEAD_INDEX = 0` selects the **first attention head** out of the 12 heads in that layer (`shape[0] == 12`).
- Try changing `LAYER_INDEX` (e.g., `0` to `11`) or `HEAD_INDEX` (e.g., `0` to `11`) to discover different attention patterns!

### 3. Why does every row sum to `1.00`?
Each row represents a **softmax probability distribution** for one Query token across all Key tokens. Whether a token spreads its attention evenly or focuses 90% on a single word, the row total is always `1.0` (100%).

### 4. What are `[CLS]`, `[SEP]`, and `Ġ`?
- `[CLS]` and `[SEP]` are special tokens BERT automatically adds to mark the start and end of a sequence.
- `Ġ` in GPT-2's BPE tokenizer simply represents a **leading space** before a word (e.g., `'Ġcat'` means `' cat'`).
