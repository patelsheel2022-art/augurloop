# augurloop

LLM agent that triages Kubernetes incidents — correlates events, logs, and
past postmortems into a ranked set of probable causes.

## Stack

| Layer | Technology |
| --- | --- |
| Agent orchestration | LangGraph |
| Retrieval | pgvector |
| API | FastAPI |
| Target platform | Kubernetes |

## Approach

Incident context (events, pod state, recent deploys, logs) is embedded and
matched against a corpus of prior incidents in pgvector. LangGraph drives a
bounded investigate → hypothesize → verify loop, so each conclusion carries
the cluster evidence it was drawn from rather than a bare assertion.

## Layout

```
src/          agent graph, retrieval, API
docs/media/   screenshots, demo recordings, graph diagrams
tests/        unit and integration tests
```

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.api.main:app --reload
```

## Status

Scaffold. No implementation yet.
