# Release Notes

## v1.1.31
GH#1335 — run Stage 1, and stop promising a stage that does not exist.

STAGE 1 NOW RUNS. `topic-narrowing-prompt` was documented as "Stage 1: Topic Refinement" — "the pipeline begins by taking the student's initial topic idea and systematically narrowing it" — and invoked by nothing. It now runs first, on a backing skill named from the stage itself (`topic-refinement`); a skill resolves to exactly one prompt per workflow, so none of the three existing skills could host it.

AND THE NARROWED QUESTION IS NOW USED. Both downstream prompts took the BROAD subject area straight from the user, under the heading "Research focus" — the role a narrowed question fills. `thesis-statement-crafter` and `literature-map-builder` now declare a required `research_question` slot bound to Stage 1, and their broad-area input is gone: the user supplies it to Stage 1, which is where it belongs. The pipeline was already grading itself on this — its own quality gates say "After Stage 1: Research question must pass the specificity test", and the thesis prompt tests for specificity in step 2 — while building on the unnarrowed topic.

STAGE 5 NOW DESCRIBES WHAT RUNS. The prose named `paper-polisher` and claimed citation accuracy and argument coherence. That prompt was never invoked, while `language-polish` ran undocumented and did the language work. Stage 5 now documents `polish-language`, states plainly what it does NOT do, and the Stage 5 quality gate no longer promises a holistic checklist nothing applies. The `paper-polisher` node is removed; its path, blob and last SHA are recorded on GH#1405, which carries the question of whether a distinct review stage should exist. A stage shaped by a surviving artefact is a stage shaped by an accident.

A LEADING INSERTION IS NEVER LOCAL — worth having in writing, because this package demonstrated it twice in one change. The step that was first has properties that only held because it was first:

  1. `literature-map-builder` referenced no upstream output. Correct as step 1; a warning as step 2, the moment Stage 1 went in ahead of it.
  2. In the sibling `stakeholder-update-pipeline`, `executive-summary-writer` read `{{steps.previous.output}}`, which was harmless with no predecessor and silently repointed to an arbitrary parallel sibling once a stage was inserted ahead of it.

Anyone adding a Stage 0 to any pipeline should check what the former first step assumed.

KNOWN REMAINING POSITIONAL REFERENCE: `section-drafter` still reads `{{steps.previous.output}}`. It is not created or moved by this change — its immediate predecessor is unchanged — but it is the next instance of the hazard above, so anyone inserting a step ahead of the drafting stage must convert it first.

contents: skills 3 -> 4, prompts 5 -> 4, total unchanged at 13.

## v1.1.30
GH#1058 — the pipeline could not run. Literature mapping now runs before thesis construction, as the documented stages always said it did.

Thesis construction read the literature review's output while running *first*, so that reference could never resolve and the step halted before any work was done — the paper pipeline produced nothing. Two fixes, because reordering alone would only have moved the problem:

- **Stage order** — literature mapping (Stage 2) now runs before thesis construction (Stage 3), matching this workflow's own stage documentation.
- **Two mislabelled inputs** — the literature map's "research question" slot was wired to the *thesis* step, and the thesis's "research question" slot would have resolved to the literature map after the reorder. Both now take the subject area and discipline you supply directly.
- **A duplicate stage** — the literature-map document step named the literature-map prompt a second time, which the engine never ran. It is now a plain template step, matching the paper-template step beside it.

Behaviour change: the thesis statement is now informed by the literature map, which is what the pipeline always claimed. No input you provide today changes, and nothing is removed.

## v1.1.29
GH#845 — republish with American English (en-US) content, completing the source-only GH#805 flip that never reached the Hub. Copy only — no functional or behaviour change.

## v1.1.28
GH#745 — declare per-step `output: {name, type}` on every execution step (thesis/text, literature_map/text, draft/text, citations/list, paper_template/text, literature_map_doc/text, polished_paper/text, evidence_report/text, consistency_verdict/decision). Lights up the #744 rich flow-map with named, typed outputs. Content-only; no bindings or logic changes.

## v1.1.27
GH#645 Row 3b — migrate to K-037 dep-referenced schema. Strip 13 inline shared-content files and declare 13 hub-shared deps (UUID id + slug name + version + checksum from `gen-dep-checksums.mjs`). Closes pre-Step-3 inline-vendoring for this bundle.

## v1.1.26
Wave 2: re-signed with canonical engine signing pipeline.

## v1.1.25
Tags migrated inline into manifest (GH#586). tags.yaml retired.

## v1.1.24
Bundle re-signed with canonical engine signing pipeline (Wave 2 migration).

## v1.1.23
Signature fix — RELEASE_NOTES.md now included in integrity checksum.

## v1.1.22
Initial catalog release with full structural and content-quality validation. All scanner checks pass.
