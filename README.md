# WriteGuard Classroom — Teacher Skills Plugin

Prepare lessons and full unit sequences, run morning cross-class teaching briefs, debrief anonymized student drafting activity, prep conference talking points, and queue teacher-approved follow-ups directly from Claude — keeping WriteGuard's classroom UI optional outside class.

Operated by **RunCraft Engineering** ([writeguard.org](https://writeguard.org)). Not affiliated with Cloudflare.

## What This Plugin Connects To

- **Remote MCP Server:** `.mcp.json` connects exclusively over HTTPS to `https://app.writeguard.org/mcp` using **OAuth 2.1 + PKCE** (`/.well-known/oauth-protected-resource/mcp`) and also advertises native **Skills over MCP (`SEP-2640` / `2026-07-28`)**.
- **Workspace Requirement:** Requires a signed-in WriteGuard teacher account on a paid workspace (**Solo Teacher**, **Department**, **School**) or an active **30-day cardless trial** (`https://app.writeguard.org`).
- **Zero Local Code Execution:** This plugin contains only Markdown skills, reference guides, a 512×512 PNG icon, and `.mcp.json` / `.claude-plugin/plugin.json`. It installs no local binaries, background hooks, scripts, or analytics telemetry.

## Privacy & Human-Approval Guarantees

- **Zero student PII:** Over `/mcp`, students are identified strictly by session-ordered anonymous codes (`S01`, `S02`, ...). Real student names, email addresses, class join codes, and student essay prose are never transmitted to Claude.
- **No AI detector:** WriteGuard logs factual writing timing, active minutes, outside pastes, refused pastes, and tab-aways — never probabilistic AI-detection percentages.
- **Approval gate (`Waiting for your yes`):** `draft_task` saves hidden, unreviewed task drafts (`is_active: false`), and `propose_return`, `propose_more_time`, and `propose_show_task` only stage suggestions in the teacher's WriteGuard approval queue (`/teacher/approvals` or the Right AI Dock). Nothing is shown to or changed for students until a teacher confirms inside WriteGuard.

## Included Skills & Live Tools Used

Only the 7 narrow tools served by `https://app.writeguard.org/mcp` are used (`list_classes`, `get_class_facts`, `get_task_spec`, `draft_task`, `propose_return`, `propose_more_time`, `propose_show_task`):

1. **`writeguard-debrief`** (`skills/writeguard-debrief/SKILL.md` + `references/debrief-signals.md`) — Summarizes lesson writing facts across coded students (`Ready at +5` starts, low word progress, outside pastes, refused pastes, tab-aways) calmly without AI-detector guesswork, and offers actionable follow-ups.
2. **`writeguard-task-factory`** (`skills/writeguard-task-factory/SKILL.md` + `references/task-quality-checklist.md`) — Converts rough teacher notes or prompts into validated `wg-task/3` assignments using `get_task_spec` and saves them as hidden drafts via `draft_task`.
3. **`writeguard-followups`** (`skills/writeguard-followups/SKILL.md`) — Verifies coded student IDs and drafts clear, human-centered proposals (`propose_more_time`, `propose_return`, `propose_show_task`) into the teacher's confirmation queue.
4. **`writeguard-morning-brief`** (`skills/writeguard-morning-brief/SKILL.md` + `references/morning-triage-rubric.md`) — Sweeps active classes before school into a single-screen morning desk brief: priority check-ins, missed `Ready at +5` starts, calm paste checks, and hidden drafts ready to show.
5. **`writeguard-unit-sequencer`** (`skills/writeguard-unit-sequencer/SKILL.md` + `references/unit-pacing-patterns.md`) — Turns a unit outline or syllabus into a calibrated 3–5 lesson scaffolded progression of hidden `wg-task/3` drafts in WriteGuard.
6. **`writeguard-conference-notes`** (`skills/writeguard-conference-notes/SKILL.md` + `references/conference-phrasing.md`) — Compares longitudinal coded trends (`S01..`) across multiple tasks into calm, strength-first parent and student conference talking points with zero PII.

## Support, Documentation & Legal

- Connector Guide: https://writeguard.org/mcp-connector
- `wg-task/3` Specification: https://writeguard.org/docs/task-spec
- Privacy Policy: https://writeguard.org/privacy
- Terms of Service: https://writeguard.org/terms
- Help & Support: https://writeguard.org/help/ · hello@writeguard.org
