# MedRAG — Medical Document Intelligence Chatbot

A Retrieval-Augmented Generation (RAG) based medical document assistant that allows users to ask questions about uploaded medical documents and receive context-aware answers using semantic search and an LLM.

## Overview

MedRAG combines document processing, semantic search, and large language models to answer questions from medical PDF documents. Instead of relying only on the model's internal knowledge, the system retrieves relevant document content and provides it as context for answer generation.

## Architecture

```text
                    Medical PDF Document
                            │
                            ▼
                    Document Loading
                       (PyPDFLoader)
                            │
                            ▼
                     Text Chunking
                  500-token chunks
                   20-token overlap
                            │
                            ▼
                HuggingFace Embeddings
                  all-MiniLM-L6-v2
                            │
                            ▼
                    Pinecone Vector DB
                   Semantic Retrieval
                            │
                       Top-3 Results
                            │
                            ▼
                     Context + Query
                            │
                            ▼
                         GPT-4o
                  Context-Aware Answer
                            │
                            ▼
                      Flask REST API
                            │
                            ▼
                         Response
```

## How It Works

1. **Document Loading** — Medical PDF documents are loaded and their text is extracted.
2. **Text Chunking** — Documents are divided into smaller overlapping chunks for efficient retrieval.
3. **Embedding Generation** — HuggingFace `all-MiniLM-L6-v2` converts each text chunk into a 384-dimensional vector representation.
4. **Vector Storage** — The generated embeddings are stored in Pinecone for efficient semantic similarity search.
5. **Query Processing** — A user's question is converted into an embedding and compared with stored document vectors.
6. **Context Retrieval** — The top 3 most relevant document chunks are retrieved.
7. **Answer Generation** — The retrieved context and user query are passed to GPT-4o to generate a context-aware response.
8. **API Response** — Flask exposes the chatbot functionality through a REST API.

## Key Features

* Retrieval-Augmented Generation (RAG)
* Semantic document search
* Medical PDF question answering
* HuggingFace sentence embeddings
* Pinecone vector database
* GPT-4o based response generation
* Flask REST API
* Docker containerization
* AWS deployment support

## Tech Stack

**AI / NLP:** Python, LangChain, HuggingFace Transformers, GPT-4o
**Vector Database:** Pinecone
**Backend:** Flask, REST API
**Document Processing:** PyPDFLoader
**Deployment:** Docker, AWS
**Version Control:** Git

## Project Structure

```text
MedRAG/
├── app/
├── data/
├── models/
├── templates/
├── static/
├── requirements.txt
├── Dockerfile
└── README.md
```

## Configuration

The application uses environment variables for external services and model configuration.

```text
OPENAI_API_KEY=
PINECONE_API_KEY=
PINECONE_ENVIRONMENT=
PINECONE_INDEX_NAME=
```

Keep API credentials in a `.env` file and do not commit them to the repository.

## Running Locally

### 1. Clone the project

```bash
git clone <https://github.com/ShivaCodeCraft1/MedRAG-Medical-Document-Intelligence-Chatbot.git>
cd MedRAG
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file and add the required API credentials.

### 4. Run the application

```bash
python app.py
```

The API will then be available locally.

## Docker

Build the Docker image:

```bash
docker build -t medrag .
```

Run the container:

```bash
docker run -p 5000:5000 medrag
```

## Future Improvements

* Add retrieval evaluation using Precision@K and Recall@K
* Add medical-domain embedding models for improved retrieval
* Implement citation-based responses
* Add document-level access control
* Introduce automated hallucination evaluation
