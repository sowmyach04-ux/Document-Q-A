# Document-Q-A


change the pdf path before executing the code.
This project presents a non-RAG document question-answering system built on the RegsNavyIV.pdf corpus. The objective is to answer user questions using information from the document while avoiding embedding-based vector search, as required by the challenge.

Unlike traditional Retrieval-Augmented Generation (RAG) systems that rely on embeddings and vector databases, this solution uses BM25 lexical retrieval, evidence aggregation, and an LLM for answer synthesis.

The system focuses on:

Accurate retrieval from policy documents
Explainable search results
Low indexing cost
Comparable per-query cost to RAG
Grounded answers with citations
Handling unanswerable questions


The proposed architecture replaces vector retrieval with BM25-based lexical retrieval
RegsNavyIV.pdf
      │
      ▼
PDF Text Extraction
      │
      ▼
Chunk Generation
      │
      ▼
BM25 Index Construction
      │
      ▼
Query Processing
      │
      ▼
Top Relevant Chunks
      │
      ▼
Neighbour Chunk Expansion
      │
      ▼
Evidence Aggregation
      │
      ▼
Gemini LLM
      │
      ▼
Answer + Citations

1. PDF Processing

The RegsNavyIV document is parsed using PyMuPDF.

The extracted text is cleaned and converted into a searchable corpus.

2. Chunking

The document is divided into overlapping chunks:

Chunk Size: 400 words
Overlap: 100 words

Overlapping chunks help preserve context across section boundaries.

3. BM25 Retrieval

Instead of embeddings, the system builds a BM25 index.

BM25 ranks chunks based on:

Query term frequency
Document term frequency
Inverse document frequency

This approach is widely used in search engines and performs well on legal, regulatory, and policy documents where exact terminology is important.

4. Evidence Aggregation

To improve reasoning across different sections of the document:

Top BM25 chunks are retrieved.
Neighbouring chunks are included.
Evidence from multiple sections is aggregated.

This helps answer questions requiring information spread across different parts of the document.

5. Answer Generation

The retrieved evidence is passed to Gemini.

The model is instructed to:

Use only retrieved evidence
Avoid unsupported claims
Provide citations
Reject unsupported questions
Handling Cross-Section Reasoning

One of the known limitations of traditional RAG is handling information distributed across multiple sections.

Example:

Question:
Summarize the procurement approval hierarchy.

Relevant information may appear in several sections.

Instead of relying on a single retrieved chunk, this system:

Retrieves multiple relevant chunks.
Expands retrieval using neighbouring chunks.
Aggregates evidence.
Generates a consolidated answer.

This improves coverage for broad regulatory questions.

Handling Unanswerable Questions

If BM25 retrieval scores are below a predefined threshold, the system returns:

The corpus does not contain enough information.

This reduces hallucinations and improves reliability.


Evaluation Metrics
Cost Per Query

Measures total token usage.

Formula:

Input Tokens + Output Tokens

Observed:

Average Context Tokens: 2010

This is comparable to many production RAG systems.

Latency

Measures end-to-end response time.

Formula:

Latency = End Time − Start Time

Observed:

Average Latency: 3.46 seconds

This includes:

Retrieval
Context construction
LLM inference
Answer generation





