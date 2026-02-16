# Attractor

Attractor is a Python workspace for building a spec-driven software factory stack:

- `attractor-llm`: unified multi-provider LLM client
- `attractor-agent`: coding-agent loop primitives and tool execution environment
- `attractor`: DOT-based pipeline parser and execution runtime

The repository also includes the source natural-language specifications that define expected behavior.

## Specifications

- [Attractor Specification](./attractor-spec.md)
- [Coding Agent Loop Specification](./coding-agent-loop-spec.md)
- [Unified LLM Client Specification](./unified-llm-spec.md)

## Quick Start

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/)

### Install dependencies

```bash
uv sync --dev
```

### Run tests

```bash
uv run pytest
```

### Run tests with coverage

```bash
uv run pytest --cov=attractor_llm --cov=attractor_agent --cov=attractor --cov-report=term
```

## Usage

### 1) Unified LLM client (`attractor-llm`)

```python
import asyncio

from attractor_llm import Client, generate


async def main() -> None:
    client = Client.from_env()  # uses OPENAI_API_KEY / ANTHROPIC_API_KEY / GEMINI_API_KEY, etc.
    result = await generate(client=client, model="gpt-5.2-codex", prompt="Say hello")
    print(result.response.text)


asyncio.run(main())
```

### 2) Pipeline runner (`attractor`)

```python
from attractor import Context, run

dot = """
digraph Flow {
  start [type=start, handler=start];
  finish [type=exit, handler=exit];
  start -> finish;
}
"""

result = run(dot_source=dot, context=Context({}))
print(result.outcome.status.value)
print(result.visited_nodes)
```

### 3) Agent loop (`attractor-agent`)

```python
import asyncio

from attractor_agent.execution import LocalExecutionEnvironment
from attractor_agent.profiles.openai import create_openai_profile
from attractor_agent.session import Session
from attractor_llm import Client


async def main() -> None:
    session = Session(
        provider_profile=create_openai_profile(),
        execution_env=LocalExecutionEnvironment("."),
        llm_client=Client.from_env(),
    )
    await session.process_input("List files in this directory")
    print(session.last_assistant_text())


asyncio.run(main())
```

## Project Layout

- `packages/attractor-llm`: request/response types, adapters, high-level helper APIs
- `packages/attractor-agent`: turns/events, tool registry, session loop, subagent manager
- `packages/attractor`: parser/validator/engine/runner for DOT execution
- `plan.md`, `todo.md`: implementation plan and progress tracking

## Developer Documentation

See [DEVELOPERS.md](./DEVELOPERS.md) for architecture internals, development workflows, and debugging guidance.

## Terminology

- **NLSpec**: natural language specification intended to be directly usable to implement and validate behavior.
