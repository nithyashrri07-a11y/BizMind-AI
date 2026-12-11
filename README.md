# BizMind AI – Smart Commerce & Business Decision Assistant

## Overview

BizMind AI is an AI-powered business information assistant prototype designed to help small businesses understand basic GST concepts through conversational questions and answers.

It uses an AI Agent, a locally hosted language model, Retrieval-Augmented Generation (RAG), and conversation memory.

## Features

- Answers basic GST-related questions.
- Retrieves relevant information from a GST knowledge base.
- Uses conversation memory to recall business details.
- Avoids guessing when requested information is unavailable.
- Supports natural-language conversations.

## Technologies Used

- **n8n** – AI workflow automation
- **Ollama** – Local LLM hosting
- **Qwen 2.5:3B** – Language model
- **Qdrant** – Vector database
- **nomic-embed-text** – Text embeddings
- **RAG** – Knowledge retrieval
- **Simple Memory** – Conversation context

## Architecture

See [Architecture Documentation](documentation/architecture.md) for the chat workflow, retrieval process, and knowledge ingestion diagram.

## Screenshots

### n8n Workflow
![BizMind AI Workflow](screenshots/01-workflow.png)

### AI Agent Configuration
![AI Agent Configuration](screenshots/02-ai-agent.png)

### GST Question and Answer
![GST Test](screenshots/03-gst-test.png)

### Conversation Memory Test
![Memory Test](screenshots/04-memory-test.png)

## Knowledge Base

The GST knowledge base includes:

- GST fundamentals
- Types of GST: CGST, SGST and IGST
- Intra-state and inter-state supplies
- Basic GST terminology
- Input Tax Credit (ITC)
- Accuracy limitations and guidance

## Testing and Validation

| Test case | Result |
|---|---|
| Difference between CGST, SGST and IGST | Passed |
| Full form of IGST | Passed |
| GST registration threshold unavailable | Passed |
| Input Tax Credit explanation | Passed |
| Intra-state vs inter-state supply | Passed |
| Business name recall using memory | Passed |

These results represent a limited set of manual prototype tests, not comprehensive GST validation.

## Limitations

- The knowledge base covers only basic GST concepts.
- It does not provide verified GST rates, registration thresholds, filing deadlines or legal advice.
- Responses depend on the available knowledge base and language model.
- The prototype has not been validated for production use.

## Future Improvements

- Expand the verified business knowledge base.
- Add more business-related knowledge domains.
- Improve response validation and error handling.
- Develop a user-friendly web interface.
- Add more comprehensive retrieval and memory tests.

## Project Structure

```text
BizMind-AI/
├── workflow/
│   └── BizMind-AI.json
├── knowledge-base/
│   └── GST-Fundamentals.txt
├── documentation/
│   └── architecture.md
├── screenshots/
│   ├── 01-workflow.png
│   ├── 02-ai-agent.png
│   ├── 03-gst-test.png
│   └── 04-memory-test.png
└── README.md
```

## Project Status

Completed prototype with manually tested GST knowledge retrieval, AI-generated responses and conversation memory.