# Retrieval-Augmented Generation Knowledge Assistant

**Status:** Planned learning project

## Objective
Create a question-answering assistant that retrieves relevant passages from a small collection of public technical documents and uses an LLM to draft grounded answers.

## What this project will demonstrate
- Document loading, text cleaning and chunking
- Embedding generation and semantic retrieval
- Vector search and retrieval evaluation
- Prompt construction with retrieved context
- Source attribution and refusal when evidence is insufficient
- Basic safeguards against prompt injection in retrieved documents

## Proposed stack
Python, a document-processing library, sentence-transformers or an embedding API, FAISS or Chroma, and an LLM interface.

## Suggested workflow
1. Ingest a small set of public Linux or infrastructure documents.
2. Split documents into overlapping chunks and retain source metadata.
3. Generate embeddings and index the chunks.
4. Retrieve relevant passages for a user question.
5. Generate an answer using only the retrieved context.
6. Display source references and test unsupported questions.

## Completion criteria
Include setup instructions, architecture diagram, sample questions, retrieval-quality observations, limitations and a small evaluation set.

**Note:** This is a project blueprint. No working assistant or evaluation results are claimed yet.
