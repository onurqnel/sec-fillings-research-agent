# Plan: SEC Filings Research Agent

Status: settled Dec 9, 2026; half C added Dec 11, 2026 · Implements [the spec](../specs/sec-filings-agent.md), AC-1 to AC-58.

How to use it: take the first slice in section 12 whose dependencies are done. Read its card, the ACs it closes in the spec, and the parts of sections 4 to 7 it touches. Claude builds the slices and the maintainer reviews them; the tasks the cards call human tasks stay with the maintainer. An issue may cover part of a slice. Section 8 holds settled decisions; section 14 records the review questions and how they were settled on Dec 9, 2026.

## 1. Summary

- 23 vertical slices: S1 to S9 are half A, and the cut line is after S9; S10 to S19 are half B; S20 is the LangGraph step; S21 to S23 are half C (follow-up questions, the Adapted embedder, the Orchestrated system). Every AC maps to at least one slice.
- Half C changes no settled card. Each of its features is measured against what it would replace, and the embedder and the Orchestrated system ship only by a rule fixed before their results exist.
- One deep entry point, `ask(question) -> Run`, serves the API, the CLI and the eval runner. It is also the one behavioural test seam.
- Built-in Citations decide the Answer's shape. The model replies in a fixed line format, and code builds and checks the Answer from the cited text blocks, because citations can't be combined with structured outputs.
- PostgreSQL holds the Corpus, the XBRL snapshot and the hand-issued tokens. The Corpus and the snapshot are derived data: they are rebuilt, never migrated.
- Section 11 proposes two throwaway prototypes. Neither is written until approved.

## 2. Starting point

- The repository holds `README.md` and the spec. There is no code and no test. `GLOSSARY.md` defines the spec's terms; `docs/adr/` holds the ADRs.
- Conventions come from two sibling repositories by the same author. `onurqnel/cli-coding-agent`: uv, pytest, a scripted fake model at the SDK client, JSONL eval records. `onurqnel/tradedss`: hand-computed expected values, database tests on throwaway databases, plain SQL with psycopg 3, FastAPI tested in process against fakes of external services, and no number ever derived from model output.
- Claude API facts this design depends on, checked against the Claude docs on Dec 8, 2026:
  - A `tool_result` may carry `search_result` blocks, but then all its blocks must be `search_result` blocks. They hold text only. Citations are on for all search results in a request or for none.
  - A citation of a search result is a `search_result_location` with `source`, `title`, `cited_text`, `search_result_index`, `start_block_index` and `end_block_index` (exclusive). The text block is the smallest citable unit, and `cited_text` is the full text of the cited blocks.
  - Citations combined with `output_config.format` return a 400. For structured data with citations, the docs say to ask for one line per field and parse the lines in code.
  - Current SDKs send API version `2026-10-21`. On it, `temperature`, `top_p` and `top_k` return a 400 on every model, so runs can't be made deterministic. A `text` block carrying `citations` inside a user message also returns a 400, so a retry must not send cited blocks back as user content.
  - Claude Opus 5.5 and Sonnet 5.5 reject forced `tool_choice`, and Opus 5.5 can't turn thinking off. Default effort is `medium` on Opus 5.5 and Haiku 5.5 and `high` on Sonnet 5.5. Thinking blocks must go back unchanged, so the loop only appends to the conversation.
  - List prices per million tokens, input and output: Haiku 5.5 $0.10 and $0.50 (prompts up to 100K tokens), Sonnet 5.5 $2 and $10, Opus 5.5 $4 and $20.

## 3. Architecture

```text
MCP client ── stdio ──────────────────────────► mcp_server ──────────┐
MCP client ── HTTP + token ────► api /mcp ────► mcp_server ──────────┤
API caller ── token, 50 a day ─► api /ask ────► agent.ask ──┐        ├──► tools ──► Sources ──► PostgreSQL:
eval runner, CLI ──────────────────────────────► agent.ask ──┴────────┘             Corpus, XBRL snapshot, tokens
                                                 agent.ask ──► Claude Messages API
half C:   /ask may carry History ─► agent.ask;   Orchestrated: Lead ──delegate──► Workers ──► tools
offline jobs:  financebench ──► ingest ──► PostgreSQL        xbrl (SEC, fair access) ──► PostgreSQL
eval only:     evals/grade ──► judge on OpenRouter (not a Claude model)
```

An ask, step by step:

1. `api` checks the bearer token and spends one of the token's 50 daily asks in a single statement. A refused request never reaches the model.
2. `agent.ask` sends a fixed system prompt (rules, the reply format, the Covered companies), the three tool definitions and the question. The prefix is cached automatically.
3. Each `tool_use` runs a function in `tools`, which reads through `Sources`. Results go back as `search_result` blocks with one text block per line, and each one is registered in the run's `Evidence` under its `source` key.
4. The final reply goes through `answer.build`, which turns lines into Claims and citations into Citations, and then `answer.check`. A failed check gets one retry; a second failure gives an Abstained Answer, except that a Declined Answer stays Declined and drops the facts it offered.
5. `ask` returns a `Run`: the Answer, usage, latency, tool calls, failed checks and the full text of every cited source. The eval runner writes it into a Record.

Half C adds two variations of step 2 and step 3, both behind the same `ask`. With History, the earlier turns go into the user message as plain text before the question (D18). In the Orchestrated system, the Lead's only tool is `delegate`; each call runs a Worker loop over the same three tools, and code hands the Lead the Worker's chosen Passages as `search_result` blocks taken from the Worker's Evidence (D19).

## 4. Modules and interfaces

One flat package, `src/filings_agent/`, as in the proposal, plus `evals/` and `tests/`. The interface column is everything a caller has to learn. The third column is what the module hides.

| Module | Interface | Hides | ACs |
| --- | --- | --- | --- |
| `financebench.py` | `questions()`, `documents()`, `pdf(doc_name) -> Path` | the pinned commit, downloads, sha256 checks against `corpus/financebench.lock`, the `data/` cache, zero-based evidence pages turned 1-based | 1, 6, 17 |
| `ingest.py` | `ingest(conn, doc_names, chunkers, embed) -> IngestReport` | pdfplumber lines with positions, Item headings (table-of-contents pages skipped, 10-Q parts, 8-K items), table line runs, both chunkers, embeddings, re-ingesting one Filing | 1, 2, 3 |
| `sources.py` | protocol `Sources` with `search(query, ticker=None, form_types=(), fiscal_year=None, k=5)`, `facts(ticker, concept, fiscal_year=None)` and `section(filing_id, name)`; `PostgresSources(conn, mode, chunker)`; `connect()` | SQL, full-text ranking over an OR query, exact cosine search, reciprocal rank fusion, filters, Section text assembly, fact selection | 2, 4, 28–30, 32 |
| `xbrl.py` | `SecClient(user_agent, transport=None)`, `build_snapshot(conn, client) -> date`, `select_facts(companyfacts, concept, fiscal_year) -> Facts` | the User-Agent, the rate limit, the disk cache, duplicate facts, the fiscal-year rule, concept suggestions | 28–31 |
| `quantities.py` | `parse(text) -> list[Quantity]`, `close(a, b, rel)`, `shown_as(quantity, value) -> bool` | currency, percent, ratio and count forms; scale words; negatives in parentheses; displayed precision; years, dates, Items, pages and form names left out | 9, 21 |
| `answer.py` | `Answer` and its parts; `build(reply_blocks, evidence) -> Answer`; `check(answer, evidence) -> list[str]`; the fixed texts | the reply format, citation-to-line mapping, quote verification, the number check, CALC arithmetic through stdlib `ast`, the period rule | 18–27 |
| `tools.py` | `TOOLS` (name, description, input model, `call(sources, input)`), `resolve_company(text)` | ticker, name and alias matching against `corpus/companies.csv`, not-covered results, result models | 5, 33, 34 |
| `agent.py` | `ask(question, *, history=(), llm, sources, settings=Settings()) -> Run` | the loop, model, effort and round limits, caching, `search_result` rendering, `Evidence`, the retry, refusals, usage; History rendering; with `settings.orchestrated`, the Lead, `delegate`, the Worker loops and the hand-over of sources | 18–27, 30, 52, 57 |
| `mcp_server.py` | `server(sources) -> FastMCP`; the `filings-mcp` command over stdio | FastMCP registration from `TOOLS` | 33–35 |
| `api.py` | `create_app(*, ask, tokens, sources, mcp) -> FastAPI`; protocol `TokenStore` with a PostgreSQL adapter | the bearer check, the daily counter, error shapes, the health query, mounting MCP with its session manager in the app lifespan, the History bounds | 33, 36–39, 53 |
| `cli.py` | `filings ingest`, `corpus list`, `search`, `snapshot build`, `ask`, `serve`, `token issue`, `token revoke` | argument parsing, environment | none |
| `evals/` | `run.py` (`--set`, `--system`, `--model`, `--limit`, later `--endpoint`), `systems.py` (Closed-book, Naive RAG), `grade.py`, `report.py` (`--check`) | split loading, Records, recall@5, judge calls, the bootstrap, report and README rendering, the Follow-up set, the ship rules of half C | 6–17, 42–48, 50, 51, 54, 56, 58 |
| `evals/embedder.py` | `pairs(conn, split) -> list[Pair]`, `train(pairs, seed) -> Path`, `export(path) -> Path` | synthetic questions per Passage, the Evidence-page exclusion, LoRA training, merging the adapter, ONNX export; its dependencies (torch, peft, sentence-transformers) live only in a `train` dependency group | 55, 56 |

Deletion test: without `tools.py`, company resolution, not-covered handling and result shapes would be written twice, once for the agent and once for MCP. Without the `Sources` protocol, every agent test would need PostgreSQL. Both earn their place. Every other module is concrete, with one implementation and no interface of its own.

## 5. Data model

PostgreSQL 17 with pgvector. Everything lives in schema `filings`, not `public`, so Supabase's Data API doesn't expose it. One idempotent `schema.sql`; no migration framework (decision D7).

```sql
create table filings.company (ticker text primary key, cik text not null unique, name text not null, aliases text[] not null);
create table filings.filing (
  id text primary key,                                   -- FinanceBench doc_name
  ticker text not null references filings.company,
  form_type text not null check (form_type in ('10-K', '10-Q', '8-K', 'EARNINGS')),
  fiscal_year int not null, period text not null,        -- fiscal_year: the company's own label (Ulta's FinanceBench 2023 is fiscal 2022); period: FinanceBench's label ('2022', '2023Q2'), kept to match questions
  accession_number text,                                 -- null when the source isn't on EDGAR
  source_url text not null, pdf_sha256 text not null, page_count int not null);
create table filings.page (
  filing_id text references filings.filing on delete cascade,
  number int,                                            -- 1-based PDF page index
  text text not null,                                    -- extracted lines joined by '\n'
  primary key (filing_id, number));
create table filings.section (
  filing_id text references filings.filing on delete cascade,
  name text,                                             -- 'Item 7', 'Part II Item 1A', 'Item 2.02'
  title text not null,
  start_page int not null, start_line int not null, end_page int not null, end_line int not null,
  primary key (filing_id, name));
create table filings.passage (
  id bigint generated always as identity primary key,
  filing_id text not null references filings.filing on delete cascade,
  chunker text not null check (chunker in ('section', 'fixed')),
  page int not null, first_line int not null, last_line int not null,
  section text, is_table boolean not null,
  text text not null,
  tsv tsvector generated always as (to_tsvector('english', text)) stored,
  embedding vector(384));                                -- null when embeddings are off
create index on filings.passage using gin (tsv);
create index on filings.passage (filing_id, chunker);
create table filings.xbrl_company (
  cik text primary key references filings.company (cik),
  fetched_at timestamptz not null,
  facts jsonb not null);                                 -- companyfacts as the SEC served it
-- Kept, not derived: a rebuild never touches these two.
create table filings.api_token (
  id bigint generated always as identity primary key, name text not null,
  sha256 text not null unique,                           -- the token itself is never stored
  created_at timestamptz not null default now(), revoked_at timestamptz);
create table filings.token_usage (
  token_id bigint references filings.api_token, day date,   -- UTC day
  asks int not null, primary key (token_id, day));
```

Rules the schema can't show:

- A Passage is a run of whole lines from one page's stored text. Its text is therefore verbatim on that page (AC-2), and a table's lines are never split across Passages (AC-3).
- A Passage's `source` key is `passage/{filing_id}/p{page}/l{first_line}-{last_line}`. Identity ids change on every rebuild; this key doesn't, so committed Records stay resolvable. A Section Page's `source` key is `section/{filing_id}/{name}/p{page}`, so Citations from `get_filing_section` stay resolvable too.
- Page numbers are 1-based PDF page indexes everywhere. FinanceBench's zero-based `evidence_page_num` is converted once, in `financebench.py`.
- The snapshot's as-of date is its earliest `fetched_at`. A fact's fiscal year is the `fy` of its earliest-filed instance, because companyfacts' `fy` belongs to the filing and comparative values carry later years. Facts with the same concept, unit, period and value collapse to their earliest filing; a restated value from a later filing stays as its own fact. `get_financial_facts` returns each value with its Filing, and the system prompt states the rule: the value of the Filing the question names, otherwise the most recent Filing's (AC-28).
- `corpus/companies.csv` (FinanceBench name, ticker, CIK, aliases; 32 rows checked by hand) and `corpus/financebench.lock` (the commit and the sha256 of every downloaded file) are committed. Neither holds FinanceBench content.

Whether this fits the free Supabase tier (500 MB) is an open question in the spec. A rough estimate for the shipped configuration: page text about 35 MB, section-aware Passages with `tsv` and the GIN index about 100 MB, embeddings about 40 MB, the XBRL snapshot about 30 to 60 MB after compression, so roughly 200 to 250 MB. S2 and S6 measure it with `pg_total_relation_size`. Fixed-size Passages serve only the eval and stay local.

## 6. Contracts

### 6.1 Reply format, from the model to code

The system prompt asks for one item per line, and `answer.build` parses them:

```text
OUTCOME: answered | abstained | declined
ANSWER: <the direct answer in one sentence>                         answered: exactly one, cited
CLAIM: <one supporting fact>                                        any number, each cited
CALC: <label> = <arithmetic on the numbers shown> = <result>        one per computed number
CATEGORY: advice | forecast | outside_filings | uncovered_company   declined: exactly one
REASON: <why>                                                       abstained: exactly one
```

The API splits the reply into text blocks at citation boundaries. `build` joins the blocks back into lines and gives each line the citations of every block it overlaps, as the citations docs recommend. Any other line is ignored. A reply without a valid OUTCOME line fails the `unparseable` check. The baselines use the same format without the citation rules, since they have no Evidence.

### 6.2 Answer

```text
Answer
  outcome           answered | abstained | declined
  claims            [Claim]         answered: at least one, exactly one marked direct; declined: cited facts on offer, may be empty
  calculations      [Calculation]   expression, result, inputs
  reason            text or null    required unless answered; for a decline, the fixed text of its category
  decline_category  advice | forecast | outside_filings | uncovered_company | null
  xbrl_as_of        date or null    set by code whenever an XBRL fact is cited (AC-30)
  note              "Not investment advice."   on every Answer
Claim       text, direct (bool), citations: [Citation], at least one
Citation    kind "quote":      source, filing_id, company, form_type, fiscal_year, section or null, page, quote
            kind "xbrl_fact":  source, ticker, concept, label, period_start or null, period_end, unit,
                               value (decimal string), accession_number, form, filed
```

`quote` is the citation's `cited_text`, verified against Evidence; a `quote` Citation may come from a Passage or a Section Page. Failed checks belong to the Run, not to the Answer.

### 6.3 Tools

One input model per tool feeds both the Anthropic tool definition and the MCP input schema, so AC-33's "same input schemas" holds by construction. All three tools only read the derived tables (AC-34).

| Tool | Input | What the agent's model receives | What MCP clients receive |
| --- | --- | --- | --- |
| `search_filings` | `company` (ticker or name), `query`, optional `form_types` and `fiscal_year`, `limit` (default 5, at most 10) | one `search_result` per Passage, with its source key, a title like `Boeing · 10-K FY2022 · Item 3 · page 23` and one text block per line; or plain text saying the company isn't covered, with the Covered list | `{passages: [...]}` or `{not_covered, covered}` |
| `get_financial_facts` | `company`, `concept` (a us-gaap name), optional `fiscal_year` | one `search_result` per fact, latest period first, with lines for the value, the period and the filing, and the snapshot's as-of date; or plain text with concept suggestions | `{as_of, facts: [...], suggestions: [...]}` |
| `get_filing_section` | `filing_id`, `section` (`Item 1A`, `1A` or `Risk Factors`) | one `search_result` per page of the Section, one text block per line; or plain text listing the Filing's Sections | `{filing_id, section, title, start_page, end_page, text}` or `{not_found, available}` |

### 6.4 HTTP

| Route | Auth | Success | Failure |
| --- | --- | --- | --- |
| `POST /ask` with `{"question": "..."}`, 1 to 1,000 characters, and optional `"history": [{"question": "...", "answer": "..."}]`, at most 5 turns and 8,000 characters in all (a 422 otherwise, before any model call) | bearer token, counted | 200 with the Answer | 401 `{"error": "unauthorized"}` for a missing, unknown or revoked token; 429 `{"error": "rate_limited", "reset_at": "<next 00:00 UTC>"}` with `Retry-After`; 422 for a bad body; 503 when the database is down. A 401 or 429 never calls the model |
| `GET /health` | none | 200 `{"status": "ok"}` when `select 1` succeeds | 503 `{"status": "unhealthy"}` |
| `/mcp`, Streamable HTTP | bearer token, not counted | MCP | 401 |

### 6.5 Eval Record

One JSON line per question, written as soon as the question finishes, as the coding-agent runner does:

```text
eval_run_id, set, question_id, question, question_type, gold_answer, system, model, effort,
answer (the Answer), reply_text, cited_sources {source: full text}, failed_checks [...],
grade {correct, method: numeric | judge | refusal, detail}, judge {model, verdict, rationale} or null,
retrieved [5 source keys from one search on the raw question] or null, recalled or null,
usage {requests, input, output, cache_read, cache_write}, cost_usd, latency_s,
history [{question, answer}] or null, usage_by_agent {lead, workers: [...]} or null,
code_version, prompt_sha256, created_at
```

`cited_sources` is what lets the report rerun `answer.check` and re-verify every quote without the database (AC-14, AC-19).

## 7. Tests and seams

### The seam

There is one behavioural seam: `ask(question, *, llm, sources, settings) -> Run`. The API, the CLI and the eval runner cross it, and the tests cross it too, with different adapters plugged in:

| Spec test kind | `llm` | `sources` | What it proves |
| --- | --- | --- | --- |
| unit | a scripted client that returns real SDK `Message` objects (built with `Message.model_validate`) in order and records each request | `InMemorySources` in `tests/fakes.py` | the loop, tool calls, rendering, Evidence, building, checks, the retry, declines, "latest", usage |
| integration | the scripted client | `PostgresSources` on a throwaway database | SQL, filters, Sections, facts |
| eval | the Anthropic client | `PostgresSources` | accuracy, recall@5, Outcomes, cost, latency |

Each dependency has two adapters, so the seam is real rather than hypothetical. Internals such as the reply parser, the rendering and the order of checks can change without touching the agent tests.

Three edge seams exist only because an AC asks for a unit test that `ask()` can't reach:

- `xbrl.SecClient(transport=...)`: `httpx.MockTransport` plays the SEC (AC-31), with an injected clock for the rate assertion. httpx is already a direct dependency for the judge (S8), and the MCP SDK and FastAPI's test client use it too.
- `api.create_app(tokens=..., ask=...)`: an in-memory `TokenStore` and an `ask` that fails on any call (AC-37, AC-38).
- Pure functions tested with a table of cases where the AC says so: `quantities` (AC-9), `answer.check` (AC-21), the chunker on a synthetic page given as lines and table boxes in JSON so that no FinanceBench page is committed (AC-3), recall on boundary pages (AC-6), the bootstrap and flip counts (AC-15), the tier rule (AC-43) and the CI gate (AC-46).

Expected values come from the spec's examples, FinanceBench gold answers or hand computation, never from the code under test.

### Tests to copy

This repository has no tests yet. The closest examples are in the sibling repositories:

- `cli-coding-agent/tests/test_agent.py`. `completion()` (lines 15–34) builds responses in the SDK's own type. `fake_api()` (lines 37–51) answers from a script and keeps a copy of every request. `test_read_then_answer` (lines 64–79) drives the top-level `run_agent` and asserts the answer, the history and the second request. Tests of `ask()` take this shape, with the client passed in rather than monkeypatched.
- `tradedss`, `tests/reference/conftest.py` (lines 1–6 and 193–210). Database tests skip with a reason when no database is configured and fail when `SWING_REQUIRE_DATABASE=1`; each runs on a database created from `template0` and dropped `WITH (FORCE)`. Here the marker is `integration` and CI sets `FILINGS_REQUIRE_DATABASE=1`.
- `tradedss`, `tests/reference/test_production_api.py` (module docstring). The app runs in process against fakes written from the external service's documented behaviour. The API tests and the fake SEC follow it.

### Layers

| Layer | When it runs | ACs |
| --- | --- | --- |
| unit | every push, offline. CI runs this job inside a fresh network namespace (`sudo unshare -n`), which is the literal AC-47 condition | 3, 5–13, 15, 18–23, 28–31, 34, 37, 38, 43–46, 52, 53, 55, 57, and the logic of 24, 26, 54 and 58 |
| integration | every push, against a PostgreSQL service container | 1, 2, 4, 28, 32, 33, 36, 39, 49 |
| eval | on demand; reports come from committed Records | 16, 19, 23, 25, 27, 42–44, 48, 51, 54, 56, 58 |
| CI | every pull request | 14, 17, 24, 26, 46, 47, 50 |
| deploy | after each deployment | 35, 40, 41 |

## 8. Decisions and alternatives

**D1. How the agent reaches the tools.** (ADR 0006) Chosen: in-process calls into `tools.py`, with the MCP server as a second adapter over the same `TOOLS`. Rejected: (a) the agent as an MCP client over an in-memory or stdio transport, which matches the proposal's wording but adds async plumbing and a hop per call, and its results must still be turned back into `search_result` blocks; (b) the API's MCP connector, which needs a public URL even in CI and returns MCP result blocks, not `search_result`, so no built-in Citations.

**D2. How the Answer is assembled.** (ADR 0003) Chosen: the cited line format of section 6.1, parsed in code. Rejected: (a) structured outputs, which return a 400 with citations; (b) a second call that extracts JSON from the cited reply, which doubles the calls and loses the mapping from cited span to Claim; (c) a `submit_answer` tool carrying Passage ids, which makes Citations model-reported, so a fabricated Citation is detected rather than impossible.

**D3. Citation granularity.** Chosen: one text block per PDF line. Rejected: (a) one block per Passage, so every quote is a whole Passage of about 400 tokens and citation precision (AC-48) has less to judge; (b) one block per sentence, which is unreliable on PDF text and meaningless for tables.

**D4. Vector index.** Chosen: none; an exact cosine scan after filters over roughly 25,000 rows. Rejected: (a) HNSW, which is approximate, needs `hnsw.iterative_scan` to stay correct under selective company filters, and costs space on a 500 MB tier; (b) IVFFlat, which needs list tuning and has the same filter problem. Add HNSW when search p95 passes 100 ms.

**D5. Keyword query.** Chosen: an OR of the question's lexemes (`plainto_tsquery` with `&` replaced by `|`), ranked by `ts_rank_cd`. Rejected: (a) `plainto_tsquery` or `websearch_to_tsquery` as they are, which AND every word, so long questions match nothing; (b) a BM25 extension, which must be available on Supabase and which the proposal already chose to do without, since fusion uses only rank order.

**D6. Where the XBRL snapshot lives.** Chosen: each company's companyfacts JSON as one `jsonb` row, with selection in pure Python (`select_facts`). Rejected: (a) a normalized fact table, which allows SQL filters but means hundreds of thousands of rows and an ETL step; (b) gzipped JSON files in the image or the repository, which add tens of megabytes and a second home for data.

**D7. Schema changes.** Chosen: one idempotent `schema.sql`; derived tables are rebuilt; the token tables only get additive changes. Rejected: (a) numbered migrations with checksums, as in tradedss, which pay off when data can't be rebuilt, and here only two small tables can't; (b) Alembic with an ORM, a framework for two tables.

**D8. Test seam.** Chosen: `ask()` with a scripted client and `InMemorySources`. Rejected: (a) agent tests on a real database, which need Docker for every unit run and break AC-47; (b) mocks of internal functions, which couple tests to the implementation, so every refactor breaks them.

**D9. Who decides a decline.** (ADR 0007) Chosen: the model states the Outcome and the category in the same loop; code owns the fixed texts, the category list and the uncovered-company signal (the tool's not-covered result and the Covered list in the system prompt). Rejected: (a) a classifier call before the loop, which adds a call's latency and cost and still needs the loop to offer cited facts; (b) keyword rules, which break on wording such as "should Boeing have disclosed".

**D10. The agent loop.** (see also ADR 0004) Chosen: a hand-written loop, as in the coding agent. Rejected: (a) the SDK's Tool Runner (beta), less code, but Evidence, the append-only retry and per-call records fit badly into its per-turn hooks; (b) Managed Agents, a hosted loop billed per session, while the proposal fixes the SDK loop.

**D11. No network in unit tests.** Chosen: CI runs the unit job under `sudo unshare -n`. Rejected: (a) `pytest-socket`, a new dependency that only blocks sockets in process; (b) `docker run --network none`, which needs an image with the dependencies installed.

**D12. Tokens and the daily cap.** Chosen: `api_token` stores only sha256 hashes, and `token_usage` counts asks per UTC day in one atomic upsert that refuses the 51st ask. Rejected: (a) tokens in an environment variable and an in-memory counter, which resets on every restart and every scale from zero; (b) Azure API Management, which costs money and setup for one route.

**D13. Single-call baselines.** Chosen: synchronous calls. Rejected: Message Batches at half price; at these volumes the saving is a few dollars at most, against submit-and-poll code. Revisit when a single run costs more than $10.

**D14. Settings for the tier benchmark.** (ADR 0008) Chosen: the same effort (`medium`) and adaptive thinking on all three tiers, recorded in every Record. Rejected: (a) each tier's default effort, which mixes the tier's effect with the effort's; (b) an effort sweep per tier, about three times the cost.

**D15. Connecting to the hosted database.** Chosen: Supabase's session pooler, which works over IPv4 and keeps prepared statements working, with a small psycopg pool. Rejected: (a) the transaction pooler, which needs `prepare_threshold=None` because psycopg prepares repeated queries on its own; (b) a direct connection, which is IPv6 unless the paid IPv4 add-on is on (verify from Azure in S17).

**D16. Model refusals.** Chosen: `stop_reason` `refusal` becomes an Abstained Answer with a reason, and no server-side fallback is set, so each tier's numbers stay its own. Rejected: `fallbacks: "default"` on Sonnet and Opus, which means fewer refusals but answers that may come from another model; Haiku 5.5 has no server-side fallback anyway.

**D17. What numeric grading reads.** Chosen: the ANSWER line, which every system, the baselines included, is asked to write. Rejected: (a) any quantity anywhere in the reply, which is lenient and can match an input instead of the result; (b) the judge for numbers too, which the spec rules out.

**D18. How follow-up questions work.** (ADR 0009) Chosen: stateless History. The caller sends earlier questions and answers with the new question; `ask` puts them into the user message as plain text, labelled as context and not Evidence, and each ask is a new Run that retrieves its own Evidence. A figure carried over from History without being retrieved again fails the number check, so the grounding guarantee holds across turns. Rejected: (a) a server-side `conversation` table with the full message history sent again, which the API allows because citations in assistant turns may be sent back, but which stores user data, needs a retention policy and stretches Evidence across Runs, so AC-19 would change meaning; (b) query rewriting by a separate model call before the loop, which adds a call and is the classifier ADR 0007 already rejected. MCP clients need nothing: they hold the conversation themselves.

**D19. How the Orchestrated system passes evidence between agents.** (ADR 0010) Chosen: a Worker ends with `SOURCE: <source key>` lines; code looks the keys up in the Worker's Evidence and gives the Lead those texts as `search_result` blocks in the `delegate` tool result. The Lead cites them, and `answer.build` and `answer.check` run unchanged. Rejected: (a) the Worker's reply text as the tool result, which lets model-written numbers reach the Lead and breaks "never derive a number from model output"; (b) the Worker's cited blocks passed on as they are, which the API rejects with a 400 because a `text` block with citations may not appear in user content; (c) `delegate` as a fourth tool in `tools.TOOLS`, which would change the MCP tool list and break AC-33 and AC-34. Workers run on Haiku 5.5 at effort `medium`; the Lead runs on the shipped tier.

**D20. What gets fine-tuned.** (ADR 0011) Chosen: a LoRA adapter on `BAAI/bge-small-en-v1.5` (rank 8, multiple-negatives ranking loss, fixed seed), trained on questions that Haiku 5.5 writes for section-aware Passages, with every Passage on an Evidence page of the 150 questions left out so that neither split's decision is contaminated. The adapter is merged, exported to ONNX and loaded through fastembed as a custom model, so the service gains no dependency; training dependencies live in a `train` dependency group. Rejected: (a) fine-tuning a Claude model, which isn't offered for the 5.5 tier (the only Claude fine-tuning was Claude 3 Haiku on Bedrock, now retired); (b) LoRA on an open-weight answering model, which loses built-in Citations (ADR 0003) and Goal 5's Claude model, and trains on CC BY-NC material; (c) training on the Tuning questions themselves, 50 questions, too few to train on and the split the decision is taken on.

## 9. Risks

| Risk | Early signal | Mitigation |
| --- | --- | --- |
| AC-1's counts (84 Filings, 32 companies) don't match the dataset | `filings corpus list` in S2 | stop and fix the spec, not the code |
| pdfplumber misses tables drawn with whitespace in SEC PDFs, so AC-3 fails on real pages | prototype P1 | choose the table strategy from P1; fall back to runs of numeric lines |
| Ingest is slow (around 10,000 pages) | ingest time in S2 | cache page extraction by PDF sha256; CI restores a cached dump of the Smoke Filings |
| Our pages don't line up with FinanceBench's page numbers or PDF versions | P1, then S3: compare our page with `evidence_text_full_page` | check every Tuning evidence page; fix any offset once, in `financebench.py` |
| Haiku 5.5 doesn't keep to the reply format or cites the wrong lines | prototype P2 | an example in the system prompt; the retry; lenient parsing of extra lines |
| Runs can't be made deterministic (`temperature` returns a 400) | the same question flips between runs | the gate checks only deterministic properties, as the spec says; report flip counts; never relax a check to stop a flaky run |
| Goal 3 is enforced by the same check that reports it, so the reported count is zero by construction | report | report what the check caught and what the retry rescued; S19's hand audit of 40 pairs and the citation judge give independent evidence |
| Supabase free tier: 500 MB, pauses after a week idle, Data API exposes `public` | size query; keepalive failures | only the shipped chunker goes to the hosted database; daily `/health`; schema `filings`, RLS on, a least-privilege role |
| GitHub stops scheduled workflows in a public repository after 60 days without activity | keepalive history | say so in the README; re-enable when needed |
| Cold start on Azure Container Apps with scale to zero and an embedding model | first-request latency | if keyword-only search ships, no model loads; latency targets exclude hosting anyway |
| Cost overruns | `cost_usd` in Records | prepaid credits with auto-reload off; price every full run on 10 questions first; develop on Haiku 5.5; the tier benchmark is estimated at tens of dollars |
| The SEC throttles the snapshot build | 403 or 429 responses | User-Agent with name and email from the environment, at most 8 requests a second, disk cache, one build per snapshot |
| FinanceBench licence | CI | no FinanceBench file in git; `evals/records/NOTICE.md` carries CC BY-NC 4.0 and the paper citation |
| Prompt injection through filing text | none | structural, as the spec says: read-only tools, Filing text only inside `search_result` blocks |
| Long Sections, such as a 30-page Item 7, cost tokens and seconds | S11 measurements | measure first; cap pages per call with a continuation hint only if p95 needs it |
| XBRL concept names differ between companies | S10, Scenario 1 | concept suggestions from labels; Passages remain a fallback |
| Python 3.14 wheels missing for onnxruntime or psycopg | probe in S1 | fall back to Python 3.13 |
| Time runs out | slice burn-down | the cut line after S9 |
| History carries a figure the caller made up | AC-52's unit case | History is never Evidence, so the number check fails any figure that isn't retrieved again; the caller controls History as much as the question, so it adds no new trust |
| The Orchestrated system multiplies tokens and latency | `usage_by_agent` and p95 in S23 | the ship rule includes AC-43's p95 bound; run 10 Tuning questions first and price the full run |
| Synthetic training questions are too easy, so the adapter learns little | S22 recall rows | report it; the adapter ships only by AC-56, so a weak one costs nothing but the run |

## 10. Migration and rollback

The project is new, so "migration" means moving between versions of derived data, code and configuration.

| What changes | Roll out | Roll back |
| --- | --- | --- |
| Corpus, chunker or search mode | build locally, verify AC-1, AC-2 and recall, `pg_dump` the derived tables, restore into Supabase | keep the previous dump and restore it, a matter of minutes. Chunker and mode are settings, and both chunkers coexist locally |
| Derived table schema | edit `schema.sql`, rebuild | rebuild from the previous commit |
| Token tables | additive `alter table ... add column if not exists` only | old code ignores new columns; nothing destructive ever runs |
| XBRL snapshot | a new build with a new as-of date; the previous dump is kept | restore the previous dump |
| Service image | a new Azure Container Apps revision from a GHCR tag | reactivate the previous revision and send it all traffic |
| Shipped tier or effort | environment variables on a new revision | the previous revision |
| Eval Records and report | committed Records are only added; a rerun replaces its file in one commit | `git revert`; `report --check` regenerates |
| A leaked token | `filings token revoke <id>` sets `revoked_at` | issue a new token |

## 11. Prototypes (waiting for approval)

Both follow the prototype skill's general rules: throwaway code on its own branch, one command to run, no persistence, and the verdict written on the slice's issue. Neither fits the skill's two branches (a logic demo or UI variants), because both ask whether a technique works on real inputs.

- **P1. PDF fidelity, before S2 and S4.** Question: does pdfplumber's line extraction keep tables as whole runs of lines, and does it number pages the way FinanceBench does? A script over three PDFs (a 10-K, a 10-Q and an earnings release) and the Tuning evidence pages prints the tables each strategy detects, the Passages that result, and how similar our page is to FinanceBench's `evidence_text_full_page`. No API cost. It decides S4's table strategy and S2's page basis.
- **P2. The reply format on Haiku 5.5, before S7.** Question: given line-level `search_result` blocks, does Haiku 5.5 keep to the OUTCOME, ANSWER, CLAIM and CALC lines and put citations on the right lines? It also shows the exact `cited_text` for a span of several blocks, and the tokens and seconds per call. Five Tuning questions with hand-made search results; the script prints the raw content blocks and the parsed lines. Cost under $0.05. It confirms D2 and D3 or switches D3 to one block per paragraph.

## 12. Implementation

### 12.1 Step 0, before any slice

There is no code, so nothing needs refactoring up front. The refactors the plan does need come first in the slice that needs them, as changes with no behaviour change and the existing tests green: S5 (search takes a mode), S7 (S3's search moves behind `Sources`; `InMemorySources` is added), S10 and S11 (`Sources` grows), S14 (MCP is an adapter over `TOOLS`, with no tool change).

Repository prerequisites, for the maintainer:

1. Done Dec 9, 2026: `GLOSSARY.md` defines the spec's capitalized terms.
2. Done Dec 9, 2026: `CLAUDE.md` holds the project rules: test first, with expected values from the spec, gold answers or hand computation; unit tests never touch the network; never derive or complete a number from model output; never commit a FinanceBench file; never tune on the Held-out split or the Unanswerable set; secrets only in the environment.
3. Buy prepaid Anthropic credits with auto-reload off and a small OpenRouter credit. Put `SEC_USER_AGENT` (name and email) in the shell environment only.
4. Create the milestones (half A, half B, LangGraph) and one issue per slice. `/setup-matt-pocock-skills` and then `/to-tickets` do this from this file.

### 12.2 Slices

#### S1. Eval tracer: Closed-book on the Tuning split

Half A · size L · needs Step 0 · closes AC-7, AC-8, AC-9, AC-10, AC-13, AC-17, AC-47

- **Delivers:** `uv run evals/run.py --system closed-book --limit 5` writes one Record per question and a report with accuracy. It is the first use of the Claude API, cost accounting and CI.
- **Builds:** `pyproject.toml` (uv, Python 3.14, ruff, pytest markers), `.gitignore` with `data/`, `financebench.py` with `corpus/financebench.lock`, `evals/sets/split.json` (generated once by a seeded, stratified script, then committed as the source of truth; it also holds each question's `grading` label, `numeric` or `text`, proposed by a script that counts the Gold answer's quantities and confirmed by the maintainer, which is a human task), `quantities.py` and numeric grading (the gold value's scale comes from hints such as "in USD millions"; the answer's value comes from its ANSWER line), the `Answer` model, `systems.closed_book`, the Record writer, report v0, `evals/records/NOTICE.md`, and the CI unit job under `unshare -n`.
- **Tests:** unit: split sizes, strata and no overlap (AC-7); an Eval run that names no set uses Tuning (AC-8); the numeric grading table, including both spec examples, and every question has a `grading` label (AC-9); Abstained or Declined on a Held-out question is graded wrong and counted as a Wrongful refusal (AC-10); Record schema (AC-13); `git ls-files` holds no PDF or FinanceBench file and NOTICE carries both strings (AC-17); the CI job itself (AC-47).
- **First:** check that uv resolves pdfplumber, psycopg, fastembed, mcp and fastapi on Python 3.14.
- **Done when:** CI is green, and a 5-question Eval run on Haiku 5.5 writes Records, their cost and a report.
- **Split point:** if the session runs long, land the loader, split, Records and CI first, and grading next.
- **Not here:** PostgreSQL; the judge (text answers show "not graded" until S8).

#### S2. Corpus ingest: pages and fixed-size Passages

Half A · size M · needs S1 (P1 recommended) · closes AC-1, AC-2

- **Delivers:** `filings ingest` loads the 84 Filings, and `filings corpus list` lists them.
- **Builds:** `docker-compose.yml` with `pgvector/pgvector:pg17`, `schema.sql` (company, filing, page, passage, with the generated `tsv` column and its GIN index), `corpus/companies.csv`, `ingest.py` (pdfplumber lines with positions into `page`; a page-bound fixed-size chunker making line runs), the integration-test harness (throwaway database, `FILINGS_REQUIRE_DATABASE`), and the CI integration job.
- **Tests:** integration: exactly the 84 Filings the 150 questions reference, from 32 companies (AC-1); a seeded sample of 50 Passages found verbatim in a fresh `extract_text()` of their page (AC-2).
- **Done when:** a full local ingest has run, with its size and duration written on the issue as input for D4 and the free-tier question.
- **Not here:** Sections, tables, embeddings.

#### S3. Keyword search, filters, coverage and recall@5

Half A · size M · needs S2 · closes AC-4, AC-5, AC-6

- **Delivers:** `filings search "<query>" --company ... --form ... --year ...`, and recall@5 per system in Records and the report.
- **Builds:** keyword search (D5), filters through `filing`, `tools.resolve_company` with the not-covered result, recall@5 (one unfiltered search on the raw question; FinanceBench page plus one), `retrieved` and `recalled` in Records, keyword recall on Tuning.
- **Tests:** integration: every result matches every filter (AC-4). Unit: an uncovered company returns no Passages and the not-covered message (AC-5); recall on Passages at boundary pages (AC-6).
- **Done when:** keyword recall@5 on Tuning is in the report.

#### S4. Section-aware Passages with whole tables

Half A · size M · needs S3 and the P1 verdict · closes AC-3 and the chunking part of AC-16

- **Delivers:** `chunker=section` Passages that name their Section, the `section` table, and recall@5 for section-aware against fixed-size Passages.
- **Builds:** Item heading detection (table-of-contents pages skipped, 10-Q parts, 8-K items), table line runs from pdfplumber's table boxes using P1's strategy, the section-aware chunker (about 400 tokens, paragraph boundaries, tables whole even when longer), and `section` rows with line-level bounds.
- **Tests:** unit: a synthetic page (lines and a table box in JSON) gives one Passage holding the whole table (AC-3); a heading-detection table that includes a table-of-contents page. Integration: the Sections of one 10-K and one 10-Q.
- **Done when:** recall@5 for both chunkers, keyword mode, on Tuning is in the report.

#### S5. Dense search and the Naive RAG baselines

Half A · size M · needs S3 · closes AC-15 and the baselines part of AC-16

- **Delivers:** the Naive RAG and the Naive RAG with an oracle company and fiscal-year filter systems, with Records, and paired comparisons in the report.
- **First:** search takes a `mode` argument, with only `keyword` so far and the tests green.
- **Builds:** `BAAI/bge-small-en-v1.5` embeddings (384 dimensions) through fastembed at ingest; the dense mode (exact cosine after filters); `systems.naive_rag` (fixed-size Passages, dense, the top 5 pasted into the prompt as plain text, one call, the ANSWER line); the filtered variant, with company and fiscal year taken from the gold document's metadata and labelled as an oracle in Records and the report; the paired bootstrap (10,000 resamples, fixed seed) and the flip counts.
- **Tests:** unit: the interval, the flips and "a gain only when the interval excludes zero" on synthetic Records with hand-computed values (AC-15).
- **Done when:** the Tuning report compares Closed-book with both Naive RAG variants, with intervals.

#### S6. Hybrid search and the search-mode decision

Half A · size S · needs S4, S5 · closes the search part of AC-16, with its decision record

- **Delivers:** `mode=hybrid`; the recall@5 grid of keyword, dense and hybrid against section-aware and fixed-size; a decision record in `docs/adr/`.
- **Builds:** one SQL statement fusing the keyword top 50 and the dense top 50 by reciprocal rank fusion (k = 60); the grid in the report; the decision by the agreed rule (embeddings stay only if hybrid beats keyword-only), taken on Tuning, with Held-out numbers reported in S9.
- **Tests:** integration: on a tiny fixture corpus, hybrid returns the order of hand-computed fusion ranks.
- **Done when:** a decision record in `docs/adr/` states the shipped mode and chunker with their numbers, and the database size of that configuration is written on the issue. If keyword-only wins, embeddings leave the hosted path.

#### S7. Full system v1: the agent, `search_filings` and built-in Citations

Half A · size L · needs S3 and the P2 verdict · closes AC-18, AC-20 and the unit part of AC-19

- **Delivers:** `filings ask "<question>"` prints a cited Answer, and the eval runner gains `--system full`.
- **First:** S3's search moves behind `Sources` as `PostgresSources`, with S3's tests green; `tests/fakes.py` gets `InMemorySources` and the scripted client.
- **Builds:** `tools.TOOLS` with `search_filings`; `agent.ask` (the loop; settings for model, effort, maximum tool rounds and `max_tokens`; automatic prompt caching; an append-only conversation); `search_result` rendering (line blocks, source keys, titles); `Evidence`; `answer.build` (lines into Claims, citations into Citations, each quote checked against Evidence); refusals and the round limit become Abstained; usage and cited source texts go into Records. The agent runs on whatever mode S6 picks, by setting.
- **Tests:** unit, through `ask()`: a scripted cited reply gives a well-formed Answer (AC-18); a Citation of a source not returned in this run is rejected (AC-19); an answered reply without Citations becomes Abstained, and a pure decline without Citations stays Declined (AC-20); the round limit; a refusal.
- **Done when:** five Tuning questions on Haiku 5.5 give cited Records.
- **Split point:** stop after the unit-tested `ask()` and wire `--system full` in the next session.

#### S8. The text-answer judge and its calibration

Half A · size M · needs S1 (draw the hand-graded answers after S5 and S7) · closes AC-11, AC-12

- **Delivers:** judge verdicts in Records, the agreement rate in the report, and text accuracy shown only at 90% agreement or more.
- **Builds:** the judge in `evals/grade.py` over OpenRouter with httpx (model pinned in configuration, not a Claude model, and named in a decision record in `docs/adr/`), a rubric built on FinanceBench's gold answer and justification and written on Tuning answers outside the 40, and `evals/calibration/hand_graded.jsonl` with 40 Tuning answers graded by the maintainer, which is a human task.
- **Tests:** unit: the report withholds text accuracy at 89% agreement and shows it at 90%, and a withheld report labels its headline as Numeric questions only (AC-11); the configured judge isn't a Claude model (AC-12).
- **Done when:** the rubric is fixed, the judge grades the 40 answers once, agreement and Cohen's kappa are in the report, and text accuracy is shown or withheld as AC-11 says.

#### S9. The half A report and the README results table

Half A · size M · needs S6, S7, S8 · closes AC-14 and completes AC-16; measures Goals 1 and 2

- **Delivers:** Held-out Eval runs of Closed-book, both Naive RAG variants and the Full system on Haiku 5.5; the recall grid on Held-out; the README table; the CI `report --check` job.
- **Builds:** the report writes `evals/REPORT.md` and the README block between markers, deterministically: seeded bootstrap, sorted rows, fixed number formats.
- **Tests:** CI: regenerating from the committed Records gives the committed files byte for byte (AC-14).
- **Done when:** the README shows the table with intervals. This is the cut line: half A is resume-ready.

#### S10. The XBRL snapshot and `get_financial_facts`

Half B · size L · needs S7 · closes AC-28, AC-29, AC-30, AC-31

- **Delivers:** `filings snapshot build`; the agent gets the facts tool, and MCP gets it in S14; answers about the latest period name the snapshot's as-of date.
- **First:** `Sources` and `InMemorySources` gain `facts`.
- **Builds:** `xbrl.SecClient` (User-Agent from `SEC_USER_AGENT`, at most 8 requests a second, disk cache), `build_snapshot` (32 companyfacts files into `xbrl_company`), `select_facts` (duplicates, the fiscal-year rule, latest first, concept suggestions), fact rendering as `search_result` blocks, and `xbrl_as_of` set by code whenever a fact is cited.
- **Tests:** unit with a fake SEC built on `httpx.MockTransport`: the User-Agent has a name and an email, the rate stays under the limit, a cached response isn't fetched again (AC-31); the same facts twice with the network blocked (AC-29); latest period first and the as-of date on the Answer (AC-30); a restated fact returns both values, each with its Filing (AC-28). Integration: every Covered company is present, and every fact names its concept, period, unit, value and Filing (AC-28).
- **Done when:** Scenarios 1, 2 and 4 answer with fact Citations on Haiku 5.5.

#### S11. `get_filing_section`

Half B · size S · needs S4, S7 · closes AC-32

- **Delivers:** a whole Section by name.
- **First:** `Sources` and `InMemorySources` gain `section`.
- **Builds:** name matching (`Item 1A`, `1A`, `Risk Factors`, 10-Q parts), the text taken from `page` lines inside the Section's bounds, one `search_result` per page, and not-found with the Filing's Sections.
- **Tests:** integration: a known Section returns its full text and page range; an unknown one returns not-found (AC-32).
- **Done when:** Scenario 3 answers with quotes from Item 3, and the token cost of the longest Section is written on the issue.

#### S12. Answer checks and the one retry

Half B · size M · needs S7 (S10 for fact Citations) · closes AC-21, AC-22, AC-23 and the eval part of AC-19

- **Delivers:** no Unsupported number reaches an Answer, every computation shows its inputs, and every figure names its period end and Filing.
- **Builds:** `answer.check` with the number check (every line but OUTCOME and CATEGORY, against the full text of every cited source, matched at displayed precision, ignoring years, dates, Items, pages and form names), CALC evaluation (stdlib `ast`, the four operations only, inputs supported by cited sources), and the period rule (a line with a figure carries a date and a Citation); the retry in `ask()`, which keeps the assistant reply and sends the error as plain user text with no citations; Abstained with the failed check after a second failure (a Declined Answer stays Declined, without its offered facts); "caught" and "rescued" counts in the report.
- **Tests:** unit: a table with the spec's four cases plus edge cases (AC-21); a scripted reply that fails, then the retry, then Abstained, and a Declined reply whose offered facts fail twice stays Declined without them (AC-22); the period rule (AC-23). Eval: every quote re-verified from Records (AC-19), and every figure's period end and Filing checked on Records (AC-23).
- **Done when:** a Tuning Eval run shows the caught and rescued counts.

#### S13. Declines and the Unanswerable set

Half B · size M · needs S12, and the Unanswerable set and the Unanswerable dev set written and committed by the maintainer first · closes AC-25, AC-27, AC-44 and the logic of AC-24 and AC-26

- **Delivers:** Declined with a fixed text for advice, forecasts, sources outside the Filings and uncovered companies; Abstained for facts no Filing discloses.
- **Builds:** CATEGORY handling; the fixed texts (the decline for advice and forecasts; "reads Filings only"; "not covered, see the list of Covered companies in the README"); the Covered list in the system prompt, which also says that judgments grounded in the Filings are in scope; a README section listing the Covered companies; report rows per category.
- **Tests:** unit: the set has 5 of each category with the expected Outcomes, and the dev set has 2 of each and shares no question with it (AC-44); scripted declines carry the fixed text and keep their offered facts cited (logic of AC-24 and AC-26). Eval: the Unanswerable Eval run per category (AC-25, AC-27). Decline behaviour is developed on the dev set only.
- **Suggestion for the maintainer:** make one undisclosed-fact question in the Unanswerable set a "latest 10-K" text question (AC-30).
- **Done when:** the Unanswerable set's results are in the report, with any gap to 18 of 20 recorded.

#### S14. The MCP server over stdio

Half B · size S · needs S10, S11 · closes AC-34, the stdio half of AC-33 and the local half of AC-35

- **Delivers:** `filings-mcp` with the three tools, and the Claude Desktop setup in the README.
- **Builds:** FastMCP registration from `TOOLS` (Pydantic results become structured content), the entry point, and a README snippet that includes local database and ingest steps.
- **Tests:** unit: the exact tool list, and each tool's only dependency is the read-only `Sources` interface (AC-34). Integration: an MCP client over stdio lists the three tools with the expected input schemas (stdio half of AC-33).
- **Done when:** a manual check in Claude Desktop answers a sample question with cited Passages.

#### S15. The HTTP service: `/ask`, tokens, the daily cap, `/health` and `/mcp`

Half B · size L · needs S14 · closes AC-36, AC-37, AC-38, AC-39 and the HTTP half of AC-33

- **Delivers:** `filings serve`, `filings token issue` and `filings token revoke`.
- **Builds:** `create_app`; `TokenStore` with PostgreSQL and in-memory adapters; the bearer check on `/ask` and `/mcp`; the atomic daily upsert with a cap of 50; 429 with `reset_at` and `Retry-After`; `/health` running `select 1`; FastMCP's Streamable HTTP app mounted at `/mcp` with its session manager in the app lifespan; one JSON log line per ask (token id, Outcome, tokens, latency).
- **Tests:** unit: a missing, unknown or revoked token gives 401 and the fake `ask` is never called (AC-37); the 51st ask gives 429 with the reset time while another token still works (AC-38). Integration: a valid token gets the Answer (AC-36); `/health` gives 200 with the database and 503 without it (AC-39); an MCP client over HTTP sees the same three tools and input schemas (HTTP half of AC-33).
- **Split point:** mount `/mcp` in a session of its own if the lifespan wiring takes long.

#### S16. The Smoke set and the CI gate

Half B · size M · needs S13 · closes AC-45, AC-46 and the CI half of AC-24 and AC-26

- **Delivers:** every pull request runs the Smoke set on Haiku 5.5, fails only on deterministic checks, and gets an accuracy-trend comment.
- **First:** run each of the 5 CI-only decline questions 20 times on Haiku 5.5 and write the decline rate on the issue. If any rate is below 99%, the gate judges those questions by the majority of 3 runs.
- **Builds:** `evals/sets/smoke.jsonl` (15 Tuning questions, 5 per type, and 5 CI-only ones: 2 advice, 2 forecast, 1 uncovered company); the gate as a function over Records; the workflow (restore the cached dump of the Smoke Filings, rebuilt when ingest code or the lock changes; run; gate; post the accuracy comment with `gh`); repository secrets for Anthropic and OpenRouter; `filings ingest --smoke`, which loads only the Smoke set's Filings and becomes the README's local MCP path (the hosted path is the one-minute path, AC-35).
- **Tests:** unit: the set's composition, with no Held-out or Unanswerable question (AC-45); the gate on synthetic Records fails if and only if there is an Unsupported number, an invalid Citation, a schema failure or a missed decline, and never on accuracy (AC-46).
- **Done when:** a pull request shows the gate's result and the trend comment.

#### S17. Deploy on Azure Container Apps and Supabase

Half B · size L, mostly maintainer steps · needs S15, S16 · closes AC-40, AC-41 and the hosted half of AC-35

- **Delivers:** the public, token-gated service; the reviewer's Claude Code setup; the keepalive.
- **Builds:** a Dockerfile (uv, slim base, non-root user); the image on GHCR; the Supabase project (schema `filings`, RLS on, a least-privilege role, the session pooler URL); the corpus and snapshot restored from verified dumps; the Container Apps app (scale to zero, secrets); `.github/workflows/keepalive.yml` calling `/health` daily; the hosted Smoke run through `evals/run.py --endpoint`; the README's Claude Code command. The human-only provisioning steps fit a `/wizard` script.
- **Tests:** deploy: the hosted Smoke run passes the gate (AC-41); a scripted MCP client reaches `/mcp` with a token and gets a cited result (hosted half of AC-35); the last keepalive run is under 24 hours old (AC-40); a manual Claude Desktop check before each release.
- **Done when:** the README's hosted steps work from a clean machine.

#### S18. The tier benchmark and the shipped tier

Half B · size M · needs S9, S12, S13 (S17 to apply the choice) · closes AC-42, AC-43

- **Delivers:** Held-out and Unanswerable runs on Haiku, Sonnet and Opus 5.5; the rule's choice; a decision record in `docs/adr/`; the hosted model updated.
- **Builds:** the per-tier table (accuracy with a paired interval against the best tier, Wrongful refusals, Unsupported numbers, Unanswerable results per category, cost per answer, p50 and p95 latency) and the selection rule as a pure function, which returns "no tier qualifies" with the numbers when even the best tier fails a hard check, leaving the choice to the maintainer.
- **Tests:** unit: the rule on synthetic tier results, including the case where no cheaper tier qualifies and the case where no tier passes the hard checks (AC-43). Eval: the real runs (AC-42).
- **Done when:** the decision record has its numbers, and a new revision runs the chosen model.

#### S19. Citation precision

Half B · size S · needs S8, S12 (best run on S18's shipped tier) · closes AC-48

- **Delivers:** citation precision, published only when the judge agrees with hand checks at least 90% of the time.
- **Builds:** the judge over every Claim and Citation pair of the Answered Held-out answers, and 40 pairs checked by hand by the maintainer, which also audits the number check as independent evidence for Goal 3.
- **Tests:** unit: precision withheld below 90% agreement. Eval: the real run.

#### S20. The LangGraph example

LangGraph step · size M · needs S14, S16 · closes AC-49, AC-50, AC-51

- **Delivers:** `examples/langgraph_agent.py` answering the Smoke set through the unchanged MCP tools.
- **Builds:** langchain-mcp-adapters over stdio and a small tool-calling LangGraph agent on Haiku 5.5; Records in the same schema with `system=langgraph`, marked not gated; a report section; the citation-survival statement computed from the Records; a README section.
- **Tests:** integration: the adapters load exactly the three tools (AC-49). CI: its Records appear in the report and never fail the build (AC-50). Eval: the survival statement (AC-51).

#### S21. Follow-up questions with History

Half C · size M · needs S12, S15 · closes AC-52, AC-53, AC-54

- **Delivers:** `/ask` and the eval runner take History; follow-up accuracy beside standalone accuracy in the report.
- **Builds:** `history` on `ask` (rendered as plain text before the question, with a label saying it is context and not Evidence); the `/ask` body with its bounds, checked before the token is spent; `history` in Records; `evals/sets/follow_up.jsonl` (15 Tuning questions, 5 per type, each a context turn and an elliptical follow-up, with the original question id), drafted by Claude and confirmed by the maintainer, which is a human task; `evals/run.py --set follow-up`; a paired report row against the same questions asked standalone.
- **Tests:** unit, through `ask()`: History appears only as plain text in the request, no Citation points into it, and a scripted reply that repeats a figure from History without searching fails the number check (AC-52); 6 turns or 8,001 characters give 422 and the fake `ask` is never called, and an ask with History spends one ask (AC-53); the Follow-up set has 5 of each type and only Tuning question ids (AC-54). Eval: the paired row (AC-54).
- **Done when:** the report shows Follow-up accuracy beside standalone accuracy on Haiku 5.5.
- **Not here:** any server-side storage; MCP, which needs nothing.

#### S22. The Adapted embedder

Half C · size M · needs S6 · closes AC-55, AC-56

- **Delivers:** recall@5 rows for the Adapted embedder, dense and hybrid, on both splits, and a decision record.
- **First:** generate questions for 10 Passages and price the full run (estimate: about $2 on Haiku 5.5 for the Corpus).
- **Builds:** `evals/embedder.py` with `pairs` (one or two synthetic questions per section-aware Passage, leaving out every Passage on an Evidence page of the 150 questions), `train` (LoRA, rank 8, fixed seed) and `export` (merge, ONNX); the `train` dependency group; an `embed_model` setting that fastembed loads as a custom model; re-embedding into a second column or a local copy so both embedders coexist for the grid. Training pairs and weights stay in `data/` and are never committed.
- **Tests:** unit: on a fixture split and fixture Passages, no pair comes from an Evidence page and no pair holds a question or Gold answer text (AC-55). Eval: the grid rows and the ship decision on Tuning (AC-56).
- **Done when:** the decision record in `docs/adr/` states whether the adapter ships, with its numbers. If it ships, the hosted database is re-embedded from a verified dump, as section 10 says.

#### S23. The Orchestrated system

Half C · size L · needs S12, S13, S18 · closes AC-57, AC-58

- **Delivers:** `--system orchestrated` in the eval runner and the ship decision.
- **Builds:** `settings.orchestrated`; the Lead's system prompt and its one tool, `delegate(task)`, defined in `agent.py` and not in `tools.TOOLS`; the Worker loop, which reuses the existing loop with the three tools and ends with `SOURCE:` lines; the hand-over, which renders the named sources from the Worker's Evidence as `search_result` blocks and adds them to the Run's Evidence; parallel Workers when the Lead calls `delegate` several times in one turn; `usage_by_agent` and its cost in Records; the ship rule as a pure function.
- **Tests:** unit, through `ask()` with a scripted client serving the Lead and the Workers: the Lead's `delegate` result holds only `search_result` blocks whose text equals what the tools returned to that Worker, the Worker's reply text appears in no Lead request, and the MCP tool list is still the three tools (AC-57); the rule on synthetic results, including a gain whose interval touches zero and a gain that breaks the p95 bound (AC-58). Eval: Tuning runs of both systems on the shipped tier (AC-58).
- **Split point:** land `delegate`, the hand-over and their unit tests first; the eval runs and the rule next.
- **Done when:** the decision record in `docs/adr/` states whether orchestration ships, with its numbers, and the Held-out numbers are in the report as reported only.

### 12.3 Order and coverage

```text
Step 0 ─► S1 ─► S2 ─► S3 ─┬─► S4 ──────┬─► S6 ─┐
                          ├─► S5 ──────┘       ├─► S9   ── cut line, half A done
                          └─► S7 ──────────────┤
          S1 ─► S8 ────────────────────────────┘
S7 ─► S10;  S4 + S7 ─► S11;  S7 ─► S12 ─► S13 ─► S16;  S10 + S11 ─► S14 ─► S15;  S15 + S16 ─► S17
S9 + S12 + S13 ─► S18;  S8 + S12 ─► S19;  S14 + S16 ─► S20
half C:  S12 + S15 ─► S21;  S6 ─► S22;  S12 + S13 + S18 ─► S23
```

- The critical path of half A is S1, S2, S3, S4, S6, S9. S5, S7 and S8 can run beside it.
- In half B, S10 and S11 are independent; S12's fact Citations need S10.
- Every one of the 58 ACs is closed by at least one slice. AC-16, AC-19, AC-24, AC-26, AC-33 and AC-35 are split across two slices, as their cards say.
- Half C comes after S20 and never blocks halves A and B. S22 needs only S6, so it can start once half A is done; S21 needs S12 and S15; S23 needs S12, S13 and S18. Suggested order: S21, S22, S23.

## 13. ADR candidates

Each candidate passes all three tests: hard to reverse, surprising without context, and the result of a real trade-off. Written so far: candidate 1 as ADR 0003, 2 as ADR 0006, 4 as ADR 0007 and 5 as ADR 0008; candidate 3 waits on prototype P2.

1. **Answers are built in code from a cited line format.** Hard to reverse: the prompts, the parser, the checks and every committed Record depend on it. Surprising: there is no JSON-schema output. Trade-off: built-in Citations against structured outputs, which the API won't combine.
2. **The agent calls tools in process; MCP is a second adapter over the same tool table.** Hard to reverse: the loop, Evidence and the eval wiring would change. Surprising: the proposal says the agent reaches data only through the MCP server. Trade-off: one path for every client against simplicity and native `search_result` blocks.
3. **One citable text block per PDF line.** Hard to reverse: it changes the quotes in committed Records and what citation precision measures, and a rerun costs model and judge calls. Surprising: an unusual block size. Trade-off: tight quotes against more blocks per result.
4. **The model decides declines; code fixes the texts and the categories.** Hard to reverse: moving to a rule or a classifier adds a stage, new prompts and a new CI history. Surprising: a compliance-like requirement is left to the model. Trade-off: one call and nuance against determinism.
5. **The tier benchmark holds effort and thinking constant across tiers.** Hard to reverse: a rerun costs tens of dollars, and the shipped tier rests on it. Surprising: no tier runs at its default effort. Trade-off: a clean comparison of tiers against each tier at its own best setting.

Considered and dropped: the exact vector scan (an index is easy to add later), rebuilding instead of migrating (a migration runner is easy to add later), 1-based page numbers (no real alternative; it belongs in the glossary), and Records holding cited source text (AC-14 forces it).

## 14. Review questions, settled Dec 9, 2026

| # | Question | Decision |
| --- | --- | --- |
| 1 | The glossary doesn't exist. Terms that need a decision: Filing (only Corpus documents, or also the SEC filings an XBRL fact names?), Page (PDF index or the printed number?), Section for 10-Q and 8-K, "latest", Claim versus Calculation | written in Step 0, with `/grill-with-docs` |
| 2 | Is recall@5 one unfiltered search on the raw question for every system? That is this plan's reading of AC-6 | unfiltered |
| 3 | Does Naive RAG with a company and fiscal-year filter take its filters from the gold document, as an oracle? | oracle filters, labelled as such |
| 4 | Is the search-mode decision taken on Tuning, with Held-out only reported, so that nothing is tuned on Held-out? | Tuning |
| 5 | Does AC-20 apply only to replies whose Outcome is answered? A pure decline has no Citations | yes |
| 6 | Read literally, AC-22 turns a Declined Answer whose offered facts fail twice into Abstained, which breaks AC-24. Keep it Declined and drop the facts? | keep Declined |
| 7 | AC-43: what ships if the best tier fails a hard check itself? | report that no tier qualifies; the maintainer decides |
| 8 | Does the daily cap count only `/ask`, with `/mcp` needing a valid token but not counted? | yes |
| 9 | AC-35's local stdio path needs a local Corpus, and ingest takes many minutes because the PDFs can't be shipped. Accept that, or add `filings ingest --smoke` as the reviewer's local path? | add `--smoke`; the hosted path is the one-minute path |
| 10 | Tier benchmark effort: `medium` on all three tiers? | `medium` |
| 11 | No server-side refusal fallback anywhere? | none |
| 12 | Decision records in `DECISIONS.md`, as the proposal says, or in `docs/adr/`? | `docs/adr/`, where five records already exist |
| 13 | Does the maintainer write the Unanswerable set? It must come before any decline tuning, and each undisclosed fact must be checked against the Corpus | the maintainer writes it; a unit test checks its composition |
| 14 | The repository's final name, an open question in the spec | doesn't block code |

Half C was settled on Dec 11, 2026:

| # | Question | Decision |
| --- | --- | --- |
| 15 | Multi-agent: a measured system, only the LangGraph example, or not at all? | a measured system that ships only by AC-58 |
| 16 | Multi-turn: stateless History, a server-side session, or not at all? | stateless History; the service stores nothing |
| 17 | Fine-tuning: LoRA on the embedder, LoRA on an open answering model, or not at all? | LoRA on the embedder only; no Claude model can be fine-tuned |
| 18 | Where do these go: a new half C, the existing slices, or a note only? | a new half C after S20 |
