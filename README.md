# ContradictAI

**Multimodal Hybrid-RAG for Contradiction Detection in Long Documents**

ContradictAI is a document-intelligence system that ingests PDF documents and automatically surfaces logical contradictions — both within the text and between text and embedded charts/graphs. It combines hybrid retrieval, NLI-based pre-filtering, LLM enrichment, vision-based chart extraction, and knowledge-graph reasoning into a single deployable pipeline.

## Why

Long structured documents (annual reports, policy manuals, regulatory filings) are built collaboratively over time, which makes them prone to internal contradictions — e.g. a policy that mandates VPN use in one section but calls it optional in another, or a chart showing Q3 revenue at $4.2M while the accompanying text claims "over $5M." Manual review doesn't scale, and naive "find contradictions in this document" LLM prompting suffers from context-window limits, hallucination, and poor cross-section reasoning. Purpose-built NLI pipelines (e.g. SummaC) are precise on adjacent sentence pairs but can't handle multi-hop chains, visual content, or very long documents.

ContradictAI addresses this with four coordinated innovations:

1. A **calibrated compound NLI scoring formula** that reduces false positives from unrelated text pairs.
2. A **six-class visual-textual contradiction taxonomy** applied to chart-text pairs via a vision LLM.
3. **Multi-hop and circular contradiction reasoning** using a Neo4j knowledge graph with Cypher-native traversal.
4. **LLM-driven automatic parameter calibration** that adapts chunking and retrieval hyperparameters to each document's structure.

## Results

| Method | Precision | Recall | F1 |
|---|---|---|---|
| SummaC-ZS | 0.71 | 0.58 | 0.64 |
| Direct LLM (no filter) | 0.65 | 0.79 | 0.71 |
| Pure NLI (DeBERTa) | 0.83 | 0.61 | 0.70 |
| **ContradictAI (ours)** | **0.81** | **0.76** | **0.786** |

- Correctly identifies **73%** of chart-text numerical/trend contradictions (8/11 in the test set), a class of inconsistency not addressed by prior published systems.
- Reveals **5 of 7** transitive contradiction chains via Neo4j graph traversal.
- Ground-truth benchmark: 35 contradiction pairs across 28 segments, Cohen's κ = 0.88 inter-annotator agreement.

See the ablation study below for what drives these gains.

| Configuration | F1 | ΔF1 |
|---|---|---|
| Full ContradictAI | 0.786 | — |
| w/o compound NLI score (Pc only) | 0.731 | −0.055 |
| w/o BM25 (dense-only retrieval) | 0.748 | −0.038 |
| w/o topical-overlap gate | 0.762 | −0.024 |
| w/o auto-parameter calibration | 0.763 | −0.023 |

## Architecture

The pipeline runs in eleven sequential stages grouped into four layers:

**Ingestion & Caching (Stages 0–3)**
- **Stage 0 — Cache Check:** Hashes the uploaded document and checks ChromaDB for existing chunks; version-aware invalidation avoids stale caches.
- **Stage 1 — Text & Image Extraction:** PyMuPDF extracts text and rasterizes pages/images for the chart-analysis branch.
- **Stage 2 — Automatic Parameter Detection:** LLaMA-3.3-70B inspects the document opening and returns tuned `top_k`, `alpha`, chunk size, and confidence thresholds.
- **Stage 3 — Semantic Chunking:** Heading-based splitting with a paragraph/overlap fallback for table-heavy documents.

**Retrieval & Pre-filtering (Stages 4–5)**
- **Stage 4 — Embedding & Indexing:** `all-MiniLM-L6-v2` dense embeddings (FAISS) combined with BM25-Okapi sparse retrieval via a document-calibrated weighted hybrid score.
- **Stage 5 — NLI Pre-filter:** DeBERTa-v3 cross-encoder scores contradiction/neutral/support probabilities. A compound score `s = Pc × (1 − Pn)` filters out false positives from superficially similar but unrelated pairs (same-section threshold ≥ 0.40, cross-section ≥ 0.55).

**Contradiction Detection (Stages 6–9)**
- **Stage 6 — Heuristic Type Classification:** Rule-based seven-class taxonomy (Numerical, Temporal, Scope, Direct, Conditional, Exception, Definitional).
- **Stage 7 — LLM Enrichment:** LLaMA-3.3-70B generates structured explanations, severity (High/Medium/Low), and confidence for top candidate pairs, with an optional multi-temperature self-consistency mode.
- **Stage 8 — Chart Analysis:** A Groq vision model (LLaMA-4-Scout-17B, with fallbacks) detects charts/graphs/tables and extracts structured data (type, title, labels, series) as text chunks indexed alongside regular text.
- **Stage 9 — Visual-Textual Contradiction Detection:** Compares chart claims against retrieved prose using a six-class taxonomy (Numerical, Trend, Scope, Categorical, Temporal, Omission), with an optional multi-hop three-way comparison mode.

**Knowledge Synthesis & Output (Stages 10–11)**
- **Stage 10 — Knowledge Graph Construction:** Builds a Neo4j property graph (Document, Section, Statement, Entity, Chart nodes) supporting transitive-chain detection, entity clustering, section centrality ranking, and circular-contradiction cycles.
- **Stage 11 — Visualization & Reporting:** Nine interactive Plotly visualizations in a Streamlit dashboard, plus branded PDF report export via fpdf2.

## Tech Stack

| Component | Library / Model | Role |
|---|---|---|
| UI | Streamlit ≥1.32 | Web interface |
| Embedding | all-MiniLM-L6-v2 | 384-dim dense vectors |
| Dense index | FAISS-CPU ≥1.8 | ANN retrieval |
| Sparse index | rank-bm25 ≥0.2.2 | BM25 lexical retrieval |
| NLI filter | DeBERTa-v3 CrossEncoder | Pair scoring |
| LLM | LLaMA-3.3-70B (Groq) | Reasoning and enrichment |
| Vision LLM | LLaMA-4-Scout-17B (Groq) | Chart extraction |
| PDF parsing | PyMuPDF ≥1.24 | Text and image extraction |
| Vector store | ChromaDB ≥0.5 | Persistent chunk cache |
| Graph DB | Neo4j ≥5.18 | Multi-hop reasoning |
| Reporting | fpdf2 ≥2.7 | PDF export |

## Features at a Glance

- Hybrid BM25 + FAISS retrieval tuned per document
- Calibrated NLI pre-filtering to cut wasted LLM calls
- Seven-class text contradiction taxonomy + six-class visual-textual taxonomy
- Optional self-consistency voting for more reliable LLM confidence scores
- Neo4j-powered multi-hop and circular contradiction detection
- Interactive dashboard with severity/type/confidence breakdowns and a network graph
- Exportable branded PDF reports and a RAG-based Q&A system over the document

## Getting Started

> Fill in with your actual setup instructions once the codebase is published, e.g.:

```bash
git clone https://github.com/<your-org>/contradictai.git
cd contradictai
pip install -r requirements.txt
```

Set your Groq API key:

```bash
export GROQ_API_KEY="your-key-here"
```

(Optional) Start Neo4j for multi-hop reasoning:

```bash
docker run -p7474:7474 -p7687:7687 -e NEO4J_AUTH=neo4j/password neo4j:5.18
```

Run the app:

```bash
streamlit run app.py
```

## Limitations & Future Work

- The visual taxonomy currently omits table-text and equation-text conflicts.
- Multi-hop reasoning can miss chains where a single-statement segment gets fused into surrounding context during chunking.
- Neo4j is required for multi-hop/circular reasoning; a NetworkX-based fallback is planned.
- The compound NLI scoring formula is hand-tuned; a learned reranker is planned to replace it.
- Evaluation is on a purpose-built benchmark; broader validation on public datasets (e.g. ContractNLI) is planned.

