# LangChain + LangGraph — Hands-on Practice

A layer-by-layer path through LangChain 1.x and LangGraph, from chat models and prompts to RAG, agents, multi-agent graphs and production. Each layer is a set of Jupyter notebooks with concepts, small exercises and a hands-on build. Everything leads up to one capstone project: a **claims assistant agent**.

Versions used: `langchain 1.5.2` · `langchain-core 1.9.0` · `langgraph 1.2.25` · Python 3.12

The full topic-by-topic checklist is in [src/practice/langchain-syllabus-checklist.md](src/practice/langchain-syllabus-checklist.md).

## Progress

| Layer | Topic | Status |
|---|---|---|
| 1 | Core building blocks: chat models, messages, prompt templates, structured output | ✅ Done |
| 2 | LCEL & Runnables | ✅ Done |
| 3 | Memory: manual history, trimming, summarizing, facts card, Postgres, checkpointers | 🔄 In progress |
| 4 | RAG: load, split, embed, vector stores, retrievers, citations, conversational RAG + **advanced RAG** (hybrid search, reranking, query transformation, chunking strategies, RAG evaluation) | ⏳ Pending |
| 5 | Tools, agents & middleware: `@tool`, `create_agent`, middleware hooks, guardrails (input, PII, human approval, limits, output checks), MCP tools | ⏳ Pending |
| 6 | LangGraph: state & reducers, ReAct graph by hand, persistence, human-in-the-loop, time travel, streaming, subgraphs, multi-agent, `Send` | ⏳ Pending |
| 7 | Production: LangSmith tracing & evaluation, Agent Server deployment, debugging | ⏳ Pending |

Also covered: **legacy `langchain-classic` APIs** (LLMChain, ConversationChain, the memory classes, RunnableWithMessageHistory, AgentExecutor). They are not used to build anything, but knowing them helps when reading older code.

## Notebooks

```
src/practice/
├── layer-1/   Core building blocks
│   ├── core_fundamentals.ipynb
│   ├── L1_Core_Building_Blocks.ipynb
│   └── 01.lanchain_hands_on.ipynb
├── layer-2/   LCEL & Runnables
│   ├── L2_LCEL_Runnables.ipynb
│   └── layer_2.ipynb
└── layer-3/   Memory
    ├── L3_1_Manual_History_Sessions.ipynb   history, MessagesPlaceholder, sessions
    ├── L3_2a_Trim_Messages.ipynb            trim_messages + itemgetter
    ├── L3_2b_Summarizing.ipynb              summarizing old turns, summary drift
    ├── L3_Part2b_Facts_Card.ipynb           key-facts card with structured output
    ├── fact_card.ipynb
    ├── L3_3_Postgres_History.ipynb          persistent history in Postgres
    ├── L3_Legacy_Memory_APIs.ipynb          legacy memory classes
    └── 03.Layer-3_memory.ipynb
data/          sample files for document loaders
```

## Setup

Requires [uv](https://docs.astral.sh/uv/) and Python 3.12.

```bash
git clone git@github.com:Kondurusai2903/langchain-langgraph.git
cd langchain-langgraph
uv sync
```

Create a `.env` file in the project root (it is git-ignored):

```bash
GOOGLE_API_KEY=...        # Gemini models
GROQ_API_KEY=...          # Groq-hosted models
LANGSMITH_TRACING=true    # optional: LangSmith tracing
LANGSMITH_API_KEY=...
LANGSMITH_PROJECT=...
```

Open the notebooks in VS Code or Jupyter and select the `.venv` kernel. For local models, install [Ollama](https://ollama.com/) and pull a model.

The Postgres notebook (`L3_3_Postgres_History`) expects a local Postgres at `postgresql://postgres:postgres@localhost:5432/postgres`, or whatever URL you set in `PG_URL`.

### Notebook outputs

Notebooks are committed **without outputs** by an [nbstripout](https://github.com/kynan/nbstripout) git filter (see `.gitattributes`). Your local copies keep their outputs, and no printed keys or large outputs reach the repo. After cloning, turn the filter on once:

```bash
uv tool install nbstripout
nbstripout --install
```

## Capstone: Claims Assistant Agent

An agent that brings every layer together:

- **Layers 1–2:** extract structured claim data from emails
- **Layer 3:** memory per conversation thread
- **Layer 4:** RAG over policy documents, with citations
- **Layer 5:** tools for policy lookup, coverage checks and claim history, plus PII middleware
- **Layer 6:** human approval for high-value claims
- **Layer 7:** LangSmith tracing and evaluations
