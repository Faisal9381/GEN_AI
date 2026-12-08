# Week 8: Scaled Dot-Product & Multi-Head Attention from Scratch

Welcome to **Week 8**! 👋 In this lab, you will build the **core engine of every Transformer and LLM**: **Self-Attention**, written completely from scratch using PyTorch!

Attention is what allows models like GPT and BERT to look at all words in a sentence and figure out **which words are most relevant to each other** (for example, knowing that `"it"` refers to `"cat"`). Here, you will implement both **Scaled Dot-Product Attention** and **Multi-Head Attention** step by step.

---

## 📖 Table of Contents
- [What You Will Learn](#-what-you-will-learn)
- [Project Structure](#-project-structure)
- [How Attention Works](#-how-attention-works)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Setup](#-step-by-step-setup)
- [How to Run](#-how-to-run)
- [Key Concepts Explained (Beginner Friendly)](#-key-concepts-explained-beginner-friendly)

---

## 🎯 What You Will Learn
1. **Queries, Keys, and Values ($Q, K, V$)**: How embeddings are projected into three distinct roles to compute relevance.
2. **Scaled Dot-Product Attention**: Implementing $\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$ in PyTorch.
3. **Causal Masking**: Using an upper-triangular mask filled with $-\infty$ so decoder models (like GPT) cannot peek at future tokens.
4. **Multi-Head Attention**: Splitting an embedding (`embed_dim = 8`) into multiple parallel heads (`num_heads = 2`), running attention on each head, and projecting the combined output with `nn.Linear`.

---

## 📂 Project Structure

```text
Week8/
├── main.py             # Implements scaled_dot_product_attention() and MultiHeadAttention
├── requirements.txt    # Python dependencies (torch)
└── README.md           # This guide
```

---

## ⚙️ How Attention Works

### 1. Scaled Dot-Product Attention
```text
   Q (Query)     K (Key)                   V (Value)
       \           /                           |
        v         v                            |
     [ Q @ K^T ]  (Similarity scores)          |
           |                                   |
           v                                   |
     [ / sqrt(d_k) ]  (Scale for stability)    |
           |                                   |
           v                                   |
     [ Causal Mask ]  (Optional: set future    |
           |           positions to -inf)      |
           v                                   |
     [  Softmax  ]  -> Attention Weights       |
           |                                   |
           +-----------------> [ Weights @ V ]-+
                                      |
                                      v
                              Attention Output
```

### 2. Multi-Head Attention (`embed_dim = 8`, `num_heads = 2`)
```text
Input x: (1, 3, 8)
   ├──> W_Q, W_K, W_V (Linear projections)
   ├──> Split into 2 heads: (1, 2, 3, 4)  [head_dim = 8 / 2 = 4]
   ├──> Run Scaled Dot-Product Attention on both heads in parallel
   ├──> Combine heads back to (1, 3, 8)
   └──> Final Linear layer W_O -> Output: (1, 3, 8)
```

---

## 🛠️ Prerequisites
1. **Python 3.10+**
2. **PyTorch** (`torch`)

---

## 🚀 Step-by-Step Setup

### Step 1: Open Terminal in the Week 8 Folder
```bash
cd "2520030381_GENAI/Week8"
```

### Step 2: Install Required Packages
```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

Execute the script:
```bash
python main.py
```

### Example Terminal Output:
```text
Scaled Dot-Product Attention
--------------------------------
Query Shape: torch.Size([1, 3, 4])
Key Shape: torch.Size([1, 3, 4])
Value Shape: torch.Size([1, 3, 4])

Attention Weights:
tensor([[[...],
         [...],
         [...]]])

Attention Output:
tensor([[[...],
         [...],
         [...]]])

Output Shape: torch.Size([1, 3, 4])


Multi-Head Attention
--------------------------------
Input Shape: torch.Size([1, 3, 8])
Number of Heads: 2
Attention Weights Shape: torch.Size([1, 2, 3, 3])

Multi-Head Attention Output:
tensor([[[...]]], grad_fn=<ViewBackward0>)

Output Shape: torch.Size([1, 3, 8])
```
*(Exact tensor values are random on each run because `Q`, `K`, `V`, and `x` are generated with `torch.randn`.)*

---

## 💡 Key Concepts Explained (Beginner Friendly)

### 1. What are Query ($Q$), Key ($K$), and Value ($V$)?
Think of searching for a video online:
- **Query ($Q$)**: What you are looking for.
- **Key ($K$)**: The title/tags of each video.
- **Value ($V$)**: The actual video content you get back.

Each token creates a Query and compares it against every token's Key. High matches get higher attention weights, meaning more of that token's Value is blended into the output.

### 2. Why divide by $\sqrt{d_k}$?
When the dimension $d_k$ is large, dot products ($QK^T$) can grow very large, pushing the `softmax` function into regions with tiny gradients. Dividing by $\sqrt{d_k}$ keeps the numbers well-behaved during training.

### 3. Why does Causal Masking use `-inf`?
In `scaled_dot_product_attention(..., causal=True)`, `torch.triu(..., diagonal=1)` marks all **future token positions** above the diagonal. Setting their scores to `-inf` ensures that after `softmax`, their attention weight becomes **exactly `0.0`**—preventing the model from cheating by looking ahead.

### 4. Why use Multiple Heads?
A single attention head can only focus on one type of relationship at a time. **Multi-Head Attention** lets the model learn multiple relationships simultaneously (for example, Head 1 might track subject-verb agreement while Head 2 tracks adjectives and nouns).
