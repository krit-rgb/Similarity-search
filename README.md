# Semantic Text Search using LangChain

This project implements a semantic text search pipeline using LangChain.
It demonstrates text preprocessing, chunking, embeddings, and similarity search
using local HuggingFace models and FAISS.

## Tech Stack
- Python
- LangChain
- HuggingFace Embeddings
- FAISS

## How it works
1. Raw text is cleaned and normalized
2. Text is split into overlapping chunks
3. Each chunk is converted into an embedding
4. Embeddings are stored in a FAISS vector index
5. Semantic similarity search is performed on user queries

Dependencies:
pip install langchain langchain-community sentence-transformers faiss-cpu
