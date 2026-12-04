# CSS Lessons

A hands-on practice project for learning CSS from the ground up. It follows a free, 11-hour beginner course in 24 chapters ([video](https://youtu.be/n4R2E7O-Ngo)). The goal is to finish every chapter and apply each new concept to the practice page in this repo.

## Project structure

```
css-lesson01/
├── index.html   # Practice page: text, boxes, cards, table and form sections
├── style.css    # All styles, written up lesson by lesson
└── README.md
```

## How to run

No build step or dependencies are needed.

1. Open `index.html` in a browser, or
2. Use a live-reload extension such as **Live Server** in VS Code to see changes as you save.

## Practice page

Each section of `index.html` is a playground for a group of CSS topics:

| Section | `id` | Topics to practise |
|---|---|---|
| Text | `#text` | Selectors, fonts, color, `line-height`, `text-align`, links, lists |
| Box | `#boxes` | Box model, `display`, `position`, Flexbox, Grid |
| Card | `#cards` | Borders, shadows, images, `:hover`, transitions, responsive layout |
| Table | `#table` | `border-collapse`, `:nth-child()`, row hover effects |
| Form | `#form` | Attribute selectors, `:focus`, `:hover`, `:disabled` |

## Curriculum and progress

Tick a box when the chapter is finished and its ideas have been applied in this project.

### Part 1: Fundamentals

- [ ] **1. Start Here**: what CSS is; inline, internal (`<style>`) and external stylesheets; rule syntax (selector, property, value); comments
- [ ] **2. Selectors**: element, class, id and universal selectors; grouping; descendant and child combinators; specificity and the cascade; inheritance
- [ ] **3. Colors**: named colors, hex, `rgb()`/`rgba()`, `hsl()`/`hsla()`; `color` vs `background-color`; opacity and contrast
- [ ] **4. Units & Sizes**: absolute units (`px`) vs relative units (`%`, `em`, `rem`, `vw`, `vh`, `ch`); `width`/`height`, `min-*`/`max-*`
- [ ] **5. Box Model**: content, `padding`, `border`, `margin`; shorthand values; `box-sizing: border-box`; margin collapsing; centering with `margin: auto`
- [ ] **6. Typography**: `font-family` and fallback stacks, web fonts, `font-size`, `font-weight`, `font-style`, `line-height`, `letter-spacing`, `text-align`, `text-decoration`, `text-transform`
- [ ] **7. Styling Links**: link states in LVHA order (`:link`, `:visited`, `:hover`, `:active`), plus `:focus` for keyboard users
- [ ] **8. List Styles**: `list-style-type`, `list-style-position`, `list-style-image`, custom markers with `::marker`, turning lists into navigation bars
- [ ] **9. Mini Project**: put chapters 1–8 together on a small styled page

### Part 2: Layout

- [ ] **10. Display**: `block`, `inline`, `inline-block`, `none`; `display: none` vs `visibility: hidden`
- [ ] **11. Floats**: `float`, `clear`, wrapping text around images, the clearfix technique, `display: flow-root`
- [ ] **12. Columns**: multi-column text with `column-count`, `column-gap`, `column-rule`, `column-span`
- [ ] **13. Position**: `static`, `relative`, `absolute`, `fixed`, `sticky`; offsets (`top`, `right`, `bottom`, `left`); `z-index` and stacking context
- [ ] **14. Flexbox**: flex container and items; `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `align-content`, `gap`; `flex-grow`, `flex-shrink`, `flex-basis`, `order`
- [ ] **15. Grid Layout**: `grid-template-columns`/`rows`, the `fr` unit, `repeat()`, `minmax()`, `grid-area`, `grid-template-areas`, line-based placement
- [ ] **16. Images**: responsive images (`max-width: 100%`), `object-fit`, background images (`background-size`, `background-position`, `background-repeat`), gradients
- [ ] **17. Media Queries**: mobile-first design, the viewport meta tag, `@media` with `min-width`/`max-width`, breakpoints, `prefers-color-scheme`
- [ ] **18. Card Project**: build responsive cards with Flexbox/Grid, images, shadows and media queries

### Part 3: Advanced CSS

- [ ] **19. Pseudo-classes & Pseudo-elements**: `:hover`, `:focus`, `:nth-child()`, `:first-child`, `:not()`, form states; `::before`, `::after`, `::first-letter`, `::selection`
- [ ] **20. Variables**: custom properties (`--name`), `var()` with fallbacks, `:root` scope, theming (for example, dark mode)
- [ ] **21. Functions**: `calc()`, `min()`, `max()`, `clamp()` for fluid sizing; transforms: `translate()`, `rotate()`, `scale()`, `skew()`
- [ ] **22. Animations**: `transition` (property, duration, timing function, delay); `@keyframes` and the `animation` properties; respecting `prefers-reduced-motion`
- [ ] **23. Organization**: organizing a stylesheet (reset, variables, base, layout, components, utilities); naming conventions such as BEM; keeping CSS readable and reusable
- [ ] **24. Final Project**: build a complete, responsive multi-section website from scratch

## Key ideas to remember

- **The cascade**: when rules conflict, the winner depends on importance, then specificity, then source order.
- **Specificity**: inline styles > `#id` > `.class` / `:pseudo-class` / `[attr]` > `element`.
- **Box model**: an element's size is its content, plus padding, plus border. Use `box-sizing: border-box` so `width` includes padding and border.
- **Flexbox vs Grid**: Flexbox lays content out in one dimension (a row *or* a column). Grid lays out two dimensions (rows *and* columns).
- **Mobile-first**: write the base styles for small screens, then add `min-width` media queries for larger ones.
- **Relative units**: prefer `rem` for font sizes and spacing so pages scale with the user's font settings.