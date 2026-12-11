# The Corpus is FinanceBench's PDFs, and every Passage is located by page

Answers and retrieval are measured against FinanceBench, which gives its evidence as pages of its own PDFs, so the Corpus is those PDFs read page by page and every Passage and Citation names a page. Ingesting the same Filings as EDGAR HTML would give cleaner Item structure, but recall@5 against FinanceBench's evidence pages could no longer be computed. Phase 2's live filings arrive as HTML, which has no pages, so Citations will need a second kind of locator then.
