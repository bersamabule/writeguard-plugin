---
name: writeguard-debrief
description: Debrief a WriteGuard writing lesson, interpret coded student counts (S01..), spot stalled starts or paste/tab-away flags calmly without AI-detector claims, and decide follow-up actions. Use when a teacher asks who wrote today, who stalled, how a class or task went, or what needs attention after class.
---

Help the teacher understand what happened in a writing lesson in plain language, keeping the WriteGuard UI optional after class.

## Workflow

1. **Resolve class and task IDs first:**
   - Call `list_classes` (`include_archived: false` unless the teacher asks for archived classes).
   - If multiple active classes match the teacher's prompt, ask a one-line clarification naming only class titles and section codes before proceeding.
   - Call `get_class_facts` with `class_id` (and `task_id` if specified). If `get_class_facts` returns recent `tasks` and the teacher asked about a specific assignment rather than the latest one, call `get_class_facts` again with that exact `task_id`.
2. **Read `references/debrief-signals.md` before interpreting numbers:**
   - Classify coded students (`S01`, `S02`, ...) into three clear buckets using only observed facts:
     1. **Slow starts / stalled (`Ready at +5` missed or low progress):** Flag students who had not started 5 minutes after the lesson clock began (`Ready at +5`) or logged minimal active minutes/word count.
     2. **Process checks to review calmly:** Note unusually large outside pastes, refused pastes, or high tab-away counts/minutes away.
     3. **Submitted / steady progress:** Summarize completion and healthy drafting counts briefly so the teacher sees the whole class picture.
3. **Present a crisp post-lesson briefing (never dump raw JSON or Markdown verbatim):**
   - State class label, task title, total student count, and a 2-sentence headline takeaway first.
   - List only noteworthy coded students (`S01..`) with exact numbers from the coded pack.
   - Never guess real student names or claim WriteGuard ran an AI detector or read student prose — note calmly that student names sit only inside the teacher's WriteGuard screen (the server code map matches `S01..` order).
4. **Offer clear next steps the teacher can stage right here:**
   - Suggest targeted, proportional actions — for example, drafting a supportive `propose_return` revision note for coded students who need another pass, or staging `propose_more_time` for slow starters.
   - Do not call any `propose_*` tool until the teacher confirms the students, exact message, or deadline (unless the teacher already asked for a specific action in their prompt).

## Strict Guardrails

- If WriteGuard returns a paid-plan error (`paid_plan_required`), explain politely that the Teacher MCP Connector requires a paid WriteGuard plan (Solo Teacher, Department, or School) or an active 30-day cardless trial inside WriteGuard.
- Keep zero student PII or fabricated behaviors out of the briefing; if a count is missing or zero, say so plainly.
