---
name: prezi-ai-prompts
description: >-
  Writes, refines, and structures high-efficiency presentation prompts specifically
  for Prezi AI, grounded in Prezi's official 100-prompt library and FAQs from
  prezi.com/prompts. Use this skill whenever the user asks to create, improve,
  rewrite, or critique a Prezi AI prompt, turn raw notes, a topic, or an outline
  into a prompt for Prezi, adapt an example from Prezi's prompt library, or asks
  how Prezi AI prompting and outline generation work—even if they casually say
  "help me prompt Prezi for a deck on X" or "turn this into a Prezi presentation."
---

# Prezi AI Prompt Engineering

Use this skill to turn rough ideas, topics, or outlines into crisp, direction-setting prompts tailored to **Prezi AI**. Every rule and pattern below is grounded directly in Prezi's live prompt library and FAQs at `https://prezi.com/prompts/`.

## How Prezi AI Turns a Prompt into a Presentation

Prezi AI builds presentations in three steps:

1. **Analyze your topic** — Reads your prompt (or uploaded file) for themes, content, and structure.
2. **Create an outline** — Generates an outline of topics and subtopics covering what you asked for, which you review before the canvas is built.
3. **Build your canvas** — Once you approve the outline, turns it into a zoomable presentation organized for presenting.

Because Step 2 sits between your prompt and the final canvas, write prompts that **set clear direction** (topic, audience, tone, format, and key sections) rather than pasting full slide scripts. Giving Prezi AI structured direction lets its models organize topics and subtopics cleanly on the first pass instead of guessing what matters most.

## Core Principles from Prezi's Official FAQs

- **Clarity first:** Describe *what you need*, *who it's for*, and *how you want it delivered*. Vague requests like *"Make a presentation"* force Prezi AI to invent scope and audience; specifics produce usable outlines immediately.
- **Set direction, not prose:** Include your **topic, audience, tone, and format** so Prezi AI can combine your goal with its models rather than making you do the whole presentation yourself.
- **Start with an action verb:** Prezi's FAQs recommend verbs like *summarize*, *describe*, or *explain*—and its 100-prompt library routinely opens with *Create*, *Build*, *Design*, *Develop*, *Analyze*, *Draft*, *Write*, *Generate*, *Turn*, or *Pitch*.
- **Focus on one idea at a time:** Keep the prompt anchored to a single presentation goal and avoid unexplained technical jargon unless your audience already shares that vocabulary.
- **Direct entry point:** Output a prompt ready to paste straight into the text field on `Prezi.com` (Prezi notes you can try it free without an account).

## High-Efficiency Patterns from Prezi's 100-Prompt Library

Patterns drawn verbatim from Prezi's catalog in [prompt_library_100.md](./references/prompt_library_100.md):

1. **Ordered `Include:` section lists** (`#13`, `#29`, `#34`, `#51`) — Enumerate the exact sections in order (e.g., *current state, pain points, proposed solution, alternatives with tradeoffs, cost estimate, ROI/payback narrative, risks, and final approval ask*). This maps directly onto Prezi's Step 2 topics and subtopics.
2. **Canvas-native spatial layout cues** (`#16`) — When sections orbit one core topic, tell Prezi AI to lay out the presentation like an *idea map*: *"Start with one central frame titled [Title], then branch outward into connected sections that clearly show how everything relates back to the center: ..."*
3. **Length, density, and speaker-note bounds** (`#1`, `#8`, `#23`) — Constrain output volume when needed (*"max 8 slides, 2–4 bullets per slide, and 1–2 sentence speaker notes"*, *"concise and executive-friendly"*, or *"striking visuals and minimal text"*).
4. **Named frameworks and real-world anchors** (`#9`, `#18`, `#29`, `#54`, `#71`, `#72`, `#99`) — Name the exact lens so content stays sharp (*STAR*, *Prosci ADKAR*, *DESC*, *30–60–90 days*, real company examples like *Sephora Beauty Insider, Starbucks Rewards, Amazon Prime*, or specific KPIs like *MRR, growth, churn*).
5. **Repeated per-item schema** (`#80`) — For portfolios or multi-case decks, tell Prezi AI to apply the same sub-frame sequence to every item (*Context, Goal, My Role, Process, Constraints, Key Decisions, Deliverables, Outcome*).
6. **Visual and interactive delivery cues** (`#14`, `#15`, `#36`, `#52`, `#61`, `#72`, `#74`, `#86`, `#87`, `#98`) — Ask explicitly for *charts*, *dashboards*, *maps*, *timelines and images*, *scientific diagrams*, *heat maps*, *analogies and visual aids*, *scripts and evaluation criteria*, or *role-play exercises* when the deck benefits from them.

## Workflow

1. **Check what's missing.** Inspect the user's request for:
   - Core **topic & goal** (with an action verb)
   - **Audience** (who is viewing this?)
   - **Tone & format** (e.g., executive-friendly, visual narrative, beginner-friendly, slide/frame cap)
   - **Ordered sections or framework** (what Step 2 should build as topics/subtopics)
   - **Visual/interactive cues** (charts, idea map, timelines, role-play, speaker notes)
   Ask 1–2 brief clarifying questions only when the topic or audience is genuinely ambiguous. Otherwise, infer sensible defaults and state your assumptions in one line *outside* the prompt block.

2. **Consult the matching reference file when helpful:**
   - Read [prompt_library_100.md](./references/prompt_library_100.md) when adapting a prompt from Prezi's 11 categories (`AI topics`, `Business`, `Consulting`, `Education`, `Finance`, `Health`, `HR`, `Marketing`, `Sales`, `Students`, `Training`) or borrowing a proven section sequence.
   - Read [faq_and_guidance.md](./references/faq_and_guidance.md) when the user asks how Prezi AI works or wants exact verbatim wording from Prezi's FAQs and 3-step pipeline.

3. **Draft a tight, direction-setting prompt.** Match the density of Prezi's own library (typically 1–3 crisp sentences for standard decks, or one structured `Include:` paragraph for complex proposals like `#13` and `#34`). Keep jargon explained or matched to the audience, and focus on one goal.

4. **Present the result cleanly:**
   - **Ready-to-Paste Prezi AI Prompt:** Put the prompt inside a single fenced `text` block with no markdown clutter inside it so the user can copy straight into `Prezi.com`.
   - **Optional Alternate Angle (only when useful):** Provide a second framing when there is a meaningful structural choice—for example, a *standard ordered outline* vs. an *idea-map canvas* modeled on `#16`, or a *concise executive* version vs. a *workshop* version.
   - **Outline Check:** Add 2–3 short bullets on what to verify or reorder during Step 2 (*Creates an outline*) before approving Prezi AI to build the canvas.

## Example Makeover

**User input:** `make a deck about our app onboarding redesign proposal for the execs`

**Output:**
```text
Create a business case proposal for leadership to invest in redesigning our app's onboarding experience. Keep it concise and executive-friendly, with charts where relevant. Include: current state (drop-off points and activation gap), pain points, proposed solution, 2 alternatives with tradeoffs, cost estimate, expected activation and retention lift, implementation milestones, risks and mitigations, and the final approval ask (budget and staffing).
```

*Why this works:* Opens with a concrete action verb (`Create`), names the audience (`leadership`), sets tone and visual format (`concise and executive-friendly, with charts where relevant`), focuses on one decision, and lists ordered topics that translate directly into Prezi AI's Step 2 outline (modeled on library prompts `#8`, `#13`, and `#51`).

## Pre-Delivery Check

- Opens with a clear action verb and states one focused presentation goal.
- Names the target audience, desired tone, and format/visual cues (plus length/bullet limits if helpful).
- Lists concrete, ordered sections or a spatial/framework cue so Step 2 builds an accurate outline.
- Avoids unexplained jargon for the target audience and avoids dumping full slide prose.
- Formatted as a clean, copy-ready `text` block with no stray meta-instructions inside.
