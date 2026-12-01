# Kasper — Creative Design Agency Template

A responsive one-page agency website built with semantic HTML5 and pure CSS3, with no framework and no build step.

**Live demo:** [kasper-agency-template.vercel.app](https://kasper-agency-template.vercel.app/)

![Kasper preview](img/Screenshot.png)

## Sections

Home, Services, Design showcase, Portfolio, Video, About, Statistics, Skills, Pricing, Newsletter and Contact.

## Features

- **Responsive:** the layout adapts from mobile to desktop, with a collapsible navigation menu on small screens.
- **Accessible:** a skip link to the main content, ARIA labels on the navigation and menu toggle (`aria-expanded`, `aria-controls`), alt text on every image, and screen-reader-only headings for the statistics and skills blocks.
- **Pure CSS:** custom properties for the palette, Flexbox and CSS Grid for layout, media queries for breakpoints, transitions and keyframe animations.
- **Lighter assets:** WebP images, self-hosted Font Awesome, and a single Google Fonts request.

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

## Notes

- `css/kaspar.css` is the only stylesheet the page loads. `base.css`, `components.css`, `layout.css` and `utilities.css` are earlier split-up drafts and are not referenced by `index.html`.

## Credits

Built as part of my frontend learning journey, following the Kasper design exercise from [Elzero Web School](https://elzero.org/). The markup and styling are my own implementation.
