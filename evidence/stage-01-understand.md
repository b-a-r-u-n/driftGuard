# Stage 1 · Understand

**Goal and prompt.** Define the onboarding problem, evaluate alternatives,
set measurable MVP boundaries and design an anonymous public-repo study.
Start with a plan and stop before Stage 2.

**Settings.** The Stage 1 and review turns ran on `gpt-6.3-astra` at
`low` reasoning effort. High was requested for comparing alternatives
and identifying sampling bias but did not take effect. Used a written
plan first. The chat did not expose native Plan mode or `/status`.

**Source.** Verified the model and effort in the local session log's
`turn_context` records during review. The log stays local.

`%USERPROFILE%\.codex\sessions\2026\12\13\rollout-2026-12-13T18-44-17-01a26f8a-308b-7601-813e-a1cc562dcceb.jsonl`

## Working plan

1. Check primary sources for free alternatives and overlapping features.
2. Define user decisions, evidence requirements, scope cuts and acceptance targets.
3. Specify sampling, exclusions, denominators, manual review and privacy before scanning.
4. Verify the documents, record limitations and stop at the stage gate.

## Results

Work commit `3c084a72f34f7fa7d87179cddf4514ea70683e3a` added the
[brief](../docs/understand.md) and [protocol](../docs/study.md).
AGENTS.md now lists the study protocol alongside the existing documents. Updated the evidence
index, this note and the model log separately.

Web research found existing deterministic alternatives including agentslint
and docs-drift. Revised the initial paid-tool assumption into a testable
cross-guide repair task. Separated flagged repos from manually confirmed
drift to avoid overclaiming. No scans or usability trials took place.

PowerShell checks passed for relative Markdown links in docs and evidence,
seven rule rows, eight stage mappings, study placement, sample size and
synthetic rounding (7 of 24 gives 29.2%). Git whitespace checks passed.
These are document checks only. Application tests have no runner yet.

## Review

Clarified the pilot's limits, full initial review, exclusion counts and
delayed repeat review. Labeled the three-person exercise anecdotal.
Corrected the settings using session metadata instead of assuming the
requested effort took effect.
