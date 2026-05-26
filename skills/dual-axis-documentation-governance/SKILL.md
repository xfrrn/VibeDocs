---
name: dual-axis-documentation-governance
description: Use when creating retained project documents, completing major features/refactors/severe bug fixes, recording engineering progress, or deciding whether DOCS_MAP.md/PROGRESS.md need updates
---

# Dual-Axis Documentation Governance

## Overview

Keep durable project knowledge discoverable without creating documentation running logs.

- `DOCS_MAP.md` is the spatial axis: where retained documents are and what topic/module/layer they belong to.
- `PROGRESS.md` is the temporal axis: what changed, when, why, impact, validation, and risks.

The two axes must be linked when retained documents or major progress are produced.

## When to Use

Use for:

- design docs, research notes, solution comparisons, technical plans, retrospectives;
- major features, key refactors, severe bug fixes, deployment/config/testing changes;
- reusable pitfalls, milestone progress, important engineering decisions;
- deciding whether `DOCS_MAP.md` or `PROGRESS.md` must be created or updated.

Do not use for low-risk changes that do not affect future understanding: typos, formatting, small copy/style tweaks, dead-code deletion, internal renames, or behavior-neutral lockfile updates.

Decision rule: record changes that affect architecture, key flows, component conventions, deployment/configuration, testing strategy, major decisions, severe bugs, or reusable pitfalls.

## Required Workflow

1. If a retained design/solution document is the basis for large coding work, create or update it before coding.
2. Finish the code or retained document change.
3. Run relevant validation.
4. If a retained `docs/` document changed, ensure root `DOCS_MAP.md` exists, has a suitable category, and links to it with a one-line purpose.
5. If work is major progress, a key deployment/config/testing change, or a reusable pitfall, ensure root `PROGRESS.md` exists and append a validated entry with a related link.
6. Report whether `DOCS_MAP.md` and `PROGRESS.md` were updated or skipped; when skipped, state the boundary reason for each.

If `DOCS_MAP.md` or `PROGRESS.md` is missing when required, create it from the base templates below. Do not invent shorter alternative base structures; copy the template headings and then replace placeholders with real project-specific content. If either exists, preserve existing content and supplement only missing structure. Never record work as completed progress before validation passes.

## Document Placement and Naming

Put retained documents under `docs/` by default:

- `docs/architecture/` — architecture, boundaries, core decisions.
- `docs/features/` — feature plans, flows, module descriptions.
- `docs/research/` — research, comparisons, selection rationale.
- `docs/ops/` — deployment, operations, environment, configuration.
- `docs/testing/` — testing strategy, QA, validation plans.
- `docs/postmortems/` — retrospectives, severe bugs, pitfall records.

Create missing directories automatically. Prefer filenames like `YYYY-MM-DD-topic.md` or `topic-purpose.md`. Avoid vague names like `notes.md`, `new-doc.md`, or `solution-1.md`.

## Update Existing vs Create New

Before creating a retained document, check whether an existing document covers the same topic.

- Same topic, same module, or clarification of an existing decision: update the existing document.
- New milestone, solution, module, design direction, or retrospective: create a standalone document.
- Replaced solution: do not silently overwrite history; mark the old conclusion as deprecated or replaced and link to the new document.
- Temporary analysis only useful for the current task: do not archive by default.

## DOCS_MAP.md Rules

`DOCS_MAP.md` is an index, not a knowledge dump. Each retained document entry needs a stable category, relative link, and one-line purpose.

Creating a retained document without updating `DOCS_MAP.md` is prohibited.

Base template when missing:

```markdown
# DOCS_MAP.md

This document is the spatial-axis map of project documentation. It indexes root-level governance documents and long-term/short-term documents under `docs/` by technical layer, module, and topic.

> Maintenance rule: After adding a retained `docs/` document, mount its relative-path link under the most appropriate category with a short one-line description.

## Project Governance and Documentation Index

- [README.md](README.md) — Project entry documentation.
- [CLAUDE.md](CLAUDE.md) — Standing collaboration rules for Claude Code in this project.
- [PROGRESS.md](PROGRESS.md) — Project development timeline that records milestones, progress, pitfalls, and validation results.
- [DOCS_MAP.md](DOCS_MAP.md) — Project documentation spatial-axis map.

## Architecture and Overall Design

- None.

## Business Modules

- None.

## Technical Research and Solution Comparison

- None.

## Operations, Deployment, and Configuration

- None.

## Testing, Quality, and Engineering

- None.

## Issue Retrospectives and Pitfall Records

- None.
```

When adding the first item to a `None.` category, replace `- None.` with the real entry.

Example entry:

```markdown
- [Cache Strategy Comparison](docs/research/cache-strategy-comparison.md) — Compares cache placement options and records the selected approach.
```

## PROGRESS.md Rules

`PROGRESS.md` is a timeline, not a design document. Add entries only after validation passes. Use local time accurate to the minute in `YYYY-MM-DD HH:MM` format.

Every entry must include a related link to a relevant `docs/` document, `DOCS_MAP.md` anchor, or root-level document.

Base template when missing:

```markdown
# PROGRESS.md

This document is the project development timeline. It records development progress, key decisions, pitfall retrospectives, and validation results by date and milestone.

> Maintenance rule: After completing a major iteration, refactor, severe bug fix, or key engineering change, update this file with a relative link to a `docs/` document, `DOCS_MAP.md` anchor, or related root-level document.

## Current Milestone

- Name: Initial project documentation governance
- Status: In progress
- Spatial-axis entry: [DOCS_MAP.md](DOCS_MAP.md)

## YYYY-MM-DD

### Title

- Time: YYYY-MM-DD HH:MM
- Progress: What was done and what result was achieved.
- Impact scope: Which modules, processes, configurations, or user paths were affected.
- Validation: What command was run, or what local validation was completed.
- Pitfalls/Risks: Problems encountered, solutions, and remaining risks; write “None” if there are none.
- Related documents: Links to `docs/` documents, `DOCS_MAP.md` anchors, or related root-level documents.
```

When appending an entry, use the current date heading. If the date heading does not exist, create it. Do not leave placeholder text in final entries.

## Bidirectional Linkage

If a detailed document exists under `docs/`:

- `DOCS_MAP.md` must link to it.
- `PROGRESS.md` should link to it or the relevant `DOCS_MAP.md` anchor when it corresponds to major progress.

If progress is recorded without a new `docs/` document, link to a relevant root-level document or `DOCS_MAP.md` anchor.

## Common Rationalizations

| Excuse | Reality |
| --- | --- |
| “The user only asked for one doc.” | Retained docs must be discoverable through `DOCS_MAP.md`. |
| “Putting it in `docs/` is enough.” | A folder is not an index; update `DOCS_MAP.md`. |
| “No code changed, so no progress entry.” | Important decisions/research can be project progress. |
| “Tests passed, so docs are overhead.” | Major validated work needs traceability. |
| “This is small.” | Skip only if it does not affect future understanding or reusable lessons. |
| “The index already exists.” | Existing files may still need missing categories, links, or date entries supplemented. |

## Final Check

Before finishing, check:

- Was validation run, or is this documentation-only validation?
- Did any retained `docs/` document change?
- Does `DOCS_MAP.md` need creation, missing structure, or a new link?
- Does `PROGRESS.md` need creation, a date heading, or a validated entry?
- Is skipping documentation justified by the small-change boundary?

Final response must state for both `DOCS_MAP.md` and `PROGRESS.md`:

- updated: list files;
- skipped: below recording threshold, with reason;
- skipped: exploratory/no durable knowledge produced, with reason.
