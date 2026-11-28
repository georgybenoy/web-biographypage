# Personal Biography Website — Georgy Benoy

A minimal, responsive personal biography website built with pure **HTML5** and **CSS3**—no JavaScript, frameworks, or external UI libraries. Designed with a dark charcoal theme, crisp white typography, and subtle blue accents.

**Live Website:** [https://georgybenoy.github.io/web-biographypage/](https://georgybenoy.github.io/web-biographypage/)

## Sections Included

1. **Hero** — Name, role (`Software Developer`), brief introduction, call-to-action buttons, and framed portrait.
2. **About Me** — Personal introduction paired with key academic and focus details.
3. **Education** — B.Tech in Computer Science & Engineering at **Providence College of Engineering**, along with core coursework areas.
4. **Technical Skills** — Organized into Web Development, UI/UX Design, Artificial Intelligence, and Core Software Foundations.
5. **Interests & Hobbies** — Technology & Innovation, UI/UX & Digital Craft, and Building & Exploring.
6. **Contact** — Direct email link and social profiles (GitHub, LinkedIn, Instagram).

## Features

- **Pure HTML5 & CSS3:** Zero JavaScript or third-party CSS/JS frameworks.
- **Semantic Structure:** Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<dl>`, `<address>`, and `<footer>` landmarks.
- **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile screens using CSS Grid, Flexbox, and fluid `clamp()` typography.
- **Accessible & Motion-Aware:** Includes a keyboard skip link, `:focus-visible` outlines, dark native scrollbars (`color-scheme: dark`), and `@media (prefers-reduced-motion: reduce)` support.
- **CSS-Only Interactions:** Subtle hover transitions, animated navigation underlines, top-rim card highlights, and a lightweight initial hero reveal.

## Project Structure

```text
.
├── index.html   # Semantic HTML5 markup and page content
├── style.css    # CSS3 design tokens, layouts, and responsive rules
├── me.jpeg      # Profile portrait image
└── README.md    # Project overview and usage guide
```

## Run Locally

No build tools or server setup are required:

1. Clone the repository:
   ```bash
   git clone https://github.com/georgybenoy/web-biographypage.git
   ```
2. Open `index.html` directly in your web browser.

## Customization

- Edit text, coursework details, or replace the placeholder email (`georgy.benoy@example.com`) inside `index.html`.
- Adjust colors, spacing, or typography tokens in the `:root` block at the top of `style.css`.
