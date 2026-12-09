---
name: init-memory
description: Cold start project memory, backfill missing project decisions from relevant sessions, or migrate an installed memory protocol. Use for requests such as “初始化项目记忆”, “冷启动”, or “从以前的会话回填这个决定”. Use update-living-docs for routine writeback and Digest of existing records.
---

# Init Memory

Turn installed `memory-docs/` templates into truthful, concise project memory
without losing useful source detail.

## Required Reference

Before initializing or migrating memory, read
`references/memory-architecture.md` completely. It defines ownership,
distillation, archive bundles, conflict handling, and the optional research
ledger.

## Workflow

### Choose the starting point

- **New project.** On “initialize project memory”, inspect the repository and the user's brief.
  If little has happened yet, record the known goal, entry points and first agreed step.
  Leave unknowns open and skip session search.
- **Established project adopting memory.** The same request starts from existing code,
  docs, artifacts and Git. Identify questions that would change how someone continues
  the work, then use scoped session backfill for the unanswered ones.
- **Existing memory with a specific gap.** “Backfill why we chose X” goes straight to
  that question. Preserve initialized files and skip the full initialization workflow.
  A request merely to explain a past decision calls for a read-only answer.

First distinguish an absent or placeholder memory system from a newly created *project*.
An ordinary visit to either project does not start initialization. An explicit request
to install **and initialize** it covers both steps.

### Session backfill

1. Identify the repository, relevant subproject and known worktrees. Start with a
   concrete clue from the current work: a PR, old feature name, artifact or branch.
2. Search the available local session index (e.g. Codex or Pi) for matching threads.
   Open the relevant turns and follow later corrections. Match the work itself when a
   thread started in a parent directory; omit unrelated projects and private details.
3. Use direct user statements for intent. Check implementation against a diff, merge
   against Git, and experiments or deployment against their actual results. An assistant's
   earlier summary alone is a lead. If history is unavailable, continue from repository
   evidence and identify any consequential gap.
4. Patch the existing owner, keeping the event date separate from today's recording time.
   Retain a useful source pointer (session and turn, commit or artifact). If the owner
   already answers the question with that evidence, finish without a duplicate entry.
   Stop once the question is resolved or the available leads are exhausted.

An explicit initialization or protocol-migration request authorizes that work without another
memory closeout question. Installation alone is not a standing instruction to rewrite memory.
Preserve later choices to defer updates or let the user summarize a discussion themselves.

### 1. Confirm the installed contract

1. Resolve the memory root and entry from repository instructions. Prefer `memory-docs/INDEX.md`;
   accept an existing registered entry such as `docs/README.md`. If none exists, use the
   installer within the authorized setup scope rather than inventing a parallel layout.
2. Read `AGENTS.md`, the actual memory entry and relevant standard-file frontmatter.
3. Classify the installed memory as:
   - **template**: mostly placeholders;
   - **partial**: real content mixed with placeholders;
   - **initialized**: substantial project-specific content.
4. If memory is already initialized, preserve it and use `update-living-docs`
   unless the user requests a migration or scoped backfill.
5. For an explicit migration of initialized memory:
   - replace generic confirmation and before/after validator boilerplate with work-unit writeback and checks appropriate to the change; preserve deliberately chosen local approval policies and registered paths;
   - never use template replacement to perform the migration;
   - preserve current owners, frontmatter, custom directories, and project rules;
   - merge the work-unit writeback, retrieval and lifecycle rules into the actual
     `AGENTS.md`, memory entry and related protocol owners; retain project business contracts;
   - add the decision registry progressively from existing stable IDs and
     high-signal current decisions rather than rewriting all history at once;
   - archive detail only after its live conclusion and pointer are secure;
   - keep old IDs searchable through topic indexes without retaining every row in the current view;
   - do not migrate `_test_` scripts or fill all test gaps unless separately requested.

### 2. Establish repository truth

- Inspect repository instructions and the worktree before editing.
- Inventory initial briefs, plans, READMEs, notes, existing docs, code entry
  points, configuration, tests, artifacts, and relevant Git history.
- Separate verified facts from proposals, assumptions, stale statements, and
  unresolved conflicts.
- Treat plans as proposals unless code, artifacts, decisions, or later records
  confirm their execution and outcome.
- Record where important claims came from. Do not silently choose between
  conflicting sources.
- Exclude secrets, private environment files, generated/vendor trees, large
  datasets, and unrelated repositories.

Use Git confidence carefully:

- **high**: valid recent history aligned with a mostly clean tree;
- **medium**: valid but sparse, old, or moderately dirty history;
- **low**: no usable history or a broadly dirty tree.

Git supports observed history; it does not prove current intent, priorities, or
blockers.

When deciding whether work happened before, whether an old route should reopen,
why a decision exists, or which of several historical outcomes is final, use
the bounded historical retrieval gate in `references/memory-architecture.md`.
Do not preload the complete archive or stop at the first matching plan. Search
archive filenames and manifests first; use matching flat archive notes as a
bounded fallback when no manifest routes the topic.

### 3. Define ownership before writing

- Give every recurring question one detailed owner.
- Keep the standard framework files compact.
- Put module detail in `detail_mem/` and register semantic custom directories in
  `DIRS.md`.
- Do not add optional owners unless the information recurs, changes on a
  distinct cadence, or needs a distinct verification method.
- For research projects with repeated experiments, copy
  `assets/research/EXPERIMENT_LEDGER.md` to
  `memory-docs/research/EXPERIMENT_LEDGER.md` and register `research/` in
  `DIRS.md`.

### 4. Confirm material unknowns

Before writing, summarize the inferred project identity, main workflow,
modules, conventions, Git confidence, source conflicts, and important unknowns.

Ask only when an unknown would materially change the project description or
overwrite real content. If the user requested autonomous initialization, mark
the fact `Unknown / needs confirmation` instead of guessing.

### 5. Initialize the standard layers

Process files in this order:

1. `OVERVIEW.md` (`rewrite`): identity, goals, workflow, major areas, stack.
2. `detail_mem/MAP.md` (`patch`): concepts or artifacts to 1–2 authoritative
   entry files, never a full inventory.
3. `CONVENTIONS.md` (`patch`): observed or user-confirmed hard rules.
4. `GLOSSARY.md` (`patch`): domain-specific meanings only.
5. `detail_mem/PROGRESS.md` (`patch`): module-level implementation state.
6. `STATUS.md` (`rewrite`): project-level current focus, recent milestones,
   next actions, and blockers.
7. `HISTORY.md` (`append`): evidence-backed stages and turning points.
8. `detail_mem/DECISIONS.md` (`append`): build the compact decision registry,
   then append detail for choices whose alternatives and reasons are known.
9. `DIRS.md` (`patch`): actual detailed-memory directories.

Leave `INDEX.md`, `SHORT_MEMORY/README.md`, and `archive/README.md` as protocol
files unless the structure itself changed. During first initialization, replace
template entries even in patch/append files; afterwards obey update modes.

If the project adopts DIGEST.md, link it from the actual memory entry. For a
new project, set the initial check time at completion. For existing real memory
with no baseline, leave it due for a first check; preserve any established
schedule and timestamps during migration.

### 6. Preserve source detail

- Keep active detailed evidence in its working source or a registered detailed
  owner.
- When source material becomes completed, superseded, rejected, or too detailed
  for the live surface, first distill stable conclusions into owners.
- Then preserve multi-file source detail in
  `memory-docs/archive/YYYYMMDD_topic/` with a manifest.
- Give every manifest non-empty provenance fields, a valid local Markdown link
  back to the distilled owner, natural retrieval terms, and a reopen condition.
- Link a live summary to the archive when the detail remains useful.
- Never archive an unresolved blocker or operational fact still needed today.

### 7. Validate

For a standard installation, run the installed validator once after initialization or migration. For a custom layout, use its applicable project check.

```bash
python3 .memory-docs-tools/validate_memory_docs.py .
```

Repair initialization-caused errors and high-signal warnings. Treat warnings as
prompts for judgment, not instructions to delete useful context.

## Safety Rules

- Merge with existing content; never overwrite it blindly.
- Preserve provenance, disagreement, and uncertainty.
- Never fabricate status, completion, validation, decisions, or rationale.
- Never infer current state from a proposal or pilot alone; preserve an explicit
  closure or superseded pointer for completed or abandoned plans.
- Do not move active evidence to archive merely to reduce line count.
- Use the project's primary language.

## Completion Report

Report initialized and preserved files, ownership decisions, optional owners
created or omitted, archived source detail, unresolved conflicts, Git
confidence, and validation results.
