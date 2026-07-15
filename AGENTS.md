# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
Companion code for the book *Context Engineering for Multi-Agent Systems*. It is
**not** a single deployable service — it is a set of per-chapter Jupyter
notebooks (`Chapter01`–`Chapter10`, `sovereign_ai`) plus a reusable Python
package in `commons/engine/` (`utils.py`, `helpers.py`, `agents.py`,
`registry.py`, `engine.py`). There is **no test suite, linter config, or build
system** in the repo. Per-chapter `commons/chN/` folders are snapshots of the
engine as it evolves through the book.

### The application (Chapter 10 Universal Context Engine)
The primary runnable app is the **Gradio UI** in
`Chapter10/Universal_Context_Engine_Gradio_UI.ipynb` (batch/IPython variants:
`Universal_Context_Engine.ipynb`, `Universal_Context_Engine_UI.ipynb`). It
orchestrates Librarian → Researcher → Writer agents via a planner with context
chaining, and renders a glass-box trace dashboard.

Running the real notebook end-to-end requires:
- `OPENAI_API_KEY` and `PINECONE_API_KEY`.
- A pre-populated Pinecone index (default `genai-mas-mcp-ch3`) with namespaces
  `ContextLibrary` (blueprints) and `KnowledgeStore` (documents).
- Note: `commons/engine/utils.py::initialize_clients()` reads keys via
  `google.colab.userdata`, so the notebooks are **Colab-first** and will not
  initialize clients on a plain local machine without adaptation, even though a
  markdown cell mentions env vars.

### Dependencies / environment
- Python 3.12 system interpreter. The VM's Python is PEP 668 "externally
  managed", so packages are installed with `pip install --break-system-packages`
  (no virtualenv). `python3 -m venv` would additionally need the
  `python3.12-venv` apt package, which is not installed by default.
- Key pins used by the book: `openai==2.28.0`, `pinecone==7.0.0`,
  `tenacity==9.0.0`; plus `tiktoken`, `gradio`, `markdown`, `jupyter`,
  `nbconvert`, `ipykernel`, `fastapi`. These are installed by the startup update
  script.

### Running / smoke-testing the engine
- The `commons/engine` modules import each other by bare name (`import helpers`,
  `import agents`), so put that dir on `sys.path` (or run from inside it).
  Import order matters: `helpers` before `agents`, `registry` before `engine`.
- The engine uses **dependency injection**: `engine.context_engine(goal, client,
  pc, ...)` takes the OpenAI `client` and Pinecone `pc` as arguments. This makes
  it possible to smoke-test the full planner → agents → trace flow **without API
  keys** by passing mock `client`/`pc` objects (mock `chat.completions.create`,
  `embeddings.create`, and `pc.Index(...).query(...)`).

### Known gotcha: Gradio version
The installed Gradio is v6+, but the notebook passes `theme=` and `css=` to
`gr.Blocks(...)`. Gradio 6 moved those args to `.launch()`, so you get a
harmless `UserWarning` and the custom CSS is not applied — the app still runs
and functions correctly. To launch locally, serve with
`demo.launch(server_name="127.0.0.1", server_port=7860)`.
