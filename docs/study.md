# DriftGuard pilot · protocol before collection

**Status — no repositories scanned.** Run once during Ship after testing the
core. The question is what fraction of this sample has at least one finding.
No target prevalence is required for success.
This pilot sample is not representative of GitHub.

## Select before inspecting results

1. Record UTC collection time, checker commit, enabled rules, limits and
   settings. Freeze them for the run. Use GitHub repository search separately
   for JavaScript, TypeScript and Python. Substitute each language for LANG in
   `language:LANG is:public fork:false archived:false stars:10..500 size:10..5000`.
   Request the first 100 sorted by most recently updated, descending.
2. Preserve returned order within each language. Deduplicate by repository
   ID across lists in the order above. Use only the first qualifying repo
   per owner across the sample. Require a root Markdown README and either
   a root package manifest for JS/TS or pyproject.toml, setup.py or
   requirements.txt for Python. Do not select on AGENTS.md presence or findings.
3. Choose the first eight eligible snapshots per language, targeting 24.
   Record exclusion counts by reason. Freeze default-branch revisions locally
   before viewing reports. Use read-only public archives and never install
   dependencies or execute content. Keep identifying metadata out of Git.
4. Retry transient acquisition failures twice with backoff. Respect rate
   limits. Record final failures separately. Replace failed or incomplete
   scans in list order within the same group until eight complete or the
   pool runs out. Never replace a completed scan based on its findings.
   If fewer than 20 complete, report an incomplete pilot and the shortfall.

## Count and review

Count each completed repo once. A complete scan finishes all applicable
enabled checks without truncation or errors. Record unsupported patterns and
inapplicable checks separately. A scan with no evaluable claims is inconclusive,
excluded and replaced. Report the number of repos excluded for having no
evaluable claims, including a count of zero. A finding means a reported drift item of any severity,
excluding skips and diagnostics. Use the frozen report before manual review.

**Primary percentage** = 100 × completed repos with at least one finding /
all completed repos. Publish numerator, denominator and percentage to one
decimal place. A zero denominator means unavailable. Never average group rates.

Manually review every finding against its source and comparison evidence.
The initial review uses no finding sampling.
Classify each as confirmed, false positive or uncertain. For example, a
documented host port mapped to a different container port is valid. An
unresolved service mapping is uncertain. Keep both in the primary measure.
Report separately the share of completed repos with a confirmed mismatch,
confirmed blocking findings divided by all reviewed blocking findings,
and repos with agent-specific flags divided by repos containing AGENTS.md.
Give raw counts for each and mark empty denominators unavailable.

### Repeat review

At least seven days after completing the initial review, the same reviewer
will re-label a random 20% of all findings without seeing their original
labels. Draw without replacement, round the sample size up and record the
seed, anonymized finding IDs, dates and both labels. Report exact agreement
as matches divided by re-labeled findings, with counts and percentage. If
there are no findings, report agreement as unavailable. Keep the original
labels for the primary analysis. Mark agreement pending until review is complete.

## Evidence and limits

Save anonymized row-level data in the Evidence Pack during Ship. Use random
study IDs, language group, completion status, coarse failure reason, agent
file presence, applicable checks and per-rule counts including zeros. Keep
one related row per finding with rule, severity, blocking status, document
type, review label and reason category. Include run metadata and selection
counts. Recompute aggregates from these rows and reconcile totals before publishing.

Exclude names, URLs, source text, file paths, environment values, repository
hashes and identifying logs from public data. Keep any temporary ID mapping
outside the repository and discard after review. Aggregates can be audited,
but the exact sample cannot be independently reconstructed from public rows.

This small activity-ranked sample favors recently updated, documented projects
within fixed size and star bands. Search order changes. One reviewer can err.
Static checks miss unsupported syntax and a clean report cannot establish
correct setup. The study estimates neither ecosystem prevalence nor recall,
time saved or actual onboarding failures.
