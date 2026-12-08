# Week 7: Next-Token Prediction with GPT-2 & Hugging Face

Welcome to **Week 7**! 👋 In this lab, we explore **how Large Language Models (LLMs) actually generate text** under the hood: by predicting the **next token** one step at a time.

Instead of just receiving a finished paragraph from a chatbot, you will inspect the raw **top 5 candidate tokens** and their **exact probabilities** using both a **local GPT-2 model** (`transformers` + PyTorch) and a **cloud-hosted model** via the **Hugging Face Inference API**.

---

## 📖 Table of Contents
- [What You Will Learn](#-what-you-will-learn)
- [Project Structure](#-project-structure)
- [How Next-Token Prediction Works](#-how-next-token-prediction-works)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Setup](#-step-by-step-setup)
- [How to Run](#-how-to-run)
- [Key Concepts Explained (Beginner Friendly)](#-key-concepts-explained-beginner-friendly)

---

## 🎯 What You Will Learn
1. **Next-Token Prediction**: How causal language models like GPT-2 take an incomplete prompt and predict what comes next.
2. **Logits & Softmax**: Converting raw model scores (*logits*) into human-readable probabilities that add up to 100%.
3. **Top-K Candidates**: Extracting and decoding the top 5 most likely next tokens (`torch.topk`).
4. **Local vs. Cloud Inference**: Running an open-source model locally on your machine (`main.py`, `local_model.py`) versus calling a remote model through Hugging Face's `InferenceClient` (`huggingface.py`).

---

## 📂 Project Structure

```text
Week7/
├── main.py             # Runs GPT-2 locally (no .env required) and prints top-5 next tokens
├── local_model.py      # Runs GPT-2 locally using HF_TOKEN from .env
├── huggingface.py      # Queries a remote model via Hugging Face InferenceClient (.env required)
├── requirements.txt    # Python dependencies (transformers, torch, python-dotenv, huggingface_hub)
├── gitignore           # Keeps .env and __pycache__/ out of version control
└── README.md           # This guide
```

---

## ⚙️ How Next-Token Prediction Works

```text
+---------------------------------------+
|  Prompt: "Artificial Intelligence is  |
|           ruling the"                 |
+---------------------------------------+
                   |
                   v  Tokenizer (Text -> Token IDs)
+---------------------------------------+
|  Model: openai-community/gpt2         |
|  Outputs raw scores (Logits)          |
+---------------------------------------+
                   |
                   v  torch.softmax(logits, dim=-1)
+---------------------------------------+
|  Probabilities across entire vocab    |
+---------------------------------------+
                   |
                   v  torch.topk(..., k=5)
+---------------------------------------+
|  Top 5 Next-Token Candidates (%)      |
+---------------------------------------+
```

---

## 🛠️ Prerequisites
1. **Python 3.10+**
2. **Hugging Face Account & Token** *(required for `local_model.py` and `huggingface.py`)*:
   - Create a free account at [huggingface.co](https://huggingface.co/).
   - Generate an Access Token under **Settings → Access Tokens**.

---

## 🚀 Step-by-Step Setup

### Step 1: Open Terminal in the Week 7 Folder
```bash
cd "2520030381_GENAI/Week7"
```

### Step 2: Install Required Packages
```bash
pip install -r requirements.txt
```

### Step 3: Create a `.env` File *(for `local_model.py` and `huggingface.py`)*
Create a file named `.env` inside `Week7/` with your Hugging Face credentials:
```env
HF_TOKEN=hf_your_access_token_here
HF_MODEL_ID=your_selected_model_id_here
```
> **Note:** `main.py` downloads and runs `openai-community/gpt2` directly without needing a `.env` file.

---

## ▶️ How to Run

### Option 1: Run GPT-2 Locally (No `.env` Needed)
```bash
python main.py
```

#### Example Terminal Output:
```text
Loading GPT-2 model...

Input sentence: Artificial Intelligence is ruling the

Top 5 next-token predictions:
--------------------------------
1. Token: ' world' | Probability: 42.1530%
2. Token: ' roost' | Probability: 3.8412%
3. Token: ' internet' | Probability: 2.1045%
4. Token: ' market' | Probability: 1.8720%
5. Token: ' tech' | Probability: 1.5431%

Experiment completed!
```
*(Exact probabilities may vary slightly depending on library versions.)*

### Option 2: Run GPT-2 Locally with `HF_TOKEN`
```bash
python local_model.py
```
This runs the same `openai-community/gpt2` next-token experiment while authenticating downloads with `HF_TOKEN` from `.env` (useful for higher rate limits).

### Option 3: Query a Remote Model via Hugging Face Inference API
```bash
python huggingface.py
```
This sends the prompt `"The sun rises in the"` to the model specified by `HF_MODEL_ID` using `InferenceClient.text_generation(..., max_new_tokens=1, details=True, top_n_tokens=5, do_sample=False)` and converts each token's `logprob` into a percentage using `math.exp(token.logprob)`.

---

## 💡 Key Concepts Explained (Beginner Friendly)

### 1. What are Logits?
When an LLM processes your prompt, it doesn't immediately output a word. Instead, it outputs a list of raw, unnormalized numbers—one for every token in its vocabulary (50,257 tokens for GPT-2). These raw numbers are called **logits**.

### 2. Why do we apply `softmax`?
Raw logits can be negative, zero, or huge positive numbers. The **softmax** function converts those raw scores into **probabilities between 0 and 1** (or 0% to 100%) that all sum up to 1.

### 3. What does `logits[:, -1, :]` mean?
- `:` selects all items in the batch (here, 1 sentence).
- `-1` selects the **last token position** of the input prompt—because that is the position predicting what comes *next*.
- `:` selects the scores for every token in the vocabulary.

### 4. What is `logprob` in `huggingface.py`?
Cloud APIs often return the **natural logarithm of the probability** (`logprob`) instead of the raw percentage for numerical stability. Calling `math.exp(token.logprob)` converts it back into a standard probability between `0` and `1`.
