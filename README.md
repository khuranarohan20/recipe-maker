# Recipe Finder + Weekly Plan (4‑hour Assessment)

A real‑world vanilla **HTML + CSS + JavaScript** challenge that’s beginner‑friendly (≈1 month into learning) yet engaging for experienced devs.

---

## Objective

Build a small web app (no frameworks) that lets users:

1. **Browse/search recipes** from a local JSON file
2. **View recipe details**
3. **Persist** favorites and plan in LocalStorage

Use the provided starter template and JSON data. Keep it simple, clean, and accessible.

---

## Constraints

- **Tech**: Vanilla **HTML + CSS + JS only** (no libraries, no build tools)
- **Files to use**: `index.html`, `styles.css`, `app.js`, `data/recipes.json`
- **Timebox**: 4 hours (aim for 2–3 hrs if you’re experienced)
- **No internet APIs**: Use the local JSON only
- **Accessibility & semantics matter**
- **Responsive**: mobile‑first; check widths 360px, 768px, 1200px+
- **No copy‑pasted templates**—write your own HTML/CSS/JS

---

## Core Requirements (60 pts)

### A) Layout & Styling (15 pts)

- Header with app title and a search input.
- Two‑column layout on tablet/desktop: **Left** = recipe list (scrollable), **Right** = detail/weekly plan (tabs/toggle).
- Mobile stacks vertically.
- Use **Flexbox or Grid**, CSS **custom properties** (≥ 3), and a **media query**.

### B) Render Recipes from JSON (10 pts)

- Fetch `data/recipes.json` and render a **card list**: name, cuisine, prep time (mins), tags.
- Show a count like “12 recipes”.

### C) Search & Filter (15 pts)

- **Search‑as‑you‑type** on name or tags (case‑insensitive).
- **Filter by cuisine** via `<select>` built from unique cuisines in the data.
- **Sort** by prep time (ASC/DESC).
- Combine search + filter + sort.

### D) Recipe Details (10 pts)

- Click a recipe to see details: name, cuisine, time, ingredients (list), steps (ordered list).
- Detail view must be **distinct** (right pane or modal) and **keyboard reachable**.

---

## Persistence & UX (20 pts)

### E) Local Storage (10 pts)

- Persist the weekly plan so reload keeps choices.

### F) Favorites (10 pts)

- “⭐ Favorite” toggle on each recipe.
- Favorites persist; add a **“Show favorites only”** filter.

---

## Accessibility & Polish (10 pts)

- Semantic HTML: `<main>`, `<nav>`, ordered headings.
- **Accessible labels** for inputs; `aria-live="polite"` for results count.
- Keyboard interactions: Enter/Space to open details, Escape to close modal (if used).
- Visible focus outlines; avoid removing focus styles.

---

## Bonus (up to 10 pts)

- Debounce the search (≈250ms)
- Empty states (no results / nothing planned)
- Basic form validation (e.g., prevent duplicate same‑day add)
- Print view for weekly plan (`@media print`)

## File Tree

```
.
├── data
│   └── recipes.json
├── app.js
├── index.html
├── styles.css
└── README.md
```

---

## Starter Hooks (What you need to wire up)

- Fetch recipes in `app.js` (`loadRecipes()`).
- Render recipe cards into `#recipe-list`.
- Implement search/filter/sort using `#search`, `#cuisine`, `#sort`.
- Show details in `#detail` when a card is clicked.
- Persist `planner` and `favorites` to LocalStorage (keys `planner:v1`, `favorites:v1`).
- Implement the “Favorites only” checkbox.
