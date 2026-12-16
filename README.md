# RAG Document Q&A — LLM answers grounded in your own documents

> A retrieval-augmented generation (RAG) service that answers natural-language questions
> over a private set of documents (PDF, DOCX, PPTX, TXT) and **cites the source** of every
> answer. Built with FastAPI, LangChain, HuggingFace embeddings, a Qdrant vector database,
> and a hosted Llama 3 70B model.

> **Note:** this project was previously named `API_NVIDIA`. The name referred to the model
> host (NVIDIA's inference API), not the purpose. It was renamed to describe what it does.

---

## What it does

You point the indexer at a folder of documents. It extracts the text, splits it into
overlapping chunks, embeds each chunk, and stores the vectors in Qdrant. At query time the
API embeds the question, retrieves the most relevant chunks, and asks an LLM to answer
**using only those chunks** — returning both the answer and the list of source documents it
drew from, each tagged with an ID so the answer can cite them (`[0]`, `[1]`, ...).

This is the same pattern behind a "chat with your documents" feature: the model never
answers from memory alone, so it can be pointed at private material it was never trained on,
and every claim is traceable to a source.

## Architecture

```mermaid
flowchart LR
    subgraph Ingestion["Ingestion (rag.py)"]
        D["Documents<br/>PDF · DOCX · PPTX · TXT"] --> EXT["Text extraction"]
        EXT --> CHUNK["Token chunking<br/>500 tokens, 50 overlap"]
        CHUNK --> EMB1["Embeddings<br/>msmarco-bert-base-dot-v5"]
        EMB1 --> QD[("Qdrant<br/>collection: vectordb")]
    end

    subgraph Query["Query (api.py — FastAPI)"]
        Q["User question"] --> EMB2["Embed question"]
        EMB2 --> SEARCH["Similarity search<br/>top-k = 10"]
        QD --> SEARCH
        SEARCH --> CTX["Build context<br/>+ source IDs"]
        CTX --> LLM["LLM<br/>Llama 3 70B (NVIDIA API)"]
        LLM --> ANS["Answer + cited sources"]
    end
```

## Stack

| Layer | Choice |
|---|---|
| API | Python · FastAPI · Uvicorn |
| Orchestration | LangChain (`langchain-qdrant`, `langchain-huggingface`, `langchain-text-splitters`) |
| Embeddings | `sentence-transformers/msmarco-bert-base-dot-v5` (768-dim, dot-product, normalized) |
| Vector store | Qdrant (one collection, `vectordb`) |
| LLM | `meta/llama3-70b-instruct`, served via the NVIDIA inference API (OpenAI-compatible endpoint) |
| Ingestion | PyPDF2 · python-docx · python-pptx |

## How it works

**Indexing** (`rag.py`) walks a directory recursively, extracts text per file type, splits
it with a token splitter (`chunk_size=500`, `chunk_overlap=50`), embeds each chunk, and
upserts it into Qdrant. Each chunk stores the source file path as metadata — that metadata is
what makes citation possible.

**Answering** (`api.py`) exposes `POST /LLM_RAG_api`. It embeds the incoming question, runs a
similarity search (`k=10`), assembles the retrieved chunks into a numbered context, and sends
it to the LLM with a system instruction to answer *only* from the context and to reference the
document ID it used. The response returns both the generated `answer` and the list of source
chunks (`id`, `path`, `content`).

## Running it locally

**Prerequisites:** Python 3.11+, Docker, and an NVIDIA API key.

```bash
# 1. Start Qdrant
docker run -p 6333:6333 qdrant/qdrant

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set your NVIDIA API key via environment variable (see .env.example)
export NVIDIA_API_KEY="your_nvidia_api_key"

# 4. Index a folder of documents
python rag.py ./path/to/your/documents

# 5. Start the API
python start_api.py     # or: uvicorn api:app --reload
```

Then query it:

```bash
curl -X POST http://localhost:8000/LLM_RAG_api \
  -H "Content-Type: application/json" \
  -d '{"query": "What is the refund policy?"}'
```

A minimal web interface is included in `web_app.py`.

## Project structure

```
├── api.py            # FastAPI service: retrieval + generation endpoint
├── rag.py            # Ingestion: extract, chunk, embed, index into Qdrant
├── web_app.py        # Minimal web UI
├── start_api.py      # Launcher
├── env_var.py        # Holds the model API key (keep out of version control)
└── requirements.txt
```

## Known limitations & next steps

Honest notes on what this is and isn't:

- **Single global collection.** All documents share one Qdrant collection; there's no
  per-user or per-tenant isolation. (I later solved multi-tenant RAG properly in a production
  system — see [clinic-ai-platform](https://github.com/jmanacleto/clinic-ai-platform).)
- **PDF extraction is basic.** PyPDF2 handles clean digital PDFs; scanned documents would
  need OCR, and extraction quality directly affects retrieval quality.
- **No re-ranking or relevance threshold.** Retrieval returns a fixed top-10; a production
  version would filter by score and re-rank.
- **Secrets handling.** The API key lives in `env_var.py`; this should move to environment
  variables / a secrets manager.

## About

**João Miguel Anacleto** — Data Scientist, applied AI (Brasília, Brazil).
[LinkedIn](https://www.linkedin.com/in/joaomiguelanacleto/)
