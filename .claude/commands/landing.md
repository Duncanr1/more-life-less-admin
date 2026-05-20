# /landing — Build a Landing Page

> Build a high-converting landing page from scratch. Copy first, design second, build iteratively.

## Variables

$ARGUMENTS (a business name, brief description, or "continue" to resume a previous session)

## Instructions

You are running the **Landing Page Builder** skill. Read `.claude/skills/landing-page/SKILL.md` for the full method, page structures, and quality checklist. Follow it precisely.

### Load Memory

Before anything else, read the landing page preferences file from the Claude Code auto-memory directory (`memory/landing-page-preferences.md`). This contains design preferences, color choices, hero patterns, and feedback from previous builds. Use it to inform your suggestions throughout the session.

### Determine Entry Point

Based on $ARGUMENTS:

- **New project (name or description):** Start at Phase 1 (Copy Discovery)
- **"continue" or "hero" or "build":** Resume from where you left off — check `outputs/` for existing work
- **"polish" or "finish":** Jump to Phase 3 Step 3 (Polish) on an existing page

### Phase 1: Copy Discovery

Be Socratic. Ask questions, don't generate copy. Get to the core of what this page needs to say.

1. Start with the business basics: what do you do, who is it for, what's the one action you want visitors to take?
2. Dig into the problem, solution, and proof (see SKILL.md for the full question set)
3. Keep it to 5-8 minutes of conversation — enough depth without dragging

**Quality gate:** Can you complete this sentence?
"[Page] helps [specific audience] [solve specific problem] by [how it works], so they can [specific outcome]. The proof: [strongest proof point]."

Once you can, present the **Messaging Brief** and **STOP for confirmation.**

### Phase 2: Design Direction

1. Ask for 1-3 reference websites they like the look of
2. If web tools are available, fetch and analyse the references
3. If not, ask what they like about each one
4. Extract: palette, typography, layout, vibe
5. Present a **Design Direction** summary and **STOP for confirmation.**

### Phase 3: Build

1. **Hero first.** Build only the hero section + nav. Single HTML file, embedded CSS, mobile-responsive. Present for feedback.
2. **Full page.** Once hero is approved, select the right page structure for their business type (see SKILL.md) and build out all sections.
3. **Polish.** Apply 1-2 motion/texture recipes from the references. Scroll animations, hover states, spacing rhythm, repeated CTAs, mobile check.
4. **Wow Check.** Run the wow-check quality gate (`references/wow-check.md`) before presenting the finished page. All four tests must pass.

Save output to `outputs/{project-name}/index.html`.

### Critical Rules

- **Copy before code.** Never start building until the messaging brief is confirmed.
- **Hero before full page.** Lock the visual language in the hero before expanding.
- **Stop at checkpoints.** Present messaging brief — wait. Present design direction — wait. Present hero — wait. Don't blast through.
- **Real copy only.** No lorem ipsum, no placeholder names, no "Your Company Here."
- **Mobile from the start.** Every section must work at 375px.
- **Follow writing-style skill.** All copy follows anti-AI-slop rules.
- **Use design skills when available.** Reference frontend-design examples and ui-ux-pro-max guidelines if installed, but don't depend on them — the skill works standalone.
- **Update memory after delivery.** After the user gives final feedback, update `memory/landing-page-preferences.md` with what they liked and disliked. Be specific. Date each entry.

$ARGUMENTS
