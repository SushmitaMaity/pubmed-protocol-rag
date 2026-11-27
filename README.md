# Biomedical Protocol Hybrid Search & Citation-Grounded RAG

*(Work in Progress — Active build starting mid-December 2026)*

A two-stage retrieval and citation-grounded question-answering pipeline for biomedical wet-lab protocols (PubMed Central Open Access), designed to prevent reagent/entity mismatches and synthesis hallucinations.

## Planned Architecture
1. **Domain-Aware Ingestion:** Section-aware chunking of PMC `Methods` sections enriched with article metadata (`Title`, `Section`, `Organism`).
2. **Stage 1 — Hybrid Retrieval:** Lexical search (`BM25`) + dense semantic search (`BAAI/bge-small-en-v1.5` + `FAISS`), merged via **Reciprocal Rank Fusion (RRF)** to preserve exact reagent, gene, and protocol identifiers.
3. **Stage 2 — Reranking:** Cross-encoder reranking (`ms-marco-MiniLM-L-6-v2`) to score `(query, protocol_chunk)` pairs jointly for high-precision top-$k$ selection.
4. **Citation-Grounded Q&A (`FastAPI`):** Constrained generation requiring inline `[PMC_ID]` citations per claim, with an automated offline evaluation harness tracking **Recall@k**, **MRR**, and **citation faithfulness** across retrieval ablations.

## Status & Roadmap
- [x] Architecture & evaluation design
- [ ] PMC Open Access protocol ingestion & section-aware chunker
- [ ] Hybrid BM25 + Dense index with RRF and Cross-Encoder reranker
- [ ] FastAPI `/query` endpoint with strict inline citation grounding
- [ ] Offline ablation benchmark (BM25 vs. Dense vs. Hybrid + Reranker)
