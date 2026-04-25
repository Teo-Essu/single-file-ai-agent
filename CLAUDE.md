# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

The agent is a single Python script with PEP 723 inline dependencies (`anthropic`, `pydantic`) declared in the header of `main.py`. There is no `requirements.txt`, `pyproject.toml`, or virtualenv — `uv` resolves and caches deps on first run.

```bash
export ANTHROPIC_API_KEY="..."
uv run main.py                       # main agent
uv run runbook/01_basic_script.py    # any tutorial step
uv run tools/read_file.py            # standalone tool demo
```

API key can also be passed via `--api-key`. There are no tests, linters, or build steps configured.

## Architecture

The repo is a tutorial, not a library. Three layers:

- **`main.py`** — the finished agent. One `AIAgent` class wraps an `Anthropic` client and a growing `self.messages` list. The agent loop lives in `chat()`: send messages → collect `tool_use` blocks from the response → execute each via `_execute_tool` → append results as a single `{"role": "user", "content": [tool_result, ...]}` message → loop until the response has no tool calls, then return the first text block. Conversation state persists across `chat()` calls for the lifetime of the process.
- **`runbook/01_*.py` … `07_*.py`** — incremental rebuild of `main.py`, one concept per file (basic script → class → tool schemas → execution → chat loop → CLI → system prompt). Edit these only when the corresponding section of `main.py` changes; they are pedagogical mirrors.
- **`tools/{read_file,list_files,edit_file}.py`** — standalone, importable versions of the three tool implementations. They duplicate the logic of the `_read_file` / `_list_files` / `_edit_file` methods on `AIAgent`. If you change tool behavior, update both places.

## Tool conventions

- Tools are declared as `Tool` (Pydantic) instances in `AIAgent._setup_tools()` and dispatched by name in `_execute_tool()`. Adding a tool requires three edits: append to `_setup_tools`, add an `elif` in `_execute_tool`, implement the method. Tools must always return a string (errors included) — never raise — because the string is sent back to the model as `tool_result.content`.
- `edit_file` is overloaded: if the file exists *and* `old_text` is non-empty it does a string-replace (errors if `old_text` is absent); otherwise it creates/overwrites the file with `new_text`. Preserve this dual behavior when modifying it.

## Other notes

- Model is hardcoded to `claude-sonnet-4-5-20250929` in `chat()`.
- The system prompt forbids markdown and asterisks because output is rendered directly in a terminal — keep that constraint if you change the prompt.
- Logging is configured to write to `agent.log` only (no stdout handler); `httpx`/`httpcore` are silenced. `agent.log` is gitignored.
