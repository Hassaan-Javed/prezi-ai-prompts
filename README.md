# Prezi AI Prompts — AI Agent Skill for Prezi Presentations

**Prezi AI Prompts** (`prezi-ai-prompts`) is an open-standard AI agent skill (`SKILL.md`) that turns rough topics, raw notes, or slide outlines into high-converting, ready-to-paste **[Prezi AI](https://prezi.com/prompts/) presentation prompts**. Grounded in Prezi's official **100-prompt library** and 3-step outline workflow, it works out of the box with **Google Antigravity**, **Claude Code**, **Gemini CLI**, **Cursor**, **OpenAI Codex**, and other `SKILL.md`-compatible AI agents.

## Why Use This Prezi AI Prompt Skill?

Prezi AI builds presentations in three steps: **Analyze topic → Create outline → Build zoomable canvas**. Rather than pasting full slide prose, this skill crafts structured, direction-setting prompts so Prezi AI generates a clean topic/subtopic outline on the first pass:

- **Clear presentation direction:** Defines topic, audience, tone, visual aids (charts, timelines, dashboards), and frame/bullet limits.
- **Outline-ready structure:** Uses ordered `Include:` section lists, proven frameworks (*STAR*, *ADKAR*, *30–60–90 days*), or zoomable **idea-map** canvas layouts.
- **Copy-and-paste output:** Produces a clean `text` block ready for `Prezi.com`, paired with a quick **Step 2 Outline Check**.

## Installation

### Option 1: Install with the `skills` CLI

```bash
npx skills add <your-username>/prezi-ai-prompts
```

### Option 2: Clone into Your AI Agent's Skills Directory

```bash
# Google Antigravity / Gemini (Global)
git clone https://github.com/<your-username>/prezi-ai-prompts.git ~/.gemini/config/skills/prezi-ai-prompts

# Claude Code (Global)
git clone https://github.com/<your-username>/prezi-ai-prompts.git ~/.claude/skills/prezi-ai-prompts

# Project Workspace (Antigravity / Cursor / Codex)
git clone https://github.com/<your-username>/prezi-ai-prompts.git .agents/skills/prezi-ai-prompts
```

## Usage & Trigger Examples

Once installed, your AI assistant activates the skill automatically whenever you ask to create, refine, or structure a **Prezi AI presentation prompt**. Try prompts like:

- `"Write a Prezi AI prompt for a seed-stage SaaS pitch deck aimed at VCs."`
- `"Turn these rough notes into a Prezi presentation prompt for a high school biology class."`
- `"Create an idea-map Prezi AI prompt for our Q3 marketing campaign kickoff."`
- `"Rewrite my Prezi prompt into a concise 8-frame executive board deck with charts."`

### Example Input → Output

**You ask your AI agent:**
> `"Help me prompt Prezi for an app onboarding redesign proposal for executives."`

**Ready-to-paste Prezi AI prompt:**
```text
Create a business case proposal for leadership to invest in redesigning our app's onboarding experience. Keep it concise and executive-friendly, with charts where relevant. Include: current state (drop-off points and activation gap), pain points, proposed solution, 2 alternatives with tradeoffs, cost estimate, expected activation and retention lift, implementation milestones, risks and mitigations, and the final approval ask (budget and staffing).
```

## What's Included

| Path | Contents |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Prompt-engineering workflow, Prezi AI rules, spatial canvas patterns, and pre-delivery checklist. |
| [`references/prompt_library_100.md`](./references/prompt_library_100.md) | Prezi's official **100 AI presentation prompts** across 11 categories (*AI, Business, Consulting, Education, Finance, Health, HR, Marketing, Sales, Students, Training*). |
| [`references/faq_and_guidance.md`](./references/faq_and_guidance.md) | Official Prezi AI FAQs, 3-step canvas pipeline, and empirical prompt patterns. |

## Compatible AI Agents

Works with any agent supporting the open `SKILL.md` standard, including **Google Antigravity**, **Claude Code**, **Gemini CLI**, **Cursor**, **Windsurf**, and **OpenAI Codex**.
