# Generative AI Lab Experiments

This repository contains lab experiments covering end-to-end Generative AI concepts—from foundational API calls to provider-agnostic architectures, database observability, and tokenizer analysis.

---

## Experiments Overview

| Week | Experiment Title | Description | Technologies |
| :---: | :--- | :--- | :--- |
| [**Week 1**](week-1/README.md) | **Getting Started with Google Gemini API** | Basic text generation and environment configuration using Google GenAI SDK. | Python, Google GenAI SDK, python-dotenv |
| [**Week 2**](week-2/README.md) | **Provider-Agnostic LLM Client** | Unified adapter interface over cloud (Gemini) and local (Ollama/Llama 3.2) models with unit tests. | Strategy Pattern, Ollama, REST API, pytest |
| [**Week 3**](week-3/README.md) | **LLM Observability with MongoDB** | Capturing token usage, latency (ms), and cost, with retry mechanisms and MongoDB Atlas persistence. | PyMongo, MongoDB Atlas, Fault Tolerance |
| [**Week 4**](week-4/README.md) | **Tokenizer Lab: BPE vs. WordPiece vs. SentencePiece** | Comparing subword tokenizers across English, Telugu, and Hindi scripts. | Hugging Face Transformers, SentencePiece |
| [**Week 5**](week-5/README.md) | **LLM Feature Budget and Capacity Planning** | Modeling token economics, RPM/TPM limits, cost estimation, and capacity planning with unit tests. | Python, dataclasses, unittest, python-dotenv |
| [**Week 6**](week-6/README.md) | **Golden Question Set Baseline Evaluation** | Evaluating local LLM (`llama3.2`) answers against a curated golden dataset with keyword coverage scoring. | Python, Ollama REST API, requests, CSV |
| [**Week 7**](week-7/README.md) | **Next-Token Prediction & Logits Inspection** | Inspecting next-token logits and top-k softmax probabilities using GPT-2. | Python, PyTorch, Hugging Face Transformers |
| [**Week 8**](week-8/README.md) | **Scaled Dot-Product & Multi-Head Attention** | Implementing Scaled Dot-Product Attention (with causal masking) and Multi-Head Attention from scratch. | Python, PyTorch (`torch.nn`) |
| [**Week 9**](week-9/README.md) | **Attention Visualization (BERT vs. GPT-2)** | Extracting and visualizing self-attention heatmaps, causal masking, and sink tokens across BERT and GPT-2. | Python, PyTorch, Transformers, Matplotlib |
| [**Week 10**](week-10/README.md) | **Three Transformer Families (BERT vs. DistilGPT-2 vs. Flan-T5)** | FastAPI web app comparing encoder, decoder, and encoder-decoder transformers on DSA prompts. | FastAPI, Uvicorn, Transformers, PyTorch |
| [**Week 11**](week-11/README.md) | **Decoding Strategies & Sampling Sweep** | Interactive sampling inspector and automated decoding sweep (`greedy`, `temperature`, `top_k`, `top_p`) on Qwen2.5-0.5B-Instruct. | FastAPI, Transformers, Pandas, Matplotlib |

---

## Global Environment Setup

Create and activate a virtual environment in the workspace root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Navigate into any week's directory and run its corresponding application:

```powershell
# Example: Week 2
cd week-2
pip install -r requirements.txt
python main.py
```
