# LLM Zoomcamp 2026 - Homework 4: Evaluation

This homework evaluates text, vector, and hybrid search over the course lesson chunks using a fixed ground-truth dataset.

## Setup

Install dependencies:

```bash
uv sync
```

Download the local ONNX embedding model:

```bash
uv run python download.py
```

Create a `.env` file with your `OPENAI_API_KEY` before running Q1.

## Run

```bash
uv run jupyter notebook
```

Open `homework.ipynb` and run the cells in order.

## Homework Answers

### Q1. Generating questions

Question: What's the average number of input tokens across the 3 OpenAI structured-output calls for the first 3 lesson pages?

Answer: `1400`

Measured average: `1352.0` input tokens (`1019`, `1285`, `1752`).

### Q2. First result with text search

Question: After running `text_search` for the first ground-truth question, what's the `filename` of the first result?

Answer: `01-agentic-rag/lessons/03-rag.md`

### Q3. First result with vector search

Question: After running `vector_search` for the same question, what's the `filename` of the first result?

Answer: `01-agentic-rag/lessons/01-intro.md`

### Q4. Evaluating text search

Question: Evaluate `text_search` on the ground truth data. What's the Hit Rate?

Answer: `0.76`

Measured value: `0.7583`.

### Q5. Evaluating vector search

Question: Evaluate `vector_search`. What's the MRR?

Answer: `0.55`

Measured value: `0.5486`.

### Q6. Tuning hybrid search

Question: Which RRF `k` gives the best MRR among `1`, `50`, `100`, and `200`?

Answer: `1`

Measured MRR values: `k=1` -> `0.6482`; `k=50` -> `0.6379`; `k=100` -> `0.6379`; `k=200` -> `0.6379`.

## Files

- `homework.ipynb`: starter notebook laid out by homework question.
- `ground-truth.csv`: provided full ground truth with 360 questions.
- `evaluation_utils.py` and `rag_helper.py`: course helper modules.
- `embedder.py` and `download.py`: local ONNX embedding setup from HW2.
- `pyproject.toml`: dependencies.
