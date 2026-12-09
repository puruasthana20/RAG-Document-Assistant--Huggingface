# RAG Document Assistant

A PDF question-answering application built with Retrieval-Augmented Generation (RAG). Users upload a PDF through a Streamlit interface, the document is split and indexed locally, relevant passages are retrieved and reranked, and the answer is generated with Google Gemini.

## Features

- Upload PDF documents from a Streamlit chat interface
- Recursive text chunking with 500-character chunks and 100-character overlap
- Local Hugging Face embeddings using `BAAI/bge-small-en`
- FAISS in-memory vector search
- Cross-encoder reranking using `BAAI/bge-reranker-base`
- Context-grounded answers in normal or MCQ response mode
- Retrieved source passages displayed in the UI
- FastAPI upload and query endpoints
- Optional RAGAS-based evaluation utilities

## Technology Stack

- **Frontend:** Streamlit
- **API:** FastAPI
- **RAG Framework:** LangChain
- **PDF Processing:** PyPDFLoader
- **Embeddings:** Hugging Face `BAAI/bge-small-en`
- **Vector Store:** FAISS
- **Reranker:** Sentence Transformers `BAAI/bge-reranker-base`
- **Answer Generation:** Google Gemini 2.5 Flash
- **Evaluation:** RAGAS and Hugging Face datasets

## Project Structure

```text
RAG-Document-Assistant--Huggingface/
├── app.py                  # Streamlit frontend
├── rag_basic.py            # Standalone basic RAG example
├── eval_data.py            # Evaluation data helpers
├── evaluation.py           # RAGAS evaluation helper
├── requirements.txt
├── src/
│   ├── main.py             # FastAPI application
│   ├── rag_pipeline.py     # Document processing and RAG flow
│   ├── loader.py           # PDF loading
│   ├── chunking.py         # Text splitting and filtering
│   ├── embeddings.py       # Hugging Face embeddings
│   ├── vectorstore.py      # FAISS vector store
│   ├── retriever.py        # Similarity retriever
│   ├── reranker.py         # Cross-encoder reranking
│   └── generator.py        # Gemini answer generation
└── data/                   # Temporary uploaded PDFs
```

## Prerequisites

- Python 3.10 or newer
- A Google Gemini API key
- Internet access for downloading Hugging Face models and calling Gemini

## Installation

```bash
git clone https://github.com/puruasthana20/RAG-Document-Assistant--Huggingface.git
cd RAG-Document-Assistant--Huggingface
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**Linux/macOS**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

## Running the Application

Start the FastAPI backend:

```bash
uvicorn src.main:app --reload
```

Backend documentation will be available at:

- API: `http://127.0.0.1:8000`
- Swagger UI: `http://127.0.0.1:8000/docs`

In a second terminal, start Streamlit:

```bash
streamlit run app.py
```

Open `http://localhost:8501`, upload a PDF, choose `normal` or `mcq`, and ask a question.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Health/status message |
| `POST` | `/upload` | Upload and process a PDF |
| `POST` | `/query` | Query the currently processed document |

Example query request:

```json
{
  "question": "What is the main topic of this document?",
  "mode": "normal"
}
```

## RAG Pipeline

```text
PDF Upload
    ↓
PyPDF document loading
    ↓
Chunking and filtering
    ↓
Hugging Face embeddings
    ↓
FAISS similarity search
    ↓
Cross-encoder reranking
    ↓
Top 3 context passages
    ↓
Gemini 2.5 Flash
    ↓
Answer and source passages
```

## Evaluation

The repository includes `evaluation.py`, which accepts questions, answers, retrieved contexts, and ground-truth answers and returns RAGAS evaluation results.

## Limitations

- One PDF is kept in memory at a time
- Uploaded files and the FAISS index are not persistent after the backend restarts
- Answers require a valid Gemini API key
- Hugging Face embedding and reranker models require an initial download
- The backend and Streamlit UI currently use fixed local URLs

## Latest Commit

The repository state described here corresponds to the latest commit:

- **Commit:** [`695ed2ba49747868b241f725bc35948ed65efaf3`](https://github.com/puruasthana20/RAG-Document-Assistant--Huggingface/commit/695ed2ba49747868b241f725bc35948ed65efaf3)
- **Message:** `Restore Hugging Face working pipeline with sentence-transformers and local embeddings`
- **Date:** 2026-07-04
- **Branch:** `huggingface-pipeline`

## Author

**Puru Asthana**

AI/ML enthusiast focused on machine learning, NLP, large language models, and retrieval-augmented generation.