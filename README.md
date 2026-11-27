# Verified GraphRAG for Manufacturing Text

A local, CPU-only research prototype that extracts an RDF knowledge graph from synthetic manufacturing documents, verifies it with SHACL, repairs validation violations, and compares GraphRAG against plain vector RAG.

The project uses Ollama and a local 3B language model, RDFLib, pySHACL, LangChain, Hugging Face sentence embeddings, and Streamlit. No paid API or GPU is required for the documented workflow.

## Table of contents

- [Pipeline](#pipeline)
- [Key findings](#key-findings)
- [Technology stack](#technology-stack)
- [Dataset](#dataset)
- [Getting started](#getting-started)
- [Running the pipeline](#running-the-pipeline)
- [Dashboard](#dashboard)
- [Results](#results)
- [Limitations](#limitations)
- [Project structure](#project-structure)
- [Reproducibility](#reproducibility)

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

1. **Extract** RDF triples from manufacturing documents using a local instruction-tuned model.
2. **Validate** the resulting graph against the ontology and SHACL shapes.
3. **Repair** only violated properties with targeted prompts and multiple-choice values where applicable.
4. **Gate** repairs by comparing total SHACL violations before and after a change.
5. **Compare** GraphRAG and vector RAG using 25 questions and the hand-written ground truth.

## Key findings

- Requiring every JSON field and capping output length improved extraction F1 from **0.423** to **0.742**.
- Targeted, multiple-choice repair reduced violations from **54** to **21** and improved extraction F1 from **0.742** to **0.767**.
- Rewriting whole entities in the earlier repair approach reduced extraction quality and introduced unrelated changes.
- On the extracted graph, vector RAG scored **0.52 lenient accuracy** versus **0.40** for repaired GraphRAG.
- With the hand-written ground-truth graph, GraphRAG reached **0.64 lenient accuracy**, showing that extraction quality is the main bottleneck.
- The 25-question sample is small; none of the observed QA differences is statistically significant.

## Technology stack

| Tool | Purpose |
|---|---|
| **Python** | Core implementation and test suite |
| **Ollama** | Local Qwen 2.5 3B inference |
| **LangChain** | Prompt and structured-output integration |
| **RDFLib** | RDF graph parsing, construction, and SPARQL |
| **pySHACL** | SHACL validation |
| **sentence-transformers** | Document embeddings for vector RAG |
| **Streamlit** | Interactive pipeline dashboard |
| **Plotly** | Dashboard charts |
| **pytest** | Automated tests |

## Dataset

The repository contains 21 self-authored synthetic manufacturing documents:

- A production-line overview
- Six machine data sheets
- A buffer layout
- A shift plan
- Eight maintenance reports
- Two shift notes
- An energy audit
- A distractor safety document

The fictional line contains presses P1/P2, washer W1, assembly cell A1, inspection I1, packer K1, and buffers B1–B5.

Supporting files include:

| File | Description |
|---|---|
| `data/ground_truth.ttl` | Hand-written 179-triple reference graph |
| `data/questions.json` | 25 evaluation questions |
| `schema/ontology.ttl` | Ontology classes and properties |
| `schema/shapes.ttl` | SHACL node/property shapes and SPARQL constraints |
| `tests/test_questions.py` | SPARQL-based answer verification |

## Getting started

### Prerequisites

- Python 3.10 or later
- [Ollama](https://ollama.com/) installed
- Windows or Linux/WSL
- CPU with at least 8 GB RAM recommended

### Setup

On Windows:

```powershell
ollama pull qwen2.5:3b-instruct

python -m venv .venv
.venv\Scripts\python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
.venv\Scripts\python -m pip install -r requirements.txt
```

On Linux or macOS:

```bash
ollama pull qwen2.5:3b-instruct

python3 -m venv .venv
source .venv/bin/activate
python -m pip install torch
python -m pip install -r requirements.txt
```

The model reloads for every LLM call to improve reproducibility. CPU-only inference is intentionally used, so extraction and evaluation may take several hours.

## Running the pipeline

Run all tests without making LLM calls:

```bash
.venv\Scripts\python -m pytest tests -v
```

Run the individual stages:

```bash
.venv\Scripts\python -m src.hello          # Ollama smoke test
.venv\Scripts\python -m src.phase1_schema  # Ontology and SHACL statistics
.venv\Scripts\python -m src.extract         # Document extraction and scoring
.venv\Scripts\python -m src.repair_v2       # Targeted, gated repair
.venv\Scripts\python -m src.phase4_eval     # GraphRAG versus vector RAG
.venv\Scripts\python -m src.report          # Generate results/summary.md
```

On Linux or macOS, replace `.venv\Scripts\python` with `.venv/bin/python`.

## Dashboard

A read-only or interactive Streamlit dashboard exposes the pipeline and published results.

```bash
.venv\Scripts\python -m streamlit run dashboard/Home.py --server.port 8503
```

Then open `http://localhost:8503`.

The dashboard includes:

- Pipeline and extraction overview
- Live document extraction workflow
- Production-line visualization
- Factory analytics
- SHACL violations and data-quality reports
- Repair history
- GraphRAG versus vector RAG question evaluation
- Local LLM call monitoring
- Custom live questions

Set `DASHBOARD_MODE=readonly` to disable live controls and restrict the dashboard to published artifacts.

## Results

See `results/summary.md` for generated tables and source files. The important result files are:

### Extraction

| Run | Precision | Recall | F1 | Extracted triples | Gold triples |
|---|---:|---:|---:|---:|---:|
| Optional fields, v1 | 0.651 | 0.313 | 0.423 | 86 | 179 |
| Required fields with output cap, v2 | 0.613 | 0.939 | 0.742 | 274 | 179 |

### SHACL repair

| Round | Accepted repairs | Violations | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| 0 | — | 54 | 0.613 | 0.939 | 0.742 |
| 1 | 17 | 24 | 0.650 | 0.922 | 0.762 |
| 2 | 1 | 21 | 0.657 | 0.922 | 0.767 |
| 3 | 0 | 21 | 0.657 | 0.922 | 0.767 |

### Question answering

| Condition | Exact accuracy | Lenient accuracy |
|---|---:|---:|
| Vector RAG on source documents | 0.48 | 0.52 |
| GraphRAG on unrepaired graph | 0.20 | 0.36 |
| GraphRAG on repaired graph | 0.20 | 0.40 |
| GraphRAG on ground-truth graph | 0.40 | 0.64 |

The ground-truth GraphRAG result is an upper-bound reference, not a production result. Numbers may vary with hardware, model versions, seeds, and prompt changes.

## Limitations

- The documents, ground truth, and questions are synthetic and were authored for this project.
- The evaluation uses only 21 documents and 25 questions, so a one-question change represents 0.04 accuracy.
- SHACL detects structural violations, not every factual error.
- The repair gate can accept an invented but shape-valid value.
- Entity resolution is simple and relies on codes present in the source text.
- The 3B model has limited aggregation capabilities.
- Some reported designs were informed by earlier failed runs on the same data.
- Single-model, one-seed results do not measure variance across models or runs.

## Project structure

```text
Verified-Graphrag/
├── dashboard/            # Streamlit application and dashboard pages
├── data/
│   ├── docs/             # 21 synthetic manufacturing documents
│   ├── ground_truth.ttl  # Hand-written reference RDF graph
│   └── questions.json    # Evaluation questions
├── prompts/              # LLM system and user prompts
├── results/              # Graph versions, scores, logs, and reports
├── schema/
│   ├── ontology.ttl      # RDF ontology
│   └── shapes.ttl        # SHACL shapes and constraints
├── src/
│   ├── config.py         # Paths and runtime configuration
│   ├── llm.py            # Local Ollama interface
│   ├── extract.py        # LLM document extraction
│   ├── to_rdf.py         # JSON-to-RDF conversion
│   ├── validate.py       # SHACL validation
│   ├── repair.py         # Initial full-entity repair
│   ├── repair_v2.py      # Targeted and gated repair
│   ├── graph_rag.py      # Graph retrieval and answer generation
│   ├── vector_rag.py     # Vector retrieval and answer generation
│   ├── qa.py             # Question-answer scoring
│   ├── phase4_eval.py    # RAG comparison evaluation
│   └── report.py         # Results summary generator
└── tests/                # Unit and integration tests
```

## Reproducibility

The repository records:

- LLM inputs and raw outputs in `results/llm_log.jsonl`
- LLM call counts and runtime in `results/llm_usage.json`
- Published graphs for every extraction and repair stage
- v1 and v2 repair baselines
- Vector-RAG and GraphRAG answers
- The exact 25-question evaluation scores
- A generated summary in `results/summary.md`

The implementation uses temperature `0`, seed `42`, and reloads Ollama models per call where available. Running `src.report` regenerates the summary from result files.
