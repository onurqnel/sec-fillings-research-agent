# SEC Filings Research Agent

An agent that answers questions about US public companies from their Filings, cites every Claim or declines, and is measured against FinanceBench.

## Language

### Corpus and evidence

**Filing**:
A report a company published for investors: a 10-K, 10-Q, 8-K or earnings release. An XBRL fact names the Filing that reported it, which need not be in the Corpus.
_Avoid_: document, doc, report

**Corpus**:
The 84 Filings from FinanceBench's open sample that the agent can search.
_Avoid_: dataset, knowledge base, index

**Covered company**:
One of the 32 companies with at least one Filing in the Corpus.
_Avoid_: supported company, tracked ticker

**Page**:
A page of a Filing's PDF, counted from 1 as a PDF viewer counts them; never the number printed on the page, and never FinanceBench's zero-based count.
_Avoid_: printed page number, sheet

**Section**:
One numbered Item of a Filing, named as its form numbers it: "Item 7" in a 10-K, "Part II Item 1A" in a 10-Q, "Item 2.02" in an 8-K. Earnings releases, cover pages and exhibits have no Section.
_Avoid_: Item (as the term), part, chapter

**Passage**:
A run of consecutive lines from one Page of a Filing; the unit search returns and recall@5 counts. It names its Filing, its Page and, where it has one, its Section.
_Avoid_: chunk, snippet

**Section Page**:
The text of one Page inside a Section, as a Section lookup returns it; it can be quoted like a Passage.
_Avoid_: section chunk

**Source key**:
The stable string that names one Passage, Section Page or XBRL fact in a search result and in a Record. It doesn't change when the Corpus is rebuilt, so committed Records stay resolvable. It is an address, not a Citation.
_Avoid_: id, bare "source"

**XBRL fact**:
One value as one Filing reported it in XBRL: its concept, Period, unit and value. When a later Filing reports a different value for the same concept and Period, each is its own XBRL fact.
_Avoid_: data point, metric

**XBRL snapshot**:
The XBRL facts of every Covered company, fetched once and then frozen; nothing reaches the SEC while answering.
_Avoid_: live data, cache

**As-of date**:
The date the XBRL snapshot was taken; an Answer that cites an XBRL fact names it.

**Fiscal year**:
A company's accounting year, labelled as the company labels it in its own Filings. An Answer always names it together with its end date.
_Avoid_: FinanceBench's FY label, calendar year

**Period**:
The time a figure covers: a fiscal year, a quarter, or a single date for balance-sheet figures, identified by its end date.
_Avoid_: timeframe

**Latest**:
The most recent Period of the kind asked (year or quarter) as of the XBRL snapshot's as-of date. Text Claims about it need a Corpus Filing for that Period.
_Avoid_: current, most recent in the Corpus

### Answers

**Run**:
One question answered once, end to end: the retrieval, tool calls and model calls that produce one Answer. Evidence and Citations belong to exactly one Run.
_Avoid_: ask, session, request

**Evidence**:
Everything the tools returned during one Run: Passages, Section Pages and XBRL facts. A Citation may point only to its Run's Evidence.
_Avoid_: context, retrieved docs

**History**:
The earlier questions and answers a caller sends with a follow-up question, passed to the model as plain text to resolve references such as "that year". History is never Evidence and is never cited, and the service stores none of it.
_Avoid_: memory, session, conversation state

**Answer**:
The agent's reply to one question: exactly one Outcome, its Claims and Calculations, a reason unless Answered, and the "not investment advice" note.

**Outcome**:
Which of three kinds an Answer is: Answered, Abstained or Declined. Declined is decided by the question alone; Abstained by the Evidence or the checks.

**Answered**:
Every Claim is cited, and one Claim is the direct answer.

**Abstained**:
The question is in scope, but no supported answer survived: the Evidence doesn't hold one, the checks failed twice, or the model refused.
_Avoid_: refused, no answer

**Declined**:
The question is out of scope: a recommendation to buy, sell or hold, a forecast or price target, a source other than Filings, or a company that isn't Covered. It may offer cited Claims. A judgment grounded in the Filings, such as whether a business is capital-intensive, is in scope.
_Avoid_: refused, rejected

**Claim**:
One statement in an Answer, backed by at least one Citation. In an Answered Answer, exactly one Claim is the direct answer.
_Avoid_: statement, assertion, fact

**Calculation**:
Arithmetic shown in an Answer that derives a number from cited numbers. It is not a Claim and has no Citation of its own, but every input must be supported by a Citation.
_Avoid_: computation, derived figure

**Citation**:
The link from a Claim to its support: a Quote or an XBRL fact, retrieved in the same Run.
_Avoid_: reference, source, footnote

**Quote**:
Text copied exactly from one Page of a Filing, retrieved in the same Run either in a Passage or in a Section.
_Avoid_: excerpt, snippet

**Unsupported number**:
A quantity in an Answer (an amount, percentage, ratio or count) that matches no number in the Evidence the Answer cites and isn't the result of a shown Calculation. Years, dates, Item numbers and Page numbers are not quantities.
_Avoid_: hallucinated number, made-up number

### Evaluation

**Eval run**:
One System answering every question in one question set, leaving one Record per question.
_Avoid_: bare "run", benchmark run

**Record**:
What an Eval run keeps for one question: the Answer, its grade, cost and latency, and the full text of every Passage, Section Page and XBRL fact it cited, so the report can be recomputed without the database.
_Avoid_: log, trace, result

**Gold answer**:
FinanceBench's reference answer to a question, with its justification.
_Avoid_: expected answer, ground truth

**Gold Filing**:
The Filing a FinanceBench question is about.
_Avoid_: gold document, doc_name

**Evidence page**:
A Page that FinanceBench marks as holding a question's evidence; recall@5 checks Passages against it.
_Avoid_: bare "evidence" (that is a Run's Evidence), gold page

**Judge**:
The non-Claude model that grades text answers against Gold answers, and Claim–Citation pairs for citation precision. Its grades count only when it agrees with hand grading on at least 90% of 40 cases.
_Avoid_: grader, evaluator, LLM-as-judge

**CI gate**:
The pull-request check that runs the Smoke set and fails only on deterministic checks: an Unsupported number, an invalid Citation, a malformed Answer, or a missed Decline. Accuracy never fails it.
_Avoid_: regression test

**Tuning split**:
The 50 FinanceBench questions used for development and for every tuning decision.
_Avoid_: dev set, train set

**Held-out split**:
The other 100 FinanceBench questions; results are reported on them. No prompt, code or setting is ever tuned on them; the only choice made from their results is the shipped Tier, by a rule fixed in advance and applied once.
_Avoid_: test set, eval set

**Unanswerable set**:
20 questions about Covered companies whose correct Outcome is Declined or Abstained; never used for tuning.
_Avoid_: refusal set, negative set

**Unanswerable dev set**:
8 questions, 2 per Unanswerable-set category, written together with the Unanswerable set and sharing no question with it; decline behaviour is developed on them, and they are never reported.
_Avoid_: decline dev set

**Smoke set**:
The 20 questions the CI gate runs on every pull request: 15 from the Tuning split and 5 written only for CI.
_Avoid_: CI set

**Follow-up set**:
The 15 Tuning questions, 5 of each Question type, each rewritten as a follow-up that needs a context turn in History. It measures follow-up accuracy against the same questions asked standalone.

**Question type**:
FinanceBench's label for where a question came from: metrics-generated, domain-relevant or novel-generated. Both splits are stratified by it.

**Numeric question**:
A FinanceBench question whose Gold answer states exactly one quantity, labelled once by the maintainer in the split file and graded in code. Every other question is a text question, graded by the Judge.
_Avoid_: number question, metrics question

**System**:
One way of answering that the evaluation compares: Closed-book, Naive RAG, Naive RAG with oracle filters, Full system, Orchestrated system, or the LangGraph example.
_Avoid_: pipeline, variant

**Closed-book**:
A System in which the model answers from memory, with no retrieval.

**Naive RAG**:
The baseline System: fixed-size Passages, dense search only, and the top 5 placed into a single call. With oracle filters, its search is restricted to the Gold Filing's company and fiscal year, taken from FinanceBench's metadata.

**Full system**:
The agent as shipped, with section-aware Passages, the chosen search mode, the tools, Citations and checks.

**Orchestrated system**:
A System in which a Lead hands parts of the question to Workers and answers from the sources they hand back. It ships in place of the Full system only by a rule fixed in advance.
_Avoid_: multi-agent system, swarm

**Lead**:
The agent in the Orchestrated system that receives the question, delegates to Workers and writes the reply that becomes the Answer.
_Avoid_: orchestrator, supervisor

**Worker**:
An agent in the Orchestrated system that searches with the three tools and hands the Lead source keys, never its own words.
_Avoid_: subagent, helper

**Adapted embedder**:
The embedding model with a LoRA adapter trained on synthetic questions about Corpus Passages, no Evidence page included. It ships only if it beats the shipped search mode on recall@5.
_Avoid_: fine-tuned model

**Wrongful refusal**:
An answerable question whose Outcome is Abstained or Declined.
_Avoid_: false refusal, over-refusal

**Tier**:
A Claude model size compared in the benchmark: Haiku, Sonnet or Opus 5.5.
_Avoid_: model size
