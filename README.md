# Relatix AI

**Understand what you know. Discover what you don't.**

An adaptive skill assessment and prerequisite-aware learning engine that estimates conceptual mastery from assessment evidence and recommends targeted practice.

## Problem

Course completion, question counts and aggregate scores do not reliably measure mastery. A learner struggling with dynamic programming may actually have gaps in recursion, state representation or recurrence construction. Relatix aims to identify probable underlying gaps and select useful next questions instead of recommending an entire course again.

## Proposed differentiation

Bayesian knowledge tracing (BKT), deep knowledge tracing (DKT), item response theory (IRT), computerized adaptive testing and prerequisite graphs are established techniques. Relatix proposes combining prerequisite-aware diagnostic assessment, uncertainty-aware question selection and explainable remediation in a local-first developer learning product. Its research hypothesis is that this combination can improve gap localization and reduce assessment length relative to simpler baselines. Novelty is not verified; conduct a literature and competitor review before making research claims.

## Initial scope

Start with DSA in C++: arrays, hashing, recursion, binary search, trees, graphs and dynamic programming. Use curated multiple-choice, code tracing and conceptual questions with reviewed answers and skill tags. Do not execute arbitrary learner code in the MVP. Later add isolated code execution and other domains.

### Example journey

1. Learner selects dynamic programming and completes a short diagnostic.
2. The engine updates mastery estimates for tagged concepts.
3. The prerequisite graph identifies plausible gaps in recursion and state representation.
4. The engine selects a discriminating question to distinguish these hypotheses.
5. The learner receives a ranked remediation plan, evidence and uncertainty.
6. Subsequent assessments update the profile and measure progress.

## Architecture

```mermaid
flowchart TD
 A[Next.js learner dashboard] --> B[FastAPI]
 B --> C[Assessment service]
 C --> D[Curated question bank]
 C --> E[Response history]
 E --> F[Mastery estimation: BKT]
 F --> G[Prerequisite graph and gap ranking]
 G --> H[Adaptive question selection]
 D --> H
 H --> C
 G --> I[Personalized learning plan]
 I --> A
 E --> J[Offline model training and evaluation]
 J --> F
```

## AI and ML strategy

### 1. Bayesian knowledge tracing (baseline)

Maintain per-learner, per-skill mastery probabilities. Parameters: initial mastery L0, learning transition T, guess G and slip S. For prior mastery p, a correct answer updates mastery to p(1-S)/(p(1-S)+(1-p)G); an incorrect answer updates it to pS/(pS+(1-p)(1-G)). Apply learning transition p_next = posterior + (1-posterior)T. Use documented initial parameters and later fit on training sequences. Distinguish assessment evidence from learning opportunities; do not assume every response teaches a skill. Start with single-primary-skill items to avoid double-counting evidence.

### 2. Prerequisite graph

Represent concepts as a directed acyclic graph (prerequisite -> dependent). Validate cycles and missing nodes. Rank possible gaps using mastery, uncertainty, prerequisite relevance and observed errors. A graph edge is not proof of causation. Confirm suspected gaps with targeted questions rather than automatically marking prerequisites as unmastered.

### 3. Item response theory

Implement a Rasch/1PL baseline, then optionally 2PL: P(correct) = sigmoid(a(theta-b)), where theta is ability, b difficulty and a discrimination. Calibrate on sufficient training data; initially use curated difficulty levels. Do not treat uncalibrated parameters as measured psychometric quantities.

### 4. Adaptive question selection

Compare random, fixed difficulty and uncertainty-based selection. Select eligible unseen items using expected information gain, skill coverage, prerequisite relevance and exposure limits. Stop at a configurable question budget or uncertainty threshold. Avoid repeated items and overconfident mastery claims.

### 5. Deep knowledge tracing (advanced)

Train a small PyTorch GRU/LSTM on chronological skill-response sequences to predict next-response correctness. Compare against BKT and simple frequency/logistic baselines. Use masked losses for padding and prevent future-response leakage. Only add graph-aware neural models if simpler methods establish a useful benchmark. No GPU dependency for the first milestone.

### 6. Learning path generation

Use graph traversal and ranked gaps to recommend reviewed learning resources and practice items in prerequisite order. Reassess after practice. Treat mastery estimates as uncertain predictions, not diagnoses or guaranteed learning outcomes.

## Data strategy

- Curated DSA question bank with stable IDs, skill tags, difficulty, answer keys, distractor rationales and resource references.
- Synthetic learner trajectories with known latent mastery and injected slips/guesses for testing diagnostic logic. Synthetic performance is not evidence of real-world efficacy.
- Investigate ASSISTments and EdNet for public knowledge-tracing benchmarks; verify access, licensing and dataset terms before download. Their domains do not directly validate DSA mastery.
- Collect consented, pseudonymous real learner interactions later. No scraping proprietary question banks.
- Split by learner and preserve chronological order; fit preprocessing and model parameters on training data only. Evaluate unseen items or concepts separately when feasible.

## Evaluation

| Metric | Purpose |
|---|---|
| ROC-AUC, log loss, Brier score | Next-response prediction and calibration |
| Top-k gap precision/recall | Gap localization on synthetic or independently annotated ground truth |
| Questions to target confidence | Assessment efficiency |
| Skill coverage and item exposure | Adaptive policy quality |
| Pre/post assessment improvement | Learning outcomes, requiring real learner studies |

Compare BKT, logistic baseline and DKT; compare adaptive selection against random and fixed assessments at matched budgets. Report sample sizes, uncertainty, limitations and runtime. Do not fabricate results or claim mastery accuracy from next-response prediction alone.

## Technology stack

Python 3.11 (if installed), FastAPI, Pydantic, SQLite, NumPy, scikit-learn (later), NetworkX, PyTorch (advanced milestone), Next.js/TypeScript and React Flow (later), pytest. Use a modular monolith; no mandatory LLM APIs, Docker, Redis or external database server in the MVP.

## Repository structure

```text
relatix-ai/
  apps/backend/
  apps/frontend/           # later
  relatix/
    assessment/
    knowledge/
    tracing/
    adaptive/
    recommendations/
  ml/
    datasets/
    training/
    evaluation/
  data/fixtures/
  tests/
  scripts/
  docs/
  .venv/                   # ignored
  pyproject.toml
  AGENTS.md
  README.md
```

## API contracts (planned)

- GET /skills: concept graph and metadata
- POST /sessions: create diagnostic session with target skill and budget
- GET /sessions/{id}/next: return eligible question without answer key
- POST /sessions/{id}/responses: validate and record response, update mastery once
- GET /sessions/{id}/report: mastery estimates, evidence, uncertainty and ranked gaps
- GET /learners/{id}/plan: prerequisite-ordered recommendations

Use stable identifiers, validation, idempotent response submission and session ownership checks before multi-user deployment. Keep answer keys server-side.

## Frontend (later milestone)

Learner dashboard, diagnostic interface, interactive concept graph, mastery history, evidence panel, personalized practice plan and model benchmark dashboard. Clearly distinguish estimates from confirmed assessment outcomes.

## Windows environment and storage requirements

Keep repository, virtual environment, caches, datasets, models and outputs on D:. Never install project dependencies globally. If repository is on C:, stop and ask before relocating it. Check Python availability with `py -0p`; do not install another interpreter without approval. Example PowerShell setup from the repository root on D: (only if Python 3.11 is installed):

```powershell
$cache = 'D:\AI_Cache\relatix-ai'
New-Item -ItemType Directory -Force -Path $cache, "$cache\temp" | Out-Null
$env:PIP_CACHE_DIR = "$cache\pip"
$env:UV_CACHE_DIR = "$cache\uv"
$env:HF_HOME = "$cache\huggingface"
$env:TORCH_HOME = "$cache\torch"
$env:SENTENCE_TRANSFORMERS_HOME = "$cache\sentence-transformers"
$env:XDG_CACHE_HOME = "$cache\general"
$env:npm_config_cache = "$cache\npm"
$env:TEMP = "$cache\temp"
$env:TMP = "$cache\temp"
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e '.[dev]'
.\.venv\Scripts\python.exe -m pytest
```

The install command assumes Codex has created pyproject.toml with a dev extra. Reuse an existing compatible venv. Create idempotent scripts/setup.ps1, activate.ps1, check_environment.ps1 and check_storage.ps1. Activation should apply session-local cache variables (document dot-sourcing). Configure VS Code interpreter to the repository venv. Ignore caches, secrets, venv, private learner data and model outputs in Git. Keep small synthetic fixtures tracked. Do not alter global environment variables, install WSL/Docker/CUDA, download large models or change system settings without approval. Some OS/application files may still use C:. Cloud Codex cannot configure the user's local Windows drive; generate scripts and provide local verification instructions instead.

## Development milestones

1. Foundation: environment, documentation, curated skill DAG and question fixtures, BKT implementation, tests.
2. Adaptive assessment: session state, response storage, gap ranking, information-gain selection, FastAPI endpoints.
3. Evaluation: synthetic trajectories, baseline comparisons, calibration and reproducible reports.
4. Product UI: assessment dashboard, graph, evidence and learning plans.
5. Advanced ML: real benchmark preparation, fitted IRT, DKT and ablation studies.
6. Release: privacy review, integration tests, documentation and optional deployment.

## First milestone instructions for Codex

- Inspect repository and git status first. Preserve existing work; if previous Relatix data-discovery code exists, report the conflict and request approval before removing or replacing it.
- Create AGENTS.md, docs/ARCHITECTURE.md, docs/ML_STRATEGY.md and docs/ENVIRONMENT_SETUP.md.
- Configure minimal pyproject.toml, gitignore, setup scripts and VS Code interpreter settings.
- Implement validated prerequisite DAG, curated sample DSA questions and pure-Python BKT functions.
- Include deterministic synthetic learner fixtures and unit tests for probability bounds, correct/incorrect updates, invalid parameters, cycle detection and fixture integrity.
- Run tests if the environment permits; report actual results, dependency locations and blockers. Do not claim local Windows setup from a cloud environment.
- Stop after milestone 1. Do not install heavy ML packages, implement frontend, push commits or delete existing code without approval.

## Privacy and limitations

Collect minimal learner data, allow deletion/export, avoid logging raw personal information, and use local storage initially. The engine is a learning aid, not a high-stakes hiring or grading authority. Predictions can be wrong due to sparse evidence, poor item design or model assumptions. Human review is required for question quality and prerequisite definitions.

## Status

Proposed project specification. No implementation, measured benchmarks or verified novelty claims yet. License to be selected by the repository owner.
