# Legal RAG – AI Legal Document Assistant

An AI-powered Legal Document Assistant built using **Retrieval-Augmented Generation (RAG)**. The system allows users to upload legal PDF documents, retrieve relevant legal information through semantic similarity search, and generate context-aware answers using a Large Language Model (LLM).

The project combines **LangChain, ChromaDB, Ollama, Llama 3.1, and Nomic Embeddings** to create a document-based question-answering system.

## Project Overview

Legal documents often contain complex terminology, lengthy sections, and important legal provisions that can be difficult to locate manually.

This project addresses that challenge by implementing a Retrieval-Augmented Generation pipeline that retrieves relevant information from uploaded legal documents and uses an LLM to generate understandable answers.

Instead of relying entirely on the LLM's pre-trained knowledge, the system retrieves relevant document passages and provides them as context for answer generation.

## Key Features

- **PDF Document Upload:** Upload legal PDF documents for processing.
- **Text Extraction:** Extract text and metadata from PDF documents using PyPDF.
- **Document Chunking:** Split extracted text into smaller, manageable chunks.
- **Semantic Search:** Retrieve relevant legal passages using vector embeddings.
- **Vector Database:** Store and search document embeddings using ChromaDB.
- **LLM Integration:** Generate natural-language answers using Llama 3.1.
- **Source References:** Track source document names and PDF page numbers.
- **Context-Based Responses:** Generate answers using retrieved legal document content.
- **Interactive Question Answering:** Ask questions about uploaded legal documents.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | RAG pipeline orchestration |
| ChromaDB | Vector database |
| Ollama | Local LLM and embedding model runtime |
| Llama 3.1 (8B) | Answer generation |
| Nomic Embeddings | Text embedding generation |
| PyPDF | PDF document extraction |
| Google Colab | Development and execution environment |

## System Architecture

The project follows a standard Retrieval-Augmented Generation architecture.

```mermaid
flowchart TD
    A[Legal PDF Documents] --> B[PDF Text Extraction]
    B --> C[Document Preprocessing]
    C --> D[Text Chunking]
    D --> E[Nomic Embeddings]
    E --> F[ChromaDB Vector Store]

    G[User Question] --> H[Query Embedding]
    H --> I[Similarity Search]
    F --> I
    I --> J[Relevant Document Chunks]
    J --> K[Context Construction]
    K --> L[Llama 3.1 via Ollama]
    L --> M[Generated Answer]
    M --> N[Source References]
```

## How It Works

### 1. PDF Document Upload

Users upload legal PDF documents through the Google Colab environment.

### 2. Text Extraction

The PyPDF document loader extracts text from the uploaded PDFs.

Document metadata, including the source filename and page number, is maintained for source tracking.

### 3. Document Chunking

The extracted text is divided into smaller chunks using LangChain's `RecursiveCharacterTextSplitter`.

Current configuration:

- Chunk Size: 1000 characters
- Chunk Overlap: 150 characters

Overlapping chunks help preserve contextual continuity between adjacent text segments.

### 4. Embedding Generation

The Nomic embedding model converts each text chunk into a numerical vector representation.

These vectors capture semantic information about the text, allowing the system to identify relevant passages based on meaning rather than exact keyword matches.

### 5. Vector Storage

ChromaDB stores the generated embeddings along with their corresponding document content and metadata.

This enables efficient similarity-based retrieval.

### 6. Semantic Retrieval

When a user submits a question, the system searches the vector database for semantically similar document chunks.

The retrieval configuration uses:

- Retrieval method: Similarity Search
- Top-K: 5

The five most relevant chunks are selected as context for the LLM.

### 7. Answer Generation

The retrieved document passages are passed to Llama 3.1 through Ollama.

A custom system prompt instructs the model to:

- Answer using the retrieved legal context.
- Avoid inventing legal provisions or section numbers.
- Explain information in simple language.
- Mention source documents and page numbers.
- Acknowledge when sufficient information is unavailable.

### 8. Source References

The generated response is accompanied by source information, including document names and PDF page numbers, to help users verify the retrieved information.

## Project Structure

```text
Legal-RAG---AI-Legal-Document-Assistant/
│
├── Legal_RAG.ipynb
│
└── README.md
```

## Getting Started

### Prerequisites

- Google Account
- Google Colab
- Basic understanding of Python
- Legal PDF documents for testing

### Step 1: Clone the Repository

```bash
git clone https://github.com/prajwal1-k/Legal-RAG---AI-Legal-Document-Assistant.git
```

```bash
cd Legal-RAG---AI-Legal-Document-Assistant
```

### Step 2: Open the Notebook

Open `Legal_RAG.ipynb` using Google Colab.

Alternatively, use the following link:

[Open Project in Google Colab](https://colab.research.google.com/github/prajwal1-k/Legal-RAG---AI-Legal-Document-Assistant/blob/pre-commit/Legal_RAG.ipynb)

### Step 3: Install Dependencies

Run the notebook installation cell:

```python
%pip install -U langchain langchain-community langchain-chroma langchain-ollama langchain-text-splitters chromadb pypdf
```

### Step 4: Configure Ollama

The notebook installs Ollama and starts its local service.

Download the required models:

```bash
ollama pull nomic-embed-text
ollama pull llama3.1:8b
```

### Step 5: Execute the Notebook

Execute the notebook cells sequentially.

The notebook will:

1. Initialize the required models.
2. Upload legal PDF documents.
3. Extract and preprocess document text.
4. Generate embeddings.
5. Store embeddings in ChromaDB.
6. Perform similarity-based retrieval.
7. Generate answers using the LLM.

### Step 6: Ask Legal Questions

Once the RAG pipeline is initialized, submit questions related to the uploaded legal documents.

Example questions:

- What are the fundamental rights?
- Explain Article 21.
- What does the document say about constitutional remedies?
- Explain the relevant legal provisions in simple language.

The system retrieves relevant passages and generates an answer based on the available document context.

## Example RAG Configuration

```python
CHUNK_SIZE = 1000
CHUNK_OVERLAP = 150

RETRIEVAL_K = 5

LLM_MODEL = "llama3.1:8b"
EMBEDDING_MODEL = "nomic-embed-text"

COLLECTION_NAME = "legal_documents"
```

## Important Note

This project is developed for educational and research purposes.

The generated responses are intended to assist with legal document understanding and information retrieval. They should not be considered professional legal advice.

Always verify important legal information against the original legal documents and consult a qualified legal professional when necessary.

## Future Improvements

- Streamlit-based interactive web interface.
- Support for multiple legal document formats.
- Improved document metadata and source citations.
- Conversation history and multi-turn question answering.
- Advanced retrieval techniques and reranking.
- Improved document management and indexing.
- Deployment as a web-based legal document assistant.

## Contributions

Contributions, suggestions, and improvements are welcome.

If you find an issue or have an idea to improve the project, feel free to open an issue or submit a pull request.

## Author

**Prajwal Kulkarni**

- GitHub: [@prajwal1-k](https://github.com/prajwal1-k)

---

If you find this project interesting, consider giving the repository a star!

**Built with Python, LangChain, ChromaDB, and Ollama.**
