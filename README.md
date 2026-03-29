# PageIndex Vectorless RAG

A clean implementation of **Retrieval-Augmented Generation (RAG) without any vector database**, using [PageIndex](https://pageindex.io) and [Groq](https://console.groq.com).

## What is Vectorless RAG?

Traditional RAG converts documents into embeddings and stores them in a vector database. Retrieval is done via cosine similarity search.

**Vectorless RAG** takes a different approach:

1. **PageIndex** reads your PDF and builds a **hierarchical reasoning tree** — a structured map of sections and summaries, not embeddings
2. **Groq LLM** reads the lightweight tree (titles + summaries only, no full text) and **reasons** over it to identify which sections are relevant
3. Only the selected sections' full text is fetched and passed to Groq for a final grounded answer

No embeddings. No vector DB. Just LLM reasoning over a document map.

```
PDF → PageIndex Tree → Groq navigates tree → fetch relevant sections → Groq answers
```

## Tech Stack

| Component | Tool |
|-----------|------|
| Document indexing | [PageIndex](https://pageindex.io) |
| LLM inference | [Groq](https://console.groq.com) (`llama-3.1-8b-instant`) |
| Notebook | Jupyter / VS Code |

## Project Structure

```
.
├── page_index.ipynb                          # Main notebook (9-step pipeline)
├── GLOBAL CORPORATE OPERATIONS & HR POLICY MANUAL.pdf   # Sample document
├── .env.example                              # API key template
├── .gitignore
└── README.md
```

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/simran681/pageindex-vectorless-rag.git
cd pageindex-vectorless-rag
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / Mac
.venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install pageindex openai python-dotenv
```

### 4. Set up API keys

```bash
cp .env.example .env
```

Edit `.env` and fill in your keys:

```env
GROQ_API_KEY=your_groq_api_key_here
PAGEINDEX_API_KEY=your_pageindex_api_key_here
```

- Groq API key → [console.groq.com](https://console.groq.com)
- PageIndex API key → [pageindex.io](https://pageindex.io)

### 5. Open the notebook

```bash
jupyter notebook page_index.ipynb
```

Or open directly in VS Code with the Jupyter extension.

## How It Works (9 Steps)

| Step | Description |
|------|-------------|
| 1 | Install dependencies |
| 2 | Set up Groq LLM client (OpenAI-compatible) |
| 3 | Connect to PageIndex |
| 4 | Upload PDF → get `doc_id` |
| 5 | Poll until processing is done, retrieve the reasoning tree |
| 5b | Parse tree into clean 6-section structure |
| 6 | `find_relevant_nodes()` — Groq reads the compact tree and picks relevant `node_id`s |
| 7 | `display_selected_nodes()` — show which pages/sections were selected |
| 8 | `generate_answer()` — fetch only selected sections' full text, send to Groq |
| 9 | `ask()` — single function wrapping the full pipeline |

## Example Queries

```python
await ask("What is the company's policy on annual leave?")
await ask("How should an employee raise a grievance?")
await ask("What are the employee categories and their work hours?")
await ask("What retirement benefits does the company offer?")
```

## Why Vectorless RAG?

| | Traditional RAG | Vectorless RAG |
|---|---|---|
| Storage | Vector database required | No vector DB |
| Retrieval | Cosine similarity | LLM reasoning |
| Transparency | Black box scores | LLM explains why sections were chosen |
| Setup complexity | High | Low |
| Best for | Large corpora | Structured documents |

## Reference

Inspired by [sjsoumil/PageIndex-Vectorless-RAG](https://github.com/sjsoumil/PageIndex-Vectorless-RAG).
