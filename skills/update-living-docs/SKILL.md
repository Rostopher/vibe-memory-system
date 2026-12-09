---
name: update-living-docs
description: Quietly write back verified findings at delivery. Run a Digest (Dreaming, 整理项目记忆) on request or when the project's DIGEST.md is due. Respect user timing and deferral.
---

# Update Living Docs

Maintain verified project knowledge at work-unit boundaries. Keep default reading focused;
allow full-length explanations when they help future diagnosis, research or continuation.

## When to write

At the agreed delivery point, consolidate verified changes that will help the next
session into the relevant owner. Skip routine questions and separate maintenance
reports. If there is nothing durable to add, leave the documents alone.
Respect explicit timing, deferral, opt-outs and project-specific approval rules.
If a choice remains unresolved, record its status and ask only about the choice
when needed. Correct consequential stale claims against evidence. A memory update
does not authorize commits, deployment, or changes to the underlying work.

## Read the Installed Contract

1. Resolve the memory directory and entry from repository instructions. Prefer the installed
   `memory-docs/INDEX.md`; respect an existing registered layout such as `docs/README.md`.
   Do not rename a project's memory to satisfy a template. Use `init-memory` for first setup.
2. Read the entry and relevant target files, including their `role`, `not_for`, `update_mode`
   and optional health metadata. Do not preload all history.
3. Ground claims in code, tests, executed commands, artifacts and explicit user decisions.
   Distinguish observation, interpretation, proposal, implementation and verification.

For a substantial archive / compression pass, health repair or triggered historical question,
read [health-and-maintenance.md](references/health-and-maintenance.md) completely.
Pre-existing warnings do not authorize unrelated rewrites.

## Historical Retrieval

### When to run a Digest

An explicit request to “digest project memory” or “整理这段记忆” starts a pass now.
With a named topic, follow only its owners and sources. With no topic, start at the
project's normal entry and status page; follow the records needed to clarify current
work. A request to inspect or recommend changes only is read-only.

During routine writeback, fix a duplicate or obsolete state directly if it affects
the current task and the evidence settles it. On project entry, read only the schedule
at the top of the registered DIGEST.md, if present. When due, follow its rules in the
next writable session; check once even if several periods elapsed. Respect deferral
and read-only tasks. Advance the project check timestamp only after a completed
project-wide check. Log actual changes with before/after counts and archive destinations.
A manual topic pass does not postpone the scheduled project check.

For each topic, establish what the next reader needs to know and at what scope.
Merge equivalent claims while preserving unique qualifications and evidence. Move a
superseded state out of the current view, retaining a dated history or archive link.
Keep distinct branches, components and populations distinguishable. If evidence is
inconclusive, leave the discrepancy visible. Remove redundant text only after its
unique information and retrieval paths are accounted for; preserve unique source files.
Verify that a fresh reader can find both the current answer and its original basis.
When a second pass would yield the same answer and pointers, stop.

### Finding the evidence

Before asserting no prior work, reopening a route, reversing a stable choice, diagnosing
a regression or explaining history, search relevant topic terms and aliases across current
owners, full decision indexes, experiments, plans, archive routes and Git. Follow useful hits
through confirmation, closure or supersession; do not stop at a promising proposal or pilot.
The current view is intentionally incomplete as a historical catalog.

## Route Each Fact to One Detailed Owner

Paths below are relative to the project's actual memory root.

| Information | Primary owner |
|---|---|
| Project identity, structure and main workflow | `OVERVIEW.md` |
| Current project focus, recent meaningful milestones | `STATUS.md` |
| Module capabilities, blockers and local next steps | `detail_mem/PROGRESS.md` |
| Current rules and contracts | `CONVENTIONS.md` |
| Terms and definitions | `GLOSSARY.md` |
| Concept to 1–2 authoritative code entry points | `detail_mem/MAP.md` |
| Significant choice, applicability and rationale | `detail_mem/DECISIONS.md` current view + detail |
| Technical exploration outcomes and reopening conditions | Registered topic record |
| Research protocols, results and claim boundaries | Optional `research/EXPERIMENT_LEDGER.md` |
| Causal stage evolution | `HISTORY.md` or linked stage detail |
| Context required to continue unfinished work | `SHORT_MEMORY/` |
| Completed, rejected or superseded historical detail | `archive/` or a registered historical owner |
| Memory subdirectory routing | `DIRS.md` |

Do not turn each changed API, bug fix or probe into a MAP / STATUS / DECISIONS update.
Only update owners affected by the completed batch. Non-owners link to the explanation.
Test coverage maps belong with testing instructions; memory links to that maintained entry.

For decision details and session handoffs, use the per-entry Markdown fields in the installed memory
index if available. Start with the actual recording timestamp in ISO 8601 with a UTC
offset, then add relevant status, repository, branch, PR URL, commit SHA and evidence
link. Group Git references by repository. Use the revision that supports the claim;
identify a base commit and material uncommitted changes separately. For a retrospective
entry preserve a known event date separately from the recording time. Omit unavailable
or inapplicable fields. Follow the fields with free prose explaining the outcome,
rationale and limits. Reuse existing equivalent fields and link to this entry from
summaries. For research, follow the optional ledger's protocol and artifact fields. Keep existing entries readable without a bulk backfill.

Successful and failed exploration records should retain the goal, conditions, observations,
interpretation, limits, failure / stopping cause, reopening conditions, repository and code
revision, data / configuration and artifact pointers. A feasible but unintegrated demo is a
valid outcome. Distinguish blocked or inconclusive from disproven. Mark uncommitted state
truthfully and preserve necessary differences; do not invent revisions or commit without scope.

Long troubleshooting narratives, failed approaches, handoffs and historical explanations are
welcome when useful. Control writing frequency and default retrieval, not evidence length.
SHORT_MEMORY owns continuation detail, not another copy of current status. The optional
research ledger owns evidence, not current TODOs or live infrastructure state.

## Update Modes and Decision Lifecycle

- `rewrite`: replace the current snapshot, preserving frontmatter and useful historical sources.
- `patch`: update structured entries only where the batch changes them.
- `append`: preserve historical reasoning; add records, dated corrections or closure notes.
- DECISIONS retains the compatible `append` frontmatter with a mixed internal contract:
  patch the current view, lifecycle and lookup routes; append rationale. Keep relevant active
  and governing choices visible by applicability and scope, not by age alone.

The full ID registry need not stay in the default-read table. As it grows, keep searchable
topic indexes or individual records, route to them from DECISIONS, and preserve each ID,
keywords, replacement relationships and valid detail links. Never reuse an ID; namespace
colliding legacy IDs. Preserve old references with redirects or repair known callers.
Move details only after the live conclusion and historical retrieval path are secure.

Plans and pilots are not evidence of implementation. At closure, link the outcome to its
confirmation or superseding evidence. A partially replaced choice must retain its scope.

## Finish the update

1. Assemble the full work-unit outcome and separate stable facts, useful history, unfinished
   context and information with no lasting value.
2. Update the smallest sufficient set of canonical owners; keep the current answer visible.
3. Before compression, preserve stable conclusions and full useful evidence, add an archive
   manifest for multi-file bundles, and retain working retrieval links.
4. Register actual new memory directories in DIRS. Do not create ceremonial empty layers.
5. For ordinary edits, review the changed claims and links against their sources. After initialization, protocol migration, directory changes or bulk archiving, run the applicable project validator once if available. Run a baseline first only when distinguishing existing findings matters.

Never archive current blockers or active evidence to satisfy a length budget. HISTORY and
detail may be long; use topic / stage navigation when needed. Never invent completed work,
tests, rationale or priorities. Do not fill empty templates with the current maintenance task.

Report material corrections or limitations that affect the task. For an explicit memory maintenance request, summarize the changes and any checks performed.
