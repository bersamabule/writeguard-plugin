---
name: writeguard-morning-brief
description: Prepare a single-screen before-school or between-class teaching brief across all active WriteGuard classes using coded student rows (S01..), highlighting missed Ready at +5 starts, low word counts, paste/tab-away checks, and hidden drafts ready to show. Use when a teacher says "morning brief", "prep my classes", "what needs attention before period 1", or wants a cross-class snapshot without opening the WriteGuard UI.
---

Give the teacher a calm, high-signal cross-class teaching brief before lessons begin so checking WriteGuard in a browser UI is completely optional outside class.

## Workflow

1. **Pull the teacher's active roster cleanly within read limits:**
   - Call `get_whats_new` first (with `since_iso` if known, or omitted for the past 24 hours) for a 1-call cross-class delta of new submissions, return requests, waiting proposals, part checks, and `Ready at +5` counts, plus `list_classes({ include_archived: false })` when checking unshown drafts.
   - Do not guess class IDs or invent sections. If the teacher asked about a subset (e.g., `"my Grade 8 classes"` or `"Period 1 and Period 3"`), filter to those matching classes; otherwise call `get_class_facts({ class_id })` (and `get_task_diagnostics` where item checks ran) for active classes needing closer inspection (up to `12` classes, leaving generous headroom under the `120 reads / 10 min` limit).
   - If `get_class_facts` shows an unshown draft in `tasks` (`shown: false`) alongside an active classroom task (`shown: true`), also inspect the active task if needed to gather live counts.
2. **Read `references/morning-triage-rubric.md` and sort findings into 4 action buckets:**
   - **Priority Check-ins (first 5 minutes of class):** Coded students (`S01..`) combining low progress (under `10` active minutes or low word count relative to prompt) with missed `Ready at +5` or high unreviewed paste/tab-away spikes.
   - **Stalled Starts / Extensions Needed:** Coded rows needing a gentle nudge or deadline adjustment, clearly noting whether work is not started, drafting, or submitted.
   - **Hidden Drafts Waiting for Review / Reveal:** Unshown tasks in `tasks` (`shown: false`) so the teacher knows which drafts are ready for `propose_show_task` (or still need a preview/review click inside WriteGuard Tasks first).
   - **Running Smoothly:** One-line summary of classes/cohorts where median progress and `Ready at +5` starts look healthy (skip listing individual codes when everyone is on track).
3. **Present a 1-screen briefing — never dump raw tables or JSON:**
   - Put a **3-bullet Headline First** summary at the very top (`Across N classes`, top 2 classes needing first-5-minute attention, and hidden drafts pending).
   - Follow with compact per-class blocks (`Class Name · Task Title · N coded rows`): keep each block to at most 4 concise bullets.
   - Remind the teacher calmly once at the bottom that codes (`S01..`) match row order inside each class's WriteGuard screen — never guess student names or claim AI detection.
4. **Offer high-leverage, teacher-confirmed next steps:**
   - Offer exact batch options the teacher can trigger in one reply (e.g., *"Say yes to stage `propose_more_time` for `S03, S07` in Year 9 English until `15:00`, or `propose_show_task` for your reviewed Bell-Ringer draft"*).
   - Never call `draft_task` or any `propose_*` tool during a morning brief unless the teacher explicitly requested staging actions in the same prompt.

## Strict Guardrails

- If WriteGuard returns `paid_plan_required`, state clearly that the Teacher MCP Connector requires a paid WriteGuard plan (`Solo Teacher`, `Department`, or `School`) or an active 30-day cardless trial inside WriteGuard.
- Keep zero student names, e-mail addresses, join codes, or student essay prose anywhere in your output.
- If a teacher has zero active classes or zero active tasks, say so plainly and offer to run `writeguard-task-factory` or `writeguard-unit-sequencer` to build their first hidden draft.
