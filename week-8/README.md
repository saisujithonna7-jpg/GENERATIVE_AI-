# Week 8: Scaled Dot-Product & Multi-Head Attention

## Aim
To implement **Scaled Dot-Product Attention** (with optional causal masking) and **Multi-Head Attention** from scratch using PyTorch.

## Key Capabilities
- **Scaled Dot-Product Attention**: Computes attention scores (`QK^T / sqrt(d_k)`), optionally applies upper-triangular causal masks, normalizes with `torch.softmax`, and computes weighted value outputs.
- **Multi-Head Attention (`nn.Module`)**: Projects input embeddings into `Q`, `K`, and `V`, splits representations across multiple heads, runs scaled dot-product attention in parallel, and applies the output projection (`W_O`).
- **Shape & Weight Verification**: Prints tensor shapes, attention weights, and output tensors for sample embeddings.

## Project Structure
```text
week-8/
├── .gitignore         # Ignores .env, .venv, and cache files
├── requirements.txt   # torch
└── main.py            # Attention implementations and test runs
```

## Setup & Execution

1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

2. **Run the script:**
   ```powershell
   python main.py
   ```
