# Relatix

> Discover the hidden relationships within your data.

**Transformation-aware data relationship discovery and validation engine**

Status: Proposed architecture / pre-implementation. Features and metrics below are requirements or targets, not completed work.

## 1. Problem statement

Organizations maintain disconnected CSV files, spreadsheets and databases with inconsistent naming conventions, identifier formats, missing constraints and undocumented relationships. Manual schema matching and join construction are time-consuming and can silently introduce incorrect matches or duplicate rows.

Relatix aims to discover candidate relationships, explain their evidence, infer safe normalization transformations, validate join behavior and learn from human corrections. It is a local-first ML engineering project, not an LLM wrapper.

## 2. Example

| customers.customer_id | transactions.client_ref | subscriptions.member_code |
|---|---|---|
| CUST-001 | 001 | U001 |
| CUST-002 | 002 | U002 |

The engine should propose prefix normalization while preserving leading zeros, test overlap and collisions, infer candidate cardinality, and present evidence for approval. Shared values alone do not establish semantic identity or a foreign-key constraint.

## 3. Differentiation and research hypothesis

Existing work includes Valentine (schema matching), Starmie (table representation learning), and foreign-key discovery systems. Relatix does not claim to invent schema matching. Its proposed differentiator is the integration of transformation-aware matching, calibrated relationship ranking, join-impact validation and feedback-driven improvement. Novelty must be verified through a literature and competitor review before making research claims.

Hypothesis: combining semantic and statistical features with bounded transformation search improves relationship recall on inconsistent identifiers without materially reducing precision compared with exact-match and schema-matching baselines.

References for investigation:
- https://github.com/delftdata/valentine
- https://www.vldb.org/pvldb/vol16/p1726-fan.pdf

## 4. Scope

### MVP
- CSV and XLSX ingestion; multiple sheets treated as separate tables.
- Column profiling: types, nulls, distinct counts, uniqueness, patterns and representative samples.
- Cross-table candidate generation and directional inclusion checks.
- Bounded, auditable transformation search: trim, case normalization, prefix/suffix removal and safe format normalization.
- Deterministic matching baseline and trained XGBoost relationship classifier.
- Join validation: coverage, orphan rate, duplicate amplification, cardinality and normalization collisions.
- Interactive relationship graph, evidence panel, accept/reject/correct feedback and SQL export.
- Local execution, tests and reproducible evaluation.

### Later extensions
- Read-only PostgreSQL connectors, composite keys, contextual column embeddings, Siamese encoders, graph neural networks and active learning.
- Versioned feedback-driven retraining, subject to validation gates.
- Large dataset optimization using sketches, blocking and approximate candidate retrieval.

### Non-goals
- Automatically modifying source datasets or production schemas.
- Treating inferred relationships as verified constraints.
- Arbitrary executable transformation code or unrestricted SQL execution.
- Mandatory commercial LLM APIs or unnecessary microservices.

## 5. Architecture

```mermaid
flowchart TD
    A[CSV / Excel / database later] --> B[Ingestion and profiling]
    B --> C[Candidate generation]
    C --> D[Transformation search]
    D --> E[Statistical and semantic features]
    E --> F[Relationship classifier]
    F --> G[Join validation]
    G --> H[Evidence and relationship graph]
    H --> I[Human review and SQL export]
    I --> J[Versioned feedback dataset]
    J --> K[Offline training and evaluation]
    K --> L[Approved model registry]
    L --> F
```

Use a modular monolith initially. Keep the core discovery engine independent of HTTP and UI. Run costly scans as bounded background jobs when needed.

## 6. Technology stack

| Layer | Technology |
|---|---|
| Core | Python 3.11+, Polars, DuckDB |
| API | FastAPI, Pydantic |
| ML | scikit-learn, XGBoost |
| Optional semantic features | Sentence Transformers |
| Advanced research | PyTorch, PyTorch Geometric |
| Frontend | Next.js, TypeScript, React Flow |
| Metadata | SQLite initially; PostgreSQL when justified |
| Experiments | MLflow or versioned local experiment artifacts |
| Tests | pytest, frontend tests |
| Packaging | Docker, GitHub Actions |

Prefer CPU-compatible baselines; GPU acceleration is optional. Pin compatible dependency versions after inspecting the environment.

## 7. Repository structure

```text
relatix-ai/
  apps/
    backend/
    frontend/
  core/
    ingestion/
    profiling/
    candidates/
    transformations/
    matching/
    validation/
    graph/
  ml/
    datasets/
    features/
    training/
    evaluation/
    inference/
  data/
    synthetic/
  tests/
  benchmarks/
  docs/
  AGENTS.md
  README.md
  pyproject.toml
  .gitignore
```

Adapt this structure to the existing repository rather than overwriting existing work. Ignore uploaded data, secrets, virtual environments and large model artifacts in Git.

## 8. Core algorithms

### Profiling and candidate generation
Infer logical types conservatively; retain raw values and leading zeros. Compute directional containment |A ∩ B| / |A| and Jaccard |A ∩ B| / |A ∪ B| over non-null distinct values, handling empty sets explicitly. Use type and pattern blocking to avoid comparing every column pair. Retain provenance and sampling metadata.

### Transformation discovery
Search a bounded allowlist of deterministic transformations on each side of a candidate pair. Score improvements in containment, penalize complexity and collisions, and reject destructive or ambiguous mappings. Validate selected transformations on held-out values where feasible. Never silently modify source files.

### Relationship prediction
Train an XGBoost classifier using name similarity, type compatibility, directional overlap, uniqueness, null rate, format similarity, transformed overlap, collision rate and context features. Separate semantic equivalence from joinability and key direction. Initially classify candidate join relationships; infer cardinality separately. Calibrate probabilities on a dedicated validation split. If no trained model exists, label outputs as heuristic scores, not probabilities.

### Join validation
Use DuckDB to measure matched and unmatched rows, multiplicity, output row count, duplicate amplification, null handling and inferred cardinality. Detect misleading overlaps such as unrelated sequential IDs. Use bounded execution and quoted identifiers. Export proposed SQL for user review; do not execute it against production databases automatically.

### Feedback
Record accepted, rejected and corrected relationships with provenance and model version. Retrain offline, compare with the previous model on held-out data and promote only after validation. Do not automatically treat all user feedback as ground truth.

## 9. Dataset and evaluation strategy

Use synthetic relational datasets with known keys, and investigate public benchmarks such as Chinook, Northwind, TPC-H and Valentine, subject to their licenses. Generate positive and hard-negative pairs with renamed columns, prefixes, missing values, duplicates, unrelated overlapping IDs and inconsistent formats.

Split by source database or schema family before generating variants. Keep test datasets untouched during tuning. Unknown relationships are not automatically negatives. Report synthetic and real-data results separately.

Compare exact matching, statistical matching, transformation-aware heuristics and ML models. Measure precision, recall, F1, PR-AUC, top-k recall, calibration error, transformation accuracy, false join rate, runtime and memory. Include ablations for semantic features and transformation search.

Aspirational targets: 95% precision and 90% recall on a defined held-out benchmark, with 50,000 labelled candidate pairs if justified by dataset diversity. These are not achieved results or guarantees.

## 10. Proposed API contracts

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/v1/datasets | Upload dataset |
| GET | /api/v1/datasets/{id}/profile | Retrieve profile |
| POST | /api/v1/discovery/jobs | Start discovery |
| GET | /api/v1/discovery/jobs/{id} | Job status |
| GET | /api/v1/discovery/jobs/{id}/relationships | Candidate relationships |
| POST | /api/v1/relationships/{id}/validate | Validate candidate join |
| POST | /api/v1/relationships/{id}/feedback | Record review |
| GET | /api/v1/relationships/{id}/sql | Export proposed SQL |

A relationship record should include source and target table/column IDs, candidate direction, transformation specification, evidence, score type, score, inferred cardinality, validation metrics, review status and model version. Use explicit error responses and stable identifiers.

## 11. UI requirements

- Workspace with dataset upload and table previews.
- Profiling panel with data quality statistics.
- Interactive graph with table nodes and candidate relationship edges.
- Evidence drawer showing before/after normalization and join metrics.
- Accept, reject and correct actions; distinguish inferred from confirmed relationships.
- SQL preview and export; clear warnings for uncertain or many-to-many joins.

## 12. Security and privacy

Process locally by default. Validate upload types, size and decompression limits; reject unsafe paths and malformed files. Treat spreadsheet contents as untrusted data; never execute formulas or macros. Avoid logging raw sensitive values. Restrict database connectors to read-only credentials, enforce query limits, and keep secrets out of Git. Provide dataset deletion and artifact cleanup. Never transmit uploaded data to external services without explicit consent.

## 13. Implementation roadmap

1. Foundation: ingestion, profiling, synthetic fixtures and tests.
2. Discovery: candidate blocking, transformations, deterministic baseline and join validation.
3. ML: labelled pairs, training, calibration, evaluation and versioned inference.
4. Product: FastAPI endpoints, local dashboard, graph, evidence and feedback.
5. Research: optional embeddings, Siamese/GNN experiments and ablations.
6. Release: reproducible benchmarks, documentation, security checks and packaging.

Estimated MVP: 3–4 weeks of focused development; adjust after the first milestone.
