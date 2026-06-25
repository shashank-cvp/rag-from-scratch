# RAG from Scratch

Building a Retrieval-Augmented Generation pipeline from scratch — document ingestion, chunking, embedding, vector search, and OpenAI API integration. No LangChain abstractions.

Understanding what's actually happening inside a RAG system before using frameworks.

---

## What's Inside

| Component | Description |
|---|---|
| `ingestion/` | Document loading and chunking |
| `embeddings/` | Text embedding via OpenAI API |
| `retrieval/` | FAISS vector store + similarity search |
| `generation/` | OpenAI API query with retrieved context |
| `api/` | FastAPI endpoint exposing the RAG pipeline |
| `notebooks/` | Step-by-step walkthrough |

---

## Structure

```
rag-from-scratch/
├── ingestion/
│   ├── loader.py             # PDF, TXT, markdown ingestion
│   ├── chunker.py            # Fixed-size + semantic chunking
│   └── __init__.py
├── embeddings/
│   ├── openai_embedder.py    # text-embedding-3-small
│   └── __init__.py
├── retrieval/
│   ├── vector_store.py       # FAISS index build + search
│   ├── retriever.py          # Top-k retrieval
│   └── __init__.py
├── generation/
│   ├── prompt.py             # Prompt template with context injection
│   ├── generator.py          # OpenAI GPT-4o call
│   └── __init__.py
├── api/
│   ├── main.py               # FastAPI app
│   └── schemas.py
├── notebooks/
│   ├── 01_chunking_strategies.ipynb
│   ├── 02_embeddings_and_similarity.ipynb
│   ├── 03_faiss_vector_store.ipynb
│   └── 04_full_rag_pipeline.ipynb
├── requirements.txt
└── README.md
```

---

## Key Concepts Covered

- Document chunking strategies (fixed-size, overlap, semantic)
- Text embeddings and cosine similarity
- FAISS vector index — build, save, load, search
- Prompt engineering with retrieved context
- OpenAI API integration (embeddings + chat completion)
- FastAPI wrapper for the full pipeline

---

## Setup

```bash
git clone https://github.com/shashank-cvp/rag-from-scratch
cd rag-from-scratch
pip install -r requirements.txt
export OPENAI_API_KEY=your_key_here
```

---

## Run

```bash
# Index a document
python -m ingestion.loader --file docs/sample.pdf

# Query
python -m generation.generator --query "What is the main argument of this paper?"

# API
uvicorn api.main:app --reload
```

---

## Requirements

```
openai
faiss-cpu
numpy
fastapi
uvicorn
pypdf
tqdm
jupyter
```
