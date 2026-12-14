# Week 5: Advanced Portfolio with CSS Grid

## Project Overview
A responsive, accessible developer portfolio redesigned using modern CSS layout architectures, modular styling conventions, and dynamic theming.

**Goals & Objectives:**
- Replace legacy float/block positioning with **CSS Grid** and **Flexbox** layout systems.
- Implement a zero-dependency **Light/Dark theme engine** using CSS Custom Properties (`:root` and `[data-theme="dark"]`).
- Enforce scalable, collision-free CSS architecture using **BEM (Block, Element, Modifier)** naming conventions.
- Deliver smooth, GPU-composited micro-interactions while respecting `prefers-reduced-motion`.

---

## Setup Instructions
1. **Clone the repository:**
   ```bash
   git clone https://github.com/saigantala/web-development-task-5.git
   cd web-development-task-5
   ```
2. **Launch locally:**
   - Open `index.html` directly in any modern browser (Firefox, Chrome, Edge, Safari), **or**
   - Run a local development server (e.g., VS Code Live Server or Python):
     ```bash
     python3 -m http.server 8080
     ```
3. **Inspect CSS Grid:**
   - Open Firefox DevTools (`F12`) → **Layout** tab → enable Grid overlays on `.portfolio-grid` and `.gallery-grid`.

---

## Code Structure
```text
web-development-task-5/
├── index.html              # Semantic HTML5 markup structured with BEM classes
├── css/
│   ├── main.css            # Design tokens (:root), dark theme, resets, and BEM components
│   ├── layout.css          # Mobile-first CSS Grid tracks and Flexbox alignment rules
│   └── animations.css      # @keyframes, hover transitions, staggered delays, reduced-motion
├── js/
│   └── theme-switcher.js   # Theme persistence via localStorage & system color-scheme detection
├── screenshots/            # UI verification screenshots (Desktop, Mobile, Dark Mode, Grid Overlay)
└── README.md               # Project documentation and testing evidence
```

---

## Technical Details

### 1. Layout Architecture (CSS Grid & Flexbox)
- **Macro Layout (CSS Grid):** `.hero__container` (`1.3fr 1fr`), `.about-grid` (`1.45fr 1fr`), `.portfolio-grid` (`repeat(auto-fit, minmax(min(100%, 280px), 1fr))`), and `.gallery-grid` (4-column dense bento grid with `grid-column: span 2` and `grid-row: span 2`).
- **Micro Layout (Flexbox):** `.header__container`, `.nav__list`, `.hero__cta-group`, and `.project-card` internal vertical alignment (`flex-direction: column; justify-content: space-between`).

### 2. Design Tokens & Theme Switching
- All colors, spacing units (`--spacing-unit`), border radii, and shadows are defined as custom properties on `:root`.
- Toggling `[data-theme="dark"]` on `<html>` recalculates the entire palette in a single style recalculation pass without JavaScript DOM style mutations.

### 3. Advanced Selectors & Pseudo-Elements
- `:focus-visible` provides high-contrast keyboard navigation rings without cluttering pointer clicks.
- `.project-card:not(.project-card--featured):hover` differentiates standard cards from featured cards.
- `.contact-form__field:has(input:focus)` highlights parent form labels when child inputs receive focus.
- `::before` and `::after` generate custom list markers and animated navigation underlines without extra HTML elements.

### 4. Performance Optimizations
- **Compositor-Only Animations:** Hover elevation (`transform: translateY(-10px)`) and `fadeInUp` animate only `transform` and `opacity`, avoiding layout reflows.
- **Modular CSS Separation:** Splitting base tokens (`main.css`), spatial grids (`layout.css`), and motion (`animations.css`) isolates layout changes from theme rules.

---

## Visual Documentation
Add screenshots inside `screenshots/` before final GitHub push:
- `screenshots/desktop-light.png` — Desktop CSS Grid portfolio & bento gallery (Light Mode)
- `screenshots/desktop-dark.png` — Desktop portfolio with Dark Theme active
- `screenshots/mobile-responsive.png` — Mobile-first single-column layout (`375px` viewport)
- `screenshots/firefox-grid-inspector.png` — Firefox DevTools CSS Grid overlay inspection

---

## Testing Evidence

| Test Case | Viewport / Condition | Expected Behavior | Result |
| :--- | :--- | :--- | :--- |
| **TC-01: Auto-Fit Project Grid** | `375px` → `1440px` resize | Cards reflow smoothly from 1 to 4 columns with zero horizontal overflow (`min(100%, 280px)`). | Pass |
| **TC-02: Bento Grid Spanning** | `1024px+` desktop | `.gallery-grid__item--wide` spans 2 columns; `--tall` spans 2 rows cleanly. | Pass |
| **TC-03: Theme Persistence** | Toggle Dark Mode + Reload | `data-theme="dark"` persists in `localStorage` and updates `aria-pressed="true"`. | Pass |
| **TC-04: Keyboard Accessibility** | `Tab` navigation | Skip link appears on focus; all links/buttons display `--accent-color` focus rings. | Pass |
| **TC-05: Reduced Motion** | OS `prefers-reduced-motion: reduce` | Keyframe animations and hover translations reduce to `0.01ms`. | Pass |
