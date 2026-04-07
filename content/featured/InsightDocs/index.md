---
date: '1'
title: 'Insight Docs'
cover: './InsightDocs.png'
tech:
  - 
---

I built an AI research assistant using a RAG pipeline that allows users to upload PDFs and query them. The system extracts and chunks text, converts it into embeddings, and uses FAISS for semantic retrieval. The retrieved context is then passed to a local LLM to generate grounded answers with source citations, reducing hallucination and improving reliability.

Here, I chose Streamlit for rapid UI development, FastAPI for efficient backend APIs, SentenceTransformers for semantic embeddings, FAISS for fast vector search, and Ollama with Llama3 for local LLM inference. This combination allowed me to build a complete RAG system that is efficient, and scalable.

Github link: https://github.com/ReallySanidhya/InsightDocs




