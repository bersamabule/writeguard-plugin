# WriteGuard Classroom: Bring-Your-Own-AI Teacher Plugin

Turn Word handouts into structured classroom writing tasks, check coded (`S01..`) lesson progress and per-question check accuracy in seconds, run morning cross-class sweeps, stage printable A4 coaching slips, and queue extensions, daytime reminders, or revision returns in plain English from Claude or any compatible MCP client.

Operated by **RunCraft Engineering** ([writeguard.org](https://writeguard.org)). Not affiliated with Cloudflare.

## What WriteGuard Is (and How This Plugin Fits In)

1. **Inside your 40-minute lesson (`https://app.writeguard.org`):** WriteGuard is a supervised browser writing workspace where students join with a class code and 4-digit PIN (no student email required) and write inside timed, AI-free lesson windows on laptops. WriteGuard pauses saving between lessons, logs active writing minutes, pastes, and tab-aways (with zero AI-detector probability scores), checks **Ready at +5** after the bell, and prints one-page **Authentication Records** when you grade.
2. **During prep periods and after class (this plugin + `/mcp`):** Instead of copying Word prompts into twenty form boxes or clicking through twenty-eight student tabs, connect your own AI assistant once. Speak or type in plain teacher English, and review every drafted task, follow-up, or coaching packet inside WriteGuard before tapping **Yes**.

## Start in Three Calm Steps

1. **10-second taste test (no plugin needed):** Open any task on **Check work** inside WriteGuard, click **Copy coded class pack**, and paste that `S01, S02...` summary table into your AI chat to ask how the lesson went.
2. **30-second one-time connection:** Connect `.mcp.json` (or add `https://app.writeguard.org/mcp` in Claude or ChatGPT) and sign in with your normal WriteGuard teacher account. Disconnect anytime in one click inside `/teacher/approvals`.
3. **45-second plain-English workflow:** Drop a Word handout into chat to stage a hidden WriteGuard task, or tap your microphone on the walk to the staffroom to check coded class progress, spot question misconceptions, and queue follow-ups or printable coaching cards into **Waiting for your yes**.

## Privacy & Human-Approval Guarantees

- **Secret seat codes (`S01..`), zero student names:** Over `/mcp`, students are identified strictly by deterministic per-class codes (`S01`, `S02`...). Student names, student email addresses, and class join codes are never transmitted.
- **Counts-only by default, optional Scrubbed Drafts Mode behind owner & family consent:** Eleven of the twelve tools exchange coded counts, check diagnostics, task specs, and coded proposals only (zero student writing). `get_coded_submissions` is **off by default** and returns nameless student writing lines (`[STUDENT_NAME]`, `[CLASSMATE]`, school names, and emails scrubbed) only when the workspace owner explicitly enables **Scrubbed Drafts Mode** after department and family sign-off (printable one-page sheet at [writeguard.org/parent-hod-note](https://writeguard.org/parent-hod-note)).
- **No AI detector and no auto-grading:** WriteGuard records factual writing windows, active minutes, word counts, pastes, and tab-aways. It never runs probabilistic AI-detection scores and never assigns grades automatically.
- **Every change waits for your Yes:** `draft_task` saves hidden, unreviewed task drafts (`is_active: false`), and `propose_return`, `propose_more_time`, `propose_remind` (daytime `06:00-21:00` only), `propose_feedback_packet`, and `propose_show_task` stage proposals inside your **Right AI Dock** and `/teacher/approvals` queue (where real student names reappear strictly inside your signed-in browser, including printable A4 coaching slips on `/teacher/packets/[id]`). Nothing reaches students until you tap **Yes**.
- **Zero local code execution:** This repository contains only Markdown workflow skills, reference guides, a 512x512 PNG icon, and `.mcp.json` / `.claude-plugin/plugin.json`. It installs no local binaries, background hooks, scripts, or analytics telemetry.

## 6 Packaged Teacher Workflows (`SEP-2640`)

All six workflows ship both inside this open MIT repository and natively over `https://app.writeguard.org/mcp` (`io.modelcontextprotocol/skills`, protocol `2026-07-28`, Official MCP Registry `org.writeguard/mcp`):

1. **`writeguard-debrief`** (`skills/writeguard-debrief/SKILL.md` + `references/debrief-signals.md`): Summarizes post-lesson writing counts and per-item check diagnostics across coded seats (`Ready at +5` starts, low word progress, pastes, tab-aways, common wrong answers, and optional scrubbed drafts when owner-enabled) calmly without AI-detector guesswork.
2. **`writeguard-task-factory`** (`skills/writeguard-task-factory/SKILL.md` + `references/task-quality-checklist.md`): Converts Word handouts, rubrics, or spoken teaching notes into validated `wg-task/3` tasks with separated answer keys and saves them as hidden drafts via `draft_task`.
3. **`writeguard-followups`** (`skills/writeguard-followups/SKILL.md`): Verifies coded seat IDs and queues clear deadline extensions (`propose_more_time`), revision returns (`propose_return`), daytime reminders (`propose_remind`), or task reveals (`propose_show_task`) into **Waiting for your yes**.
4. **`writeguard-morning-brief`** (`skills/writeguard-morning-brief/SKILL.md` + `references/morning-triage-rubric.md`): Runs a 1-call `get_whats_new` delta and sweeps active classes before first bell for priority desk check-ins and hidden drafts waiting to be shown.
5. **`writeguard-unit-sequencer`** (`skills/writeguard-unit-sequencer/SKILL.md` + `references/unit-pacing-patterns.md`): Turns a unit outline or syllabus into a 3-5 lesson scaffolded progression of hidden `wg-task/3` drafts inside WriteGuard.
6. **`writeguard-conference-notes`** (`skills/writeguard-conference-notes/SKILL.md` + `references/conference-phrasing.md`): Compares coded progress trends (`S01..`) across recent tasks into strength-first conference talking points and browser-restored printable A4 packets (`propose_feedback_packet`).

## Technical Details & 12 Live Tools

- **Remote MCP Endpoint:** `https://app.writeguard.org/mcp` over HTTPS using `OAuth 2.1 + PKCE` (`/.well-known/oauth-protected-resource/mcp` per RFC 9728).
- **6 Read Tools (`120` reads / `10` min per teacher):** `list_classes`, `get_whats_new`, `get_class_facts`, `get_task_diagnostics` (supports `ignore_parts`), `get_task_spec`, and `get_coded_submissions` (off by default unless the workspace owner enables Scrubbed Drafts Mode).
- **6 Write / Proposal Tools (`30` writes / `10` min per teacher):** `draft_task`, `propose_return`, `propose_more_time`, `propose_remind` (refused `21:00-06:00` quiet hours), `propose_feedback_packet` (browser name restoration + A4 print at `/teacher/packets/[id]`), and `propose_show_task`.
- **Eligible Workspaces:** Included on **Solo Teacher**, **Department**, **School**, and active **30-day cardless trials** (`https://app.writeguard.org`).

## Support, Documentation & Legal

- Bring Your Own AI Overview: https://writeguard.org/mcp-connector
- Step-by-Step Teacher Guide: https://writeguard.org/kb/claude-chatgpt-mcp-for-teachers
- 1-Page Family & HoD Permission Sheet: https://writeguard.org/parent-hod-note
- `wg-task/3` Specification: https://writeguard.org/docs/task-spec
- Privacy Policy: https://writeguard.org/privacy
- Terms of Service: https://writeguard.org/terms
- Help Center & Support: https://writeguard.org/help/ · hello@writeguard.org
