# Example Design Catalog

> Condensed reference for all design examples in `examples/`. Each entry captures the vibe, palette, typography, and **reusable CSS patterns** with actual code. Read this first for inspiration, then read the full HTML file for the complete picture.

---

## creative-coder

**Vibe:** Neo-brutalist portfolio. Bold geometric shapes, hard black borders, saturated accent colors, soft organic blob backgrounds. Playful, high-energy, "serious craft with irreverent presentation."

**Palette:**
- Background: `#FFFDF5` (warm cream)
- Borders/text: `#000000`
- Yellow: `#FDE047` | Pink: `#F9A8D4` | Blue: `#2563EB`

**Fonts:** `Syne` (display, 400-800) + `Space Grotesk` (body, 300-600)

**Signature CSS:**
```css
/* Neo-brutalist shadow system */
.neo-shadow    { box-shadow: 6px 6px 0px 0px rgba(0,0,0,1); }
.neo-shadow-sm { box-shadow: 3px 3px 0px 0px rgba(0,0,0,1); }
.neo-shadow-hover:hover {
  transform: translate(-2px, -2px);
  box-shadow: 8px 8px 0px 0px rgba(0,0,0,1);
}

/* Button press-down */
.btn:hover { transform: translateY(2px); box-shadow: none; }

/* Blob background */
@keyframes move-blob {
  0%   { transform: translate(0px, 0px) scale(1); }
  33%  { transform: translate(30px, -50px) scale(1.1); }
  66%  { transform: translate(-20px, 20px) scale(0.9); }
  100% { transform: translate(0px, 0px) scale(1); }
}

/* Stroke-only text */
.text-outline { -webkit-text-stroke: 1.5px black; color: transparent; }

/* Nav with auto color inversion */
nav { mix-blend-mode: difference; }
```

**Key patterns:** Layered cards (colored bg rotated behind white card, rotation increases on hover). Marquee band rotated `rotate-1 scale-105`. Hero text at `text-[12vw]` with negative `space-y-[-3rem]`. Card hover floods with accent color.

---

## cloakclaw

**Vibe:** Dark hacker/DeFi infrastructure. Terminal aesthetics, menacing red glows, monospace labels with dramatic oversized headings. "Premium weaponized tool."

**Palette:**
- Background: `#050505` | Panel: `#0a0a0a` | Grid: `#1a1a1a`
- Accent: `#ff2a2a` | Accent deep: `#990000` | Accent light: `#ff7b7b`
- Code green: `#88ff88`
- Text: `#e5e5e5`

**Fonts:** `Space Grotesk` (display, 300-700) + `JetBrains Mono` (labels/code, 300-500)

**Signature CSS:**
```css
/* Glass panel */
.glass-panel {
  background: rgba(10, 10, 10, 0.6);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

/* CRT scanline sweep */
.scan-line {
  position: absolute; left: 0; width: 100%; height: 20%;
  background: linear-gradient(to bottom, transparent, rgba(255, 42, 42, 0.1), transparent);
  animation: scan 3s linear infinite;
}

/* Technical corner brackets (HUD reticle) */
.technical-border::before {
  content: ''; position: absolute; top: -1px; left: -1px;
  width: 8px; height: 8px;
  border-top: 1px solid #ff2a2a; border-left: 1px solid #ff2a2a;
}

/* Grid background with radial mask */
.bg-tech-grid {
  background-size: 40px 40px;
  background-image:
    linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255,255,255,0.03) 1px, transparent 1px);
  mask-image: radial-gradient(circle at 50% 0%, black 60%, transparent 100%);
}

/* Glow text */ text-shadow: 0 0 30px rgba(255, 42, 42, 0.6);
/* Glow box */ box-shadow: 0 0 20px rgba(255, 42, 42, 0.3);
```

**Key patterns:** Bento grid with mixed col/row spans at fixed `h-[600px]`. Glow blobs at `filter: blur(80px)`. Tiny `text-[10px] font-mono uppercase tracking-widest` labels contrast with massive headings.

---

## pony-house

**Vibe:** Cinematic SaaS with Three.js floating island hero. Premium developer tooling lineage (Linear/Vercel) with unexpected 3D centerpiece. Dark, atmospheric.

**Palette:**
- bg: `#0B0C0E` | surface: `#15171B` | surfaceHighlight: `#1E2127`
- border: `rgba(255, 255, 255, 0.08)`
- accent: `#3B82F6` | accentGlow: `#2563EB`
- text: `#EAEAEA` | textDim: `#888888`

**Fonts:** `Inter` (300-700)

**Signature CSS:**
```css
/* Blur reveal entrance */
.reveal {
  opacity: 0; filter: blur(5px); transform: translateY(20px);
  transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}
.reveal.active { opacity: 1; filter: blur(0); transform: translateY(0); }

/* Dot grid */
background-image: radial-gradient(rgba(255,255,255,0.05) 1px, transparent 1px);
background-size: 20px 20px;

/* Glass morphism */
.glass {
  background: rgba(255, 255, 255, 0.02);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.05);
}
```

**Key patterns:** Fixed hero + scroll spacer `400vh` for scroll-linked animations. Karaoke text (words illuminate on scroll). Tag chips: `text-[10px] border border-white/10 rounded-full`.

---

## stratum

**Vibe:** Industrial skeuomorphic control panel. Mixing consoles, analog dials, LED indicators. Obsessive layering of inset shadows, brushed metal textures, volumetric lighting on zinc palette with orange accent.

**Palette:**
- Scale: `#09090b` / `#121214` / `#18181b` / `#27272a` / `#3f3f46`
- Accent: `#f97316` (orange-500) | Signal: `#22c55e` (green) | `#ef4444` (red)

**Fonts:** `DM Sans` (display, 300-700) + monospace (technical labels)

**Signature CSS:**
```css
/* Master panel */
background: linear-gradient(135deg, #2a2a2e 0%, #121214 100%);
box-shadow:
  -16px -16px 40px rgba(63,63,70,0.04),
  32px 32px 80px rgba(0,0,0,0.9),
  inset 1px 1px 2px rgba(255,255,255,0.1),
  inset -1px -1px 4px rgba(0,0,0,0.8);

/* LED indicator */
box-shadow: 0 0 16px 2px #f97316, inset 0 1px 2px rgba(255,255,255,0.8), inset 0 -1px 2px rgba(0,0,0,0.6);

/* Brushed metal texture */
background-image: repeating-linear-gradient(90deg, #fff, #fff 1px, transparent 1px, transparent 4px);
opacity: 0.03; mix-blend-mode: screen;
```

**Key patterns:** Fastener screws at card corners. Telemetry status bars full-width. Section headers with "MOD. 01 // CORE" mono labels + LED status.

---

## ux-jonny

**Vibe:** Swiss minimal portfolio. Monochromatic neutrals, generous whitespace, wireframe 3D hero. "Designer who codes" identity.

**Palette:**
- Background: `white` / `#fafafa` alternating
- Text: `#171717` / `#525252` / `#737373` / `#a3a3a3`
- Accents (badges only): blue-50/600, purple-50/600, emerald-50/600

**Fonts:** `Geist` (display/body, 300-700) + `Geist Mono` (labels/descriptions)

**Signature CSS:**
```css
/* Section header motif */
<div class="flex items-center gap-3 mb-6">
  <span class="text-xs font-bold text-neutral-400 uppercase tracking-widest font-geist-mono">Label</span>
  <div class="h-px flex-1 bg-neutral-200"></div>
</div>

/* Grayscale-to-color portrait */
img { filter: grayscale(1); } img:hover { filter: grayscale(0); transition: 700ms; }
```

**Key patterns:** Sans for headings, mono for body/descriptions (inverted convention). No saturated color in the layout. Ping-animated availability dot.

---

## jalapao

**Vibe:** Raw, earthy adventure-tourism brutalism. Dark soil tones with rust-orange. Gritty textures, heavy type, desaturated imagery that pops to color on hover.

**Palette:**
```css
:root {
  --color-rust: #a63c06;
  --color-dirt: #2c2a26;
  --color-sand: #e8e6e1;
  --color-green: #3a4032;
}
```

**Fonts:** `Anton` (display, uppercase, `leading-[0.85]`) + `Manrope` (body) + `Permanent Marker` (handwritten accents)

**Signature CSS:**
```css
/* Noise texture overlay */
.noise-overlay {
  position: fixed; inset: 0; pointer-events: none; z-index: 50; opacity: 0.07;
  background-image: url("data:image/svg+xml,...");
}

/* Brutalist box shadow on hover */
hover:shadow-[8px_8px_0px_0px_rgba(166,60,6,1)]

/* Clip-path diagonal section */
clip-path: polygon(0 0, 100% 0, 100% 10%, 0 100%)
```

**Key patterns:** Hero at `text-[10rem]`. Horizontal snap-scroll gallery. Sticky CTA bar `fixed bottom-6`. Handwritten labels with `rotate-2`.

---

## sunplanet

**Vibe:** Refined editorial luxury. Kinfolk magazine meets Aesop. Enormous whitespace, desaturated imagery, warm cream-and-yellow palette. Quiet confidence through restraint.

**Palette:**
- Background: `#FBF7EF` (warm cream) | Accent: `#FFE459` (yellow)
- Text: `#141414` (near-black) | Card bg: `#F2EDE4` (warm stone)

**Fonts:** `Instrument Serif` (display, italic + regular) + `Manrope` (body, 200-400)

**Signature CSS:**
```css
/* Desaturated-to-color with slow zoom */
img { filter: saturate(0); }
img:hover { filter: saturate(0.5); transform: scale(1.05); transition: 1000ms ease-out; }

/* Opacity as the ONLY modulation tool */
/* Labels: opacity-40 | Body: opacity-80 | Dividers: opacity-20 */

/* Ghost button to fill on hover */
<button class="px-8 py-4 border border-[#141414] hover:bg-[#141414] hover:text-[#FBF7EF] rounded-full transition-colors duration-300">
```

**Key patterns:** 12-col grid with 9/3 asymmetric hero split. Only 4 colors total. Floating nav with `mix-blend-mode: multiply`.

---

## rinkuu-gopalani

**Vibe:** Dark luxury editorial. High-end fashion magazine meets gallery website. Deep forest-green backdrop with dusty rose accents. Quiet sophistication through restraint and whitespace.

**Palette:**
- Background: `#2A332C` (forest green) | Dark: `#252C26` | Card: `#3A453C`
- Light section: `#F3F0EB` (parchment)
- Accent: `#D4A5A5` (dusty rose)

**Fonts:** `Cormorant Garamond` (headings, serif) + `Inter` (body, sans)

**Signature CSS:**
```css
/* Clip-path image wipe reveal */
.reveal-img { clip-path: inset(0 0 100% 0); transition: clip-path 1.2s cubic-bezier(0.77, 0, 0.175, 1); }
.reveal-img.active { clip-path: inset(0 0 0 0); }

/* Slide-up text reveal */
.reveal-text { opacity: 0; transform: translateY(30px); transition: all 1s cubic-bezier(0.16, 1, 0.3, 1); }
.reveal-text.active { opacity: 1; transform: translateY(0); }

/* Ambient glow blob */
<div class="absolute w-[500px] h-[500px] bg-[#D4A5A5] rounded-full mix-blend-multiply filter blur-[120px] opacity-10 animate-pulse"></div>
```

**Key patterns:** Sticky sidebar scroll. Staggered masonry via `lg:mt-12` offset. Decorative giant numbers at `text-6xl opacity-10`. Serif headings at `leading-[0.9]` with `font-light`.

---

## nexus (multi-page)

**Vibe:** Cinematic dark-mode SaaS mission control. Glass surfaces over near-black backgrounds, film grain, particle networks, mouse-tracking spotlights. A full multi-page site.

**Palette:**
- Body: `#050505` | Cards: `#0a0a0a`
- Border: `rgba(255, 255, 255, 0.08)`
- Glass fill: `rgba(255, 255, 255, 0.03)`
- Accent: `#3b82f6` (blue-500) | `#60a5fa` (blue-400)

**Fonts:** `Space Grotesk` (display) + `Inter` (body) + `Instrument Serif` (italic accent words)

**The triple-font heading formula:**
```html
<h2 class="text-4xl md:text-6xl font-display font-semibold tracking-tighter leading-[0.95]">
  Infrastructure that
  <span class="font-serif italic font-light tracking-normal text-white/60">scales</span>
</h2>
```

**Signature CSS:**
```css
/* Glass panel (universal building block) */
.glass-panel {
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

/* Spotlight card (mouse-following radial highlight) */
.spotlight-card::before {
  content: ''; position: absolute; inset: 0;
  background: radial-gradient(600px circle at var(--mouse-x) var(--mouse-y),
    rgba(255, 255, 255, 0.08), transparent 40%);
  opacity: 0; transition: opacity 0.5s; pointer-events: none; z-index: 2;
}
.spotlight-card:hover::before { opacity: 1; }

/* Film grain overlay */
.bg-grain::after {
  content: ""; position: fixed; inset: -100%; width: 300%; height: 300%;
  background-image: url("https://upload.wikimedia.org/wikipedia/commons/7/76/Noise.png");
  opacity: 0.04; animation: grain 8s steps(10) infinite;
  pointer-events: none; z-index: 9998;
}

/* Mono label convention */
<span class="text-[10px] font-mono uppercase tracking-[0.22em] text-white/35">Step 01</span>
```

**Key patterns:** Multi-page consistent design system. Scroll-driven "door" hero. Canvas particle networks. Pricing with sliding beam indicator. GSAP `cubic-bezier(0.16, 1, 0.3, 1)` is the signature easing.

**Read the full source files in `examples/nexus/` for the complete multi-page implementation.**
