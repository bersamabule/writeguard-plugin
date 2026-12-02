# WriteGuard Classroom: Bring-Your-Own-AI Teacher Plugin

Turn Word handouts into structured classroom writing tasks, check coded (`S01..`) lesson progress in seconds, run morning cross-class sweeps, prepare parent-conference notes, and queue extensions or revision returns in plain English from Claude or any compatible MCP client.

Operated by **RunCraft Engineering** ([writeguard.org](https://writeguard.org)). Not affiliated with Cloudflare.

## What WriteGuard Is (and How This Plugin Fits In)

1. **Inside your 40-minute lesson (`https://app.writeguard.org`):** WriteGuard is a supervised browser writing workspace where students join with a class code and 4-digit PIN (no student email required) and write inside timed, AI-free lesson windows on laptops. WriteGuard pauses saving between lessons, logs active writing minutes, pastes, and tab-aways (with zero AI-detector probability scores), checks **Ready at +5** after the bell, and prints one-page **Authentication Records** when you grade.
2. **During prep periods and after class (this plugin + `/mcp`):** Instead of copying Word prompts into twenty form boxes or clicking through twenty-eight student tabs, connect your own AI assistant once. Speak or type in plain teacher English, and review every drafted task or follow-up inside WriteGuard before tapping **Yes**.

## Start in Three Calm Steps

1. **10-second taste test (no plugin needed):** Open any task on **Check work** inside WriteGuard, click **Copy coded class pack**, and paste that `S01, S02...` summary table into your AI chat to ask how the lesson went.
2. **30-second one-time connection:** Connect `.mcp.json` (or add `https://app.writeguard.org/mcp` in Claude or ChatGPT) and sign in with your normal WriteGuard teacher account. Disconnect anytime in one click inside `/teacher/approvals`.
3. **45-second plain-English workflow:** Drop a Word handout into chat to stage a hidden WriteGuard task, or tap your microphone on the walk to the staffroom to check coded class progress and queue follow-ups into **Waiting for your yes**.

## Privacy & Human-Approval Guarantees

- **Secret seat codes (`S01..`), zero student names:** Over `/mcp`, students are identified strictly by deterministic per-class codes (`S01`, `S02`...). Student names, student email addresses, class join codes, and raw student essays are never transmitted by the 7 live Stage 0 tools.
- **No AI detector and no auto-grading:** WriteGuard records factual writing windows, active minutes, word counts, pastes, and tab-aways. It never runs probabilistic AI-detection scores and never assigns grades automatically.
- **Every change waits for your Yes:** `draft_task` saves hidden, unreviewed task drafts (`is_active: false`), and `propose_return`, `propose_more_time`, and `propose_show_task` stage proposals inside your **Right AI Dock** and `/teacher/approvals` queue (where real student names reappear inside your signed-in browser). Nothing reaches students until you tap **Yes**.
- **Zero local code execution:** This repository contains only Markdown workflow skills, reference guides, a 512x512 PNG icon, and `.mcp.json` / `.claude-plugin/plugin.json`. It installs no local binaries, background hooks, scripts, or analytics telemetry.

## 6 Packaged Teacher Workflows (`SEP-2640`)

All six workflows ship both inside this open MIT repository and natively over `https://app.writeguard.org/mcp` (`io.modelcontextprotocol/skills`, protocol `2026-07-28`, Official MCP Registry `org.writeguard/mcp`):

1. **`writeguard-debrief`** (`skills/writeguard-debrief/SKILL.md` + `references/debrief-signals.md`): Summarizes post-lesson writing counts across coded seats (`Ready at +5` starts, low word progress, pastes, tab-aways) calmly without AI-detector guesswork.
2. **`writeguard-task-factory`** (`skills/writeguard-task-factory/SKILL.md` + `references/task-quality-checklist.md`): Converts Word handouts, rubrics, or spoken teaching notes into validated `wg-task/3` tasks with separated answer keys and saves them as hidden drafts via `draft_task`.
3. **`writeguard-followups`** (`skills/writeguard-followups/SKILL.md`): Verifies coded seat IDs and queues clear deadline extensions (`propose_more_time`), revision returns (`propose_return`), or task reveals (`propose_show_task`) into **Waiting for your yes**.
4. **`writeguard-morning-brief`** (`skills/writeguard-morning-brief/SKILL.md` + `references/morning-triage-rubric.md`): Sweeps active classes before first bell for priority desk check-ins and hidden drafts waiting to be shown.
5. **`writeguard-unit-sequencer`** (`skills/writeguard-unit-sequencer/SKILL.md` + `references/unit-pacing-patterns.md`): Turns a unit outline or syllabus into a 3-5 lesson scaffolded progression of hidden `wg-task/3` drafts inside WriteGuard.
6. **`writeguard-conference-notes`** (`skills/writeguard-conference-notes/SKILL.md` + `references/conference-phrasing.md`): Compares coded progress trends (`S01..`) across recent tasks into strength-first parent and student conference talking points (zero PII).

## Technical Details & Plan Eligibility

- **Remote MCP Endpoint:** `https://app.writeguard.org/mcp` over HTTPS using `OAuth 2.1 + PKCE` (`/.well-known/oauth-protected-resource/mcp` per RFC 9728).
- **7 Live Tools Served:** `list_classes`, `get_class_facts`, `get_task_spec`, `draft_task`, `propose_return`, `propose_more_time`, `propose_show_task` (capped at 120 reads and 30 write proposals per 10 minutes per teacher).
- **Eligible Workspaces:** Included on **Solo Teacher**, **Department**, **School**, and active **30-day cardless trials** (`https://app.writeguard.org`).

## Support, Documentation & Legal

- Bring Your Own AI Overview: https://writeguard.org/mcp-connector
- Step-by-Step Teacher Guide: https://writeguard.org/kb/claude-chatgpt-mcp-for-teachers
- `wg-task/3` Specification: https://writeguard.org/docs/task-spec
- Privacy Policy: https://writeguard.org/privacy
- Terms of Service: https://writeguard.org/terms
- Help Center & Support: https://writeguard.org/help/ · hello@writeguard.org
