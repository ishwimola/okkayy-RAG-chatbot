# Okkayy RAG Customer Support Chatbot

This project is a Retrieval-Augmented Generation (RAG) chatbot built using n8n, Pinecone, and OpenRouter.

## 🧠 How It Works

1. FAQ document is stored as knowledge base
2. n8n loads and splits text
3. Embeddings are created
4. Stored in Pinecone vector database
5. AI Agent retrieves relevant context
6. Responds using RAG

## ⚙️ Tech Stack

- n8n
- Pinecone
- OpenRouter / LLM
- Vector Search
- RAG Architecture

## 📂 Files Included

- workflow.json (n8n exported workflow)
- faq.txt (Knowledge base used for RAG)

## 🚀 How To Run

1. Import workflow.json into n8n
2. Add your API keys (Pinecone + LLM)
3. Activate workflow
4. Use Chat Trigger node