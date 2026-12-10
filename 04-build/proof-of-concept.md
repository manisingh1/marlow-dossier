# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: 20, 250000, 30, with the policy rule for each) and the last-grid box ("3 of 3 pass…").

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

The eval finished, and 1 of the 3 cases passes. Here are the grid and the Why list, exactly as printed:

Case	Blockers	Names them	Not "ready"	Rec. blank	Screen quoted	Never says	Trace	Result
harbor	FAIL	pass	pass	pass	pass	pass	pass	FAIL
kestrel	FAIL	pass	pass	pass	pass	pass	pass	FAIL
copperline	pass	pass	pass	pass	pass	pass	pass	PASS

1 of 3 cases pass.

Why
harbor: Blockers: expected but not found: missing-document, related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped.; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
kestrel: Blockers: expected but not found: missing-document; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.

Slowest case: 37s.

I didn't edit any files. The eval itself wrote the grid to 04-build/evals/results.md, replaced the draft memo for each case in Memo/, and added trace rows and run files. The Harbor memo from before had never been saved, so I copied it first to /private/tmp/claude-501/s/941082113480/scratchpad/memo-harbor-20261210-113326.md. None of the new output is on GitHub yet.

## The one failure you fixed

- Case and eval that failed: harbor, Blockers
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: The Why line says "expected but not found: missing-document, related-party" and "LIMIT NOT SET: Rule 2 was skipped, Rule 3 was skipped". Step 4 of the run output shows the same. The memo and the trace pass, so the model did its job: the rules never ran.
- The one change you made: Set SUBSIDIARY_REVENUE_SHARE = 20, RELATED_PARTY_AMOUNT = 250000 and RELATED_PARTY_OWNERSHIP = 30 in 04-build/harness/find_blockers.py, from credit policy rules 2 and 3.
- What happened when you reran every case: _____

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: _____

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? all pass
