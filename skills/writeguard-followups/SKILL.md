---
name: writeguard-followups
description: Stage return-for-revision feedback, deadline extensions, or show-task proposals onto WriteGuard's teacher approval queue (Waiting for your yes) for coded students (S01..). Use when a teacher wants to give students more time, return drafts for revision, batch post-lesson actions, or publish a reviewed draft.
---

Prepare and stage classroom follow-ups cleanly onto WriteGuard's **"Waiting for your yes"** approval queue so the teacher only has to tap **Yes** inside WriteGuard instead of clicking through per-student forms.

## Workflow

1. **Always verify IDs and coded student seats first:**
   - Never guess UUIDs (`class_id`, `task_id`) or student codes (`S01..`).
   - Call `list_classes` to confirm `class_id`, then call `get_class_facts({ class_id, task_id? })` to verify the exact `task_id` and current coded roster (`S01`, `S02`, ...) — remember `S01..` codes belong to that specific class/task response order.
   - When the teacher asks to reveal a hidden draft, inspect `tasks` returned by `get_class_facts` (where `shown: false`) to locate the exact `task_id`.
2. **Confirm ambiguities before calling any `propose_*` tool:**
   - **Extending a deadline (`propose_more_time`):** Ensure you have an explicit local date, clock time, and timezone before converting to ISO-8601 `until_iso`. Never silently assume midnight or UTC when a teacher says *"tomorrow"* or *"until period 3"* — clarify the exact clock time (e.g., `15:00` local time) if missing.
   - **Returning work (`propose_return`):** Draft a warm, constructive, plain-English `comment` (actionable next step for the student, free of AI-detector claims) and confirm both the coded recipients and message if the teacher didn't provide specific wording.
   - **Showing a hidden task (`propose_show_task`):** Note that WriteGuard only permits showing hidden tasks that have already been marked reviewed inside Tasks; if the server refuses an unreviewed draft, tell the teacher clearly to tap **Mark reviewed** at its Tasks link first.
3. **Stage proposals using only WriteGuard's live proposal tools:**
   - Call `propose_more_time`, `propose_return`, or `propose_show_task` with checked arguments and deduplicated `S01..` codes.
   - If the server returns a batch-size cap error for very large selections, split the `student_codes` into compliant chunks and report every queued `proposal_id`.
   - Do **not** invent or call unserved tools (such as reminder or notification tools — WriteGuard serves only `list_classes`, `get_class_facts`, `get_task_spec`, `draft_task`, `propose_return`, `propose_more_time`, and `propose_show_task`).
4. **Always close with the human-approval confirmation:**
   - Report the exact coded summary (`S03`, `S07`, etc.) and `proposal_id` returned by WriteGuard.
   - Explicitly state that **nothing has been changed or sent to students yet** — the staged proposal sits in **"Waiting for your yes"** (`/teacher/approvals` or the Right AI Dock) until the teacher approves it inside WriteGuard.
