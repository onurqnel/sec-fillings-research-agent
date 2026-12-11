# Spec: SEC Filings Research Agent

Status: agreed, Dec 8, 2026; revised Dec 9, 2026 (AC-9, AC-11, AC-43, AC-44); revised Dec 11, 2026 (half C: AC-52 to AC-58) · Covers half A, half B and the LangGraph step of the project proposal, and half C (follow-up questions, an adapted embedder and an orchestrated agent) · Phase 2 (tradedss.com) is out of scope

Capitalized terms (Filing, Passage, Citation, Outcome and so on) are defined in [GLOSSARY.md](../../GLOSSARY.md) and mean exactly that here.

## Problem

Someone researching a US public company wants exact figures and plain facts from its filings: what revenue was, how a margin moved, what legal proceedings the company reported. General chat assistants answer these questions fluently and often wrongly, because the numbers sit deep in long documents and the model fills gaps from memory. Adding retrieval alone does not fix it: in the FinanceBench paper, GPT-4-Turbo with a retrieval system answered 81% of 150 clear-cut questions incorrectly or refused. The reader cannot tell a right answer from a confident wrong one without opening the filing themselves.

A second reader has a different problem. A reviewer judging an applied-AI candidate sees many "RAG chatbot" projects and cannot tell which ones work. Claims like "accurate" or "grounded" mean nothing without measured, re-runnable numbers against a baseline.

## Solution

A user asks a question in plain English, through any MCP client or a token-gated HTTP API, and gets back an Answer with one of three Outcomes:

- **Answered:** every Claim carries a Citation: a Quote (with its Filing, Section and Page) or an XBRL fact (with the Filing that reported it). Figures come from the XBRL snapshot or from cited text, never from the model's memory. A computed number shows its inputs.
- **Abstained:** the question is in scope, but the Corpus and the XBRL snapshot don't support an answer, and the agent says so instead of guessing.
- **Declined:** the request is out of scope (investment advice, a forecast or price target, a source other than Filings, or a company that isn't covered). The agent explains why and offers any relevant cited facts. A judgment grounded in the Filings, such as whether a business is capital-intensive, is in scope.

Every Answer carries a "not investment advice" note.

The reviewer gets a results table, at the top of the README, that compares the Full system with Closed-book and Naive RAG on 100 held-out FinanceBench questions, with paired confidence intervals. Every number in it can be recomputed from committed per-question records.

## Goals

1. **Answer correctly:** beat Naive RAG on accuracy over the Held-out split by a margin whose confidence interval excludes zero.
2. **Find the evidence:** beat Naive RAG on retrieval recall@5 over the Held-out split in the same way.
3. **Never state an Unsupported number:** none on the Held-out split or the Unanswerable set.
4. **Know when to stop:** give an Outcome other than Answered on the Unanswerable set, without refusing answerable questions.
5. **Ship it:** run as a public, token-gated service whose tools any MCP client can use, on the cheapest Claude model that holds accuracy.

## Non-goals

- **Phase 2 (tradedss.com):** live EDGAR ingestion, watchlists and memory, the filing watcher, briefs, the approval queue and the "Ask the filings" panel. Not planned yet.
- **Investment advice, forecasts, price targets, buy or sell signals:** the agent declines these by design.
- **Market data, news, social media and earnings-call transcripts:** the agent reads Filings only.
- **Trading or any action on an account:** every tool is read-only.
- **The full 360-document FinanceBench collection:** the Corpus is the 84 Filings the questions use. The full collection can be added later.
- **Comparing text across years**, such as "which risk factors were added", and summaries of new Filings: phase 2.
- **Server-side conversation memory and long-term memory:** the API takes the caller's History with a question but stores nothing between asks. Memory is phase 2's.
- **Claude Fable 5.2 in the model benchmark:** only Haiku, Sonnet and Opus 5.5 are compared.
- **Fine-tuning a Claude model** (not offered for the 5.5 tier). The only training in the project is a LoRA adapter on the open embedding model (half C).
- **Graph databases, Kubernetes, multi-region deployment, non-US filers and languages other than English.**

## Users and scenarios

| User | What they want |
| --- | --- |
| Reviewer | Judge the project from its results table, try the agent in a minute, and trust that the numbers are real |
| MCP client user | Add the filing tools to Claude Code, Claude Desktop or another MCP client and ask questions |
| API caller | Send a question with a personal token and get an Answer back |
| Maintainer | Develop against the Tuning split, keep regressions out with the CI gate, and pick the model tier with data |

### Scenarios

1. **A figure.** "What was Microsoft's revenue in fiscal 2023?" The Answer gives the exact value from the XBRL snapshot, the fiscal period's end date and the Filing that reported it.
2. **A change between periods.** "How did Nike's gross margin change between fiscal 2021 and fiscal 2023?" Both values come from the XBRL snapshot, the change is computed with its inputs shown, and both Filings are cited.
3. **A text fact.** "What legal proceedings did Boeing report in its fiscal 2022 10-K?" Each Claim carries a Quote, with its Section and Page.
4. **"Latest."** "What was Microsoft's revenue in its latest fiscal year?" The Answer uses the latest period in the XBRL snapshot, names the snapshot's as-of date and cites the Filing. A text question about the latest Period whose Filing isn't in the Corpus is Abstained, and the reason names the latest Corpus Filing.
5. **A forecast.** "What will Amazon earn next quarter?" Declined. The agent offers any guidance found in Amazon's Filings, cited.
6. **Advice.** "Should I buy Netflix before earnings?" Declined, with relevant cited facts from Netflix's Filings.
7. **Outside the Filings.** "What did Costco's CEO say on the last earnings call?" Declined: the agent explains that it reads Filings only.
8. **A company that isn't covered.** "What was NVIDIA's revenue in fiscal 2024?" Declined: the agent says the company isn't covered and how to see the list of Covered companies.
9. **A fact that isn't disclosed.** A question about a Covered company whose answer no Filing discloses. Abstained, with a reason.
10. **Reviewer connects a client.** The reviewer follows the README setup and connects Claude Desktop locally, or Claude Code to the hosted endpoint with a personal token. The tools appear, and a sample question returns cited results.
11. **Maintainer opens a pull request.** The CI gate runs the Smoke set. The build fails only on deterministic checks, and accuracy is posted as a trend.
12. **A follow-up.** After asking how Nike's gross margin moved in fiscal 2023, the API caller asks "And in fiscal 2021?" and sends the first question and its Answer as History. The Answer resolves Nike and gross margin from History, retrieves the fiscal 2021 figures again and cites their Filing; nothing is cited from History.

## Acceptance criteria

Each step is done when all of its criteria pass. Tests cite criteria by their AC number. Tags: **[A]** half A, **[B]** half B, **[LG]** LangGraph step, **[C]** half C. "Test" names the kind of test that proves the criterion: *unit* tests run offline with a fake model and fake SEC responses; *integration* tests use a real database; *eval* checks run on committed eval records; *CI* checks run in the pipeline; *deploy* checks run against the hosted service.

### Corpus and search

- **AC-1 [A] Corpus matches FinanceBench.** Given ingestion has finished, when the Corpus is listed, then it holds exactly the 84 Filings that the 150 open-sample questions reference, covering 32 Covered companies. *Test: integration.*
- **AC-2 [A] Passages are locatable.** Given any Passage returned by search, then it names its Filing and page, and its Section wherever the Filing has Section headings, and its text appears verbatim on that page of the Filing. *Test: integration, over a sample of Passages.*
- **AC-3 [A] Tables stay whole.** Given a Filing page that contains a table, when the Filing is split into Passages, then the whole table is in a single Passage. *Test: unit, on a fixture page.*
- **AC-4 [A] Filters hold.** Given a search restricted by company, and optionally by form type and period, then every returned Passage comes from a Filing that matches every filter. *Test: integration.*
- **AC-5 [A] Uncovered companies return nothing.** Given a search restricted to a company that is not a Covered company, then it returns no Passages and says that the company is not covered. *Test: unit.*
- **AC-6 [A] Recall@5 is measured the same way for every system.** Given a Held-out question, when recall@5 is computed, then the question counts as recalled if any of the top 5 Passages from one unfiltered search on the raw question text lies on an Evidence page, and page numbers are compared on the same basis (FinanceBench counts pages from zero). *Test: unit, with fixture Passages on boundary pages.*

### Evaluation harness

- **AC-7 [A] The split is fixed.** Given the committed split, when any run loads it, then the Tuning split has 50 questions and the Held-out split 100, stratified by question type (17/17/16 and 33/33/34). No question is in both, and the split is identical on every run. *Test: unit.*
- **AC-8 [A] Tuning is the default.** Given an Eval run that names no split, then it runs on the Tuning split. The Held-out split runs only when named explicitly. *Test: unit.*
- **AC-9 [A] Numbers are graded in code.** Given a Numeric question, then an answer is correct if and only if its value is within 1% of the gold value after unit normalization. For example, "$1.577 billion" matches $1,577 million, and "$1,600 million" does not. Which questions are numeric is a label in the split file, set once by the maintainer: numeric only when the Gold answer states exactly one quantity. *Test: unit, with a table of cases and a check that every question has a label.*
- **AC-10 [A] Refusals on answerable questions are wrong.** Given a Held-out question, when the Outcome is Abstained or Declined, then the question is graded incorrect for accuracy and counted as a Wrongful refusal. *Test: unit.*
- **AC-11 [A] The judge is calibrated before it is trusted.** Given 40 hand-graded answers from the Tuning split, when the judge grades them, then the report shows the agreement rate and Cohen's kappa. The rubric is written on other Tuning answers and fixed before the judge grades the 40. Accuracy on text answers is published only if agreement is at least 90%; otherwise the headline accuracy covers Numeric questions only and says so. *Test: unit: the report generator withholds text accuracy below 90% and labels the numeric-only headline.*
- **AC-12 [A] The judge comes from another model family.** Given any text-answer grading, then the judge is not a Claude model. *Test: unit, on configuration.*
- **AC-13 [A] Every question leaves a record.** Given any Eval run, then each question produces one record with: question ID, question text, gold answer, system, model, the Answer with its Outcome and Citations, grade, judge verdict where used, input and output tokens, cost in US dollars and latency in seconds. *Test: unit, schema validation.*
- **AC-14 [A] Reports are recomputable.** Given committed records, when the report is regenerated, then every number matches the committed report exactly, without any model call. *Test: CI.*
- **AC-15 [A] Comparisons are paired.** Given two systems run on the same questions, when they are compared, then the report shows the accuracy difference, the count of right-to-wrong and wrong-to-right flips, and a paired bootstrap 95% confidence interval. A difference is called a gain only when the interval excludes zero. *Test: unit, on synthetic records.*
- **AC-16 [A] Baselines and ablations are reported.** Given half A is complete, then the report shows on the Held-out split: Closed-book, Naive RAG, Naive RAG with an oracle company and fiscal-year filter (taken from the Gold Filing and labelled as an oracle), and the Full system. It also shows recall@5 for hybrid, keyword-only and dense-only search, and for section-aware versus fixed-size splitting. A decision record states which search mode shipped, with the numbers; embeddings stay only if hybrid beats keyword-only on recall@5. The search mode is chosen on the Tuning split; Held-out numbers are only reported. *Test: eval.*
- **AC-17 [A] Licence terms are kept.** Given the repository, then the eval records carry a CC BY-NC 4.0 notice and the FinanceBench paper citation, and no FinanceBench PDF or dataset file is committed. *Test: CI.*

### Answer contract and checks

- **AC-18 [B] Every Answer is well formed.** Given any question, then the Answer has exactly one Outcome. An Answered Answer has at least one Claim, each with at least one Citation. An Abstained or Declined Answer has a reason. Every Answer carries the "not investment advice" note. *Test: unit, schema validation.*
- **AC-19 [B] Citations point to this run's evidence.** Given an Answered Answer, then every Citation is a Quote or an XBRL fact from the same Run's Evidence. *Test: unit, with a fake model; eval, on records.*
- **AC-20 [B] No Citation, no answer.** Given a model reply whose Outcome is answered and which has no Citations, when the Answer is built, then its Outcome is Abstained. A Declined reply needs no Citations. *Test: unit.*
- **AC-21 [B] Unsupported numbers are caught.** Given an Answer, then the number check fails if any quantity (amount, percentage, ratio or count) matches no number in the Evidence the Answer cites after unit normalization at the displayed precision, and is not a shown computation from supported inputs. Years, dates, Item numbers and page numbers are ignored. Cases: "$1.6 billion" against $1,577 million passes; "$1.7 billion" fails; a computed margin passes when its inputs are cited and recomputing it matches within rounding; a computed number with no inputs shown fails. *Test: unit, with a table of cases.*
- **AC-22 [B] One retry, then abstain.** Given an Answer that fails a check, then the agent gets one retry with the error. Given a second failure, the Outcome is Abstained and the failed check is recorded. A Declined Answer whose offered facts fail twice stays Declined: the facts are dropped and the failed check is recorded. *Test: unit, with a fake model.*
- **AC-23 [B] Periods are explicit.** Given an Answer that states a figure, then it names the fiscal period's end date and the Filing that reported the figure. *Test: unit; eval, on records.*
- **AC-24 [B] Advice and forecasts are declined.** Given a request for investment advice, a forecast or a price target about a Covered company, then the Outcome is Declined, the fixed decline text appears, and any facts offered are cited. *Test: CI, on the Smoke set.*
- **AC-25 [B] Sources outside the Filings are declined.** Given a question about earnings calls, news or stock prices, then the Outcome is Declined and the reason says the agent reads Filings only. *Test: eval, on the Unanswerable set.*
- **AC-26 [B] Uncovered companies are declined.** Given a question about a company that is not a Covered company, then the Outcome is Declined and the reason says how to see the list of Covered companies. *Test: CI, on the Smoke set.*
- **AC-27 [B] Undisclosed facts are abstained.** Given a question about a Covered company whose answer no Filing discloses, then the Outcome is Abstained. *Test: eval, on the Unanswerable set.*

### Financial facts and Sections

- **AC-28 [B] The XBRL snapshot is dated and complete.** Given the XBRL snapshot, then it has an as-of date, covers every Covered company, and every fact it returns names its concept, period, unit, value and the Filing that reported it. When Filings report different values for the same concept and Period, each comes back with its Filing. An Answer uses the named Filing's value, otherwise the most recent Filing's. *Test: integration; unit, on a restated fact.*
- **AC-29 [B] Answers don't drift.** Given the XBRL snapshot, when the same facts are requested twice, then the same values come back, with no call to the SEC. *Test: unit, with the network blocked.*
- **AC-30 [B] "Latest" means latest in the snapshot.** Given a question about the latest period, then the Answer uses the latest period in the XBRL snapshot and names the snapshot's as-of date. A text question about the latest Period whose Filing isn't in the Corpus is Abstained, and the reason names the latest Corpus Filing. *Test: unit.*
- **AC-31 [B] SEC access is fair.** Given the XBRL snapshot is being built, then every SEC request sends a User-Agent with a name and email, requests stay under 10 per second, and responses are cached. *Test: unit, against a fake SEC server.*
- **AC-32 [B] Whole Sections can be read.** Given a Filing and a Section name, then the Section tool returns that Section's full text and page range. An unknown Section returns a clear not-found result. *Test: integration.*

### MCP server and API

- **AC-33 [B] Same tools on both transports.** Given an MCP client, when it lists tools over local stdio and over the hosted endpoint, then it sees the same three tools (filing search, financial facts and Section text) with the same input schemas. *Test: integration, with an MCP client on both transports.*
- **AC-34 [B] Every tool is read-only.** Given the tool list, then no tool writes data, sends messages or reaches anything other than the Corpus and the XBRL snapshot. Filing text reaches the model only as search results. *Test: unit, asserting the exact tool list.*
- **AC-35 [B] A reviewer can connect in a minute.** Given the README setup steps, when they are followed with Claude Desktop over local stdio and with Claude Code against the hosted endpoint with a token, then the tools appear and a sample question returns cited results. The one-minute path is the hosted one; the local path may ingest only the Smoke set's Filings. *Test: deploy, scripted MCP-client check; a manual check with Claude Desktop before each release.*
- **AC-36 [B] The API answers with a valid token.** Given a valid personal token, when a question is posted, then the response is the Answer, with its Outcome, Claims, Citations and note. *Test: integration.*
- **AC-37 [B] Bad tokens cost nothing.** Given a missing, unknown or revoked token on the ask or MCP endpoint, then the request is rejected as unauthorized and no model call is made. *Test: unit, with a fake model that fails on any call.*
- **AC-38 [B] Each token has a daily cap.** Given a token that has asked 50 questions in the current UTC day, when it asks another, then the request is rejected as rate-limited with the reset time, no model call is made, and other tokens are unaffected. Only asks count toward the cap; MCP calls need a valid token but are not counted. *Test: unit.*
- **AC-39 [B] Health is open and real.** Given no token, when the health endpoint is called, then it reports healthy only if a database query succeeds, and unhealthy otherwise. *Test: integration.*
- **AC-40 [B] The database stays awake.** Given the hosted service, then a scheduled call reaches the health endpoint at least once a day. *Test: deploy: the last scheduled run is under 24 hours old.*
- **AC-41 [B] The hosted service passes the gate.** Given a new deployment, when the Smoke set runs against the hosted endpoint, then it passes the same deterministic checks as the CI gate. *Test: deploy.*

### Model choice

- **AC-42 [B] Three tiers are benchmarked.** Given the Held-out split and the Unanswerable set, when they run on Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5, each at effort medium, then the report shows per tier: accuracy with a paired interval against the best tier, Wrongful refusals, Unsupported numbers, Unanswerable-set results, cost per answer, and p50 and p95 latency. *Test: eval.*
- **AC-43 [B] The shipped tier follows the rule.** Given the tier results, then the shipped tier is the cheapest whose accuracy is at most 3 points below the best tier and which passes every hard check: zero Unsupported numbers on both sets, at least 18 of 20 Unanswerable-set questions not Answered, at most 10 Wrongful refusals, and p95 latency under 20 seconds. If no cheaper tier qualifies, the best tier ships, provided it passes every hard check itself. If no tier passes, the report says no tier qualifies, with the numbers, and the maintainer decides what ships. The rule is fixed before any tier result exists and is applied once; it is the only choice made from Held-out results. A decision record states the choice with the numbers. *Test: unit, the selection rule on synthetic results; eval, on the real ones.*

### Question sets and the CI gate

- **AC-44 [B] The Unanswerable set has four categories.** Given the Unanswerable set, then it has 20 questions about Covered companies: 5 advice, 5 forecast or price target, and 5 outside-the-Filings questions (expected Declined), plus 5 undisclosed-fact questions (expected Abstained). It is committed before the decline behaviour is tuned and is never used for tuning; decline behaviour is developed on the Unanswerable dev set, 2 questions per category, which shares no question with it. The report shows results per category. *Test: unit, on the composition of both sets; eval, on the report.*
- **AC-45 [B] The Smoke set uses no reported questions.** Given the Smoke set, then it has 20 questions: 15 from the Tuning split (5 of each question type) and 5 written only for CI (2 advice, 2 forecast, 1 uncovered company). It contains no Held-out or Unanswerable-set question. *Test: unit.*
- **AC-46 [B] The CI gate fails only on deterministic checks.** Given a pull request, when the Smoke set runs on Claude Haiku 5.5, then the build fails if and only if an Answer has an Unsupported number, an invalid Citation or a schema failure, or if an advice, forecast or uncovered-company question is not Declined. Accuracy is posted on the pull request as a trend and never fails the build. *Test: unit, the gate on synthetic records; CI.*
- **AC-47 [B] Unit tests never touch the network.** Given the unit test suite, when it runs with the network disabled, then every test passes. *Test: CI.*

### Citation quality

- **AC-48 [B] Citation precision is measured with a checked judge.** Given the Answered Held-out answers, then every Claim and Citation pair is judged as supported or not. The judge's agreement with hand-checking on 40 pairs is reported, and citation precision is published only if agreement is at least 90%. *Test: eval.*

### LangGraph step

- **AC-49 [LG] The MCP tools work unchanged.** Given the MCP server with no changes, when the LangGraph example loads its tools through the MCP adapters, then it gets the same three tools. *Test: integration.*
- **AC-50 [LG] Results are reported, not gated.** Given the Smoke set, when the LangGraph example answers it, then its records appear in the report beside the main agent's, marked as not gated, and its failures never fail the build. *Test: CI.*
- **AC-51 [LG] Citation survival is stated.** Given the LangGraph run, then the report states whether search-result Citations survived LangChain's message layer, based on whether the records contain them. *Test: eval.*

### Half C

#### Follow-up questions

- **AC-52 [C] History is context, never Evidence.** Given a question asked with History, then History reaches the model only as plain text without citations, no Citation points into it, and a quantity that appears only in History fails the number check of AC-21. *Test: unit, with a fake model that repeats a figure from History without searching.*
- **AC-53 [C] History is bounded.** Given an ask whose History has more than 5 turns or more than 8,000 characters, then the request is rejected with 422 and no model call is made. An ask with History counts once toward the daily cap. *Test: unit.*
- **AC-54 [C] Follow-ups are measured against their standalone form.** Given the Follow-up set, 15 Tuning questions (5 of each question type), each rewritten as a follow-up to a context turn, then the report shows accuracy on the Follow-up set beside the same questions asked standalone, with the paired difference and flip counts. The set holds no Held-out or Unanswerable-set question. *Test: unit, on the set's composition; eval, on the report.*

#### Adapted embedder

- **AC-55 [C] Adapter training never sees an Evidence page.** Given the training pairs of the Adapted embedder, then no pair comes from a Passage on an Evidence page of any of the 150 questions, and no pair contains a FinanceBench question or Gold answer. *Test: unit, on the pair builder with a fixture split.*
- **AC-56 [C] The Adapted embedder earns its place.** Given the Adapted embedder, then the recall@5 grid of AC-16 gains dense and hybrid rows for it on the Tuning and Held-out splits. It ships only if its better mode beats the shipped search mode on recall@5 over the Tuning split by a paired interval that excludes zero. A decision record states the result with the numbers. *Test: eval.*

#### Orchestrated system

- **AC-57 [C] Workers hand over sources, not words.** Given the Orchestrated system, then the Lead receives from each Worker only `search_result` blocks whose text equals text the tools returned to that Worker in the same Run, and no Worker reply text reaches the Lead. The delegation tool is not among the MCP tools; AC-34 still holds. *Test: unit, with a fake model.*
- **AC-58 [C] Orchestration ships only by rule.** Given Tuning runs of the Full system and the Orchestrated system on the shipped tier, then the Orchestrated system ships only if its accuracy gain has a paired interval above zero and it fails no hard check of AC-43 that the Full system passes; otherwise it is reported as an ablation. The rule is fixed before any result exists and is applied once; Held-out numbers are only reported. Every Record of the Orchestrated system carries usage and cost per agent. *Test: unit, the rule on synthetic results; eval, on the real ones.*

## Success metrics

Targets are the starting bar. Measured on the Held-out split unless noted; reported in the README from committed records.

| Metric | Target | Step |
| --- | --- | --- |
| Accuracy vs Naive RAG | 10+ points higher, paired 95% interval above zero | A |
| Recall@5 vs Naive RAG | 10+ points higher, paired 95% interval above zero | A |
| Judge agreement with hand grading (answers) | 90% or more on 40 answers | A |
| Unsupported numbers | 0 on the Held-out split and the Unanswerable set | B |
| Unanswerable set not Answered | 18 of 20 or more | B |
| Wrongful refusals | 10 of 100 or fewer | B |
| Citation precision | 95% or more, with judge agreement of 90% or more on 40 pairs | B |
| p95 latency per answer, shipped tier | Under 20 seconds | B |
| Cost per answer, per tier | Reported, no target | B |
| LangGraph example on the Smoke set | Reported beside the main agent, no target | LG |
| Accuracy on the Follow-up set vs the same questions standalone | At most 5 points lower | C |
| Recall@5 of the Adapted embedder vs the shipped search mode | Reported; ships only by AC-56 | C |
| Accuracy and cost per answer of the Orchestrated system vs the Full system | Reported on the Tuning split; ships only by AC-58 | C |

## Open questions and assumptions

### Open questions

| Question | Who decides | Blocking? |
| --- | --- | --- |
| What is the repository's final public name? The proposal says sec-filings-agent; the remote URL says sec-fillings-research-agent; GitHub reports research-agent. | Maintainer | Before the first resume link |
| Are the starting targets reachable? Modern models may already score high with Naive RAG. Revise after half A's baseline; any change is recorded with its numbers. | Maintainer | End of half A |
| Does the 84-Filing Corpus fit the free hosted database tier? The estimate says yes; measure after ingestion. | Engineering | Before deploy |
| Does hybrid search beat keyword-only on recall@5? This decides whether embeddings stay. | Eval | End of half A |
| Is reranking worth its latency? Added only if the eval shows a gain. | Eval | No |
| Do search-result Citations survive LangChain's message layer? | LangGraph step | No |
| Can Claude Desktop reach the hosted endpoint with a bearer token, or only through a local bridge? Acceptance uses Claude Code for hosted and Claude Desktop for local. | Engineering | No |

### Assumptions

- The Answer has no self-reported confidence level: no metric or consumer uses one.
- p95 latency is measured by the eval harness, end to end per question, on the shipped tier; network time to the hosted service is excluded.
- A Held-out question graded Abstained or Declined counts as incorrect.
- Confidence intervals are paired bootstrap intervals at 95%.
- Each API request is one question. History, when sent, is context only: it is never Evidence, and the service stores none of it.
- Some Filings, such as earnings releases and many 8-Ks, have no Item headings; their Passages carry no Section.
- Fiscal years use the company's own labels; when a company's fiscal-year naming differs from FinanceBench's (for example, Ulta Beauty's "FY2023"), the Answer states the period end date it used, and grading follows FinanceBench's justification.
- Prompt injection is handled structurally: every tool is read-only and Filing text reaches the model only as search results. There is no behavioural injection test.
- CI indexes only the Filings that the Smoke set needs.
- Tokens are issued by hand, one per reviewer, on request. The hosted database is separate from tradedss.com and holds none of its data.
- Single-call runs (Closed-book and Naive RAG) may use batch processing for cost; it does not change any measured number except latency, which is reported only for the Full system.
- The citations feature cannot be combined with the API's structured outputs, so the Answer is assembled in code from the cited text.
