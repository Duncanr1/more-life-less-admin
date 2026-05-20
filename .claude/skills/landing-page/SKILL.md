---
name: landing-page-builder
description: >
  Build high-converting landing pages from scratch using a copy-first method.
  Socratic discovery to nail the messaging, design direction from reference sites,
  then iterative build starting with the hero. Produces production-ready HTML/CSS.
  Includes best-practice page structures for consultants, SaaS, products, and creators.
user-invocable: false
---

# Landing Page Builder Skill

Build landing pages that look custom and convert. Copy first, design second, build iteratively.

---

## Philosophy

Most AI-generated websites look the same because people start with "make me a website." The AI has nothing specific to work with, so it produces vanilla output.

This skill front-loads the thinking. By the time we start building, we know exactly what the page needs to say, who it's talking to, and what it should look and feel like. The design serves the message, not the other way around.

The method: **Copy > Direction > Build.**

---

## Phase 1: Copy Discovery (Socratic)

Before touching any code, nail the messaging. Ask questions. Push for specifics. Don't accept vague answers.

### The Core Questions

Ask these in conversation, not as a form. Pick the ones that matter most based on context. Aim for 5-8 minutes of back-and-forth, not an interrogation.

**The Business:**
- What do you do, in one sentence? (If they can't say it simply, the landing page won't work)
- Who is this for? Be specific — not "businesses" but "freelance designers making $50-150k who want to raise their prices"
- What's the ONE thing you want someone to do on this page? (Book a call, sign up, buy, download?)

**The Problem:**
- What problem does this solve?
- What happens if they don't solve it? (The cost of inaction — this drives urgency)
- What have they already tried that didn't work? (Positions you against alternatives)

**The Solution:**
- How does it work? Walk me through the 3-step version.
- What makes this different from the obvious alternatives?
- What result do people actually get? (Specific outcomes, numbers, timeframes)

**The Proof:**
- What's your strongest proof point? (Testimonial, case study, number, credential)
- How many customers/clients? How long in business?
- Any recognisable names or logos you can use?

**The Voice:**
- How do you want this to sound? (Professional, casual, bold, understated?)
- Any brands or people whose tone you like?

### Quality Gate

You're done with discovery when you can fill in this sentence:

**"[Page name] helps [specific audience] [solve specific problem] by [how it works], so they can [specific outcome]. The proof: [strongest proof point]."**

If that sentence is vague, keep asking.

### Output: Messaging Brief

After discovery, present a short messaging brief for confirmation:

```
HEADLINE: [The core promise in 8-12 words]
SUBHEADLINE: [Supporting detail — what, for whom, or how]
PRIMARY CTA: [Button text + what happens when they click]
KEY PAIN POINTS: [2-3 specific problems the audience has]
PROOF POINTS: [2-3 strongest credibility signals]
VOICE: [2-3 words describing the tone]
```

**STOP. Get confirmation before moving on.**

---

## Phase 2: Design Direction

### Read Preferences

Before asking questions, read `memory/landing-page-preferences.md` (in the Claude Code auto-memory directory). If it exists and has relevant data, tell the user: "Based on your previous builds, you tend to prefer [X]. Continue with that direction or try something different?"

### Cross-Reference Design Library

If `frontend-design/references/example-catalog.md` exists, scan it for examples that match the emerging vibe. Name the closest match(es) in your design direction — e.g., "Drawing from the Terminal/dark SaaS style in examples 3 and 7." This gives you concrete CSS patterns to reference later. If the catalog doesn't exist, skip this step.

### Reference Sites

Ask: "Share 1-3 websites you like the look of. They don't have to be in your industry — just sites where you thought 'I want mine to feel like that.'"

For each reference site:
- Read the site using web fetch tools if available
- If not available, ask the person to describe what they like about it

**Extract from each reference:**
- Colour approach (dark/light, muted/vibrant, how many accent colours)
- Typography feel (clean sans-serif, editorial serif, mix, bold headings vs elegant)
- Layout density (spacious/airy vs compact/information-dense)
- Visual style (minimal, illustrative, photographic, abstract, geometric)
- Animation level (none, subtle, dramatic)
- Overall vibe in 3 words

### Synthesise a Design Direction

Combine what you've extracted into a clear direction:

```
PALETTE: [dark/light] with [accent colour feel]
TYPOGRAPHY: [heading style] + [body style]
LAYOUT: [spacious/compact], [structure pattern]
VIBE: [3 words]
REFERENCE BLEND: [what you're taking from each reference]
```

**STOP. Get confirmation before building.**

---

## Phase 3: Build (Hero First)

### Step 1: Hero Section

Build ONLY the hero section first. This locks the visual language for the entire page.

**Pick a hero pattern** from `references/hero-patterns.md` that matches the design direction. Use its CSS recipe as the starting skeleton — don't build from scratch. Adapt the recipe's colors, fonts, and copy to match the messaging brief and design direction.

If `frontend-design/references/example-catalog.md` matched a specific example in Phase 2, read 1-2 of those example HTML files for CSS variable patterns, spacing rhythm, and design details to carry forward.

The hero must include:
- Navigation bar
- Headline (from messaging brief)
- Subheadline
- Primary CTA button
- Supporting element (visual, social proof, or secondary info)
- Proper spacing, typography, and colour from the design direction

**Technical standards:**
- Single HTML file with embedded CSS (no external dependencies except Google Fonts)
- Mobile-responsive from the start (test at 375px, 768px, 1280px)
- Smooth, production-quality CSS (no pixelation, clean anti-aliasing)
- Semantic HTML
- Page should feel finished, not like a wireframe

**Present the hero. Get feedback. Iterate until it feels right.**

### Step 2: Full Page

Once the hero is approved, build out the remaining sections. Use the page structure that matches their business type (see reference below).

Build section by section if needed — don't dump the whole page at once if the person wants to review as you go.

**Every section should:**
- Have a clear purpose (what does this section convince the visitor of?)
- Include real copy from the messaging brief, not lorem ipsum
- Follow the visual language established in the hero
- Work on mobile

### Step 3: Polish

Final pass:
- Apply 1-2 motion/texture recipes from `references/motion-texture-recipes.md` (grain overlay, entrance animations, hover effects — pick what fits)
- Scroll-reveal animations (subtle, not distracting)
- Hover states on all interactive elements
- Consistent spacing rhythm throughout
- Social proof or trust signals visible without scrolling too far
- CTA repeated at natural decision points (not just top and bottom)
- Sticky nav or mobile CTA if appropriate

### Step 4: Wow Check

Before presenting the finished page, run `references/wow-check.md`. All four tests must pass:
1. Screenshot test — would someone share this?
2. Unexpected element test — is there a delightful surprise?
3. Template test — could Squarespace produce this?
4. Craft signals checklist — target 5+ out of 8

If the page fails any test, fix it before presenting. The page ships when it passes both the functional Quality Checklist AND the Wow Check.

---

## Page Structures by Business Type

Use these as starting frameworks. Adapt based on what the copy discovery reveals.

### Consultant / Agency / Service Business

| Section | Purpose | Key Element |
|---------|---------|-------------|
| Hero | Promise + CTA | Headline, subheadline, book-a-call button |
| Pain points | "Sound familiar?" | 3 problems the audience recognises |
| Social proof | Credibility | Testimonial, client quote, or metric |
| How it works | Remove friction | 3 simple steps |
| Benefits / Outcomes | What changes | Specific results they'll get |
| Trust signals | Reduce risk | Location, credentials, guarantees |
| Final CTA | Close | Restate the promise, repeat CTA |

### SaaS / Software Product

| Section | Purpose | Key Element |
|---------|---------|-------------|
| Hero | Product + value prop | Headline, screenshot or demo, CTA |
| Logo bar | Social proof | Customer logos or "trusted by X companies" |
| Features | What it does | 3-4 key features with visuals |
| How it works | Clarity | 3-step flow or product walkthrough |
| Testimonials | Trust | 2-3 customer quotes with names/photos |
| Pricing | Decision point | Clear plans, highlight recommended |
| FAQ | Objection handling | 5-6 common questions |
| Final CTA | Close | Free trial or demo CTA |

### Creator / Personal Brand / Course

| Section | Purpose | Key Element |
|---------|---------|-------------|
| Hero | Hook + promise | Bold headline, personal photo, CTA |
| The problem | Empathy | Describe their current situation |
| Your story | Connection | Brief credibility narrative (not a CV) |
| What you'll learn/get | Value | Clear list of outcomes or deliverables |
| Social proof | Trust | Testimonials, numbers, media logos |
| Pricing or offer | Decision | What they get, what it costs |
| FAQ | Objection handling | Address hesitations |
| Final CTA | Close | Urgency or scarcity if genuine |

### Product / E-commerce (Single Product)

| Section | Purpose | Key Element |
|---------|---------|-------------|
| Hero | Product visual + headline | Big product image, key benefit, buy CTA |
| Benefits | Why this product | 3-4 benefits (not features) |
| How it works / what's included | Clarity | Product details, specs, or contents |
| Social proof | Trust | Reviews, ratings, "as seen in" |
| Comparison | Differentiation | Why this vs alternatives |
| FAQ | Objection handling | Shipping, returns, common questions |
| Final CTA | Close | Buy button, guarantee |

---

## Quality Checklist

Before delivering a finished page:

- [ ] Headline makes sense without reading anything else on the page
- [ ] CTA is clear — visitor knows exactly what happens when they click
- [ ] Page works on mobile (text readable, buttons tappable, nothing overflows)
- [ ] No lorem ipsum or placeholder content
- [ ] Visual hierarchy is clear (eye moves headline > subheadline > CTA naturally)
- [ ] Trust signal visible within first two scrolls
- [ ] Load time is fast (single file, no heavy assets, optimised fonts)
- [ ] Copy passes the "so what?" test — every section earns its place
- [ ] Design matches the approved direction (palette, typography, vibe)
- [ ] All interactive elements have hover/focus states

---

## Anti-Patterns

- Building before the copy is nailed (design without message = vanilla)
- Using placeholder text ("Lorem ipsum", "Your Company Name Here")
- Overdesigning the hero and neglecting the rest of the page
- Too many CTAs with different actions (pick ONE primary action)
- Generic stock-photo feel (geometric abstractions > fake lifestyle photos)
- Walls of text with no visual breaks
- Animations that distract from the message
- Ignoring mobile until the end
- "Guru" landing page energy (countdown timers, fake urgency, ALL CAPS headlines)

---

## Learning System

This skill gets better over time by remembering what works.

- **At session start:** Read `memory/landing-page-preferences.md` (Claude Code auto-memory directory). Use stored preferences to inform design direction suggestions.
- **After user feedback:** Append what the user liked or disliked to the preferences file with a date. Be specific — "liked the mouse-tracking spotlight on the hero" not "liked the hero."
- **After delivery:** Update the file with any new patterns, colors, or approaches that got a positive reaction.

---

## Integration

- Uses `frontend-design` skill for design examples and patterns when available
- Uses `ui-ux-pro-max` skill for typography, colour palettes, and UX guidelines when available
- Uses `writing-style` skill for all copy output (no AI slop)
- References `references/hero-patterns.md` for hero section starting skeletons
- References `references/motion-texture-recipes.md` for polish-phase effects
- Runs `references/wow-check.md` as quality gate before delivery
- Output goes to `outputs/` directory
- Can reference any site shared by the user for design direction
