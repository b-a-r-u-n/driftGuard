# Stage 1 · Who needs DriftGuard?

**Decision to test.** Can a maintainer use one report to fix stale instructions
for contributors and coding agents before merging a change? We have evidence
of competing solutions, but no measured prevalence or user interviews yet.

Imagine a maintainer renames a test script from `verify` to `check` and updates
CI. The build passes. A contributor follows the README and an agent follows
the development guide. Both still try the old name. A useful finding points
at each stale line, identifies the manifest searched, and suggests checking
the current script list. A matching name alone cannot prove equivalent behavior.

| User | Decision the report should support |
| --- | --- |
| Solo maintainer reviewing a change | Which specific instructions need edits before merge? |
| First-time contributor inspecting a public project | Which setup steps should I verify before trying them? |
| Developer delegating to an agent | Do the listed build targets and folder map still match this checkout? |

## What already exists

The following describes published capabilities, with no comparative benchmark.

| Alternative | Evidence and implication |
| --- | --- |
| [agentslint](https://github.com/jyablonski/agentslint) | Checks AGENTS.md paths, internal links and command targets. A team focused solely on agent instructions may already be served. |
| [docs-drift](https://hermes-agent.nousresearch.com/marketplace/docs-drift) | Offers offline Markdown checks for scripts, Make targets, environment names and files. Determinism and zero API cost are already available. |
| [Lychee](https://github.com/lycheeverse/lychee/blob/master/README.md) | Supports offline links and fragments. Prefer this specialized option if broken links are the only concern. |

These examples challenge the assumption that paid tools dominate. The proposed
advantage is one public URL preview and a matching local CLI report across
README, setup guides and AGENTS.md. Test whether showing the same mismatch
in both guides helps users repair both. Avoid claiming uniqueness or market share.

## Minimum useful scan

Start with small single-root JS, TS and Python projects. Accept local paths
in the CLI and public GitHub URLs in the web app and CLI. Keep local files
on the developer's machine. Read text only, never run scanned code.

| Check | Evidence to compare | Limit on conclusions |
| --- | --- | --- |
| Commands | Explicit npm scripts and literal Make targets against declarations | Existence cannot establish successful execution. Skip generated targets and ambiguous working directories. |
| Paths | Explicit repository file and directory references against the tree | Exclude placeholders and generated output examples. |
| Environment | Literal process.env and Python os.environ names against docs and .env.example, in both directions | Show names only. Treat framework injection and dynamic access as uncertain. |
| Runtime | Explicit Node or Python versions against engines, .nvmrc or Docker base tags | Compare compatible ranges where supported. Surface conflicting sources separately. |
| Ports | Stated service ports against literal listeners or Docker EXPOSE | Host mappings can legitimately differ. Require matching service context. |
| Links | Relative Markdown destinations and fragments against files and headings | Skip external URLs and unsupported heading conventions. |
| Agent instructions | Build and test commands and explicit folder maps against declarations and tree | Reuse underlying checks and count each occurrence once. |

Every finding needs a file, line, severity, observed claim, comparison evidence
and actionable suggestion. For missing documentation cite the code line and
list the documents searched. Reserve blocking findings for clear contradictions.
Explain skipped checks and keep ambiguous cases out of blocking CI. Propose
0 for no detected drift and 100 for maximum drift. Stage 3 defines scoring,
coverage handling and the planned-section exemption. Never score a failed scan as clean.

Defer accounts, saved reports, MongoDB, private access, paid APIs, deep parsing,
complex workspaces and automatic edits. A later PR proposal requires human review.

## Proposed acceptance targets

These targets are unmeasured. Record failures alongside passes.

| Measure | Acceptance test |
| --- | --- |
| Detection | For every family, catch two seeded mismatches and leave two corresponding valid examples clean. Include both environment directions and both agent checks. |
| Report consistency | For the same fixture snapshot, CLI and web produce identical finding locations, severities, fixes and score on three runs. All findings contain evidence. |
| Speed | On a documented machine, median local check under 3 seconds across five runs on 1,000 text files totaling 5 MiB. Measure remote download separately. |
| Usability (anecdotal) | In a timed exercise, at least two of three first-time users locate and correct both stale instructions within five minutes without coaching. If recruitment fails, mark untested. |
| Noise | At least 90% of manually reviewed blocking findings confirmed in the study. Publish counts and mark fewer than 20 reviewed as insufficient evidence. |
| CI | A seeded stale script fails DriftGuard's own build and the corrected fixture passes. |

The [study protocol](study.md) measures flags and review outcomes separately.
If most flags are ambiguous, narrow the relevant rules before expanding scope.
If few repos contain AGENTS.md, limit claims about agents to fixture coverage.
