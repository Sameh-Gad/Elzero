# Elzero Portfolio Page
## Project Background

This project is based on the original HTML/CSS project provided by Elzero Web School as part of the course. I used the instructor's project as the starting point and independently modified the visual design, UI and UX. This repository is presented as a course-based adaptation, not as an original project.

A long, responsive one-page portfolio site built with semantic HTML5 and SCSS compiled to CSS3. No CSS framework.

**Live demo:** [elzero-black.vercel.app](https://elzero-black.vercel.app/)

## Screenshots

![Portfolio home section](https://github.com/user-attachments/assets/2ba275cd-108d-4a21-9c7e-feb90971fc0a)

![Pricing plans section](https://github.com/user-attachments/assets/52944580-35f4-45be-9cdf-f08e59e28a48)

## Sections

Landing header, Articles, Gallery, Features, Testimonials, Team members, Services, Skills, How it works, Latest events, Pricing plans, Top videos, Statistics and a discount request form.

## Highlights

- **Responsive layout:** Flexbox and CSS Grid with media queries for mobile, tablet and desktop.
- **Accessible markup:** landmark elements, labelled sections (`aria-labelledby`) and alt text on images.
- **Lighter assets:** WebP images, self-hosted Font Awesome and a single Google Fonts request (Cairo).
- **Small and dependency free:** open `index.html` and it works (one small inline script fades lazy-loaded images in).

## Tech stack

HTML5 · SCSS (variables, mixins, partials) compiled to CSS3 ( Flexbox, Grid, media queries) · Font Awesome · Google Fonts (Cairo) · WebP

## Run locally

```bash
git clone https://github.com/Sameh-Gad/Elzero.git
cd Elzero
python3 -m http.server 5500
```

Then open http://localhost:5500.

## Project structure

```text
Elzero/
├── index.html          # the page
├── css/
│   ├── normalize.css   # reset
│   ├── all.min.css     # Font Awesome icons
│   └── style.css       # main stylesheet
├── img/                # WebP imagery
└── webfonts/           # Font Awesome font files
```

## Styles (SCSS)

Styles are authored in SCSS under `scss/` and compiled to `css/style.css`, which is
committed so the page works as-is (including on GitHub Pages):

- `scss/_variables.scss` — design tokens (`$variables`, converted from the
  original CSS custom properties)
- `scss/_mixins.scss` — `below()` / `above()` breakpoint mixins and a
  `flex-center` mixin
- `scss/_base.scss and _sections.scss` — the styles, loaded with `@use`
- `scss/style.scss` — entry point

To rebuild after editing the SCSS:

```bash
npm install
npm run build
```
