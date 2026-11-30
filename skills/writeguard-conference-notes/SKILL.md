---
name: writeguard-conference-notes
description: Synthesize longitudinal, coded student writing habits (S01..) across multiple WriteGuard tasks into calm, parent-ready or student-conference talking points without exposing names or essay text. Use when a teacher is prepping parent-teacher conferences, counselor check-ins, report-card comments, or 1-on-1 writing conferences for a coded student seat or whole class.
---

Turn coded multi-task writing records inside WriteGuard into clear, evidence-based conference notes while upholding strict zero-PII boundaries.

## Workflow

1. **Resolve the class and gather longitudinal coded snapshots:**
   - Call `list_classes` to identify the `class_id` UUID (clarify class title/section if ambiguous).
   - Call `get_class_facts({ class_id })` for the class's latest task. Note the `tasks` list returned alongside the coded pack (`task_id`, `title`, `shown`, etc.).
   - Read up to `4`–`6` recent shown tasks (`get_class_facts({ class_id, task_id })`) so you can observe trends across multiple sittings (`Ready at +5` consistency, active minutes vs. word count trajectory, outside paste frequency, refused pastes, and tab-away minutes).
   - Read `references/conference-phrasing.md` before drafting notes.
2. **State the coded-identity boundary clearly:**
   - Explain briefly if needed that `S01`, `S02`, ... are consistent anonymized codes for that class's enrollment order in the response, and never ask the teacher to paste student names or essays into chat.
   - If the teacher names a specific coded seat (e.g., `"Prep conference notes for S04 and S11"`), trace every selected task for those codes; otherwise summarize standout patterns across the cohort (strong consistent starters, improving volume, or students needing process support).
3. **Structure every coded conference card cleanly:**
   - **Process Growth & Strengths:** Objective positive trends (e.g., *"Started within 5 minutes (`Ready at +5 = true`) in 4 of 4 tasks; active drafting climbed from 11 min / 85 words in Task 1 to 29 min / 245 words in Task 4"*).
   - **Habits to Support Next:** Neutral, actionable observations (e.g., *"Repeated missed `Ready at +5` with short bursts and frequent tab-aways suggest benefit from opening with a 3-bullet outline or oral check-in"*).
   - **Calm Parent / Student Phrasing (Ready to Read Aloud):** 2–3 warm, plain-English sentences referencing process and stamina — zero AI-detector labels, zero punitive tone.
   - **Optional WriteGuard Follow-Up:** Offer `propose_more_time` or `propose_return` only if a specific current task genuinely warrants support, waiting for teacher approval first.

## Strict Guardrails

- Never invent grades, rubric band scores, essay quotes, or student names — WriteGuard `/mcp` does not serve student writing text or grades.
- Explicitly note which `tasks` were sampled and highlight any single-task gaps cleanly rather than extrapolating.
- Remind the teacher to look up `S01..` against real student names inside their signed-in WriteGuard browser before sharing conference notes.
