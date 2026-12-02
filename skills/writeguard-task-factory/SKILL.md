---
name: writeguard-task-factory
description: Design and save a new WriteGuard classroom assignment as a hidden draft from a teacher's lesson idea, prompt, worksheet, or rubric. Use when a teacher wants to draft, convert, or scaffold a writing task or quiz inside WriteGuard without manually building forms in the UI.
---

Turn a teacher's rough teaching idea into a clean, classroom-ready `wg-task/3` assignment saved as a hidden draft inside WriteGuard.

## Workflow

1. **Gather only missing classroom parameters before fetching/drafting:**
   - Target class (name or section, if not already known).
   - Grade / age level or language phase (e.g., Grade 8, EAL Phase 4).
   - Writing goal and lesson duration (`minutes`, `1` to `240`).
   - Pasting policy if non-default (default `"standard"`; alternatives include `"paste_disabled"`, `"paste_same_page"`, `"paste_tracked"`, or `"open"` — confirm only if the prompt mentions strict test conditions).
2. **Fetch live class IDs and the authoritative `wg-task/3` spec FIRST:**
   - Call `list_classes` to locate the exact `class_id` UUID.
   - Call `get_task_spec` (passing `grade` if known) BEFORE writing any JSON spec, so block names, field limits, and schema constraints match the live server exactly.
3. **Read `references/task-quality-checklist.md` and craft a concise, EAL-friendly `wg-task/3` spec:**
   - Set `"schema": "wg-task/3"`, concise `"title"` (<= 120 chars), accurate `"intent"`, clear student `"instructions"` (<= 600 chars), and `1` to `12` purposeful `"parts"`.
   - Place part-level flags (`"pin"`, `"check"`) on the part object and block-specific fields (`"ican"`, `"do"`, `"read"`, `"ref"`, `"items"`, `"boxes"`, `"sections"`) inside each part's `"content": { ... }` object. Use `"short"` for paragraph/box writing and `"long"` for extended multi-section essays.
   - Give every part a clear `"ican"` statement starting with `"I can"`, short readable `"do"` steps, and a pinned `"ref"` or `"example"` part when students benefit from keeping success criteria visible while writing.
   - Keep teacher `"answer"`, `"why"`, and `"wrong"` (`[{ "answer": "...", "why": "..." }]`) keys separated inside item definitions, and make sure `"wrong"` hints explain the misconception without giving away the answer.
4. **Validate & save via `draft_task`:**
   - Call `draft_task({ class_id, spec, due_date? })` (`due_date` in ISO-8601 when specified; omit to let WriteGuard default).
   - If `draft_task` returns `spec_problems` or `blocked` with path errors, fix every reported field and call `draft_task` again without asking the user to debug JSON.
5. **Confirm clearly and honestly:**
   - Share the saved task title, `task_id`, part outline, and `review_url`.
   - Always state plainly that the task was saved as a **hidden, unreviewed draft** (`is_active: false`) — students cannot see it yet, and the teacher must preview/review it inside WriteGuard Tasks (`review_url`) before showing it to the class.

## Guardrails

- Never invent block types or properties not present in the `get_task_spec` output.
- If the teacher only wants a quick preview/outline first before saving, show the lesson plan first and wait for confirmation to call `draft_task`.
