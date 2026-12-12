# Week 11: Decoding Strategies, Sampling Sweep & Evaluation Kit

## Aim
To explore LLM decoding parameters (`greedy`, `temperature`, `top_k`, `top_p`) on `Qwen/Qwen2.5-0.5B-Instruct`, evaluate generation quality across a golden question set, and inspect next-token distributions interactively through a FastAPI app.

## Key Capabilities
- **Evaluation Kit (`evalkit.py`)**: Loads `Qwen/Qwen2.5-0.5B-Instruct`, formats chat prompts with a DSA tutor system instruction, generates outputs under specified decoding settings, and auto-labels responses (`correct`, `hallucination`, `over_confidence`, `missed_refusal`, `unhelpful_refusal`, `verbosity`, `language_gap`).
- **Parameter Sweep (`sweep.py`)**: Evaluates decoding strategies (`greedy`, `T=0.3`, `T=1.2`, `T=1.2 + k=10`, `T=1.2 + p=0.9`), saves raw/summary CSVs (`sweep_raw.csv`, `sweep_summary.csv`), and plots `pass_rate.png`.
- **Human Review (`review.py`)**: Compares automated labels against `reviewed_label` overrides and reports reviewer agreement.
- **Interactive FastAPI Demo (`app.py`)**: Visualizes top-15 next-token probabilities and kept/filtered tokens under live `temperature`, `top_k`, `top_p`, and `greedy` settings via `static/index.html`.

## Project Structure
```text
week-11/
├── .gitignore          # Ignores .env, .venv, and cache files
├── requirements.txt    # transformers, torch, pandas, matplotlib, fastapi, uvicorn
├── app.py              # FastAPI server for interactive sampling inspection
├── evalkit.py          # Model loading, generation, and automated evaluation logic
├── golden.json         # Curated evaluation questions and expected behaviors
├── sweep.py            # Automated decoding parameter sweep & visualization
├── review.py           # Human vs. auto-label agreement summary
├── pass_rate.png       # Generated pass rate bar chart
├── sweep_raw.csv       # Raw sweep outputs and labels
├── sweep_summary.csv   # Aggregated pass rate and word count summary
└── static/
    └── index.html      # Interactive sampling demo UI
```

## Setup & Execution

1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

2. **Run the decoding parameter sweep:**
   ```powershell
   python sweep.py
   ```

3. **Run the interactive sampling web demo:**
   ```powershell
   uvicorn app:app --reload
   ```
