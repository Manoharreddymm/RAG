# RAG (Retrieval-Augmented Generation)

## 1. Introduction

### What is RAG?

Retrieval-Augmented Generation (RAG) is a technique that combines a retrieval system with a large language model (LLM). Instead of relying only on what the LLM learned during training, RAG first retrieves relevant information from an external knowledge source (documents, PDFs, databases, etc.) and then feeds that information to the LLM as context so it can generate a grounded, accurate answer.

### Why do we need RAG?

#### Limitations of LLMs

- **Hallucinations** — LLMs can generate plausible-sounding but factually incorrect answers when they don't actually know something.
- **Knowledge cutoff** — LLMs only know information up to their training cutoff date and have no awareness of new or private data.
- **Fine-tuning is expensive** — Retraining or fine-tuning a model on new/private data requires significant compute, time, and ML expertise, and needs to be repeated whenever the knowledge changes.

#### Advantages of RAG

- Grounds answers in real, verifiable source documents
- Keeps knowledge current without retraining the model
- Works with private/proprietary data the LLM was never trained on
- Cheaper and faster to update than fine-tuning

## 2. RAG Architecture

```
User
   │
   ▼
User Query
   │
Retriever
   │
Vector Database
   │
Relevant Chunks
   │
Prompt + Context
   │
LLM
   │
Generated Response
```

The user asks a question. The retriever converts the query into an embedding and searches a vector database for the most relevant chunks of stored knowledge. Those chunks are inserted into a prompt along with the original query, and the LLM uses that combined context to generate its final response.

## 3. Data Ingestion Pipeline

The ingestion pipeline is the offline process that turns raw source documents into searchable vectors.

### Step 1: Data Collection

Raw data can come from many formats and sources:

- PDF
- Word
- HTML
- CSV
- Database

### Step 2: Document Parsing

Each file format needs to be parsed into plain, structured text before it can be used.

```
PDF
 ↓
Extract Text
 ↓
Structured Document
```

Common loaders:

- PDF Loader
- CSV Loader
- WebBaseLoader
- DirectoryLoader
- Unstructured Loader

### Step 3: Text Cleaning

Raw extracted text is often noisy and needs cleanup before embedding:

- Remove extra spaces
- Remove HTML tags
- Remove duplicate text

### Step 4: Metadata Extraction

Metadata is captured alongside the text so retrieved chunks can be traced back to their origin and filtered/sorted later:

- Source
- Page Number
- Author
- Timestamp
- Title

### Step 5: Chunking

**Why chunking?** LLMs and embedding models have limited context windows, and retrieval works best when each stored unit represents one focused idea rather than an entire document. Splitting large documents into smaller chunks improves both embedding quality and retrieval precision.

```
100-page PDF

↓

Chunk 1
Chunk 2
Chunk 3
Chunk 4
```

**Types:**

- Fixed-size chunking
- Recursive chunking
- Semantic chunking

**Key parameters:**

- `chunk_size` — the maximum size of each chunk
- `chunk_overlap` — how much text overlaps between consecutive chunks, to preserve context across chunk boundaries

### Step 6: Embedding

Each chunk of text is converted into a numeric vector that captures its semantic meaning.

```
Text
↓
Vector
↓
768 dimensions
```

**Common embedding models:**

- Sentence Transformers
- OpenAI Embeddings
- BGE Embeddings

### Step 7: Vector Database

The vector database stores embeddings and enables fast similarity search over them.

**Examples:**

- FAISS
- ChromaDB
- Pinecone
- Weaviate
- Milvus

**Similarity search methods:**

- Cosine Similarity
- Euclidean Distance
- Dot Product

## 4. Retrieval Pipeline

```
User Query

↓

Embedding Model

↓

Vector Search

↓

Top-k Documents

↓

Prompt Construction

↓

LLM

↓

Answer
```

1. The user's query is converted into an embedding using the same embedding model used during ingestion.
2. The vector database searches for the chunks most similar to the query embedding.
3. The top-k most relevant chunks are retrieved.
4. Those chunks are assembled into a prompt alongside the original query.
5. The LLM generates an answer grounded in the retrieved context.

## 5. Prompt Engineering

```
Context

+

User Query

↓

Prompt

↓

LLM
```

The prompt combines the retrieved context with the user's question, along with instructions guiding how the LLM should behave — for example, restricting it to only use the provided context.

**Example:**

```
Use only the provided context.

If the answer is not found,
say "I don't know."
```

## 6. Generation

The LLM reads the constructed prompt (context + query + instructions) and generates the final natural-language answer, drawing only on the retrieved information rather than relying purely on its internal training knowledge.

## 7. LangChain Components

- **Document** — the core data structure holding text content and metadata
- **Loader** — reads raw files and converts them into `Document` objects
- **Splitter** — breaks documents into smaller chunks
- **Embeddings** — converts text into vector representations
- **VectorStore** — stores and searches embeddings
- **Retriever** — wraps a vector store to fetch relevant chunks for a query
- **PromptTemplate** — defines the structure of the prompt sent to the LLM
- **LLM** — generates the final response
- **Chain** — connects these components together into a single pipeline

## 8. End-to-End RAG Workflow

**Ingestion (offline):**

```
Documents

↓

Loader

↓

Parser

↓

Cleaning

↓

Metadata

↓

Chunking

↓

Embedding

↓

Vector Database
```

**Retrieval + Generation (online):**

```
User Query

↓

Embedding

↓

Retriever

↓

Relevant Chunks

↓

Prompt

↓

LLM

↓

Answer
```

## 9. Advantages

- Up-to-date information
- Reduces hallucinations
- No retraining required
- Fast retrieval
- Easy to update knowledge

## 10. Limitations

- Retrieval quality affects answers
- Chunking strategy matters
- Larger vector databases require more storage
- Higher latency than plain LLMs
