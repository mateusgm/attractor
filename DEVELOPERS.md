# Developers Guide

This document is for contributors working on the implementation in this repository (not just the specs).

## Overview

This is a uv workspace with three Python packages:

- `packages/attractor-llm`: unified LLM client and provider adapters
- `packages/attractor-agent`: coding-agent loop and tool execution primitives
- `packages/attractor`: DOT parser, validation, and execution runner

Core specs live at the repo root:

- `unified-llm-spec.md`
- `coding-agent-loop-spec.md`
- `attractor-spec.md`

Implementation tracking files:

- `plan.md`
- `todo.md`

## Prerequisites

- Python 3.12+
- `uv`

## Getting Started

1) Install workspace dependencies:

```bash
uv sync --dev
```

2) Run the full test suite:

```bash
uv run pytest
```

3) Run tests with coverage:

```bash
uv run pytest --cov=attractor_llm --cov=attractor_agent --cov=attractor --cov-report=term
```

## Repository Structure

### `packages/attractor-llm`

Main modules:

- `attractor_llm/types.py`: normalized message/content dataclasses
- `attractor_llm/request.py`: request envelope (`Request`, `ToolDefinition`, `ToolChoice`, `ResponseFormat`)
- `attractor_llm/response.py`: normalized response and stream event model
- `attractor_llm/client.py`: provider routing, middleware chain, `Client.from_env()`
- `attractor_llm/adapters/*.py`: provider-specific protocol mapping
- `attractor_llm/highlevel.py`: `generate`, `stream`, `generate_object`, stream accumulation

How it works:

1. App code builds normalized `Request` data.
2. `Client` resolves a provider adapter.
3. Adapter translates request to provider schema and calls provider HTTP API.
4. Adapter normalizes provider output back to `Response`/`StreamEvent`.
5. High-level helpers add common orchestration patterns (tool loops, object generation).

### `packages/attractor-agent`

Main modules:

- `attractor_agent/turns.py`: user/assistant/system/tool-result turn dataclasses
- `attractor_agent/events.py`: event model and emitter
- `attractor_agent/execution.py`: local execution environment abstraction
- `attractor_agent/tools/`: built-in tool implementations and registry
- `attractor_agent/profiles/`: provider profiles and default toolsets
- `attractor_agent/session.py`: session config/state and orchestration entrypoint
- `attractor_agent/loop.py`: core tool-calling loop, steering, loop detection
- `attractor_agent/subagent.py`: subagent manager and depth control

How it works:

1. `Session.process_input()` appends a user turn.
2. Loop converts history into LLM messages.
3. LLM response is appended as an assistant turn.
4. Tool calls (if present) run through the `ToolRegistry` against `LocalExecutionEnvironment`.
5. Tool results are appended and the loop continues.
6. Optional steering and follow-up queues inject additional instructions.

### `packages/attractor`

Main modules:

- `attractor/parser/lexer.py`: DOT tokenization
- `attractor/parser/parser.py`: DOT AST parsing into graph model
- `attractor/validation.py`: graph/lint validation
- `attractor/condition.py`: edge-condition evaluation
- `attractor/stylesheet.py`: stylesheet parsing and selector specificity
- `attractor/engine.py`: execution loop and edge selection
- `attractor/handlers/`: built-in handlers
- `attractor/runner.py`: parse -> validate -> execute composition

How it works:

1. `runner.run()` parses DOT into AST.
2. Optional stylesheet is parsed and applied.
3. Graph validation runs and raises on invalid graphs.
4. Engine executes from start node through edges/handlers.
5. Optional artifacts are written for run output.

## Basic Development Operations

### Testing

Run all tests:

```bash
uv run pytest
```

Run a single package:

```bash
uv run pytest packages/attractor-llm/tests
uv run pytest packages/attractor-agent/tests
uv run pytest packages/attractor/tests
```

Run selected tests while iterating:

```bash
uv run pytest packages/attractor/tests -k parser -x -s
```

### Linting

```bash
uv run ruff check .
```

### Building distributables

Build all workspace packages:

```bash
uv build --all-packages
```

Build one package:

```bash
uv build --package attractor-llm
uv build --package attractor-agent
uv build --package attractor
```

### Running examples quickly

One-off script execution:

```bash
uv run python - <<'PY'
from attractor import run

dot = """
digraph Flow {
  start [type=start, handler=start];
  finish [type=exit, handler=exit];
  start -> finish;
}
"""

result = run(dot_source=dot)
print(result.outcome.status.value)
print(result.visited_nodes)
PY
```

## Debugging Tips

### Debug parser behavior

- Inspect tokenization via `attractor.parser.lexer.lex` in a local script.
- Narrow parser tests with `pytest -k parser -x -s`.

### Debug provider adapters

- Start with adapter tests in `packages/attractor-llm/tests/adapters/`.
- Keep API-level behavior deterministic with mocked HTTP responses.

### Debug agent loop state

- Subscribe to session events through `Session.events.subscribe(...)`.
- Inspect `Session.history` turns and emitted `EventKind` values.

### Debug execution engine routing

- Inspect edge attributes (`when`, `label`) and selected handler names.
- Reproduce with minimal DOT graphs under `packages/attractor/tests` patterns.

## Contributor Guidance

- Keep changes scoped to the smallest reasonable unit.
- Add/adjust tests in the same package as the change.
- Preserve normalized request/response models when extending provider adapters.
- Preserve parser -> validate -> execute flow when extending pipeline functionality.
- Update `plan.md` and `todo.md` when implementation milestones change.

## Notes on Current Scope

The implementation is intentionally pragmatic and baseline-focused. Some modules expose extension points with minimal default behavior. Additions should stay aligned with the specs and maintain existing tests.
