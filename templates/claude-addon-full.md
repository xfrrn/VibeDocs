---

# Documentation Governance Add-on: Dual-Axis Decoupling, Spatiotemporal Linkage

This project uses a dual-axis documentation workflow:

- `DOCS_MAP.md` is the spatial index: where retained documents are and what topic/module/layer they belong to.
- `PROGRESS.md` is the temporal log: what changed, when, why, impact, validation, and risks.

## When to Apply

Apply this workflow when Claude:

- creates or updates retained design documents, technical plans, research notes, solution comparisons, or retrospectives;
- completes major features, key refactors, severe bug fixes, deployment/configuration changes, testing strategy changes, or important engineering changes;
- records reusable pitfalls, important decisions, or milestone-level progress.

Do not create documentation running logs for low-risk changes such as typos, formatting, small copy/style tweaks, dead-code deletion, internal renames, or behavior-neutral lockfile updates.

Judgment rule: record changes that affect future understanding of architecture, key flows, component conventions, deployment/configuration, testing strategy, major decisions, severe bugs, or reusable pitfalls.

## Required Files

When this workflow is triggered, ensure root `DOCS_MAP.md` and `PROGRESS.md` exist. If missing, create base versions automatically. Preserve existing content and only add missing structure or new entries.

## Document Placement

Retained documents go under `docs/` by default:

- `docs/architecture/` - architecture, boundaries, core decisions.
- `docs/features/` - feature plans, flows, module descriptions.
- `docs/research/` - research, comparisons, selection rationale.
- `docs/ops/` - deployment, operations, environment, configuration.
- `docs/testing/` - testing strategy, QA, validation plans.
- `docs/postmortems/` - retrospectives, severe bugs, pitfall records.

Create missing subdirectories automatically. Prefer short lowercase filenames like `YYYY-MM-DD-topic.md` or `topic-purpose.md`; avoid vague names like `notes.md`, `new-doc.md`, or `solution-1.md`.

## Execution Order

1. If a retained design/solution document is the basis for large coding work, create or update it before coding.
2. Complete the code or document change.
3. Run relevant validation.
4. If a retained `docs/` document was created or updated, update `DOCS_MAP.md` with a suitable category, relative link, and one-line purpose.
5. If the work is major progress, a key deployment/config/testing change, or a reusable pitfall, update `PROGRESS.md` after validation passes with a related link to a retained document, `DOCS_MAP.md` anchor, or relevant root file.
6. Report whether `DOCS_MAP.md` and `PROGRESS.md` were updated or skipped; when skipped, state the boundary reason for each.

If `DOCS_MAP.md` or `PROGRESS.md` already exists, preserve existing content and supplement only missing structure. Never record work as completed progress before validation passes.

## DOCS_MAP.md Rules

`DOCS_MAP.md` is an index, not a knowledge dump. Each retained document entry needs a relative link, stable category, and one-line purpose.

```markdown
## Technical Research and Solution Comparison

- [Cache Strategy Comparison](docs/research/cache-strategy-comparison.md) - Compares cache placement options and records the selected approach.
```

Creating a retained document without updating `DOCS_MAP.md` is prohibited.

## PROGRESS.md Rules

`PROGRESS.md` is a timeline, not a design document. Use local time accurate to the minute in `YYYY-MM-DD HH:MM` format.

```markdown
### Title

- Time: YYYY-MM-DD HH:MM
- Progress: What was done and what result was achieved.
- Impact scope: Which modules, processes, configurations, or user paths were affected.
- Validation: What command was run, or what local validation was completed.
- Pitfalls/Risks: Problems encountered, solutions, and remaining risks; write "None" if there are none.
- Related documents: Links to `docs/` documents, `DOCS_MAP.md` anchors, or related root-level documents.
```

If a detailed document exists under `docs/`, `DOCS_MAP.md` must link to it and `PROGRESS.md` should link to it or the relevant `DOCS_MAP.md` anchor when it corresponds to major progress. Every `PROGRESS.md` entry must include a related link to a relevant `docs/` document, `DOCS_MAP.md` anchor, or root-level document.

## Final Check

Before finishing, Claude must check whether validation ran, whether retained documents changed, whether `DOCS_MAP.md` needs synchronization, whether `PROGRESS.md` is required, and whether skipping documentation is justified by the small-change boundary.
