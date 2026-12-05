# Week 9: Attention Visualization (BERT vs. GPT-2)

## Aim
To extract, compare, and visualize self-attention matrices across bidirectional (**BERT** `bert-base-uncased`) and causal (**GPT-2** `gpt2`) transformer models using PyTorch, Hugging Face Transformers, and Matplotlib.

## Key Capabilities
- **Attention Extraction**: Runs `bert-base-uncased` and `gpt2` with `output_attentions=True` and `attn_implementation="eager"` to collect `[layers, heads, seq, seq]` attention weights.
- **Causal & Sink Checks**: Measures upper-triangular attention mass (`causal_check`) and average attention placed on token 0 (`first_token_share`) per layer.
- **Heatmap Visualizations**: Generates single-head plots, 12-head layer grids, per-layer mean heatmaps, and side-by-side BERT vs. GPT-2 comparisons in `outputs/`.

## Project Structure
```text
week-9/
├── .gitignore         # Ignores .env, .venv, and cache files
├── requirements.txt   # torch, transformers, numpy, matplotlib
├── attention_viz.py   # Attention extraction and visualization script
└── outputs/           # Generated attention heatmap PNG figures
```

## Setup & Execution

1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

2. **Run the visualization script:**
   ```powershell
   python attention_viz.py
   ```
