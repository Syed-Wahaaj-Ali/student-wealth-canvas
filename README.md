# The Student Wealth Canvas

A single-page personal finance dashboard for university students, built as a first project to learn HTML and CSS fundamentals.

## Concept

A calm, paper-and-ink visual style instead of a typical dark, glowing dashboard look — a soft parchment background, white cards, and a navy accent used sparingly.

## Tech Stack

- **Pure HTML5** — semantic tags (`<header>`, `<main>`, `<article>`, `<nav>`, `<footer>`)
- **Pure CSS3** — Flexbox for all layout
- **No frameworks** — no Bootstrap, no Tailwind, no build tools
- **No JavaScript** — hover states and transitions are done entirely in CSS

## Layout

The dashboard is a series of Flexbox rows that wrap responsively:

- **Total Balance** — hero card, full width
- **Savings Goal** and **Monthly Flow** — side by side
- **Budget Categories** and **Spending Breakdown** — side by side, using progress bars
- **Recent Transactions** — full width list
- **Upcoming Bills** and **Quick Actions** — side by side

The header stays fixed at the top while scrolling (`position: sticky`), and clicking a nav link smooth-scrolls to that section.

## Design Tokens

| Role | Color |
|---|---|
| Page background | `#EDE9E1` |
| Card surface | `#FBFAF7` |
| Primary text | `#211F1B` |
| Primary accent (navy) | `#2B3A55` |
| Positive (moss) | `#4B6B4F` |
| Alert / overspend (clay) | `#9C4A3C` |

**Fonts:** Newsreader (headings) · Public Sans (body)

## Project Structure

```
student-wealth-canvas/
├── index.html
├── style.css
└── README.md
```

## Running Locally

Just open `index.html` in any browser — no build step needed.

## What I Learned

- Flexbox: `flex-direction`, `justify-content`, `align-items`, `flex-wrap`, and the `flex` shorthand for responsive columns
- CSS custom properties (variables) for a consistent color/font system
- `:hover` and `transition` for interactive states
- `position: sticky` for a persistent header
- Semantic HTML for structure and accessibility

---

Built as a first web development project — feedback welcome!