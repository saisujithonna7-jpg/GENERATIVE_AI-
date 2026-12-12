# Week 10: Comparing Three Transformer Families (BERT vs. DistilGPT-2 vs. Flan-T5)

## Aim
To compare encoder-only (**BERT** `bert-base-uncased`), decoder-only (**DistilGPT-2** `distilgpt2`), and encoder-decoder (**Flan-T5** `google/flan-t5-small`) transformer architectures behind a unified **FastAPI** web application acting as a DSA tutor.

## Key Capabilities
- **Unified FastAPI Server**: Loads all three transformer models at startup and serves an interactive web UI (`static/index.html`) plus REST endpoints (`/compare`).
- **Architecture Comparison**:
  - **BERT (Encoder)**: Performs masked token prediction (`[MASK]`) via `fill-mask` pipeline.
  - **DistilGPT-2 (Decoder)**: Performs autoregressive next-token continuation via `text-generation`.
  - **Flan-T5 (Encoder-Decoder)**: Performs instruction/question answering via `AutoModelForSeq2SeqLM`.
- **Latency Benchmarking**: Measures inference execution time in milliseconds for each model.

## Project Structure
```text
week-10/
├── .gitignore         # Ignores .env, .venv, and cache files
├── requirements.txt   # fastapi, uvicorn, transformers, torch, sentencepiece
├── app.py             # FastAPI backend comparing BERT, DistilGPT-2, and Flan-T5
└── static/
    └── index.html     # Interactive frontend UI
```

## Setup & Execution

1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

2. **Start the FastAPI server:**
   ```powershell
   uvicorn app:app --reload
   ```

3. **Open in browser:**
   - Web UI: `http://127.0.0.1:8000`
   - API Docs: `http://127.0.0.1:8000/docs`
