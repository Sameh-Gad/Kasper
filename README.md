# Kasper — Creative Design Agency Template

A responsive one-page agency website built with semantic HTML5 and pure CSS3, with no framework and no build step.

**Live demo:** [kasper-agency-template.vercel.app](https://kasper-agency-template.vercel.app/)

![Kasper preview](img/Screenshot.png)

## Project Background

This project is based on the original HTML/CSS project provided by Elzero Web School as part of the course. I used the instructor's project as the starting point and independently modified the visual design and styling. This repository is presented as a course-based adaptation, not as an original project.

### What I practiced

- Semantic HTML5 page structure
- Flexbox and CSS Grid layouts
- Responsive design with media queries
- CSS custom properties for the colour palette
- CSS transitions and keyframe animations

## Sections

Home, Services, Design showcase, Portfolio, Video, About, Statistics, Skills, Pricing, Newsletter and Contact.

## Features

- **Responsive:** the layout adapts from mobile to desktop, with a collapsible navigation menu on small screens.
- **Accessible:** a skip link to the main content, a keyboard-operable menu toggle that reports `aria-expanded` and swaps its label, a `:focus-visible` ring on every control, alt text on every image, and screen-reader-only headings for the statistics and skills blocks.
- **Pure CSS:** custom properties for the palette, Flexbox and CSS Grid for layout, media queries for breakpoints, transitions and keyframe animations.
- **Lighter assets:** WebP images, self-hosted Font Awesome, and a single Google Fonts request.

## Accessibility

Checked with axe-core, a keyboard-only pass and a screen-size pass at 375 / 768 / 1024 px.

- **Keyboard:** skip link to the main content, a visible focus ring on everything (`:focus-visible`), and the mobile menu is a real `<button>` that reports `aria-expanded` and swaps its label between "Open menu" and "Close menu".
- **Forms:** every field has a label (visually hidden where the design has none), and the submit buttons are real submit inputs.
- **Structure:** one `h1`, sections named with `aria-labelledby`, no skipped heading levels, `aria-current` on the active nav link.
- **Media:** alt text on every image; the progress bars are named by their skill headings; motion respects `prefers-reduced-motion`.
- **Images:** lazy images are revealed by the script even when they are already cached, and stay visible with JavaScript off.

Known limitations, left alone on purpose: the brand cyan (`#19c8fa`) is below AA as text on white, which is a palette decision rather than a bug, and the hero arrows and dots are decorative because no carousel script drives them.

## Tech stack

HTML5 · CSS3 (custom properties, Flexbox, Grid, media queries) · Font Awesome · Google Fonts (Open Sans) · WebP

## Run locally

No build step and no dependencies. Clone the repository and open `index.html`, or serve the folder:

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
│   └── kaspar.css      # main stylesheet (the one index.html loads)
├── img/                # WebP imagery, logo and preview screenshot
└── webfonts/           # Font Awesome font files
```
