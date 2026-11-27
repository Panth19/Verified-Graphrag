# Verified GraphRAG for Manufacturing Text

A small, local, fully logged research prototype that extracts a knowledge graph from manufacturing documents, validates it with SHACL, attempts targeted repairs, and compares GraphRAG with plain vector RAG.

1. A local language model extracts an RDF knowledge graph from short, unstructured manufacturing documents.
2. The graph is validated with SHACL (pySHACL), and validation violations can be sent back to the LLM for repair. This is a generate–validate–repair loop applied to extracted knowledge.
3. Questions are answered using GraphRAG over the graph and compared with vector RAG over the raw text.

The documented workflow runs locally on CPU without paid APIs. Results and run artifacts are recorded under `results/`.

## Table of contents

- [Headline results](#headline-results)
- [Pipeline](#pipeline)
- [Tools](#tools)
- [Data](#data-all-synthetic)
- [How to run](#how-to-run)
- [Dashboard](#dashboard)
- [Results](#results)
- [What worked](#what-worked)
- [Limitations](#limitations)
- [Next steps](#three-next-steps)
- [Reproducibility and traceability](#reproducibility-and-traceability)
- [Repository layout](#repository-layout)

## Headline results

- **Extraction:** the current extraction pipeline achieved triple-level F1 of **0.742** (precision 0.613, recall 0.939) against a 179-triple ground truth.
- **SHACL repair:** the initial full-entity rewrite repair degraded F1 (0.742 → 0.658; violations 54 → 71). Targeted, multiple-choice, gated repair improved F1 to **0.767** and reduced violations from 54 to **21**. The gate can still accept invented values, so fewer violations do not necessarily mean more correct facts.
- **Question answering:** on the extracted data, GraphRAG did not outperform vector RAG (lenient accuracy 0.40 vs. 0.52). GraphRAG on the hand-written ground-truth graph scored 0.64. This suggests extraction quality is a major bottleneck.
- The evaluation contains 25 questions; none of the observed QA differences is statistically significant (sign-test p ≥ 0.453).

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

## Tools

| Tool | Role in this project |
|---|---|
| **Ollama** | Runs `qwen2.5:3b-instruct` locally with temperature 0, seed 42, and `keep_alive=0`. Ollama serves the model over `localhost:11434` and supports schema-constrained output. |
| **LangChain** | Connects prompts, models, structured output, vector stores, and retrievers. Pydantic schemas are used to describe structured extraction and repair output. |
| **Hugging Face / sentence-transformers** | Provides `all-MiniLM-L6-v2` embeddings (384 dimensions) for the vector-RAG baseline via `langchain-huggingface`. |
| **RDFLib / pySHACL** | Provides RDF graph operations, SPARQL queries, SHACL validation, scoring, and answer verification. |
| **Streamlit / Plotly** | Powers the local dashboard and its visualizations. |

The reference CPU run used an Intel i5-8250U (4 cores), 7.9 GB RAM, and no discrete GPU. LLM pipeline stages can take minutes to hours on CPU; the recorded run used 7.45 hours of LLM time.

## Data (all synthetic)

`data/docs/` contains 21 short documents about a fictional manufacturing line with presses P1/P2, washer W1, assembly cell A1, inspection I1, packer K1, and buffers B1–B5:

- A line overview and six machine data sheets
- A buffer layout and a shift plan
- Eight maintenance reports and two shift notes
- An energy audit
- A safety walk containing no line facts (a distractor)

The documents include deliberate extraction challenges, including MTTR reported in minutes, a power rating that includes a heater, mixed date formats, and incidents mentioned in passing.

| File | Contents |
|---|---|
| `data/docs/` | 21 synthetic source documents |
| `data/ground_truth.ttl` | Hand-written 179-triple reference graph that conforms to the shapes |
| `data/questions.json` | 25 questions: 10 one-hop, 8 multi-hop, and 7 aggregation questions |
| `schema/ontology.ttl` | Ontology with 6 classes, 6 object properties, and 12 datatype properties |
| `schema/shapes.ttl` | SHACL shapes, including type, range, cardinality, and topology checks |
| `tests/test_questions.py` | Tests that verify question answers against ground truth using SPARQL |

The SHACL constraints include checks such as `powerKW > 0`, `mttr < mtbf`, and a topology rule requiring each machine except the line's final machine to feed a buffer.

## How to run

### Prerequisites

- Python 3.10 or later
- [Ollama](https://ollama.com/) installed
- Windows, Linux, or macOS
- CPU-only execution is supported; 8 GB RAM is recommended

### Install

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

### Run tests and pipeline

The unit tests do not require LLM calls. The following Windows commands run the tests and each pipeline phase:

```powershell
.venv\Scripts\python -m pytest tests -v
.venv\Scripts\python -m src.hello                # Phase 0: LangChain/Ollama smoke test
.venv\Scripts\python -m src.phase1_schema        # Phase 1: ontology and SHACL statistics
.venv\Scripts\python -m src.extract              # Phase 2: extraction and precision/recall/F1
.venv\Scripts\python -m src.repair_v2            # Phase 3: targeted, gated repair
.venv\Scripts\python -m src.phase4_eval          # Phase 4: RAG evaluation on 25 questions
.venv\Scripts\python -m src.report               # Phase 5: regenerate results/summary.md
```

On Linux or macOS, use `.venv/bin/python` in place of `.venv\Scripts\python`.

## Dashboard

The Streamlit dashboard in `dashboard/` presents the pipeline and its results. Start it with:

```powershell
.venv\Scripts\python -m streamlit run dashboard\Home.py --server.port 8503
```

Then visit `http://localhost:8503`.

| Dashboard page | What it shows |
|---|---|
| Overview | Headline numbers, pipeline stages, and entities that still violate a rule |
| Live pipeline | Process a new document through reader, organiser, SHACL checker, repair agent, and operator review; inspect extracted facts and conflicts |
| Production line | Material flow, data health, entity details, sources, and violations |
| Factory analytics | Machine table, availability, bottlenecks, downtime, failures, and maintenance |
| Data quality | SHACL violations by rule and entity, plus errors that shapes cannot detect |
| Repair history | Violations and F1 by repair round, attempts, gate decisions, and v1 collateral changes |
| Ask the factory | Evaluation results by question type and individual answers |
| LLM monitor | Local model calls, timing, invalid JSON, inputs, and raw outputs |
| Live questions | Ask questions using GraphRAG and/or vector RAG and inspect cited evidence |

The sidebar can switch between the extracted graph, repaired graph, ground-truth graph, and completed live runs. Live runs use the local Ollama model and write to a new `dashboard_runs/<timestamp>_<kind>/` folder; they do not modify `results/`. Set `DASHBOARD_MODE=readonly` to hide live controls. The dashboard listens on localhost and sends no usage statistics.

### Live repair-gate lesson

A live run showed that one gate per entity can allow a good repair to carry a bad one. A new note set Washer W1's power to 52 kW while the graph already contained 45 kW, and the merged entity also belonged to two lines. The model chose the correct line but selected “neither” for power. Because the line repair reduced the total violation count, the per-entity gate accepted the combined change and deleted both power values.

The live dashboard therefore gates each property independently (`gated_repair(..., per_property=True)`). It can keep the line fix, roll back the power change, and retain both power values for human review. The published Phase 3 results used the per-entity gate and were not rerun with this dashboard change. `tests/test_repair_v2.py` reproduces the weakness and the fix.

## Results

The tables below summarize `results/summary.md`, generated by `src.report` from the saved result files.

### Phase 1: schema

| Classes | Object properties | Datatype properties | Node shapes | Property shapes | Constraints |
|---:|---:|---:|---:|---:|---:|
| 6 | 6 | 12 | 7 | 26 | 86 |

Each of the 27 shapes (26 property shapes and one SPARQL rule) has a test that intentionally violates it and checks the expected violation. A meta-test ensures every shape has such a test.

### Phase 2: extraction

| Extraction run | Precision | Recall | F1 | Correct | Extracted | Gold |
|---|---:|---:|---:|---:|---:|---:|
| v1: optional JSON fields | 0.651 | 0.313 | 0.423 | 56 | 86 | 179 |
| v2: all fields required, output cap | 0.613 | 0.939 | 0.742 | 168 | 274 | 179 |

The v1 run exposed two pipeline issues: optional fields allowed the model to skip whole sections, and an uncapped response looped for 2.3 hours on one document. The v2 extraction requires all fields (null is allowed) and caps output length. Remaining errors include invented or duplicate entities, competing values for a property, and unit conversion mistakes.

### Phase 3: SHACL verification and repair

The v1 repair rewrote entire entities, which could alter unrelated facts:

| Round | Violations | Entities with violations | Triples | Precision | Recall | F1 |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 54 | 26 | 274 | 0.613 | 0.939 | 0.742 |
| 1 | 76 | 16 | 226 | 0.588 | 0.743 | 0.657 |
| 2 | 37 | 15 | 218 | 0.647 | 0.788 | 0.710 |
| 3 | 71 | 13 | 225 | 0.591 | 0.743 | 0.658 |

The v2 strategy limits edits to properties named by violations, uses multiple-choice values where there are competing values, and keeps a change only when the violation count drops:

| Round | Accepted repairs | Violations | Entities with violations | Triples | Precision | Recall | F1 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | — | 54 | 26 | 274 | 0.613 | 0.939 | 0.742 |
| 1 | 17 | 24 | 12 | 254 | 0.650 | 0.922 | 0.762 |
| 2 | 1 | 21 | 11 | 251 | 0.657 | 0.922 | 0.767 |
| 3 | 0 | 21 | 11 | 251 | 0.657 | 0.922 | 0.767 |

There were 49 repair attempts: 18 accepted and 31 rolled back. Predicate-level F1 changes included:

| Predicate | Before repair | After v2 repair | Gold triples |
|---|---:|---:|---:|
| `feeds` | 0.769 | 0.952 | 10 |
| `label` | 0.545 | 0.649 | 15 |
| `type` | 0.785 | 0.795 | 31 |
| `date` | 0.700 | 0.683 | 16 |
| `finalMachine` | 0.200 | 0.000 | 1 |

### Phase 4: GraphRAG vs. vector RAG

Exact accuracy requires the answer value or name to match. Lenient accuracy allows numbers within 2% or the expected code to appear in the answer.

| Condition | Exact | Lenient | 1-hop (10), exact / lenient | Multi-hop (8) | Aggregation (7) |
|---|---:|---:|---:|---:|---:|
| Vector RAG (raw documents) | 0.48 | 0.52 | 0.70 / 0.80 | 0.50 / 0.50 | 0.143 / 0.143 |
| GraphRAG, unrepaired graph | 0.20 | 0.36 | 0.40 / 0.60 | 0.125 / 0.375 | 0.000 / 0.000 |
| GraphRAG, repaired graph (v2) | 0.20 | 0.40 | 0.30 / 0.60 | 0.25 / 0.50 | 0.000 / 0.000 |
| GraphRAG, ground-truth graph (upper bound) | 0.40 | 0.64 | 0.60 / 1.00 | 0.375 / 0.625 | 0.143 / 0.143 |

Paired comparisons use a sign test. With only 25 questions, observed differences are not statistically significant:

| Comparison (lenient) | Both right | Only A | Only B | Both wrong | Sign-test p |
|---|---:|---:|---:|---:|---:|
| Vector RAG vs. GraphRAG, repaired graph | 6 | 7 | 4 | 8 | 0.549 |
| GraphRAG, unrepaired vs. repaired graph | 9 | 0 | 1 | 15 | 1.000 |
| Vector RAG vs. GraphRAG, ground-truth graph | 11 | 2 | 5 | 7 | 0.453 |

Vector retrieval found every needed document for 16 of 25 questions (`results/phase4_scores.json`).

### Run history

| Step | Issue in v1 | Change in v2 |
|---|---|---|
| Phase 0 | A kept-loaded model sometimes gave different answers to the same prompt | `keep_alive=0` reloads the model for each call |
| Phase 2 | Optional JSON fields were skipped; one response looped for 2.3 hours | Require all fields (null allowed), cap output at 1500 tokens, and remove real codes from prompt examples |
| Phase 3 | Rewriting whole entities corrupted unrelated facts | Use targeted edits, multiple choice, and a repair gate |
| Phase 4 | The model did not receive the JSON format; answers came before evidence | Include the format in the prompt and put evidence first |

## What worked

- SHACL detected extraction errors such as duplicate labels, competing start hours, broken topology, and invented entities with missing fields.
- Multiple-choice repair was more reliable than unconstrained generation for selecting among existing values. `feeds` F1 increased from 0.769 to 0.952.
- The repair gate rolled back many harmful changes, preventing unrelated rewrites from being retained.
- GraphRAG performed better with a clean ground-truth graph; lenient accuracy for one-hop questions was 1.0 in that condition.
- Constrained decoding still benefits from explicitly showing the expected format in the prompt; optional schema fields can be skipped, and local model caching can affect reproducibility.

## Limitations

Please consider these limitations before citing a result:

- **Synthetic data:** the documents, ground truth, and questions are self-authored and share assumptions. Real maintenance logs are more varied.
- **Small evaluation:** 21 documents, 179 gold triples, and 25 questions. One question changes accuracy by 0.04, and the QA differences are not statistically significant.
- **One model and one run:** results use `qwen2.5:3b-instruct` on CPU, temperature 0, and one seed. Variation across models, seeds, and prompts was not measured.
- **Test-set-informed changes:** v2 designs were informed by the v1 failures on this same dataset.
- **SHACL checks structure, not truth:** well-formed but incorrect values and some duplicate entities are not detected. The gate can accept invented values if they reduce violations.
- **Simplified entity resolution:** entity identity relies on codes in the text, and GraphRAG entity linking is rule-based. Triple scoring uses strict string matching.
- **Aggregation:** aggregation is left to the small LLM, which is not reliable at counting or summing.

## Three next steps

1. **Ground repairs in source text:** accept a generated repair only when its value is supported by a source span, in addition to passing the SHACL gate.
2. **Use text-to-SPARQL for aggregation:** have the model generate a query validated against the ontology, then let RDFLib perform counting and summation.
3. **Scale evaluation and entity resolution:** add real or semi-real logs, more questions, larger models, multiple seeds, and rules for likely duplicate entities.

## Reproducibility and traceability

- Temperature 0, seed 42, and model reload per call are configured in `src/llm.py`.
- Prompts are stored under `prompts/`.
- LLM calls, inputs, outputs, and timing are logged in `results/llm_log.jsonl`; aggregate usage is in `results/llm_usage.json`.
- Graphs, scores, answers, and run outputs for each phase are stored under `results/`.
- `src.report` regenerates `results/summary.md` from result files.
- Tests are run with `python -m pytest tests -v` and do not require LLM calls.

## Repository layout

```text
Verified-Graphrag/
├── dashboard/            # Streamlit dashboard, live workflow, and pages
├── data/
│   ├── docs/             # 21 synthetic manufacturing documents
│   ├── live_samples/     # Sample inputs for the live workflow
│   ├── ground_truth.ttl  # Hand-written reference RDF graph
│   └── questions.json    # Evaluation questions and SPARQL checks
├── prompts/              # Extraction, repair, and QA prompts
├── results/              # Graph versions, scores, logs, and reports
├── schema/
│   ├── ontology.ttl      # RDF ontology
│   └── shapes.ttl        # SHACL shapes and constraints
├── src/
│   ├── config.py         # Paths and runtime configuration
│   ├── llm.py            # Local LLM interface and logging
│   ├── extract.py        # Document extraction
│   ├── to_rdf.py         # JSON-to-RDF conversion
│   ├── validate.py       # SHACL validation
│   ├── repair.py         # v1 repair baseline
│   ├── repair_v2.py      # Targeted and gated repair
│   ├── graph_rag.py      # Graph retrieval and answering
│   ├── vector_rag.py     # Vector retrieval and answering
│   ├── phase4_eval.py    # RAG evaluation
│   └── report.py         # Results summary generator
└── tests/                # Unit and integration tests
```
