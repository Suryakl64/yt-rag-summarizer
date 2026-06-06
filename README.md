# YT RAG Summarizer

A GenAI-powered YouTube video summarization and Q&A system built using RAG (Retrieval-Augmented Generation).

## Features

* Extract YouTube video transcripts
* Generate AI-powered summaries
* Ask questions about videos
* Semantic search using embeddings
* Vector database retrieval with ChromaDB
* Llama 3 integration using Groq API

## Tech Stack

### Backend

* FastAPI

### AI / GenAI

* Llama 3
* Sentence Transformers
* ChromaDB
* RAG Architecture

### Libraries

* youtube-transcript-api
* langchain
* langchain-groq
* sentence-transformers

## Project Architecture

YouTube Video
→ Transcript Extraction
→ Chunking
→ Embeddings
→ ChromaDB Vector Store
→ Retrieval
→ Llama 3
→ AI Summary / Q&A

## API Endpoints

### Generate Summary

`/summary?url=YOUTUBE_URL`

### Ask Questions

`/rag-test?url=YOUTUBE_URL&question=YOUR_QUESTION`

## Future Improvements

* React frontend
* Timestamped responses
* Persistent vector storage
* Authentication
* Multi-video search
* Chat interface
* Deployment

