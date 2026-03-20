# Research Analyzer – RAG Chatbot

An n8n automation that combines document ingestion with a Retrieval-Augmented Generation (RAG) chatbot. Users upload research documents through a web form to build a knowledge base, then ask questions via a Telegram bot that retrieves relevant context before answering.

## How It Works

The workflow has two entry points:

### 1. Document Ingestion (Web Form)
- A user uploads a file through an n8n-hosted form.
- The file is loaded via the Default Data Loader and embedded using **OpenAI text-embedding-3-large** (1024 dimensions).
- The resulting vectors are stored in a **Pinecone** index for later retrieval.

### 2. Question Answering (Telegram Bot)
- A **Telegram Trigger** listens for incoming user messages.
- The message is passed to an **AI Agent** powered by **GPT-5-mini**.
- The agent uses the Pinecone vector store as a retrieval tool — it searches for the most relevant document chunks to ground its answers.
- A **buffer memory** module maintains conversation history per Telegram chat, enabling multi-turn follow-up questions.
- The agent's response is sent back to the user in the same Telegram chat.

## Tech Stack

| Component | Service / Tool |
|-----------|---------------|
| Automation platform | n8n |
| LLM | OpenAI GPT-5-mini |
| Embeddings | OpenAI text-embedding-3-large |
| Vector store | Pinecone |
| Chat interface | Telegram Bot API |
| Document upload | n8n Form Trigger |
| Memory | n8n Buffer Window Memory |

## Architecture

```
          ┌─────────────────────────┐
          │   Document Ingestion    │
          │                         │
  Web Form ──▶ Data Loader ──▶ Embed (OpenAI) ──▶ Pinecone
          └─────────────────────────┘

          ┌─────────────────────────┐
          │   Q&A Chatbot           │
          │                         │
  Telegram ──▶ AI Agent (GPT-5-mini)
                   │          │
                   ▼          ▼
              Pinecone    Buffer Memory
              (retrieve)  (chat history)
                   │
                   ▼
              Telegram (reply)
          └─────────────────────────┘
```

## Setup Notes

- Create a Pinecone index with 1024 dimensions to match the embedding model configuration.
- Upload documents via the form before querying — the chatbot can only answer based on ingested content.
- OpenAI, Pinecone, and Telegram Bot API credentials must be configured in n8n.
