# 🧠 Production-Ready RAG Document Assistant

An intelligent document question-answering system built using **Retrieval-Augmented Generation (RAG)**. It allows users to upload PDF documents and ask natural-language questions, generating context-aware answers grounded in the uploaded content.

The project combines **Hugging Face embeddings, FAISS vector search, and Ollama-powered LLM inference** with a FastAPI backend and Streamlit frontend.

## 🚀 Overview

Traditional language models can struggle to answer questions about private, domain-specific, or newly uploaded documents. This project addresses that limitation through Retrieval-Augmented Generation.

Instead of sending an entire document directly to an LLM, the system:

1. Extracts text from uploaded PDF documents.
2. Splits the extracted text into smaller, manageable chunks.
3. Converts chunks into vector embeddings using Hugging Face.
4. Stores the embeddings in a FAISS vector index.
5. Retrieves relevant document chunks based on the user's question.
6. Passes the retrieved context to an LLM running locally through Ollama.
7. Generates a response based on the retrieved document content.

## ✨ Key Features

- **Dynamic PDF Upload:** Upload documents instead of relying on predefined datasets.
- **Semantic Search:** Retrieve relevant information based on meaning rather than exact keyword matching.
- **Context-Aware Responses:** Generate answers using information retrieved from the uploaded document.
- **Local LLM Inference:** Use Ollama to run language models locally.
- **Efficient Vector Search:** Use FAISS for similarity-based retrieval.
- **Multiple Response Modes:** Support Normal Question Answering and MCQ-oriented responses.
- **Interactive Interface:** Chat with documents through a Streamlit interface.
- **REST API Backend:** Handle document uploads and queries through FastAPI.
- **Source-Aware Responses:** Display retrieved document excerpts to help users understand the basis of answers.

## 🏗️ System Architecture

```text
             USER
               |
               v
       STREAMLIT FRONTEND
               |
               v
          FASTAPI BACKEND
               |
        +------+------+
        |             |
        v             v
    PDF UPLOAD     USER QUERY
        |             |
        v             v
   PDF LOADER    QUERY EMBEDDING
        |             |
        v             v
     CHUNKING      FAISS SEARCH
        |             |
        v             v
 HUGGING FACE     RETRIEVER
  EMBEDDINGS          |
        |             v
        v       RELEVANT CHUNKS
       FAISS           |
     VECTOR STORE     v
        |          PROMPT
        |             |
        +-------------+
                      |
                      v
                 OLLAMA LLM
                      |
                      v
               GENERATED ANSWER
                      |
                      v
                STREAMLIT UI
```

## ⚙️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| LLM Runtime | Ollama |
| Embedding Model | Hugging Face Sentence Transformers |
| Embedding Model Used | `sentence-transformers/all-MiniLM-L6-v2` |
| Vector Store | FAISS |
| Document Loader | PyPDFLoader |
| Text Splitting | RecursiveCharacterTextSplitter |
| Framework | LangChain |
| API Communication | REST API, Requests |
| PDF Processing | PyPDF |

## 🔄 How It Works

### 1. Document Upload

The user uploads a PDF through the Streamlit interface.

The frontend sends the document to the FastAPI backend through the `/upload` endpoint.

### 2. Document Loading

The uploaded PDF is processed using LangChain's `PyPDFLoader`.

The loader extracts text and organizes it into document objects containing page content and metadata.

### 3. Text Chunking

Large documents are divided into smaller chunks using `RecursiveCharacterTextSplitter`.

**Configuration:**

- Chunk Size: 500 characters
- Chunk Overlap: 100 characters

Overlapping chunks help preserve contextual information across chunk boundaries.

### 4. Text Embeddings

Each chunk is converted into a numerical vector using the Hugging Face model:

`sentence-transformers/all-MiniLM-L6-v2`

Embeddings capture semantic information, allowing the system to identify text with similar meanings even when the wording differs.

### 5. Vector Storage

The generated embeddings are stored in a FAISS vector index.

FAISS enables efficient similarity-based retrieval of relevant document chunks.

### 6. Query Processing

When a user asks a question:

- The question is converted into an embedding using the same Hugging Face model.
- FAISS searches for semantically similar document vectors.
- The retriever returns the most relevant chunks.

The retrieval configuration uses `k=7` to retrieve up to seven relevant chunks.

### 7. Context Construction

The retrieved chunks are combined into a context that is passed to the language model along with the user's question.

### 8. Response Generation

Ollama runs the selected language model locally and generates an answer using the retrieved context.

The prompt instructs the model to answer based on the supplied document information rather than inventing unsupported details.

### 9. Response Display

The generated answer is returned through FastAPI and displayed in the Streamlit chat interface, along with retrieved source excerpts where available.

## 📁 Project Structure

```text
Production-Ready-RAG/
│
├── app.py                  # Streamlit frontend
├── requirements.txt        # Python dependencies
├── .env                    # Environment variables
├── .gitignore
│
├── data/
│   └──                     # Uploaded PDF documents
│
└── src/
    ├── main.py             # FastAPI application
    ├── rag_pipeline.py     # Main RAG orchestration
    ├── loader.py           # PDF document loading
    ├── chunking.py         # Text splitting
    ├── embeddings.py       # Hugging Face embeddings
    ├── vectorstore.py      # FAISS vector storage
    ├── retriever.py        # Similarity-based retrieval
    └── generator.py        # Ollama LLM integration
```

## 🛠️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Python 3.10 or later
- Git
- Ollama

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd Production-Ready-RAG
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Ollama

Download and install Ollama from:

https://ollama.com/

Download the language model you intend to use:

```bash
ollama pull <model-name>
```

Start Ollama:

```bash
ollama serve
```

Make sure the model configured in `src/generator.py` matches the model downloaded through Ollama.

### 5. Configure Environment Variables

Create a `.env` file in the project root if your application uses environment variables.

Keep sensitive configuration out of version control.

### 6. Start the FastAPI Backend

Open the first terminal:

```bash
uvicorn src.main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

### 7. Start the Streamlit Frontend

Open a second terminal:

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔌 API Endpoints

The FastAPI backend exposes the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check API status |
| POST | `/upload` | Upload and process a PDF |
| POST | `/query` | Ask questions about the uploaded document |

### Upload Document

**Endpoint:**

```http
POST /upload
```

Accepts a PDF file, saves it, and triggers the document-processing pipeline.

### Query Document

**Endpoint:**

```http
POST /query
```

Example request:

```json
{
  "question": "What are the main topics discussed in this document?",
  "mode": "normal"
}
```

The response contains the generated answer and, where provided by the backend, source information.

## 🧪 Example Usage

1. Launch the application.
2. Upload a PDF document.
3. Wait for document processing and vector indexing.
4. Enter a question related to the document.
5. Receive an answer generated using retrieved document context.
6. Explore the retrieved source excerpts.

**Example questions:**

- What is the main objective of this document?
- Summarize the important concepts.
- Explain the methodology discussed.
- What are the key findings?
- Generate multiple-choice questions based on this document.

## 💡 Why RAG?

| Traditional LLM | RAG-Based System |
|---|---|
| Relies primarily on learned knowledge | Retrieves information from external documents |
| May lack private document knowledge | Can answer using uploaded documents |
| Can generate unsupported answers | Grounds responses in retrieved context |
| Requires additional training for new knowledge | Can index new documents without fine-tuning |

RAG provides a practical way to connect language models with external knowledge sources without retraining the model whenever new documents are introduced.

## 🔍 Design Decisions

**Why Hugging Face?**

Provides pretrained embedding models that convert text into meaningful numerical representations. The selected MiniLM model offers a lightweight balance between performance and semantic retrieval quality.

**Why FAISS?**

Provides efficient similarity search over vector representations, making it suitable for retrieving relevant document chunks.

**Why Ollama?**

Allows language models to run locally, offering greater control over inference and reducing dependence on hosted LLM APIs.

**Why FastAPI?**

Provides a lightweight backend with REST endpoints, request validation, and asynchronous file-upload support.

**Why Streamlit?**

Enables rapid development of an interactive document-chat interface without building a separate frontend application.

**Why LangChain?**

Simplifies integration between document loaders, text splitters, embedding models, vector stores, and retrieval components.

## 🚧 Challenges and Learnings

During development, the project involved solving several practical engineering challenges:

- Designing a complete document-ingestion and retrieval pipeline.
- Choosing suitable chunk sizes and overlap to preserve context.
- Integrating embedding models with FAISS.
- Connecting a local LLM runtime with the retrieval pipeline.
- Separating frontend and backend responsibilities.
- Handling uploaded documents dynamically.
- Balancing retrieval quality, inference speed, and system resource requirements.

The project provided practical experience in RAG architecture, semantic search, vector databases, API development, and LLM integration.

## 🔮 Future Improvements

- Support for multiple document formats such as DOCX and TXT.
- Persistent vector storage and document indexing.
- Multi-document retrieval.
- Hybrid search combining keyword and semantic retrieval.
- Advanced reranking for improved retrieval relevance.
- Conversation memory and follow-up questions.
- User authentication and document-level access control.
- Retrieval and response evaluation using faithfulness and relevance metrics.
- Cloud deployment and performance optimization.

## 👨‍💻 Author

**Puru Asthana**

B.Tech Computer Science Engineering

- GitHub: https://github.com/puruasthana20
- LinkedIn: https://linkedin.com/in/puru-asthana

---

**Built to explore practical applications of Retrieval-Augmented Generation, semantic search, and locally hosted Large Language Models.**
