# Query-Bot (DocMate)

Ask questions about your own documents. Query-Bot is a local RAG chatbot: upload PDFs or Word files, and it extracts the text, tables and text inside images, indexes everything in a vector store, and answers questions using only what is in your documents.

## What it does

- Upload PDF and DOCX files from a React web app
- Extracts body text (PyMuPDF, docx2txt), native PDF tables (Tabula, Camelot), and tables and text from embedded images (OpenCV + Tesseract OCR)
- Splits content into 300-character chunks with 100-character overlap and embeds them with `all-MiniLM-L6-v2`
- Stores vectors in ChromaDB, retrieves the most relevant chunks for each question, and filters out low-relevance and low-quality OCR results
- Answers with Llama 3.2 3B running locally through Ollama, grounded only in the retrieved context
- Watches the upload folder and indexes new files automatically

## Architecture

```
React + Vite frontend  ──►  FastAPI backend  ──►  Ollama (llama3.2:3b)
                                 │
                                 ├─ Loader: PyMuPDF · docx2txt · Tabula · Camelot · Tesseract OCR
                                 ├─ Chunking: RecursiveCharacterTextSplitter (300 / 100)
                                 └─ ChromaDB + all-MiniLM-L6-v2 embeddings
```

## Tech stack

Python · FastAPI · LangChain · ChromaDB · Hugging Face sentence-transformers · Ollama · OpenCV · Tesseract · Tabula · Camelot · React · Vite

## Project structure

```
DocMate-main/
├── RAG-ProjectBot/src/
│   ├── api.py                       # FastAPI: /query, /upload, /process-document, /files, /health
│   ├── enhanced_document_loader.py  # Text, table and image extraction
│   ├── table_extractor.py           # OCR table extraction from images
│   ├── create_database.py           # Chunking and indexing into ChromaDB
│   ├── query_data.py                # Retrieval, filtering and prompt
│   ├── file_watcher.py              # Indexes new files in data/books
│   └── chatbot.py
└── frontend react/my-app/           # React + Vite UI
```

## Run it locally

Prerequisites: Python 3.9+, Node.js, [Ollama](https://ollama.com), Tesseract OCR, and Java (for Tabula).

```bash
# 1. Pull the model
ollama pull llama3.2:3b

# 2. Start the backend (http://localhost:8000)
cd DocMate-main/RAG-ProjectBot/src
pip install -r requirements.txt
python create_database.py        # indexes files in data/books
python api.py

# 3. Start the frontend (http://localhost:5173)
cd "DocMate-main/frontend react/my-app"
npm install
npm run dev
```

## Roadmap

- Hybrid search (BM25 + vectors) and reranking
- Page-level citations in every answer
- An evaluation set with retrieval and answer-quality metrics
- Docker setup and a hosted demo
