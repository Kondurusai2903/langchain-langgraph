# LangChain + LangGraph — Full Coverage Checklist

Every topic from the 30-page guide mapped to a layer, plus extras not in the guide.
Status: ✅ done · 🔄 started · ⏳ pending · Versions checked: langchain 1.5.2 · langchain-core 1.9.0 · langgraph 1.2.25

## Layer 1 — Core building blocks ✅
- [x] 01 Ecosystem map
- [x] 02 Chat models & init_chat_model
- [ ] 03 Messages ✅ & **content blocks** ⏳ (multimodal: images/PDFs, reasoning blocks) → Layer 5 extras
- [x] 04 Prompt templates
- [x] 06 Structured output

## Layer 2 — LCEL & Runnables ✅
- [x] 05 Runnables & LCEL (concepts + quizzes) — claim-pipeline hands-on pending

## Layer 3 — Memory 🔄
- [x] Part 1: why memory, manual history, MessagesPlaceholder, sessions
- [x] Part 2a: trim_messages (all parameters) + itemgetter
- [x] Part 2b · Step 1: summarizing old turns (compress), summary drift
- [x] Part 2b · Step 2: key-facts card (structured output + merge in code)
- [ ] Part 3: persistent history in Postgres (UUID sessions, JSONB audit rows) ⏳ — note: BaseChatMessageHistory deprecated since core 1.6.4
- [ ] Legacy memory APIs 🔄 (done: Buffer, Window, TokenBuffer · left: Summary, SummaryBuffer, Entity, LLMChain/ConversationChain, RunnableWithMessageHistory, ChatMessageHistory)
- [ ] Part 4: create_agent + checkpointer (InMemorySaver → PostgresSaver) + thread_id ⏳

## Layer 4 — RAG ⏳ (guide topic 11)
- [ ] 4.1 Load: PyPDFLoader → Document (page_content + metadata: source, page)
- [ ] 4.2 Split: RecursiveCharacterTextSplitter (chunk_size, chunk_overlap), why size matters
- [ ] 4.3 Embed: gemini-embedding-2 / nomic-embed-text · SAME model for index + query
- [ ] 4.4 Vector store: InMemoryVectorStore → Chroma → PGVector (Postgres)
- [ ] 4.5 Retrievers: as_retriever(), k, search_type="mmr", metadata filter
- [ ] 4.6 RAG chain in LCEL: itemgetter("question") | retriever | format_docs → prompt → model
- [ ] 4.7 Citations (source + page) and "I don't know" when context is missing (grounding guardrail)
- [ ] 4.8 Conversational RAG: rewrite follow-ups into full questions before searching
- [ ] 4.9 Quality basics: inspect retrieved chunks, small test question set, retrieval vs model failures
- [ ] 4.10 RAG as a tool: search_policy_docs for the agent (bridge to L5)

### Advanced RAG (production level)
Note: in LangChain 1.x, `EnsembleRetriever`, `ContextualCompressionRetriever`, `MultiQueryRetriever`, `ParentDocumentRetriever` and `CrossEncoderReranker` live in **langchain-classic** (moved, not deprecated). `BM25Retriever` and `FlashrankRerank` come from **langchain-community**: import them from there (the `langchain_classic` path for BM25 is a deprecated redirect). `langchain-community` now shows a sunset warning, so check maintained alternatives when we reach these topics. Learn the technique; you can also build each one by hand.
- [ ] 4.11 Hybrid search: keyword (`BM25Retriever` from langchain-community, needs `rank_bm25`) + vector → EnsembleRetriever (reciprocal rank fusion) · why exact IDs/terms ("IDV", "zero dep", "FIR") need keyword search
- [ ] 4.12 Reranking: fetch ~20 → rerank → keep top 4 · CrossEncoderReranker / FlashrankRerank via ContextualCompressionRetriever
- [ ] 4.13 Query transformation: MultiQueryRetriever (several phrasings), HyDE, step-back questions (builds on 4.8 rewriting)
- [ ] 4.14 Chunking & document structure: ParentDocumentRetriever (small chunks to search, big chunks to answer), section/heading-aware splitting, tables in policy PDFs, metadata enrichment + self-query filters (policy type, version, date)
- [ ] 4.15 RAG evaluation: retrieval metrics (hit rate, MRR) on a test question set + answer metrics (faithfulness, relevance) · deeper evals in L7

## Layer 5 — Tools, agents, middleware, guardrails ⏳ (guide topics 07–10)
- [ ] 5.1 Tools 🔄: @tool (docstring = description), args_schema, manual tool loop, ToolMessage + tool_call_id, tool_choice, parallel tool calls, tool errors (bind_tools seen)
- [ ] 5.2 create_agent: model, tools, system_prompt, response_format, state_schema (facts card in state), checkpointer
- [ ] 5.3 Middleware hooks: before_agent · before_model · wrap_model_call · after_model · wrap_tool_call · after_agent (decorators + AgentMiddleware classes, @dynamic_prompt)
- [ ] 5.4 Prebuilt middleware: SummarizationMiddleware, HumanInTheLoopMiddleware, PIIMiddleware, ModelFallbackMiddleware, ModelRetryMiddleware, ModelCallLimitMiddleware, ToolCallLimitMiddleware, ToolRetryMiddleware, LLMToolSelectorMiddleware
- [ ] 5.5 Extras: InMemoryRateLimiter, caching, astream_events, callbacks, multimodal content blocks, MCP tools (langchain-mcp-adapters)
- [ ] 5.6 Guardrails: input checks (prompt injection, off-topic) in before_agent / before_model · PII redact/block (PIIMiddleware) · action approval for risky tools (HumanInTheLoopMiddleware) · loop & cost limits (call-limit middleware) · output checks in after_model (grounded in policy docs, no invented coverage, Pydantic validation) · safe refusals
- [ ] 5.7 Mini-capstone: claims agent with get_policy, check_coverage, claim_history, search_policy_docs + memory + all guardrails from 5.6

## Layer 6 — LangGraph
- [ ] 14 Why LangGraph 🔄 (LCEL vs LangGraph comparison done)
- [ ] 15 State & reducers ⏳
- [ ] 16 Nodes, edges & Command ⏳
- [ ] 17 A ReAct agent graph by hand ⏳ (key milestone)
- [ ] 18 Persistence & durable execution ⏳
- [ ] 19 Human-in-the-loop ⏳
- [ ] 20 Time travel & state editing ⏳
- [ ] 21 Long-term memory with the Store ⏳
- [ ] 22 Streaming ⏳
- [ ] 23 Subgraphs ⏳
- [ ] 24 Multi-agent patterns ⏳
- [ ] 25 Map-reduce with Send ⏳
- [ ] 26 The functional API ⏳

## Layer 7 — Production
- [ ] 13 Tracing ✅, callbacks & LangSmith ⏳
- [ ] 27 Deployment: Agent Server ⏳
- [ ] 28 Evaluation with LangSmith ⏳
- [ ] 29 Production patterns & migration ⏳
- [ ] 30 Debugging playbook ⏳

## Legacy (langchain-classic) — don't BUILD with these, but know how to READ them
LLMChain, RetrievalQA, ConversationChain, ConversationBufferMemory & other memory classes, RunnableWithMessageHistory, AgentExecutor / initialize_agent. Notebook: L3_Legacy_Memory_APIs.

## Capstone
Claims assistant agent: claim email extraction (L1–2) + memory per thread (L3) + policy-doc RAG (L4) + tools for policy/coverage/history (L5) + human approval for high-value claims (L6) + LangSmith evals (L7).
