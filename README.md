<div align="center">

# drift

**Did the AI actually build what you asked for?**

drift reads an AI coding session, pulls out every requirement the user stated, and checks each one
against a deterministic code graph, so dropped requirements show up instead of hiding in a clean-looking diff.

![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![Entire](https://img.shields.io/badge/built%20on-Entire%20CLI-111111?style=flat-square)
![Local first](https://img.shields.io/badge/default-local%20(Ollama)-16A34A?style=flat-square)
![Tests](https://img.shields.io/badge/tests-unittest%2C%20no%20network-6B7280?style=flat-square)

BTW Buildathon 2026 · Track 1: Privacy Boundary

</div>

---

## The problem

A diff shows what the code *is*. It can never show what is *missing*.

In a long, multi-turn AI coding session, a requirement stated in turn one can be quietly dropped during a
refactor in turn nine, and git records nothing about it. The obvious fix, asking a model to read the diff
and confirm the requirements were met, reproduces the same failure: confident agreement.

## The idea

> **The model reads English. The graph checks code. Neither does the other's job.**

drift makes exactly **one** LLM call: turning the session transcript into a list of requirements, each
paired with a checkable assertion. Everything after that is deterministic: subprocess output, dictionary
lookups and regex. No model call appears anywhere in the verification path.

## How it works

```
Entire checkpoint ──► parse_transcript() ──► extract_requirements()  ◄── the only LLM call
  (session JSONL)                              │  schema-constrained JSON
                                               ▼
Entire graph snapshot ──► build_graph_index() ──► ASSERTION_HANDLERS ──► verdict table
  (code graph, ndjson)                          (deterministic)          + exit code
```

1. **Read the session.** `entire checkpoint explain <id> --transcript` provides the replayable multi-turn transcript, including tool-call payloads.
2. **Extract requirements.** One schema-constrained LLM call turns the user's prompts into requirements, each with an assertion picked from a closed set of five types.
3. **Index the code.** `entire graph snapshot` produces a language-aware code graph, indexed by symbol name and edge source.
4. **Verify.** Each assertion runs through a deterministic evaluator.
5. **Catch drops.** Anything `absent` is traced back through `Write`/`Edit` tool calls to find requirements that existed mid-session and vanished before the end (`dropped`).
6. **Report.** drift prints a table and exits non-zero if any row is `absent` or `dropped`, so it can gate CI.

### The five assertion types

The set is deliberately closed. The extraction model picks from it and fills in arguments; it cannot invent new checks.

| Assertion | Checks |
| :--- | :--- |
| `symbol_exists(pattern)` | A function, class or method matching the pattern exists |
| `has_inbound_edge(symbol)` | Something actually calls or uses the symbol |
| `calls(caller, callee)` | One symbol calls another |
| `test_references(symbol)` | A test file references the symbol |
| `literal_in_body(symbol, value)` | A specific value appears in the symbol's body |

### Verdicts and evidence

Every row carries a **verdict** (`landed`, `absent`, `dropped`, `unverified`) and an **evidence class** describing how much it can be trusted:

| Evidence class | Meaning |
| :--- | :--- |
| `confirmed_structural` | A graph relation lookup that anyone can independently verify |
| `heuristic` | Textual or regex-based; clearly labelled as weaker |
| `requires_verification` | Could not be decided automatically; surfaced rather than hidden |

## Privacy boundary

- **Local by default.** Extraction runs on [Ollama](https://ollama.com) on `localhost`, and nothing leaves the machine.
- **Hosted is opt-in.** `--backend api` (Anthropic) only runs with `--allow-external`, and prints exactly what is being sent.
- **Graceful degradation.** Redacted or missing transcript fields produce a partial report instead of a crash or silently dropped rows.

## Getting started

### Requirements

- Python 3
- Entire CLI 0.6.2 or later, on your `PATH` (older versions lack the `--transcript` and `--json` export flags)
- [Ollama](https://ollama.com) with a pulled model (for the default local backend)

### Install

```bash
git clone https://github.com/ComputerTech99/drift.git
cd drift
python3 -m venv venv && source venv/bin/activate
pip install requests
```

### Run

```bash
# Local backend (default): nothing leaves your machine
export OLLAMA_MODEL=llama3.1   # or any model you have pulled
python drift.py --repo <path-to-repo> --checkpoint <checkpoint-id>

# Hosted backend: explicit opt-in required
export ANTHROPIC_API_KEY=...
python drift.py --repo <path-to-repo> --checkpoint <checkpoint-id> \
  --backend api --allow-external
```

| Flag | Description |
| :--- | :--- |
| `--repo` | Path to the repository the session worked on |
| `--checkpoint` | The Entire checkpoint ID to audit |
| `--backend` | `local` (default, Ollama) or `api` (Anthropic) |
| `--allow-external` | Required with `--backend api` |

### Test

The test suite uses only the standard library and makes no network calls and no calls to `entire`.

```bash
python -m unittest test_drift -v
```

## Project structure

```
drift.py            the whole tool: transcript parsing, extraction, graph index, evaluators, CLI
test_drift.py       unit tests (complete, redacted and missing inputs; backend gating)
BUILDATHON.md       full submission write-up, checkpoint table and verification notes
CLAUDE.md           design invariants for contributors and coding agents
.artifacts/         saved Entire graph search, impact and diff evidence
```

## Known limitations

- Extraction quality with small local models is weak: small models can hallucinate requirements. The verification layer still reports invented symbols as `absent`, because it never trusts extraction output as ground truth.
- Static impact analysis cannot see calls made through the `ASSERTION_HANDLERS` dispatch table.
- The documented `partial` verdict is not yet produced as a separate row.

See [`BUILDATHON.md`](BUILDATHON.md) for the full write-up, including every checkpoint and what it proves.

## Author

Built by [Ojash Kumar Gupta](https://ojashkgupta.online) for the BTW Buildathon 2026.
