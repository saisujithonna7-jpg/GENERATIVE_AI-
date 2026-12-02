# Week 7: Next-Token Prediction & Logits Inspection (GPT-2)

## Aim
To inspect raw model logits and next-token probability distributions from a causal language model (`openai-community/gpt2`) using PyTorch and Hugging Face Transformers.

## Key Capabilities
- **Model & Tokenizer Loading**: Loads `openai-community/gpt2` in evaluation mode.
- **Input Tokenization**: Converts text prompts into token IDs (`pt` tensors).
- **Logit & Softmax Analysis**: Extracts next-token logits (`outputs.logits[0, -1, :]`) and computes probabilities using `torch.softmax`.
- **Top-K Candidate Inspection**: Displays the top 5 predicted next tokens and their probabilities for each prompt.

## Project Structure
```text
week-7/
├── .gitignore         # Ignores .env, .venv, and cache files
├── requirements.txt   # torch, transformers
└── main.py            # Next-token probability inspection script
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
