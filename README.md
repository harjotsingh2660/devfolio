# DevFolio

Personal responsive developer portfolio built with semantic HTML, CSS custom properties, Flexbox, CSS Grid, and responsive media queries.

- **Live URL:** https://harjotsingh2660.github.io/devfolio/
- **Repository:** https://github.com/harjotsingh2660/devfolio

## Sections & Features
- **Header (`<header>`):** Name/brand heading and Flexbox navigation (`#about`, `#projects`, `#contact`).
- **About (`#about`):** Short bio introducing your background and focus.
- **Projects (`#projects`):** Responsive CSS Grid of project cards (title, one-line summary, and link) that stacks to 1 column on mobile and expands across `@media (min-width: ...)` breakpoints.
- **Contact (`#contact`):** Footer with email, GitHub, and LinkedIn links.
- **Styling (`styles.css`):** CSS variables for the dark-mode colour palette and typography, focus-visible styles, hover states, and `img { max-width: 100%; height: auto; }` to prevent overflow.

## Run Locally
Open `index.html` in any browser, or serve the folder with a local static server.

## Build Checklist
- [x] `<header>`, `<main>`, `<footer>` + `<section>`s for about and projects
- [x] `<title>` and viewport meta tag in `<head>`
- [x] Colour + type system applied consistently
- [x] Flexbox used for at least one row
- [x] CSS Grid used for the projects section
- [x] At least one `@media (min-width: ...)` breakpoint that changes the layout
- [x] Images use `max-width: 100%` (nothing overflows on mobile)
- [x] Real content: name, bio, ≥2 project cards, contact links
- [x] `README.md` with a live link
- [x] Deployed on GitHub Pages and the live URL loads
