# BizMind AI – System Architecture

## 1. Overview

BizMind AI is a business information assistant prototype that uses Retrieval-Augmented Generation (RAG) and conversation memory to answer basic GST-related questions.

## 2. Chat and Retrieval Workflow

```mermaid
flowchart TD
    A[User] --> B[n8n Chat Trigger]
    B --> C[Edit Fields - Prepare Question]
    C --> D[Ollama Embeddings]
    D --> E[Qdrant Vector Store - Retrieve Knowledge]
    B --> F[Combine Question and Retrieved Context]
    E --> F
    F --> G[AI Agent]
    H[Ollama Qwen 2.5 3B] --> G
    I[Simple Memory] --> G
    G --> J[Final Response]
    J --> A
```

## 3. Knowledge Base Ingestion Workflow

```mermaid
flowchart TD
    A[GST Knowledge Text] --> B[Edit Fields]
    B --> C[Default Data Loader]
    C --> D[Qdrant Vector Store - Insert Documents]
    E[Ollama Embeddings] --> D
    D --> F[bizmind_gst Collection]
```

## 4. Technologies

- n8n – Workflow automation
- Ollama – Local language model hosting
- Qwen 2.5:3B – Language model
- Qdrant – Vector database
- nomic-embed-text – Text embeddings
- RAG – Knowledge retrieval
- Simple Memory – Conversation context

## 5. Workflow Summary

1. The user submits a question through the n8n Chat Trigger.
2. The question is converted into an embedding.
3. Qdrant retrieves relevant GST knowledge.
4. The question and retrieved context are combined.
5. The AI Agent generates a response using the Ollama model.
6. Simple Memory provides conversation context.
7. The response is returned to the user.

The GST knowledge ingestion workflow separately stores the knowledge document and its embeddings in the `bizmind_gst` collection.