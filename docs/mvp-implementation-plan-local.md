# MVP Implementation Plan (Local‑First, v0.2.1)

Status: Draft
Last updated: 2025-09-25

This plan adapts the simplified, local-first MVP using PydanticAI agents and file-based persistence to work within the existing AIIP monorepo structure. It incorporates key user stories from the product backlog CSV and leverages existing tooling.

References
- docs/mvp-proposal/mvp-overview-local.md
- docs/mvp-proposal/system-architecture-local.md
- Product backlog CSV (external): /Users/WongKang/Documents/AIIP/aiip-6-strategy-agent/docs/mvp-proposal/Strat Agent Product Backlog - Product Backlog.csv

## 1. Scope and Goals

- Domains (MVP): Defense, Finance, Cybersecurity
- Frameworks (MVP): Default and SWOT (PESTLE later)
- Interface: Local CLI (Typer); no HTTP services
- Outcome (MVP): Cited strategic report (Markdown + JSON) with rationale per claim
- Persistence: File-based artifacts (JSON/MD). Optional SQLite only if needed
- Retrieval: Hybrid BM25 + Chroma vector similarity using a local persistent DB built during ingestion
- Acceptance criteria (MVP):
  - Generates a cited report (report.md + report.json + citations.json)
  - Uses PydanticAI agents (planner, research, strategist, reporting)
  - Supports domain + framework scoping via CLI
  - Ingests local files and URLs; builds/updates vector index; produces research brief.md
  - Implements HITL checkpoints (plan, research review, strategy review)
  - Records per-claim citations and agent contributions

Out of scope (MVP): Web UI, FastAPI endpoints, Postgres/Qdrant, multi-language, advanced provenance rules, PDF/XLSX export.

## 2. Architecture Overview (Local‑First)

- Orchestrator: In-process state machine (DAG execution; concurrency ≤ 3; deterministic code—not an LLM agent)
- Agents: Planner (framework-aware; generates query seeds), Research (query generation, Tavily web search, coverage evaluation, adaptive refinement), Retrieval (hybrid: BM25 + vector), Strategist, Reporting; Critic later
- Deterministic services: Normalizers + chunking, embeddings + Chroma vector DB, BM25 index/search, citation builder, coverage evaluator, simple safety guards
- Data & storage: artifacts/{job_id}/ with JSON/MD, Chroma persistent directory; optional SQLite later
- Observability: ndjson traces + contributions.json; simple counters
- CLI: ingest, analyze, research, resume, approve-plan, provide-feedback, rate

## 3. User Stories covered (MVP)

- Link each claim to a source → per-claim citations (citations.json; anchors in report.md)
- Orchestrator and task breakdown → planner + orchestrator (DAG; limited concurrency)
- Collect/retrieve info → Tavily web search + local ingestion; hybrid BM25 + vector retrieval
- Domain-specific insights → domain-parameterized prompts in planner/strategist
- Framework-structured reports → default/SWOT templates
- Reasoning per claim → strategist outputs rationale
- Use uploaded files + links → loaders + MCP
- Prompt scoping → CLI parameters; persisted in job.json
- Summarize research → research/brief.md
- Edit plan and guide steps → HITL via CLI + hitl/*.json
- Rate usefulness → feedback recorded in feedback.json
- See contributions → contributions.json and trace.ndjson

Post-MVP (v0.2.1+)
- Allow/deny lists; PDF export; automatic retries/backoff; theme classification; optional lightweight vectors

## 4. Milestones

M0 — Integration with existing monorepo (0.5–1 day)
- Use existing apps/strategy-agent structure
- Restructure apps/data-ingestion for ingestion pipeline
- Create new modules within strategy-agent: core, agents, retrieval, io, evals
- Configure dependencies in apps/strategy-agent/pyproject.toml
- Configure dependencies in apps/data-ingestion/pyproject.toml:
  - chromadb, sentence-transformers, rank-bm25 (ingestion)
  - PyPDF2 (file loaders); Markdown/TXT handled as plain text (no HTTP fetcher)
  - pydantic, typer (structure and CLI)
- Add new dependencies to strategy-agent: langfuse (Python SDK), pydantic-evals (for offline evals)
- Leverage existing uv workspace, ruff, and basedpyright configurations

M1 — Ingestion Pipeline Infrastructure (1-2 days)
- Build apps/data-ingestion pipeline structure (loaders, processors, storage)
- File format handlers: PDF, Markdown, TXT processing
- Tavily API integration with direct use of Tavily AI-optimized content (no HTML fetching)
- Chroma vector DB management and BM25 indexing
- Artifacts directory layout and helpers (atomic writes; JSON/MD)
- Status tracking (job.json, status.json) and ndjson tracing

M2 — PydanticAI agents (2 days)
- Planner (default/SWOT) → plan.json (DAG) with search node metadata (queries_seed, aspects, constraints)
- Research (coordinates with ingestion pipeline):
  - Query generation (LLM or deterministic) with domain/framework/aspect alignment
  - Tavily web search; save AI-optimized content from results (no HTML fetching)
  - Domain scoping: exclude_domains enforced at API-level; include_domains used as preferences via site:domain mini-queries (not a hard allowlist)
  - Coverage evaluation (unique domains, per-aspect counts, content volume, redundancy)
  - Adaptive query refinement (bounded: ≤2 passes, ≤5 queries/pass)
  - Outputs: raw_sources.json + queries.json + coverage.json
- Strategist (rationale per claim) → findings.json
- Reporting (citations + MD) → report.md/report.json/citations.json
- Validation via Pydantic models (schema versions)
- Langfuse Prompt Management wiring: fetch Planner/Research/Strategist/Reporting prompts by name/label/version; compile variables; code fallback on failure

M2.5 — Pipeline Integration (1 day)
- Integration between strategy agent and data-ingestion pipeline
- CLI commands for standalone and integrated ingestion
- Shared artifacts management and status coordination

M3 — Retrieval (1–2 days)
- Hybrid retrieval: BM25 + Chroma vector similarity (re-rank/fusion)
- Per-aspect quota enforcement (SWOT): guarantees balanced coverage across S/W/O/T
- Per-query minimum within each aspect bucket for fairness
- Per-URL cap during quota selection (default: 3) with global fill-to-top_k
- Aspect normalization (strength/strengths → strengths, etc.)
- Full cleaned chunk text inline in results (no snippet truncation)
- Text cleaning pipeline:
  - PDF artifact removal (xref/obj/endobj/%%EOF)
  - HTML tag stripping and entity decoding
  - De-hyphenation of line-broken words
  - Boilerplate removal (nav/footer/cookie blocks)
  - Repeated short header/footer line removal
- Candidate pool expansion: bm25_k=max(300, 10*top_k), vector_k=max(200, 6*top_k)
- Fallback to BM25-only if vector search fails (rate-limit/quota)
- Add prompt metadata on generations/traces (prompt name/version/label) for analytics and A/B tracking

M4 — CLI runner + HITL (1–2 days)
- ingest, analyze, resume, approve-plan, provide-feedback, rate
- CLI prompt overrides: e.g., --planner-prompt-label/--planner-prompt-version, --strategist-prompt-label, --report-prompt-label
- HITL files under hitl/ with pauses/resume logic

M5 — Observability and smoke evals (1–2 days)
- Langfuse tracing instrumentation across orchestrator and agents using @observe and start_as_current_generation
- Ensure env config (LANGFUSE_HOST, LANGFUSE_PUBLIC_KEY, LANGFUSE_SECRET_KEY); set sample_rate; flush/shutdown on exit
- Record user_id/session_id/tags/metadata; correlate traces with job_id and step_id
- Add pydantic-evals dataset + evaluators; create an eval runner and persist reports to artifacts/{job_id}/evals/
- Prompt A/B evaluation: define labels (e.g., prod-a, prod-b), run datasets across variants, summarize results; optional: attach summary to Langfuse trace
- Optional: emit eval summary metrics into Langfuse (e.g., attach as trace metadata)
- ndjson tracing; contributions.json
- Minimal smoke tests and a small golden set

## 5. Technical Decisions

### Monorepo & tooling
- Leverage existing uv workspace and tools (ruff, basedpyright)
- Utilize existing poethepoet tasks for development workflows
- Structure strategy agent code within apps/strategy-agent/aiip6/strategy_agent/
- Build ingestion pipeline within apps/data-ingestion/aiip6/data_ingestion/

5.2 Agents & orchestration
- PydanticAI for agent definitions and validation
- In-process orchestration (DAG + limited concurrency)

5.3 Retrieval
- Hybrid: rank-bm25 keyword search + vector similarity (cosine) via Chroma (local persistent DB)
- Persist data in Chroma under artifacts/{job_id}/retrieval/chroma/ (collection name = job_id)
- Re-rank/fuse BM25 and vector scores for top-K
- Per-aspect quota system (SWOT frameworks):
  - Queries grouped by canonical aspect (strengths, weaknesses, opportunities, threats)
  - Quota allocation: base = max(1, top_k // 4), remainder distributed round-robin
  - Per-aspect candidate scoring: max score across aspect's queries per chunk
  - Two-pass selection per aspect:
    1. Per-query minimums (at least 1 candidate per query when possible)
    2. Fill remaining quota by aspect-level ranking
  - Per-URL cap resets per aspect to allow balanced source contribution
  - Global fill-to-top_k after quotas to ensure up to top_k results
- Aspect assignment: prefer aspect bucket of selection; fallback to best aspect score
- Text cleaning (ingestion time):
  - Strip PDF dump artifacts, HTML tags, boilerplate, repeated headers/footers
  - De-hyphenate line-broken words; normalize whitespace
  - Applied during chunking and after splitting to ensure clean text
- Full text inline: results.json includes full cleaned chunk text (not truncated snippets)
- Candidate pool defaults: bm25_k=max(300, 10*top_k), vector_k=max(200, 6*top_k)
- Robustness: vector search wrapped in try/except; falls back to BM25-only on failure

5.4 Persistence
- File-first artifacts (JSON/MD); atomic writes (temp + rename)
- Chroma persistent directory under artifacts/{job_id}/retrieval/chroma/
- Ingestion pipeline outputs to artifacts/{job_id}/ingestion/
- Optional SQLite only for orchestration/state if needed (Chroma manages its own storage)

Update (2025-10-01): Implemented per-job ingestion outputs and vector store. The ingestion pipeline now resolves paths by `JOB_ID` and writes to `artifacts/{job_id}/...`; the Chroma collection name is the `job_id`.

Update (2025-10-07): Implemented comprehensive retrieval improvements and Tavily content integration:
- Per-aspect quota enforcement with per-query minimums for balanced SWOT coverage
- Text cleaning pipeline at ingestion time (PDF artifacts, HTML tags, boilerplate removal)
- Full cleaned chunk text inline in results.json (snippet field removed)
- Larger decoupled candidate pools (bm25_k/vector_k independent of top_k)
- Aspect normalization and robust aspect assignment based on selection bucket and scores
- Fallback to BM25-only retrieval if vector embedding fails (rate-limit resilience)

5.5 HITL
- Plan approval, research review, strategy review handled via CLI + hitl/*.json
- Configurable timeout behavior (default: pause until user action)

5.6 Observability
- trace.ndjson entries with {ts, level, component, event, latency_ms?}
- contributions.json linking agent inputs/outputs
- Langfuse SDK v3 for tracing: use @observe on orchestrator entrypoints and agent methods; use start_as_current_generation for LLM calls
- Enrich traces with job_id, user_id, session_id, tags, and metadata; set sample_rate and enable tracing
- On shutdown, flush or shutdown the SDK to ensure traces are sent

5.7 Security & provenance (initial)
- Basic prompt safety; optional allow/deny lists (post-MVP)
- Consistent citation packaging from day one

5.8 Web search configuration (Tavily)
- Requires TAVILY_API_KEY environment variable
- Do not inline secrets in commands; export from a secret manager into env vars
- Optionally cache responses to reduce repeated calls
- Tavily provides AI-optimized search with clean, structured results

5.9 Langfuse setup (Observability)
- Install: langfuse
- Environment: export LANGFUSE_HOST, LANGFUSE_PUBLIC_KEY, LANGFUSE_SECRET_KEY via your secret manager; do not print secrets
- Initialize client via get_client() or Langfuse(); set tracing_enabled=True and sample_rate as needed
- Decorate orchestrator entrypoints/agents with @observe to auto-create traces/spans; nest generations with start_as_current_generation
- Attach job_id/user_id/session_id/tags/metadata; call flush() or shutdown() at program end

5.10 PydanticAI Evals (Offline)
- Install: pydantic-evals
- Create Cases and Datasets for target functions (e.g., retrieval result scoring, report section checks)
- Implement custom Evaluators (e.g., match expected, regex, JSON schema) and use built-ins (IsInstance)
- Persist reports under artifacts/{job_id}/evals/ and print summary; optional: log summary to Langfuse as trace metadata

5.11 Prompt Management (Langfuse)
- Store Planner, Research, Strategist, and Reporting prompts in Langfuse Prompt Management
- Prompt names:
  - `planner-{framework}` (e.g., planner-swot, planner-default): Generates DAG with query seeds
  - `research-query-generation`: Generates initial query seeds from prompt/domain/framework/aspects
  - `research-query-refinement`: Generates additional queries to fill coverage gaps
  - `strategist-{framework}`: Cross-dimension synthesis with rationale
  - `reporting-{framework}`: Markdown/JSON report generation with citations
- Fetch by name and optional label/version (e.g., production, staging, latest) and compile variables (domain, framework, constraints, aspects, gaps)
- Link selected prompt to generations for analytics (prompt name/version/label on span)
- Support A/B by labels (e.g., prod-a, prod-b) and optional random selection; record selection in trace metadata
- Provide code fallback and local last-good cache if Langfuse is unavailable
- Research prompts include few-shot examples and emit structured query objects (query text, aspect, include_domains, exclude_domains) for Tavily

## 6. CLI Specifications (MVP)

Note: The CLI commands and values shown below are illustrative examples only. Do not hardcode domains (e.g., sec.gov), dates, or numeric thresholds from these snippets. Provide whatever values are appropriate for your job; the system is designed to be domain-agnostic and parameterized.

### Ingestion Pipeline (apps/data-ingestion)
```bash path=null start=null
# Standalone ingestion pipeline
cd apps/data-ingestion

# Ingest from files and URLs
poe ingest --sources "file1.pdf,file2.txt" --urls "https://example.com/report1,https://example.com/report2" --job-id "job_123"

# Rebuild indices
poe index --rebuild --job-id "job_123"

# Validate ingestion artifacts
poe validate --artifacts-path "../../artifacts/job_123/"

# Pipeline status
poe status --job-id "job_123"
```

### Strategy Agent Integration
```bash path=null start=null
# Prereq: export GOOGLE_API_KEY (for LLM/embeddings) and TAVILY_API_KEY (for web search)
# Prereq: export LANGFUSE_HOST, LANGFUSE_PUBLIC_KEY, LANGFUSE_SECRET_KEY (do not print secrets)
# Use your secret manager; do not print secrets

# Analyze (traced via Langfuse decorators)
cd apps/strategy-agent && poe analyze \
  --prompt "Assess implications of sanctions on sector X" \
  --domain finance \
  --framework swot

# Analyze with LLM-based planning and research
cd apps/strategy-agent && poe analyze \
  --prompt "Assess implications of sanctions on sector X" \
  --domain finance \
  --framework swot \
  --planner-use-llm \
  --research-use-llm \
  --research-max-passes 2 \
  --research-min-sources-per-aspect 3 \
  --include-domains sec.gov,imf.org,bis.org \
  --exclude-domains example.com \
  --start-date 2024-01-01 \
  --end-date 2025-12-31 \
  --auto-approve

# Research only (generates queries, searches, evaluates coverage)
cd apps/strategy-agent && poe research \
  --prompt "Sanctions impact on finance sector" \
  --domain finance \
  --framework swot \
  --num-results 10 \
  --research-use-llm \
  --include-domains sec.gov,imf.org \
  --start-date 2024-01-01

# Resume a paused job
cd apps/strategy-agent && poe resume job_123

# Approve plan or modify
cd apps/strategy-agent && poe approve-plan job_123 --approved true --feedback "Proceed"

# Optional prompt overrides (labels or versions)
cd apps/strategy-agent && poe analyze \
  --prompt "..." \
  --domain defense \
  --framework swot \
  --planner-prompt-label prod-b \
  --research-prompt-label prod-a \
  --strategist-prompt-version 3 \
  --report-prompt-label latest

# Provide stage feedback (research|strategy)
cd apps/strategy-agent && poe provide-feedback job_123 --stage research --continue false \
  --add-queries "fintech sanctions opportunities, APAC sanctions finance" \
  --add-domains "*.sec.gov,*.imf.org"

cd apps/strategy-agent && poe provide-feedback job_123 --stage strategy --continue true --feedback "Refocus on supply chain"

# Rate final report
cd apps/strategy-agent && poe rate job_123 --thumbs-up true

# Run offline evals (pydantic-evals); emits artifacts and optional Langfuse metadata
cd apps/strategy-agent && poe eval --dataset tests/evals/cases/basic.json
```

## 7. File Schemas (Contracts)

```json path=null start=null
// plan.json (DAG with search node metadata)
{
  "nodes": [
    {
      "id": "plan",
      "kind": "plan",
      "title": "Generate framework-aligned plan",
      "depends_on": [],
      "metadata": {
        "domain": "finance",
        "framework": "swot",
        "generated_by": "llm",
        "planner_prompt": {"name": "planner-swot", "label": "production", "version": "3", "source": "langfuse"}
      }
    },
    {
      "id": "search",
      "kind": "search",
      "title": "Execute research queries",
      "depends_on": ["plan"],
      "metadata": {
        "queries_seed": [
          "finance sector sanctions impact 2024",
          "regulatory compliance sanctions finance",
          "supply chain disruption financial services",
          "alternative payment systems sanctions"
        ],
        "aspects": ["strengths", "weaknesses", "opportunities", "threats"],
        "include_domains": ["sec.gov", "imf.org", "bis.org"],
        "exclude_domains": ["example.com", "social.com"],
        "seed_generation": "llm",  
        "prompt_meta": {
          "name": "research-query-generation",
          "label": "production",
          "version": "2",
          "source": "langfuse"
        }
      }
    },
    {"id": "ingest", "kind": "ingest", "title": "Process and chunk documents", "depends_on": ["search"]},
    {"id": "retrieve", "kind": "retrieve", "title": "Hybrid retrieval", "depends_on": ["ingest"]},
    {"id": "strategy", "kind": "strategy", "title": "Synthesize insights", "depends_on": ["retrieve"]},
    {"id": "report", "kind": "report", "title": "Generate report", "depends_on": ["strategy"]}
  ],
  "version": "1.0.0"
}
```

```json path=null start=null
// report.json
{
  "title": "...",
  "sections": [
    {"type": "key_findings", "content_md": "..."},
    {"type": "causal_analysis", "content_md": "..."},
    {"type": "implications", "content_md": "..."}
  ],
  "citations": [
    {"id": "src_1", "title": "...", "url": "...", "publisher": "...", "published_at": "..."}
  ],
  "schema_version": "1.0.0"
}
```

```json path=null start=null
// citations.json (per-claim anchoring supported in report.md)
[
  {"id": "src_1", "url": "...", "title": "...", "publisher": "...", "published_at": "..."}
]
```

```json path=null start=null
// feedback.json
{
  "job_id": "job_123",
  "rating": "thumbs_up|thumbs_down",
  "notes": "...",
  "created_at": "..."
}
```

```json path=null start=null
// index.json (retrieval manifest)
{
  "version": "1.0.0",
  "bm25": {"documents": 123, "updated_at": "..."},
  "chroma": {
    "collection": "job_123",
    "store_path": "artifacts/job_123/retrieval/chroma/",
          "embedding_model": "gemini-embedding-001",
    "updated_at": "..."
  }
}
```

```json path=null start=null
// embeddings (row format if JSONL)
{
  "chunk_id": "doc1_0001",
  "vector": [0.0123, -0.0456, ...],
  "norm": 1.0,
  "metadata": {"document_id": "doc1", "source": "...", "tokens": 256}
}
```

```json path=null start=null
// queries.json (research query log)
{
  "seed_queries": [
    {"id": "q1", "query": "finance sector sanctions impact 2024", "aspect": ["S", "W"], "results": 12, "source": "llm"},
    {"id": "q2", "query": "regulatory compliance sanctions finance", "aspect": ["T"], "results": 8, "source": "llm"}
  ],
  "refined_queries": [
    {"id": "q3", "query": "fintech sanctions compliance opportunities", "aspect": ["O"], "results": 7, "reason": "Gap: only 6 initial sources for Opportunities", "pass": 2}
  ],
  "passes": [
    {"pass": 1, "queries": 4, "sources_found": 41, "sources_saved": 10, "coverage": {"S": 4, "W": 5, "O": 2, "T": 4}},
    {"pass": 2, "queries": 1, "sources_found": 7, "sources_saved": 3, "coverage": {"S": 4, "W": 5, "O": 3, "T": 4}}
  ],
  "generation_method": "llm",
  "prompt_meta": {
    "seed_generation": {"name": "research-query-generation", "label": "production", "version": "2", "source": "langfuse"},
    "refinement": {"name": "research-query-refinement", "label": "production", "version": "1", "source": "langfuse"},
    "config": {
      "include_domains": ["sec.gov", "imf.org"],
      "exclude_domains": ["example.com"],
      "start_date": "2024-01-01",
      "end_date": "2025-12-31"
    }
  },
  "schema_version": "1.0.0"
}
```

```json path=null start=null
// raw_sources.json (research sources metadata)
[
  {
    "id": "src_001",
    "url": "https://www.sec.gov/news/example",
    "title": "Example SEC Release",
    "publisher": "SEC",
    "domain": "sec.gov",
    "published_at": "2024-04-10",
    "query": {"text": "regulatory compliance sanctions finance", "aspect": "T", "pass": 1, "source": "llm"},
    "saved_path": "ingestion/documents/web_001_sec_gov.md",
    "hash": "sha256:...",
    "bytes": 24567
  }
]
```

```json path=null start=null
// coverage.json (research coverage metrics)
// Note: For frameworks without aspect taxonomy (e.g., default), use general_coverage instead of per_aspect_coverage.
{
  "unique_domains": 8,
  "per_aspect_coverage": {
    "strengths": 4,
    "weaknesses": 5,
    "opportunities": 3,
    "threats": 4
  },
  "total_sources": 13,
  "total_content_kb": 245,
  "is_sufficient": true,
  "thresholds": {
    "min_sources_per_aspect": 3,
    "min_unique_domains": 5
  },
  "gaps_identified": [
    "Opportunities aspect: only 3 sources (threshold: 3, recommended: 5+)",
    "No sources from financial regulatory bodies (SEC, FINRA, etc.)"
  ],
  "recommendations": [
    "Add queries for: fintech sanctions compliance opportunities, APAC sanctions finance",
    "Include regulatory domains: sec.gov, finra.org"
  ],
  "schema_version": "1.0.0"
}
```

```json path=null start=null
// eval-report.json (pydantic-evals)
{
  "target": "answer_question",
  "cases": [
    {"id": "capital_question", "inputs": "What is the capital of France?", "expected_output": "Paris", "score": 1.0}
  ],
  "averages": {"MatchAnswer": 1.0},
  "duration_ms": 10,
  "created_at": "..."
}
```

```json path=null start=null
// contributions.json (provenance linking)
{
  "edges": {
    "queries_to_sources": [
      {"query_id": "q1", "source_id": "src_001"},
      {"query_id": "q2", "source_id": "src_002"}
    ],
    "sources_to_claims": [
      {"source_id": "src_001", "claim_id": "c1"},
      {"source_id": "src_002", "claim_id": "c2"}
    ]
  },
  "schema_version": "1.0.0"
}
```

## 8. Risks & Mitigations

- Retrieval quality without vectors → Start with curated seeds + BM25; add vectors only if needed
- File state integrity → Schema validation + atomic writes; keep errors.log with context
- HITL friction via CLI → Provide clear prompts and prefilled examples; support resume reliably

## 9. Dev Workflow (Adapted to Existing Environment)

- Use existing Python environment (3.12) and tooling
- Leverage poethepoet tasks: `poe lint`, `poe fmt`, `poe check`, `poe test`
- Secrets: export GOOGLE_API_KEY (LLM), TAVILY_API_KEY (web search), and LANGFUSE_HOST/LANGFUSE_PUBLIC_KEY/LANGFUSE_SECRET_KEY via secret manager; do not print secrets
- Tests: unit + smoke for both strategy agent and ingestion pipeline; add goldens in evals directory; add pydantic-evals datasets and runners
- Run: CLI commands above; artifacts written to artifacts/{job_id}/; Langfuse traces visible in UI
- Pipeline testing: standalone ingestion tests in apps/data-ingestion

## 10. Change Log

- v0.2.1 (2025-09-25)
  - Adapt local-first approach to existing AIIP monorepo structure
  - Leverage existing tools and poethepoet tasks
  - Structure code within apps/strategy-agent while preserving core design
- v0.2.0 (2025-09-24)
  - Pivot to local-first PydanticAI + MCP
  - File-first artifacts; optional SQLite
  - CLI runner with HITL; BM25 retrieval; per-claim citations
