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

## Content

Every word on the page is about the template itself: there are no invented statistics, awards, testimonials, prices or contact details. The two forms are layout demos and say so on the page; the real contact routes are the email address and the GitHub profile.

## Sections

Home, Services, Design showcase, Portfolio, About, Statistics, Skills, a quote band, Inside The Code (four cards describing the markup, styling, behaviour and responsive work), Newsletter and Contact.

## Features

- **Responsive:** the layout adapts from mobile to desktop, with 31 media queries at widths between 567px and 1400px, and a collapsible navigation menu on small screens.
- **Accessible:** a skip link to the main content, ARIA labels on the navigation and menu toggle (`aria-expanded` is updated as the menu opens and closes), alt text on the images that carry meaning and an empty alt on the decorative artwork, including the eight gallery thumbnails, screen-reader-only headings for the statistics, skills and quote blocks, and skill bars labelled as a self-assessment whose values are also given as text.
- **Pure CSS:** custom properties for the palette, Flexbox and CSS Grid for layout, media queries for breakpoints, transitions and keyframe animations.
- **Lighter assets:** WebP images, self-hosted Font Awesome, and a single Google Fonts request.
- **Progressive enhancement:** the image fade-in only applies once the script has run, so images stay visible if it never does.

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
│   └── kasper.css      # main stylesheet (the one index.html loads)
├── img/                # WebP imagery, logo and preview screenshot
└── webfonts/           # Font Awesome font files
```
