# Week 3 — Prompting Techniques: The Support-Desk Assistant

Four prompting techniques applied to one domain: an AI support-desk assistant for a
small online store. Everything runs locally on the open model **`llama3.1:8b`** through
[Ollama](https://ollama.com), and each script has a built-in PASS/FAIL check.

This is the Week 3 assignment from
[AI-Augmented Software Engineering](https://github.com/scottyUX/AI-Augmented-Software-Engineering)
(`assignments/03-anatomy-of-coding-agents/prompting-techniques/`). Only the parts of the starter
files marked `TODO` were edited (the prompts, the tool descriptions, and the retriever in `rag.py`).
The model, test cases and checks are unchanged.

| File | Technique | Task |
|---|---|---|
| `k_shot_prompting.py` | Few-shot (k-shot) prompting | Classify a ticket as `billing`, `shipping`, `returns` or `technical` |
| `chain_of_thought.py` | Chain-of-thought | Decide refund eligibility, ending in `DECISION: YES/NO` |
| `tool_calling.py` | Tool calling | Call `get_order_status(order_id)` with the right order ID |
| `rag.py` | Retrieval-augmented generation | Answer only from `data/help_center.txt`, and refuse when the answer isn't there |

See [`writeup.md`](writeup.md) for the final prompts, real sample inputs and outputs, and what I learned.

## Requirements
- [Ollama](https://ollama.com/download)
- Python 3.10+
- About 5 GB of disk space for the model

## Setup
1. Install Ollama and make sure it is running (the desktop app starts the server, or run `ollama serve`).
2. Download the model:
   ```bash
   ollama pull llama3.1:8b
   ```
3. Install the Ollama Python client:
   ```bash
   python -m pip install ollama
   ```

## Run the four checks
```bash
python k_shot_prompting.py
python chain_of_thought.py
python tool_calling.py
python rag.py
```
Expected results: k-shot 4/4, chain-of-thought 3/3, tool calling PASS, RAG 3/3.
The first run can take a minute or more while the model loads into memory.
