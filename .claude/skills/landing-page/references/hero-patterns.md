# Hero Patterns Library

8 named hero archetypes. Pick one based on brand vibe and business type, then use the CSS recipe as your starting skeleton.

---

## 1. Cinematic Gradient

**When to use:** SaaS, premium tools, dark-mode brands, anything that needs to feel expensive without photography.
**Frontend-design match:** Dark SaaS examples with gradient backgrounds.
**Signature:** Giant headline floating over animated gradient mesh blobs.

```html
<section class="hero hero--cinematic">
  <div class="hero__gradient-bg">
    <div class="blob blob--1"></div>
    <div class="blob blob--2"></div>
    <div class="blob blob--3"></div>
  </div>
  <div class="hero__content">
    <p class="hero__label">LABEL TEXT</p>
    <h1 class="hero__headline">Your headline here</h1>
    <p class="hero__sub">Supporting line goes here</p>
    <a href="#" class="hero__cta">Call to Action</a>
  </div>
</section>
```

```css
.hero--cinematic {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: #0a0a0f;
  color: #fff;
}
.hero__gradient-bg {
  position: absolute;
  inset: 0;
  filter: blur(80px);
  opacity: 0.6;
}
.blob {
  position: absolute;
  border-radius: 50%;
  animation: float 12s ease-in-out infinite alternate;
}
.blob--1 { width: 500px; height: 500px; background: #6366f1; top: -10%; left: -5%; }
.blob--2 { width: 400px; height: 400px; background: #ec4899; bottom: -10%; right: -5%; animation-delay: -4s; }
.blob--3 { width: 300px; height: 300px; background: #06b6d4; top: 30%; left: 40%; animation-delay: -8s; }
@keyframes float {
  to { transform: translate(60px, -40px) scale(1.1); }
}
.hero__content {
  position: relative;
  z-index: 1;
  text-align: center;
  max-width: 800px;
  padding: 2rem;
}
.hero__label {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  opacity: 0.7;
  margin-bottom: 1.5rem;
}
.hero__headline {
  font-size: clamp(2.5rem, 7vw, 5rem);
  font-weight: 700;
  line-height: 1.05;
  margin-bottom: 1.5rem;
}
.hero__sub {
  font-size: 1.2rem;
  opacity: 0.8;
  max-width: 600px;
  margin: 0 auto 2rem;
}
@media (prefers-reduced-motion: reduce) {
  .blob { animation: none; }
}
```

---

## 2. Editorial Asymmetric

**When to use:** Luxury, consultants, creators, anyone who wants to look like a magazine editorial.
**Frontend-design match:** Clean editorial layouts with serif typography.
**Signature:** Serif headline, 7/5 grid split, generous whitespace, understated elegance.

```html
<section class="hero hero--editorial">
  <div class="hero__grid">
    <div class="hero__text">
      <p class="hero__eyebrow">Eyebrow text</p>
      <h1 class="hero__headline">A headline with <em>editorial weight</em></h1>
      <p class="hero__sub">One or two sentences that support the headline.</p>
      <a href="#" class="hero__cta">Call to Action</a>
    </div>
    <div class="hero__visual">
      <div class="hero__image-placeholder"></div>
    </div>
  </div>
</section>
```

```css
.hero--editorial {
  min-height: 100vh;
  display: flex;
  align-items: center;
  background: #faf9f6;
  color: #1a1a1a;
  padding: 6rem 4rem;
}
.hero__grid {
  display: grid;
  grid-template-columns: 7fr 5fr;
  gap: 4rem;
  max-width: 1300px;
  margin: 0 auto;
  align-items: center;
}
.hero__eyebrow {
  font-family: 'Inter', sans-serif;
  font-size: 0.7rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: #888;
  margin-bottom: 2rem;
}
.hero__headline {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  font-weight: 400;
  line-height: 1.15;
  margin-bottom: 1.5rem;
}
.hero__headline em {
  font-style: italic;
  color: #b8860b;
}
.hero__sub {
  font-size: 1.1rem;
  line-height: 1.7;
  color: #555;
  max-width: 520px;
  margin-bottom: 2.5rem;
}
.hero__image-placeholder {
  width: 100%;
  aspect-ratio: 4/5;
  background: #e8e4de;
  border-radius: 2px;
}
@media (max-width: 768px) {
  .hero--editorial { padding: 4rem 1.5rem; }
  .hero__grid { grid-template-columns: 1fr; gap: 2rem; }
}
```

---

## 3. Terminal / Hacker

**When to use:** Dev tools, security, crypto, AI/ML products, anything targeting technical audiences.
**Frontend-design match:** Terminal/hacker aesthetic examples with mono fonts and grid backgrounds.
**Signature:** Mono labels, HUD brackets, scan-line texture, tech grid background.

```html
<section class="hero hero--terminal">
  <div class="hero__grid-bg"></div>
  <div class="hero__scanline"></div>
  <div class="hero__content">
    <div class="hero__bracket-top"></div>
    <p class="hero__label">[SYSTEM.INIT]</p>
    <h1 class="hero__headline">Your headline here</h1>
    <p class="hero__sub">// supporting line in mono</p>
    <div class="hero__cta-row">
      <a href="#" class="hero__cta hero__cta--primary">$ get-started</a>
      <a href="#" class="hero__cta hero__cta--ghost">view docs --></a>
    </div>
    <div class="hero__bracket-bottom"></div>
  </div>
</section>
```

```css
.hero--terminal {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #0c0c0c;
  color: #e0e0e0;
  overflow: hidden;
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
}
.hero__grid-bg {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
  background-size: 40px 40px;
  mask-image: radial-gradient(ellipse 60% 50% at 50% 50%, black 40%, transparent 100%);
}
.hero__scanline {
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
.hero__content {
  position: relative;
  z-index: 1;
  text-align: center;
  max-width: 750px;
  padding: 2rem;
}
.hero__label {
  font-size: 0.75rem;
  color: #00ff88;
  letter-spacing: 0.15em;
  margin-bottom: 1.5rem;
}
.hero__headline {
  font-family: 'Inter', sans-serif;
  font-size: clamp(2rem, 6vw, 4rem);
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: 1rem;
}
.hero__sub {
  font-size: 0.9rem;
  color: #888;
  margin-bottom: 2rem;
}
.hero__cta--primary {
  display: inline-block;
  background: #00ff88;
  color: #0c0c0c;
  padding: 0.75rem 2rem;
  font-weight: 700;
  text-decoration: none;
  font-family: inherit;
  font-size: 0.85rem;
}
.hero__cta--ghost {
  display: inline-block;
  color: #00ff88;
  padding: 0.75rem 2rem;
  text-decoration: none;
  font-family: inherit;
  font-size: 0.85rem;
}
@media (prefers-reduced-motion: reduce) {
  .hero__scanline { display: none; }
}
```

---

## 4. Minimal Statement

**When to use:** Confident brands, personal brands, high-end agencies. When the message is strong enough to stand alone.
**Frontend-design match:** Minimal/typographic examples.
**Signature:** One massive centered sentence, almost nothing else. Confident whitespace.

```html
<section class="hero hero--minimal">
  <div class="hero__content">
    <h1 class="hero__headline">One sentence that says everything.</h1>
    <a href="#" class="hero__cta">Do The Thing</a>
  </div>
</section>
```

```css
.hero--minimal {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #fff;
  color: #111;
  padding: 4rem 2rem;
}
.hero__content {
  text-align: center;
  max-width: 900px;
}
.hero__headline {
  font-size: clamp(2.5rem, 8vw, 6rem);
  font-weight: 300;
  line-height: 1.1;
  letter-spacing: -0.02em;
  margin-bottom: 3rem;
}
.hero__cta {
  display: inline-block;
  font-size: 0.8rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #111;
  text-decoration: none;
  border-bottom: 2px solid #111;
  padding-bottom: 0.3rem;
  transition: opacity 0.3s ease;
}
.hero__cta:hover { opacity: 0.5; }
```

---

## 5. Split Visual

**When to use:** Products with strong visuals, apps with screenshots, anything where you have a compelling image.
**Frontend-design match:** Split-screen or asymmetric visual layouts.
**Signature:** Half text / half image with a clip-path or diagonal divide.

```html
<section class="hero hero--split">
  <div class="hero__text-side">
    <p class="hero__label">Label</p>
    <h1 class="hero__headline">Headline with impact</h1>
    <p class="hero__sub">Supporting text that makes you want to learn more.</p>
    <a href="#" class="hero__cta">Get Started</a>
  </div>
  <div class="hero__image-side">
    <div class="hero__image-placeholder"></div>
  </div>
</section>
```

```css
.hero--split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  min-height: 100vh;
}
.hero__text-side {
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 4rem 5rem 4rem 4rem;
  background: #111;
  color: #fff;
}
.hero__image-side {
  position: relative;
  overflow: hidden;
}
.hero__image-side::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 60px;
  background: #111;
  clip-path: polygon(0 0, 100% 0, 0 100%);
  z-index: 1;
}
.hero__image-placeholder {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #1a1a2e, #16213e, #0f3460);
  min-height: 100vh;
}
.hero__label {
  font-size: 0.7rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  opacity: 0.6;
  margin-bottom: 2rem;
}
.hero__headline {
  font-size: clamp(2rem, 4vw, 3.5rem);
  font-weight: 700;
  line-height: 1.1;
  margin-bottom: 1.5rem;
}
.hero__sub {
  font-size: 1rem;
  opacity: 0.7;
  line-height: 1.7;
  max-width: 450px;
  margin-bottom: 2.5rem;
}
@media (max-width: 768px) {
  .hero--split { grid-template-columns: 1fr; }
  .hero__text-side { padding: 4rem 1.5rem; }
  .hero__image-side { min-height: 50vh; }
  .hero__image-side::before { display: none; }
}
```

---

## 6. Parallax Layered

**When to use:** Immersive brands, adventure, storytelling, anything that benefits from depth.
**Frontend-design match:** Multi-layer or immersive hero examples.
**Signature:** Multiple depth layers that shift on scroll for a sense of depth.

```html
<section class="hero hero--parallax">
  <div class="hero__layer hero__layer--bg"></div>
  <div class="hero__layer hero__layer--mid"></div>
  <div class="hero__layer hero__layer--fg">
    <div class="hero__content">
      <h1 class="hero__headline">Your Adventure Starts</h1>
      <p class="hero__sub">A single line that draws them in.</p>
      <a href="#" class="hero__cta">Explore</a>
    </div>
  </div>
</section>
```

```css
.hero--parallax {
  position: relative;
  min-height: 100vh;
  overflow: hidden;
  color: #fff;
}
.hero__layer {
  position: absolute;
  inset: 0;
}
.hero__layer--bg {
  background: linear-gradient(180deg, #0a1628 0%, #1a2744 50%, #2d3a5c 100%);
  transform: translateZ(-2px) scale(3);
}
.hero__layer--mid {
  background: radial-gradient(ellipse at 50% 80%, rgba(255,140,50,0.15) 0%, transparent 60%);
}
.hero__layer--fg {
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}
.hero__content {
  text-align: center;
  max-width: 700px;
  padding: 2rem;
}
.hero__headline {
  font-size: clamp(3rem, 8vw, 5.5rem);
  font-weight: 700;
  line-height: 1.05;
  margin-bottom: 1rem;
  text-shadow: 0 4px 30px rgba(0,0,0,0.5);
}
.hero__sub {
  font-size: 1.2rem;
  opacity: 0.85;
  margin-bottom: 2.5rem;
}
.hero__cta {
  display: inline-block;
  padding: 1rem 2.5rem;
  border: 2px solid rgba(255,255,255,0.5);
  color: #fff;
  text-decoration: none;
  font-size: 0.85rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  backdrop-filter: blur(4px);
  transition: all 0.3s ease;
}
.hero__cta:hover {
  background: rgba(255,255,255,0.1);
  border-color: #fff;
}
@media (prefers-reduced-motion: reduce) {
  .hero__layer--bg { transform: none; }
}
```

**JS (minimal, for scroll parallax):**
```js
window.addEventListener('scroll', () => {
  const y = window.scrollY;
  document.querySelector('.hero__layer--bg').style.transform = `translateY(${y * 0.3}px)`;
  document.querySelector('.hero__layer--mid').style.transform = `translateY(${y * 0.15}px)`;
}, { passive: true });
```

---

## 7. Neo-Brutalist

**When to use:** Creative agencies, startups, disruptors. When the brand wants to feel bold and anti-corporate.
**Frontend-design match:** Brutalist or high-contrast examples.
**Signature:** Hard borders, offset shadows, saturated accent pops, deliberate rawness.

```html
<section class="hero hero--brutalist">
  <div class="hero__content">
    <div class="hero__tag">NEW</div>
    <h1 class="hero__headline">Big bold thing.</h1>
    <p class="hero__sub">Short, direct. No fluff.</p>
    <a href="#" class="hero__cta">Let's Go</a>
  </div>
</section>
```

```css
.hero--brutalist {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #fffbe6;
  color: #1a1a1a;
  padding: 4rem 2rem;
  border-bottom: 4px solid #1a1a1a;
}
.hero__content {
  max-width: 700px;
  text-align: left;
}
.hero__tag {
  display: inline-block;
  background: #ff5252;
  color: #fff;
  font-size: 0.75rem;
  font-weight: 800;
  padding: 0.3rem 0.8rem;
  border: 3px solid #1a1a1a;
  box-shadow: 4px 4px 0 #1a1a1a;
  margin-bottom: 2rem;
}
.hero__headline {
  font-size: clamp(3rem, 8vw, 6rem);
  font-weight: 900;
  line-height: 0.95;
  margin-bottom: 1.5rem;
  letter-spacing: -0.03em;
}
.hero__sub {
  font-size: 1.25rem;
  line-height: 1.5;
  max-width: 500px;
  margin-bottom: 2rem;
  color: #444;
}
.hero__cta {
  display: inline-block;
  background: #1a1a1a;
  color: #fffbe6;
  padding: 1rem 2.5rem;
  font-size: 1rem;
  font-weight: 700;
  text-decoration: none;
  border: 3px solid #1a1a1a;
  box-shadow: 4px 4px 0 #ff5252;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.hero__cta:hover {
  transform: translate(-2px, -2px);
  box-shadow: 6px 6px 0 #ff5252;
}
```

---

## 8. Video/Media Backdrop

**When to use:** Agencies, events, experience brands. When you have (or will have) strong video/media content.
**Frontend-design match:** Full-bleed media hero examples.
**Signature:** Full-viewport video or image with dark overlay and white type.

```html
<section class="hero hero--video">
  <div class="hero__media">
    <!-- Replace with <video> when media is available -->
    <div class="hero__media-placeholder"></div>
  </div>
  <div class="hero__overlay"></div>
  <div class="hero__content">
    <h1 class="hero__headline">Statement headline</h1>
    <p class="hero__sub">Supporting line beneath.</p>
    <a href="#" class="hero__cta">Primary Action</a>
  </div>
</section>
```

```css
.hero--video {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  color: #fff;
}
.hero__media {
  position: absolute;
  inset: 0;
}
.hero__media video,
.hero__media img,
.hero__media-placeholder {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.hero__media-placeholder {
  background: linear-gradient(135deg, #1a1a2e, #16213e, #0f3460);
}
.hero__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    180deg,
    rgba(0,0,0,0.4) 0%,
    rgba(0,0,0,0.6) 50%,
    rgba(0,0,0,0.8) 100%
  );
}
.hero__content {
  position: relative;
  z-index: 1;
  text-align: center;
  max-width: 800px;
  padding: 2rem;
}
.hero__headline {
  font-size: clamp(2.5rem, 7vw, 5rem);
  font-weight: 700;
  line-height: 1.05;
  margin-bottom: 1.5rem;
  text-shadow: 0 2px 20px rgba(0,0,0,0.3);
}
.hero__sub {
  font-size: 1.2rem;
  opacity: 0.9;
  max-width: 550px;
  margin: 0 auto 2.5rem;
}
.hero__cta {
  display: inline-block;
  padding: 1rem 2.5rem;
  background: #fff;
  color: #111;
  font-weight: 600;
  text-decoration: none;
  font-size: 0.9rem;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.hero__cta:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.3);
}
@media (prefers-reduced-motion: reduce) {
  .hero__media video { animation: none; }
}
```

---

## Usage

During Phase 3 Step 1 (Hero), pick the pattern that best matches the design direction. Use the CSS recipe as the starting skeleton, then customize colors, fonts, and copy to match the messaging brief. Don't copy-paste blindly — adapt the recipe to the specific brand.
