# Northstar RAG Systems Engineering

## Project Overview

A Retrieval-Augmented Generation (RAG) knowledge assistant that retrieves relevant, authorized and source-attributed information from mixed-format policy documents.

## Implemented Features

- PDF, HTML, HTML table and TXT ingestion
- Text normalization and recursive chunking
- Deterministic chunk IDs and version metadata
- Role-based access control
- BM25 lexical retrieval
- FAISS semantic retrieval
- Reciprocal Rank Fusion (RRF)
- Cross-encoder reranking
- Source attribution and context budget management
- Grounded prompt preparation
- Reference-based retrieval evaluation

## Evaluation Results

| Component | Result |
|---|---|
| Required functions | 13/13 completed |
| Source documents | 7 |
| Generated chunks | 30 |
| Evaluation questions | 9 |
| Average Hit@4 | 100% |
| Average Source Recall@4 | 100% |
| Manual review cases | 2 |
| Integration tests | Passed |

Retrieval metrics were calculated across seven scored questions. Restricted and out-of-scope questions were reviewed separately.

## How to Run

1. Download the notebook and original dataset ZIP.
2. Open the notebook in Google Colab.
3. Install the required dependencies using the provided setup cell.
4. Upload the original dataset ZIP.
5. Execute the required cells sequentially.
6. Review the integration tests, evaluation results and final reflection.

## Security

The system excludes superseded policies and filters unauthorized sources before retrieval. No API keys are required for the core assignment.

## Conclusion

All 13 required functions were implemented, and the instructor-provided integration assertions passed successfully.
