---
name: writeguard-unit-sequencer
description: Turn a unit plan, curriculum outline, rubric, or syllabus into a cohesive multi-lesson sequence (3 to 5 scaffolded tasks) of hidden wg-task/3 drafts inside WriteGuard. Use when a teacher wants to prep a week or unit of writing lessons in advance without manually creating each assignment in the UI.
---

Build a cohesive, classroom-tested sequence of `wg-task/3` assignments from a unit goal or syllabus and save each lesson as a **hidden, unreviewed draft** inside WriteGuard.

## Workflow

1. **Lock down the classroom scope in one quick check (skip questions already answered):**
   - Target class (`class_id` resolved via `list_classes`, asking only if multiple classes could apply).
   - Unit topic, grade / EAL language phase, and lesson count (default `3` or `4` lessons if the teacher says *"a week"* or *"unit"* without a number; cap a single pass at `6` drafts to stay well below the `30 writes / 10 min` limit).
   - Available session block length in minutes (e.g., `35`, `40`, `55` min; `wg-task/3` supports `1` to `240` min) and whether the final task in the sequence should use stricter assessment pasting rules (`paste_disabled` or `paste_same_page` vs. default `standard`).
2. **Fetch authoritative `get_task_spec` and inspect `references/unit-pacing-patterns.md` FIRST:**
   - Call `list_classes` to get the exact `class_id` UUID (and `get_class_facts` lightly only if checking existing task titles avoids duplicates).
   - Call `get_task_spec` once for the grade/level before designing JSON specs so all block types, limits, and fields strictly match the live server schema.
   - Read `references/unit-pacing-patterns.md` to calibrate lesson roles, pasting progression, and EAL scaffolding across the sequence.
3. **Preview the sequence BEFORE batch-creating (unless the teacher said `"save them all now"`):**
   - Present a crisp table showing for each lesson: `#`, `Title`, `Duration (min)`, `Pasting Policy`, `Blocks Used`, and `1-line I-Can Goal`.
   - Ask for a quick `"looks good — draft them"` go-ahead so the teacher controls what lands in WriteGuard Tasks.
4. **Save each approved lesson cleanly via `draft_task`:**
   - Create lessons in chronological order (`Lesson 1 -> Lesson N`), numbering titles cleanly (e.g., `Unit 2 · 01: ...`) so they sort clearly in the teacher's Tasks view.
   - Keep `instructions <= 600` chars, `1..12` parts per task, valid lowercase `id` values, explicit `"I can"` `ican` lines, pinned `ref` word banks/criteria where helpful, and clean separation of teacher `answer` / `why` / `wrong` keys.
   - If `draft_task` returns `spec_problems` on any lesson, repair and retry that lesson directly without asking the teacher to debug JSON.
5. **Close with an actionable preview checklist:**
   - Return a neat summary table of every saved `task_id` and `review_url`.
   - Explicitly remind the teacher that **all lessons were saved as hidden, unreviewed drafts (`is_active: false`)** — students see nothing until the teacher previews/marks each reviewed in WriteGuard Tasks (or stages them one by one via `propose_show_task` later).

## Strict Guardrails

- Never call `propose_show_task` immediately on newly created drafts (`draft_reviewed_at = null`); WriteGuard enforces teacher review in Tasks before any connector draft can be revealed.
- Never invent block properties outside `get_task_spec`, and never leak answer keys inside student-facing prompts or `wrong` hints.
