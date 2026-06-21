# Project 2 — Responsive Web Layout
**DecodeLabs · Industrial Training Kit · Batch 2026**

---

## Goal
Build a responsive webpage that works across different screen sizes using CSS media queries, responsive navigation, and proper spacing and alignment.

---

## File Structure
```
project-2/
├── index.html   ← Full webpage structure
├── style.css    ← All styles, fluid units, media queries
└── README.md    ← This file
```

---

## How to Run
1. Download all three files into one folder named `project-2`
2. Open `index.html` in any browser (Chrome, Firefox, Edge)
3. Resize the browser window to test all breakpoints
4. No server or installation needed

---

## Implementation Checklist (PDF Page 17)

| # | Requirement | Where |
|---|-------------|-------|
| ✅ | `<meta name="viewport" content="width=device-width, initial-scale=1.0">` | `index.html` line 4 |
| ✅ | Mobile-First Base CSS (`min-width` media queries) | `style.css` section 15 |
| ✅ | Layout: CSS Grid (Macro) + Flexbox (Micro) | `style.css` sections 10–14 |
| ✅ | Fluid Units (`%`, `rem`, `vw`) via `clamp()` | `style.css` section 1 |
| ✅ | Hamburger / Popover Navigation | `index.html` + `style.css` section 5 |
| ✅ | Accessible Touch Targets (min 44×44px) | `style.css` — all buttons, links, nav |

---

## Key Technical Concepts Used

### Fluid Typography with `clamp()` (PDF Page 13)
```css
--fs-xl: clamp(2rem, 5vw, 3rem);
/* Min size → fluid middle → max size */
/* Scales smoothly between any viewport width */
```

### Mobile-First Media Queries (PDF Page 8)
```css
/* Base CSS targets mobile */
.cards-grid { grid-template-columns: 1fr; }

/* Complexity added as screen grows */
@media (min-width: 640px)  { .cards-grid { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 768px)  { .cards-grid { grid-template-columns: repeat(3, 1fr); } }
```

### CSS Grid: Two-Dimensional Architect (PDF Page 11)
```css
grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
/* Auto-fit fills available space, minmax sets min card width */
```

### Flexbox: One-Dimensional Specialist (PDF Page 10)
```css
display: flex;
justify-content: space-between;
align-items: center;
/* Used for nav, hero actions, stats, contact row */
```

### Popover API Navigation — No JS Required (PDF Page 14)
```html
<!-- Trigger -->
<button popovertarget="mobile-nav">☰</button>

<!-- Menu -->
<div id="mobile-nav" popover>...</div>
```
```css
#mobile-nav::backdrop { background: rgba(0,0,0,.4); }
```

### Accessible Touch Targets (PDF Page 15)
```css
/* All buttons and links: minimum 44×44px */
.btn { min-height: 44px; }
.nav-links a { min-height: 44px; }
```

---

## Breakpoints (PDF Page 9)

| Breakpoint | Width | Layout Change |
|------------|-------|---------------|
| Mobile Core | base (0px+) | Single column, hamburger nav |
| Tablet | 480px | Buttons go inline |
| Tablet+ | 640px | 2-col cards, 4-col team |
| Desktop | 768px | 3-col cards, desktop nav shows |
| Wide | 1024px | 3-col work grid |

---

## Technologies
- **HTML5** — Semantic tags: `<header>`, `<nav>`, `<section>`, `<article>`, `<footer>`
- **CSS3** — Grid, Flexbox, custom properties, `clamp()`, media queries
- **Popover API** — Native HTML attribute, zero JavaScript for mobile menu

---

*DecodeLabs · Project 2 · Frontend Development · Batch 2026*
