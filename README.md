# Kasper — Creative Design Agency Template

A responsive one-page agency website built with semantic HTML5 and SCSS compiled to CSS3, with no CSS framework.

**Live demo:** [kasper-agency-template.vercel.app](https://kasper-agency-template.vercel.app/)

![Kasper preview](img/Screenshot.png)

## Project Background

This project is based on the original HTML/CSS project provided by Elzero Web School as part of the course. I used the instructor's project as the starting point and independently modified the visual design and styling. This repository is presented as a course-based adaptation, not as an original project.

### What I practiced

- Semantic HTML5 page structure
- Flexbox and CSS Grid layouts
- Responsive design with media queries
- SCSS variables for the colour palette (originally CSS custom properties)
- CSS transitions and keyframe animations

## Content

Every word on the page is about the template itself: there are no invented statistics, awards, testimonials, prices or contact details. The two forms are layout demos and say so on the page; the real contact routes are the email address and the GitHub profile.

## Sections

Home, Services, Design showcase, Portfolio, About, Statistics, Skills, a quote band, Inside The Code (four cards describing the markup, styling, behaviour and responsive work), Newsletter and Contact.

## Features

- **Responsive:** the layout adapts from mobile to desktop, with 31 media queries at widths between 567px and 1400px, and a collapsible navigation menu on small screens.
- **Accessible:** a skip link to the main content, a keyboard-operable menu toggle that reports `aria-expanded` and swaps its label between "Open menu" and "Close menu", a `:focus-visible` ring on every control, alt text on the images that carry meaning and an empty alt on the decorative artwork, including the eight gallery thumbnails, screen-reader-only headings for the statistics, skills and quote blocks, and skill bars labelled as a self-assessment whose values are also given as text.
- **SCSS:** variables for the palette, Flexbox and CSS Grid for layout, media queries for breakpoints, transitions and keyframe animations.
- **Lighter assets:** WebP images, self-hosted Font Awesome, and a single Google Fonts request.
- **Progressive enhancement:** the image fade-in only applies once the script has run, so images stay visible if it never does.

## Accessibility

- **Keyboard:** skip link to the main content (dark background, so its white text is readable), a visible focus ring on everything (`:focus-visible`), and the mobile menu is a real `<button>` that reports `aria-expanded` and swaps its label between "Open menu" and "Close menu". With JavaScript off, the navigation links stay visible instead of hiding behind the toggle.
- **Forms:** every field has a label (visually hidden where the design has none), and the submit buttons are real submit inputs.
- **Structure:** one `h1`, sections named with `aria-labelledby`, no skipped heading levels, `aria-current` on the active nav link, and no decorative widget roles — there are no fake tabs or progress bars. The skill bars are decorative (`aria-hidden`); each value is given as screen-reader text in its skill heading.
- **Media:** alt text on the images that carry meaning, an empty alt on decorative artwork, and motion respects `prefers-reduced-motion`.
- **Images:** lazy images are revealed by the script even when they are already cached (`img.complete`), and stay visible with JavaScript off.
- **Contrast:** body grey text is `#6b6b6b`, dark enough for AA on white.

Known limitations, left alone on purpose: the brand cyan (`#19c8fa`) is below AA as text on white, and white text on that cyan is too, which is a palette decision rather than a bug; and the page is English and left-to-right only — there is no RTL layout or `dir` handling.

## Tech stack

HTML5 · SCSS (variables, mixins, partials) compiled to CSS3 ( Flexbox, Grid, media queries) · Font Awesome · Google Fonts (Open Sans) · WebP

## Run locally

The compiled CSS is committed, so no build step is needed to view it. Clone the repository and open `index.html`, or serve the folder:

```bash
git clone https://github.com/Sameh-Gad/Kasper.git
cd Kasper
python3 -m http.server 5500
```

Then open http://localhost:5500.

## Project structure

```text
Kasper/
├── index.html          # the page
├── css/
│   ├── normalize.css   # reset
│   ├── all.min.css     # Font Awesome icons
│   └── kasper.css      # main stylesheet (the one index.html loads)
├── img/                # WebP imagery, logo and preview screenshot
└── webfonts/           # Font Awesome font files
```

## Styles (SCSS)

Styles are authored in SCSS under `scss/` and compiled to `css/kasper.css`, which is
committed so the page works as-is (including on GitHub Pages):

- `scss/_variables.scss` — design tokens (`$variables`, converted from the
  original CSS custom properties)
- `scss/_mixins.scss` — `below()` / `above()` breakpoint mixins and a
  `flex-center` mixin
- `scss/_base.scss and _sections.scss` — the styles, loaded with `@use`
- `scss/kasper.scss` — entry point

To rebuild after editing the SCSS:

```bash
npm install
npm run build
```
