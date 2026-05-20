# Landing Page Builder — Claude Code Skill

A Claude Code skill that builds high-converting landing pages from scratch. Copy first, design second, build iteratively.

## What it does

Run `/landing` in Claude Code and it walks you through:

1. **Copy Discovery** — Socratic questioning to nail your messaging before touching code
2. **Design Direction** — Analyse reference sites to extract palette, typography, layout, vibe
3. **Build** — Hero first, then full page, then polish. Single HTML file, production-ready

The output is a standalone HTML/CSS file with no dependencies (except Google Fonts). Mobile-responsive, animated, ready to deploy.

## What's included

| Skill | Purpose |
|-------|---------|
| `landing-page` | Core build method, page structures, quality checklist |
| `frontend-design` | 9 curated design examples (HTML) for reference and adaptation |
| `ui-ux-pro-max` | Typography, color palettes, UX guidelines, 13 framework stacks |
| `writing-style` | Anti-AI-slop enforcement for all copy output |

### Reference libraries

- **8 hero patterns** with copy-paste CSS recipes (Cinematic Gradient, Editorial, Terminal, Minimal, Split Visual, Parallax, Neo-Brutalist, Video Backdrop)
- **20 motion/texture recipes** (grain overlays, gradient text, scroll animations, mouse tracking, glass morphism)
- **Wow Check** quality gate — catches "correct but boring" output

## Install

Clone this repo into your project, or copy the `.claude/` directory into your existing workspace:

```bash
git clone https://github.com/Duncanr1/more-life-less-admin.git
cp -r more-life-less-admin/.claude/ your-project/.claude/
```

Or add it as a git submodule if you want to pull updates.

## Usage

```
/landing MyBusiness
/landing continue
/landing polish
```

The skill saves output to `outputs/{project-name}/index.html`.

## Learning system

The skill remembers your design preferences across sessions. After each build, it updates a preferences file with what you liked and disliked (colors, hero patterns, layout choices). Next time you run `/landing`, it starts from where your taste left off.

## Example output

See `examples/more-life-less-admin/index.html` for a sample page built with this skill.
