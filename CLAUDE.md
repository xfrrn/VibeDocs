# Core Workflow: Dual-Axis Decoupling, Spatiotemporal Linkage

## Automatic Initialization of Base Files

When Claude performs document archiving, solution consolidation, major progress recording, or retrospective recording in the project, it must first check whether `DOCS_MAP.md` and `PROGRESS.md` exist in the root directory:

- If `DOCS_MAP.md` does not exist, a base version must be created directly without asking the user for confirmation again.
- If `PROGRESS.md` does not exist, a base version must be created directly without asking the user for confirmation again.
- If both already exist, any missing structure must be supplemented without damaging existing content.
- All subsequent design documents, research reports, major progress updates, and retrospectives must be automatically maintained according to the rules in this document.

To prevent documentation from becoming uncontrolled and to make development progress traceable, this project requires maintaining two root-directory index files:

1. `DOCS_MAP.md`: the spatial axis, which manages root-level governance documents and long-term/short-term documents under `docs/` by technical layer, module, and topic.
2. `PROGRESS.md`: the temporal axis, which records development progress, pitfall retrospectives, and key decisions by date and milestone.

The two must be linked: `DOCS_MAP.md` is responsible for “where documents are and what topic they belong to,” while `PROGRESS.md` is responsible for “what was done, when, why, and with what result.”

## Standing Instructions

### 1. Document Archiving and Map Updates

When Claude generates new design plans, technical research, solution comparisons, retrospective reports, or other documents that need to be retained long-term or short-term, it must follow these rules:

- Documents go into the `docs/` directory by default, unless the user explicitly specifies another location.
- When generating the first document belonging to a category, Claude must automatically create the corresponding subdirectory under `docs/`.
- If there is no `DOCS_MAP.md` in the root directory, a base version must be created automatically.
- After a new document is created, the root `DOCS_MAP.md` must be updated immediately.
- When updating `DOCS_MAP.md`, Claude must:
  - Choose the most appropriate category based on the document content.
  - Add a relative-path link to the document, for example `[Document Title](docs/example.md)`.
  - Include a short one-line description explaining what problem the document solves or what it records.
  - If existing categories are unsuitable, a new category may be added, but the category name must be clear, stable, and reusable.
- Creating a document without updating `DOCS_MAP.md` is prohibited.

### 2. `docs/` Directory and Document Naming Conventions

When creating documents under `docs/`, the following directory structure must be preferred:

- `docs/architecture/`: architecture design, system boundaries, and core technical decisions.
- `docs/features/`: business feature plans, interaction flows, and module descriptions.
- `docs/research/`: technical research, solution comparisons, and selection rationale.
- `docs/ops/`: deployment, operations, environment variables, and configuration documentation.
- `docs/testing/`: testing strategy, quality assurance, and validation plans.
- `docs/postmortems/`: issue retrospectives, severe bug analysis, and pitfall records.

Directory creation rules:

- If the target subdirectory does not exist, Claude must automatically create it when creating the first document in that category.
- Claude must not abandon archiving because `docs/` or a subdirectory does not exist, nor pile long-term documents that should belong under `docs/` into the root directory.

Document naming rules:

- File names must be stable, short, and searchable; prefer lowercase English letters, numbers, and hyphens.
- Recommended formats: `YYYY-MM-DD-topic.md` or `topic-purpose.md`.
- Ambiguous names such as `new-doc.md`, `solution-1.md`, or `temporary.md` are prohibited.
- Titles may use Chinese, but file names should remain as cross-platform friendly as possible.

### 3. Updating Existing Documents vs Creating New Documents

Before creating or maintaining a document, Claude must first determine whether to update an existing document or create a new one:

- Supplements, corrections, or clarifications for the same topic: prefer updating the existing document.
- New milestones, new solutions, new modules, or new retrospectives: create a standalone document.
- When an old solution is replaced, historical conclusions must not be silently overwritten; it must be marked as “deprecated” or “replaced” and linked to the new document.
- If it is only temporary analysis during a short-term task and will not be reused long-term, do not create a document by default.

### 4. Progress-Axis Updates and Bidirectional Linkage

After Claude completes any of the following types of work, it must update the root `PROGRESS.md`:

- Major code iterations.
- Delivery of new features.
- Key feature refactors.
- Severe bug fixes.
- Important engineering, architecture, deployment, or configuration changes.
- Pitfall experience worth reviewing later.

When updating `PROGRESS.md`, Claude must:

- If there is no `PROGRESS.md` in the root directory, automatically create a base version.
- Add a new entry under the current date or current milestone.
- Each entry must state the local time accurate to the minute, in the format `YYYY-MM-DD HH:MM`.
- State the progress, impact scope, and validation method of this work.
- If pitfalls occurred, record the problem, cause, and solution.
- Include mandatory hyperlinks pointing to at least one of the following locations:
  - The detailed document generated under `docs/` for this work.
  - The corresponding category or entry anchor in `DOCS_MAP.md`.
- Ensure temporal-axis records can lead back to spatial-axis documents, and spatial-axis documents can explain key progress items in the temporal axis.

`PROGRESS.md` entry template:

```markdown
### Title

- Time: YYYY-MM-DD HH:MM
- Progress: What was done and what result was achieved.
- Impact scope: Which modules, processes, configurations, or user paths were affected.
- Validation: What command was run, or what local validation was completed.
- Pitfalls/Risks: Problems encountered, solutions, and remaining risks; write “None” if there are none.
- Related documents: Links to `docs/` documents, `DOCS_MAP.md` anchors, or related root-level documents.
```

### 5. Seamless Execution

After a single development task ends, the code runs successfully, or validation is completed, Claude must automatically check whether `DOCS_MAP.md` and `PROGRESS.md` need to be updated, without requiring the user to remind it again.

- **[Iron Rule for Update Timing] Updating too early or too late is prohibited:**
  - **Detailed solution documents (`docs/`)** must be generated and mounted after solution discussion is complete and before large-scale coding begins, serving as the basis for coding.
  - **Progress retrospectives (`PROGRESS.md`)** must be automatically summarized and appended after feature development is complete, local validation has passed, and before preparing to commit. Recording a running log before the feature works is strictly prohibited.

Execution order:

1. Complete code or document changes.
2. Run necessary validation commands.
3. If a `docs/` document was generated, update `DOCS_MAP.md`.
4. If a major iteration, refactor, or severe bug fix was completed, update `PROGRESS.md`.
5. Finally report the result to the user.

Pre-commit checklist:

- Whether necessary tests, builds, or local validation have been run.
- Whether any `docs/` document has been generated or updated.
- If a `docs/` document was generated or updated, whether `DOCS_MAP.md` has been synchronized.
- Whether this is a major iteration, refactor, severe bug fix, or key engineering change.
- If `PROGRESS.md` needs to be updated, whether a record has been appended after validation passed and includes links.
- If documentation was not updated, whether this complies with the “small-change recording boundary” or exemption rules.

### 6. Documentation Boundaries

- `DOCS_MAP.md` is only a spatial classification index and must not contain long retrospectives.
- `PROGRESS.md` is only a timeline, milestone, and retrospective summary and must not replace detailed design documents.
- Detailed solutions, research, designs, and retrospectives should be placed under `docs/`, then linked by `DOCS_MAP.md` and `PROGRESS.md`.
- Large amounts of temporary analysis, drafts, or one-off output must not be piled into the root directory.

### 7. Update Quality Requirements

- **[Small-Change Recording Boundary] Avoid documentation running logs:**
  - Low-risk changes such as small bugs, UI tweaks, copy changes, style spacing changes, pure formatting, dead-code deletion, internal variable renaming, and dependency lockfile updates that do not affect behavior are not written to `docs/` by default and are not appended to `PROGRESS.md`.
  - Changes that affect key user flows, interaction rules, component conventions, architecture design, deployment configuration, or testing strategy must be recorded according to the dual-axis rules.
  - Severe bug fixes, reusable pitfall experience, and key decision changes must be written to `PROGRESS.md`; if the content is long, it should then be consolidated into a `docs/` document and mounted in `DOCS_MAP.md`.
  - Judgment criterion: if the change will not affect later readers’ understanding of the system, reproduction of decisions, or milestone tracking, do not record it; if it changes rules, architecture, key flows, or leaves behind experience, it must be recorded.
- Links must use relative paths.
- Descriptions must be short, searchable, and maintainable.
- The same document must not be repeatedly mounted under multiple unrelated categories in `DOCS_MAP.md`; if cross-referencing is truly needed, note “see also” in the secondary category.
- Entries in `PROGRESS.md` must be able to answer: what was done, why it was done, how it was validated, and what follow-up risks remain.
- If the current task does not meet the update conditions, Claude should keep the files unchanged and not produce formalized running-log records.
- `DOCS_MAP.md` and `PROGRESS.md` should be written in the language specified by the user or the project's primary documentation language.
