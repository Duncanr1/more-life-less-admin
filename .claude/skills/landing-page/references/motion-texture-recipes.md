# Motion & Texture Recipes

Copy-paste CSS snippets to elevate landing pages from functional to polished. Pick 2-3 per build — don't overdo it.

---

## Background Textures

### 1. Gradient Mesh Blobs

Soft, organic color blobs behind content. Works with any palette.

```css
.bg-mesh {
  position: relative;
  overflow: hidden;
}
.bg-mesh::before,
.bg-mesh::after {
  content: '';
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.4;
  pointer-events: none;
}
.bg-mesh::before {
  width: 500px; height: 500px;
  background: var(--accent-1, #6366f1);
  top: -15%; left: -10%;
}
.bg-mesh::after {
  width: 400px; height: 400px;
  background: var(--accent-2, #ec4899);
  bottom: -15%; right: -10%;
}
```

### 2. Noise/Grain Overlay

Adds subtle film grain texture. Makes flat backgrounds feel tactile.

```css
.bg-grain::after {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 9999;
  opacity: 0.5;
}
/* Performance: fixed position + will-change avoids repaint on scroll */
```

### 3. Dot Grid

Clean, technical dot pattern. Good for SaaS/dev tools.

```css
.bg-dots {
  background-image: radial-gradient(circle, rgba(255,255,255,0.08) 1px, transparent 1px);
  background-size: 24px 24px;
}
/* Fade edges with mask */
.bg-dots-masked {
  background-image: radial-gradient(circle, rgba(255,255,255,0.08) 1px, transparent 1px);
  background-size: 24px 24px;
  mask-image: radial-gradient(ellipse 70% 50% at 50% 50%, black 30%, transparent 100%);
}
```

### 4. Tech Grid with Radial Mask

Subtle grid lines that fade from center. Terminal/hacker aesthetic.

```css
.bg-techgrid {
  background-image:
    linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
  background-size: 40px 40px;
  mask-image: radial-gradient(ellipse 60% 50% at 50% 50%, black 40%, transparent 100%);
}
```

### 5. Brushed Metal

Subtle directional noise that looks like brushed aluminum.

```css
.bg-brushed {
  background:
    linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.03) 50%, transparent 100%),
    linear-gradient(var(--bg-color, #1a1a1a), var(--bg-color, #1a1a1a));
  background-size: 3px 100%, 100% 100%;
}
```

---

## Text Effects

### 6. Gradient Text Clip

Text filled with a gradient. Use sparingly — one headline max.

```css
.text-gradient {
  background: linear-gradient(135deg, var(--grad-1, #6366f1), var(--grad-2, #ec4899));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

### 7. Glow Text

Soft neon glow behind text. Works on dark backgrounds only.

```css
.text-glow {
  text-shadow:
    0 0 20px rgba(99, 102, 241, 0.5),
    0 0 40px rgba(99, 102, 241, 0.2);
}
```

### 8. Stroke-Only Text

Outlined text with no fill. Bold and graphic.

```css
.text-stroke {
  color: transparent;
  -webkit-text-stroke: 2px var(--stroke-color, #fff);
  font-weight: 900;
}
/* Fallback for Firefox */
@supports not (-webkit-text-stroke: 1px black) {
  .text-stroke { color: var(--stroke-color, #fff); }
}
```

### 9. Triple-Font Heading

Display + serif italic + mono label stack. Creates visual hierarchy within a single heading block.

```css
.heading-triple .heading__label {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  opacity: 0.6;
  display: block;
  margin-bottom: 0.75rem;
}
.heading-triple .heading__main {
  font-family: 'Inter', sans-serif;
  font-size: clamp(2rem, 5vw, 4rem);
  font-weight: 800;
  display: block;
}
.heading-triple .heading__accent {
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-weight: 400;
}
```

---

## Entrance Animations

All animations include `prefers-reduced-motion` fallback. Use `IntersectionObserver` (see JS at bottom) to trigger on scroll.

### 10. Blur Reveal

Element starts blurred and transparent, sharpens into view.

```css
.reveal-blur {
  opacity: 0;
  filter: blur(10px);
  transform: translateY(20px);
  transition: opacity 0.8s ease, filter 0.8s ease, transform 0.8s ease;
}
.reveal-blur.is-visible {
  opacity: 1;
  filter: blur(0);
  transform: translateY(0);
}
@media (prefers-reduced-motion: reduce) {
  .reveal-blur { opacity: 1; filter: none; transform: none; transition: none; }
}
```

### 11. Clip-Path Wipe

Content reveals via a clip-path expansion.

```css
.reveal-wipe {
  clip-path: inset(0 100% 0 0);
  transition: clip-path 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.reveal-wipe.is-visible {
  clip-path: inset(0 0 0 0);
}
@media (prefers-reduced-motion: reduce) {
  .reveal-wipe { clip-path: none; transition: none; }
}
```

### 12. Staggered Cascade

Children animate in one after another.

```css
.cascade > * {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.5s ease, transform 0.5s ease;
}
.cascade.is-visible > * { opacity: 1; transform: translateY(0); }
.cascade.is-visible > *:nth-child(1) { transition-delay: 0s; }
.cascade.is-visible > *:nth-child(2) { transition-delay: 0.1s; }
.cascade.is-visible > *:nth-child(3) { transition-delay: 0.2s; }
.cascade.is-visible > *:nth-child(4) { transition-delay: 0.3s; }
.cascade.is-visible > *:nth-child(5) { transition-delay: 0.4s; }
@media (prefers-reduced-motion: reduce) {
  .cascade > * { opacity: 1; transform: none; transition: none; }
}
```

### 13. Slide-Up with Spring Easing

Bouncy entrance. Good for cards and feature blocks.

```css
.reveal-spring {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.6s ease, transform 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.reveal-spring.is-visible {
  opacity: 1;
  transform: translateY(0);
}
@media (prefers-reduced-motion: reduce) {
  .reveal-spring { opacity: 1; transform: none; transition: none; }
}
```

---

## Interactive Effects

### 14. Mouse-Tracking Spotlight

Radial gradient follows the cursor. Atmospheric.

```css
.spotlight {
  position: relative;
}
.spotlight::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(600px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
    rgba(99, 102, 241, 0.08), transparent 60%);
  pointer-events: none;
  z-index: 0;
}
```
```js
document.querySelector('.spotlight').addEventListener('mousemove', (e) => {
  const rect = e.currentTarget.getBoundingClientRect();
  e.currentTarget.style.setProperty('--mouse-x', `${e.clientX - rect.left}px`);
  e.currentTarget.style.setProperty('--mouse-y', `${e.clientY - rect.top}px`);
});
```

### 15. Hover Shadow Escalation

Shadow grows on hover. Good for cards.

```css
.card-hover {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}
.card-hover:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0,0,0,0.15);
}
```

### 16. Ghost-to-Fill Button

Outlined button fills on hover. Clean and satisfying.

```css
.btn-ghost {
  padding: 0.75rem 2rem;
  border: 2px solid currentColor;
  background: transparent;
  color: inherit;
  font-weight: 600;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: color 0.3s ease;
}
.btn-ghost::before {
  content: '';
  position: absolute;
  inset: 0;
  background: currentColor;
  transform: scaleX(0);
  transform-origin: right;
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: -1;
}
.btn-ghost:hover::before { transform: scaleX(1); transform-origin: left; }
.btn-ghost:hover { color: var(--bg-color, #fff); }
```

### 17. Desaturated-to-Color Image

Images start grey, colorize on hover. Good for team/logo grids.

```css
.img-desat {
  filter: grayscale(100%);
  opacity: 0.7;
  transition: filter 0.4s ease, opacity 0.4s ease;
}
.img-desat:hover {
  filter: grayscale(0%);
  opacity: 1;
}
```

---

## Atmospheric Effects

### 18. Ambient Glow Blob

Slow-moving, soft color blob for backgrounds. More subtle than gradient mesh.

```css
.glow-blob {
  position: absolute;
  width: 400px;
  height: 400px;
  border-radius: 50%;
  background: var(--glow-color, rgba(99, 102, 241, 0.15));
  filter: blur(100px);
  animation: glow-drift 15s ease-in-out infinite alternate;
  pointer-events: none;
}
@keyframes glow-drift {
  0% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(30px, -20px) scale(1.05); }
  66% { transform: translate(-20px, 15px) scale(0.95); }
  100% { transform: translate(10px, -10px) scale(1.02); }
}
@media (prefers-reduced-motion: reduce) {
  .glow-blob { animation: none; }
}
```

### 19. CRT Scanline

Faint horizontal lines for retro/hacker feel. Overlay on the whole hero.

```css
.scanline-overlay {
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(255,255,255,0.015) 2px,
    rgba(255,255,255,0.015) 4px
  );
  pointer-events: none;
}
/* Performance: no animation needed, pure CSS, zero JS */
```

### 20. Glass Morphism Panel

Frosted glass effect for content cards or nav overlays.

```css
.glass {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}
/* Dark variant */
.glass--dark {
  background: rgba(0, 0, 0, 0.3);
  border-color: rgba(255, 255, 255, 0.05);
}
/* Performance note: backdrop-filter can be expensive on large areas.
   Use on smaller panels (nav, cards), not full-page overlays. */
```

---

## Scroll Observer (Required for Entrance Animations)

Drop this at the bottom of the HTML file. Triggers `.is-visible` on any element with a `reveal-*` or `cascade` class.

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('is-visible');
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

document.querySelectorAll('.reveal-blur, .reveal-wipe, .reveal-spring, .cascade')
  .forEach(el => observer.observe(el));
```
