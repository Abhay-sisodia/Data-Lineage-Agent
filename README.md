# Evidence-First Data Lineage Engine

**Column-level lineage through procedural SQL, with every edge backed by evidence, and a Claude agent that answers lineage questions from the graph without guessing.**

> 🎥 **Demo (3 min):** _add Loom / YouTube link_ · 🖼️ _add a GIF of the Streamlit explorer here_

## Why this exists

Regulated companies have to prove where every number in a report comes from. Most of that logic sits inside thousands of lines of stored procedures, where catalog tools stop at table level and LLMs alone confidently invent edges. This engine does the opposite: a deterministic analyser extracts lineage, says what it could not see, and an agent answers questions only from evidence it can cite.

## Results (Phase 0, signed 8 Sep 2026)

Measured against **258 hand-labelled edges** across **36 PL/SQL packages**, scored per difficulty band and never blended ([verdict](docs/phase0-verdict.md), [raw numbers](measurements/t3_6_full_run.json)):

| Band / flow | Precision | Recall |
|---|---|---|
| Band 0 value | 100% | 100% |
| **Band 1 value (the gate, ≥ 95%)** | **96.2%** | **96.2%** |
| Band 2 value | 100% | 69.4% |

- **1 false positive** across the whole corpus; **0 of 29** forbidden "trap" edges produced
- **0 edges** emitted from the 11 statements the classifier refused: it abstains instead of guessing
- 439 tests, including an adversarial silent-failure suite
- Agent Q&A evals: golden 30/30 · business 5/5 · hard 10/10

**Caveat, stated up front:** the corpus is synthetic and written by me, so 96.2% is a ceiling, not a field estimate. The next milestone is a blind run on production code.

## How it works

```mermaid
flowchart LR
    SQL[PL/SQL and SQL files] --> P[Parser: ANTLR + SQLGlot]
    DICT[Data dictionary: synonyms, views, schema] --> P
    P --> A[Analysis: CFG, def-use, interprocedural summaries]
    A --> L[Lineage edges + boundaries + refusals]
    L --> KG[Neo4j lineage graph]
    KG --> T[Typed read-only tools]
    T --> MCP[MCP server]
    T --> AG[Claude agent harness]
    AG --> UI[CLI and Streamlit explorer]
```

1. **Parse:** ANTLR captures program shape; SQLGlot captures statement semantics.
2. **Resolve:** names resolve through synonyms, views and schema context from the data dictionary.
3. **Analyse:** control-flow graph, def-use chains, guards and interprocedural summaries produce column-level edges, each tagged with an evidence tier.
4. **Declare gaps:** constructs it cannot resolve become explicit *boundaries* and *refusals*, never guessed edges.
5. **Serve:** edges load into Neo4j. A Claude agent answers questions ("what breaks if I change this column?") through typed, read-only tools, and also exposes them over MCP.

## Design decisions worth reading

- **Score per band, always.** A blended number hides that the easy band is perfect and the hard band is broken.
- **Abstention is a deliverable.** A wrong lineage edge in a regulatory filing is worse than a declared unknown.
- **Reproducible builds.** Hash-pinned dependencies, because the target deployment is an air-gapped customer VPC.
- ADRs in [docs/decisions](docs/decisions)

**Stack:** Python 3.11 · ANTLR · SQLGlot · Neo4j · Anthropic API and Claude Agent SDK · MCP · Streamlit · Docker · pytest · ruff · mypy

---

## Developer guide (Phase 0 spike)

Column-level lineage through procedural Oracle PL/SQL, plus a scoring harness that says
how good it is.

**The output of Phase 0 is a number, not software.** Two things get built: an analyser and
a scoring harness. No database, no API, no UI, no packaging, no agents. See
[trackers/Phase0_tracker.md](trackers/Phase0_tracker.md) for the task list and the gates,
and [docs/phase0-verdict.md](docs/phase0-verdict.md) for the signed result.

The question the phase answers: *can column-level lineage through real procedural PL/SQL
reach ≥ 95% precision against hand-labelled ground truth?* Everything downstream is
contingent on that number.

---

## Setup

Requires Python 3.11, Java 17+ (for the ANTLR tool jar), and Docker (for Oracle XE).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip pip-tools
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pip install -e . --no-deps
```

`--no-deps` on the editable install is deliberate: dependencies come from the hashed
requirements files and nowhere else, so an install can never silently resolve a different
version than the one that was pinned.

### Dependencies

`requirements.in` / `requirements-dev.in` hold loose constraints. The authoritative sets
are the compiled `requirements.txt` and `requirements-dev.txt` — fully pinned, with
hashes. **Install only from the compiled files.**

To change a dependency, edit the `.in` file and recompile:

```powershell
.\.venv\Scripts\python.exe -m piptools compile --generate-hashes --strip-extras --output-file=requirements.txt requirements.in
.\.venv\Scripts\python.exe -m piptools compile --generate-hashes --strip-extras --output-file=requirements-dev.txt requirements-dev.in
```

Both compiled files are committed. This is not ceremony: the product ships as installed
software into a customer VPC — eventually as an air-gapped bundle with signed images and
no network access at install time — so a build that cannot be reproduced exactly is a
build that cannot ship.

---

## Layout

```
src/lineage/
  config.py       analysis budgets and limits - config is data, and every limit
                  that can change an answer is reported alongside that answer
  parsing/        ANTLR (program shape) + SQLGlot (statement semantics)
  resolution/     data-dictionary name resolution: synonyms, views, schema context
  analysis/       CFG, def-use, guards, interprocedural summaries
  ir/             the v0 intermediate representation
  harness/        scoring: precision, recall, coverage - per band, never blended
corpus/           test packages, by band
ground_truth/     hand-labelled edges - frozen and hashed
tests/            unit tests + the adversarial silent-failure suite
docs/decisions/   ADRs
trackers/         phase trackers
```

## Running

```powershell
.\.venv\Scripts\python.exe -m pytest              # all tests
.\.venv\Scripts\python.exe -m pytest -m "not requires_oracle"   # skip Oracle-dependent
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m mypy
```

## Two rules that hold for the whole phase

- **Score per band, always.** A blended number hides that band 0 is perfect and band 1 is
  broken, which is the only thing worth learning here.
- **Never emit a guessed edge.** A construct the analyser cannot resolve is detected and
  declared. Abstention is a deliverable, not a failure mode.
