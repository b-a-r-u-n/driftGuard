# Stage 1 · Understand

**Goal and prompt.** Define the onboarding problem, evaluate alternatives,
set measurable MVP boundaries and design an anonymous public-repo study.
Start with a plan and stop before Stage 2.

**Settings.** Requested GPT-6.3-Astra with high effort for comparing
alternatives and identifying sampling bias. Actual runtime identifies as
GPT-6 family, exact variant and effort unverified. No Plan mode control
was available in this session. Used a written plan first.

## Working plan

1. Check primary sources for free alternatives and overlapping features.
2. Define user decisions, evidence requirements, scope cuts and acceptance targets.
3. Specify sampling, exclusions, denominators, manual review and privacy before scanning.
4. Verify the documents, record limitations and stop at the stage gate.

## Results

Work commit `3c084a72f34f7fa7d87179cddf4514ea70683e3a` added the
[brief](../docs/understand.md) and [protocol](../docs/study.md) and moved
the study file into the present layout in AGENTS.md. Updated the evidence
index, this note and the model log separately.

Web research found existing deterministic alternatives including agentslint
and docs-drift. Revised the initial paid-tool assumption into a testable
cross-guide repair task. Separated flagged repos from manually confirmed
drift to avoid overclaiming. No scans or usability trials took place.

PowerShell checks passed for relative Markdown links in docs and evidence,
seven rule rows, eight stage mappings, study placement, sample size and
synthetic rounding (7 of 24 gives 29.2%). Git whitespace checks passed.
These are document checks only. Application tests have no runner yet.
