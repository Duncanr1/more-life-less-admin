# Wow Check

Aesthetic quality gate. Run this AFTER the functional Quality Checklist passes. A page can be correct and still boring. This catches boring.

---

## The Four Tests

### 1. Screenshot Test

Take a mental screenshot of the hero section.

**Would someone share this in a design inspiration channel?** If no, ask: what's missing? What would make someone stop scrolling and screenshot this?

Common fixes: stronger color contrast, a texture or animation that catches the eye, bolder typography choice, an unexpected layout break.

### 2. Unexpected Element Test

**Is there one thing on this page the user didn't ask for but will love?** Something that makes them say "oh, nice."

Examples: a custom cursor effect on the hero, an animated gradient behind the headline, a clever hover state on the CTA, a scroll-triggered color shift, a subtle grain texture, styled scrollbar, a mono label they didn't specify.

If nothing qualifies — add one. Pick from `motion-texture-recipes.md`.

### 3. Template Test

**Could Squarespace, Framer, or a free Tailwind template produce this?** If yes, the page doesn't have enough craft. It needs more intentional design decisions.

Signs you're in template territory:
- Plain white/dark background with no texture
- Standard border-radius cards with drop shadows
- Default hover states (color change only)
- Single font weight used everywhere
- No animation or only basic fade-in
- Generic spacing (equal padding everywhere)

### 4. Craft Signals Checklist

Count how many of these the page has. **Target: 5+ out of 8.**

- [ ] Custom `::selection` color (matches brand palette)
- [ ] Styled scrollbar (webkit + Firefox, or hidden with custom indicator)
- [ ] Background texture or pattern (grain, dots, grid, gradient mesh)
- [ ] Intentional hover states (not just color swap — transforms, shadows, fills)
- [ ] At least one scroll-triggered animation
- [ ] 2+ font families used with clear hierarchy
- [ ] A color surprise (one element breaks the palette rules in a good way)
- [ ] Designed spacing rhythm (not equal padding — intentional variation between sections)

---

## If the Page Fails

1. Pick a hero pattern from `hero-patterns.md` that fits the brand
2. Add 1-2 motion/texture recipes from `motion-texture-recipes.md`
3. Check if typography is working hard enough (try a triple-font heading, gradient text, or stroke text)
4. Add missing craft signals from the checklist
5. Re-run all four tests

The page ships when it passes both the functional Quality Checklist AND all four Wow Check tests.
