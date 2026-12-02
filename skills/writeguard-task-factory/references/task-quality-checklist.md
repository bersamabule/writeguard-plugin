# WriteGuard `wg-task/3` Quality Checklist

Always pull the live specification from `get_task_spec` first; use this checklist to make generated tasks genuinely teachable on the first preview.

## Envelope Rules

- **`schema`:** Always `"wg-task/3"`.
- **`title`:** Clear, student-facing assignment title (`<= 120` chars).
- **`intent`:** Include `{ goal, minutes, grade?, kind? }` (`minutes` `1..240`).
- **`instructions`:** Concise opening directions (`<= 600` chars) written in plain, concrete English — avoid dense teacher jargon on the student page.
- **`pasting`:** Use `"standard"` unless the teacher explicitly requests `"paste_disabled"` (in-class assessment), `"paste_same_page"` (working strictly from a source text in the task), `"paste_tracked"`, or `"open"`.
- **`parts`:** `1` to `12` parts, each with a unique lowercase `id` (`^[a-z][a-z0-9_-]*$`, `<= 32` chars), a valid `block` kind from `get_task_spec` (`ref`, `rows`, `example`, `short`, `long`, etc.), `title` (`<= 80` chars), and block fields nested inside `content: { ... }`.

## Classroom Craft Standards

1. **`ican` clarity:** Start every `content.ican` line literally with `"I can"` describing one concrete student outcome.
2. **Pin references (`pin: true`):** When students write from a word bank, rubric ladder, or sentence-starter `ref` block, set `"pin": true` on the part so the support stays visible above their writing box.
3. **Worked examples (`example`):** On structured `rows` parts (`check: true` on the part), include a short `content.example` (`{ text, answer }`) so EAL students immediately see the expected answer shape without asking the teacher.
4. **Clean key separation:** Format distractors as `wrong: [{ answer, why }]`. Never leak answers inside student-facing `do`, `read`, or `wrong` feedback — each `wrong.why` explanation should nudge thinking rather than reveal the target answer.
5. **Hidden draft lifecycle:** Remember `draft_task` creates a hidden, unreviewed draft (`draft_reviewed_at = null`). WriteGuard requires the teacher to review a connector-created draft in Tasks before it can be shown (`propose_show_task` refuses unreviewed drafts).
