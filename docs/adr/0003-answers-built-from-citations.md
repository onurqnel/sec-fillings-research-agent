# Answers are built in code from the model's cited reply

Every Citation must be an exact quote from evidence retrieved in the same run, and the API's built-in citations on `search_result` blocks guarantee that by construction. The API rejects citations combined with structured outputs, so the model replies in plain text and code builds the Answer, its Claims and their Citations from the cited text, then checks it before anyone sees it. Having the model report Passage ids itself was rejected, because a fabricated Citation would then be detected at best, never made impossible.
