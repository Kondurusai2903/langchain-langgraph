# CLAUDE.md

Context for Claude (and Claude Code) working in this repo.

## What this repo is
Sai's hands-on learning path for **LangChain 1.x + LangGraph**, layer by layer, ending in one capstone:
a **claims assistant agent** for bike/motor insurance (claim extraction → memory → policy-doc RAG → tools → human approval → evals).
Target: confident LangGraph agent + capstone by **31 Dec 2026**; Databricks GenAI after that.

Sai is a full-stack JS developer (React, Node, Postgres) learning Python/AI. Explain Python idioms when they first appear
(e.g. `itemgetter`, slicing, `setdefault`) and compare to JS where it helps.

## Layout
```
src/practice/
  langchain-syllabus-checklist.md   ← full topic checklist (source of truth for progress)
  layer-1/ … layer-7/               ← one folder per layer, notebooks only
data/                               ← sample files for document loaders
README.md                           ← progress table + notebook index
```
Notebook naming: `L<layer>_<part>_<Topic>.ipynb` (e.g. `L3_2a_Trim_Messages.ipynb`). Sai's own practice notebooks keep his names.

## Versions (pinned via uv)
`langchain 1.5.2` · `langchain-core 1.9.0` · `langgraph 1.2.25` · Python 3.12. Manage deps with `uv add` / `uv sync`.

## Models (all free tiers)
| Role | Model |
|---|---|
| Agents / tools | Groq `openai/gpt-oss-120b` (backups `qwen/qwen3.8-27b`, `openai/gpt-oss-20b`) |
| RAG chat | Gemini `gemini-3.5-flash-lite` |
| Bulk / cheap calls (summaries, extraction) | Groq `openai/gpt-oss-20b` or Gemini `gemma-4-31b-it` |
| Embeddings | Gemini `gemini-embedding-2` / Ollama `nomic-embed-text` (same model for index + query!) |
| Offline fallback | Ollama `llama3.1` |
Use `init_chat_model("provider:model", temperature=0)`. Groq free tier is 8K tokens/min, so keep prompts lean.

## Notebook conventions
- **Markdown cell before every code cell**: explain the idea, then show code. Include a 🧠 "predict before running" question where useful.
- **`USE_FAKE = True` switch** in the setup cell: every notebook must run end-to-end with fake models (`FakeListChatModel`, `RunnableLambda` stand-ins for structured output) and no API key. `False` → real Groq/Gemini.
- Embed flow diagrams (Graphviz PNG, consistent colour key: blue data · purple LLM · amber your code · green output · red error) as markdown attachments.
- Running scenario: claim **CLM-778**, customer **Ravi**, bike stolen **1 Dec**, Hyderabad, **FIR-2291**, policy **POL-552**.
- End each notebook with a ✅ recap table and a short quiz.
- **Run every notebook top to bottom (fake mode) before committing.** Ship notebooks without outputs.

## Teaching rules
- Current APIs first (`create_agent`, checkpointers, middleware, `with_structured_output`). Legacy `langchain-classic` APIs are taught **for reading old code only**, with the modern equivalent next to them.
- Verify API claims against the installed versions (run code / inspect source) before stating them. Several things are deprecated:
  `BaseChatMessageHistory` / `InMemoryChatMessageHistory` / `RunnableWithMessageHistory` (core 1.6.4), all `ConversationXMemory` classes (0.3.1).
- One concept at a time; check understanding before moving on. Only mark a topic ✅ when Sai has run it himself.
- "The LLM extracts, your code decides": business rules live in Python, not prompts.

## Rules
- API keys only in `.env` (git-ignored). Never in notebooks, outputs or commits.
- Postgres for practice: `PG_URL` in `.env` (e.g. `postgresql://postgres:postgres@localhost:5432/postgres`, Docker `postgres:16`).
- Work on a branch and open a PR; don't push to `main` directly.

## Progress tracking (keep in sync)
1. `src/practice/langchain-syllabus-checklist.md`
2. README progress table + notebook index
3. Slack workspace: `#langchain-learning` (notes), `#code-snippets` (snippets), "LangChain Progress Tracker" canvas

## Current status (update as we go)
- L1 ✅ · L2 ✅ (hands-on homework pending)
- L3 🔄: Parts 1, 2a, 2b (summarizing + facts card) understood · Part 3 Postgres pending · legacy APIs 3/9 · Part 4 (`create_agent` + checkpointer) next
- L4 RAG and L5 tools/agents/middleware: detailed topic lists in the checklist
