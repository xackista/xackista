# Retrieval-Augmented Generation Knowledge Assistant

**Status: In Progress**

## Overview

This project explores a retrieval-augmented generation (RAG) workflow for answering questions from a curated collection of public technical documents. The central objective is to ground responses in retrieved material and make the supporting sources visible.

## Work areas

- Load and normalize technical documents while retaining source metadata.
- Split documents into useful chunks and examine chunk-size trade-offs.
- Generate embeddings and index content for semantic retrieval.
- Retrieve relevant passages for a user query.
- Construct prompts that distinguish source material from user instructions.
- Return answers with source references and handle questions unsupported by the retrieved content.
- Test retrieval quality and basic prompt-injection risks in retrieved documents.

## Technical areas

Python, document processing, embedding models, FAISS or Chroma, and an LLM interface.

## Workflow

1. Select a small collection of public Linux or infrastructure documents.
2. Parse documents and retain document and section metadata.
3. Chunk content and generate embeddings.
4. Build a vector index and retrieve relevant passages.
5. Generate a context-grounded answer with source references.
6. Test supported, ambiguous and unsupported questions.
7. Record retrieval failures and improve the pipeline.

## Validation checklist

- [ ] Document source collection and ingestion approach.
- [ ] Implement chunking and metadata retention.
- [ ] Build and test semantic retrieval.
- [ ] Add answer generation grounded in retrieved context.
- [ ] Verify source references against original documents.
- [ ] Test unsupported questions and prompt-injection cases.
- [ ] Document setup, limitations and evaluation observations.

## Notes

This is an active learning project. The repository will distinguish implemented components from items still being explored; answer-quality measurements and working examples will be added after testing.
