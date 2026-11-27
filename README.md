# Verified GraphRAG

A local, fully logged research project for extracting RDF knowledge graphs from manufacturing text and comparing GraphRAG with vector RAG.

## Pipeline

```mermaid
flowchart LR
    D["21 text documents<br/>data/docs/"] --> E["LLM extraction<br/>LangChain + Ollama<br/>JSON schema output"]
    E --> R["JSON → RDF<br/>(deterministic, src/to_rdf.py)"]
    R --> G1["Extracted graph<br/>(Phase 2)"]
    G1 --> V{"SHACL validation<br/>pySHACL, 26 property shapes<br/>+ 1 SPARQL rule"}
    V -- violations --> F["Targeted LLM repair<br/>only violated properties,<br/>multiple choice for duplicates"]
    F --> GATE{"Gate: did total<br/>violations drop?"}
    GATE -- yes: keep --> G1
    GATE -- no: roll back --> G1
    V -- "conforms, or 3 rounds" --> G2["Repaired graph<br/>(Phase 3)"]
    Q["25 questions"] --> GR["GraphRAG<br/>entity linking + 2-hop expansion<br/>→ fact lines → LLM"]
    G2 --> GR
    Q --> VR["Vector RAG<br/>HF all-MiniLM-L6-v2<br/>top-4 documents → LLM"]
    D --> VR
    GR --> S["Scoring vs answers<br/>checked with SPARQL on ground truth"]
    VR --> S
```

## Overview

The pipeline extracts structured RDF from short, synthetic manufacturing documents, validates the graph with SHACL, applies targeted repairs, and compares GraphRAG against plain vector RAG.

## How to run

```bash
python -m venv .venv
.venv\Scripts\python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
.venv\Scripts\python -m pip install -r requirements.txt
ollama pull qwen2.5:3b-instruct
```

Run the tests:

```bash
.venv\Scripts\python -m pytest tests -v
```

Run the pipeline:

```bash
.venv\Scripts\python -m src.hello
.venv\Scripts\python -m src.phase1_schema
.venv\Scripts\python -m src.extract
.venv\Scripts\python -m src.repair_v2
.venv\Scripts\python -m src.phase4_eval
.venv\Scripts\python -m src.report
```

## Dashboard

```bash
.venv\Scripts\python -m streamlit run dashboard\Home.py --server.port 8503
```

## Repository structure

```text
src/        extraction, RDF conversion, validation, repair, RAG, and evaluation code
prompts/    LLM prompt templates
schema/     ontology and SHACL shapes
data/       source documents, ground truth, and evaluation questions
results/    graphs, scores, logs, and generated reports
tests/      automated tests
```
