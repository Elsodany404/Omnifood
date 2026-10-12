# Omnifood

A responsive landing page for **Omnifood**, a fictional AI-powered food subscription service. Built with plain HTML, CSS and JavaScript, with no build step and no framework.

## Features

- **Sections:** hero, "As featured in", how it works, meals, testimonials and gallery, pricing, call to action with sign-up form, footer
- **Responsive layout** using rem-based breakpoints (84em, 75em, 59em, 44em, 34em)
- **Mobile navigation** with a toggleable menu
- **Sticky header** that shows up once the hero section scrolls out of view (`IntersectionObserver`)
- **Smooth scrolling** for in-page links, plus a polyfill for older browsers
- **Safari flexbox `gap` fallback** for older Safari versions
- **Footer year** set automatically to the current year
- **Web app manifest** and icons (favicon, Apple touch icon, 192/512 PNGs)

## Project structure

```
.
├── index.html             # Page markup
├── manifest.webmanifest   # Web app manifest (icons)
├── css/
│   ├── general.css        # Variables, reset, typography, reusable components
│   ├── style.css          # Section-specific styles
│   └── queries.css        # Media queries / responsive rules
├── js/
│   └── script.js          # Mobile nav, smooth scroll, sticky nav, year, Safari fix
└── img/                   # Logo, hero, meals, customers, gallery, app screens, press logos
```

## Getting started

You don't need to install anything. Clone the repo and open `index.html` in a browser:

```bash
git clone <https://github.com/Elsodany404/omnifood.git>
cd OmniFood
xdg-open index.html   # or: open index.html (macOS), start index.html (Windows)
```

For live reloading during development, serve the folder locally, for example with the VS Code **Live Server** extension or:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## External dependencies (loaded from CDNs)

- [Rubik](https://fonts.google.com/specimen/Rubik) from Google Fonts
- [Ionicons 5.4.0](https://ionic.io/ionicons) for icons
- [smoothscroll-polyfill 0.4.4](https://github.com/iamdustan/smoothscroll) for smooth scrolling in older browsers

## Deployment

The page is fully static, so any static host works (GitHub Pages, Netlify, Vercel, Render Static Sites and so on). Publish the repository root; there is no build command.

## Credits

Based on the Omnifood project from Jonas Schmedtmann's *Build Responsive Real-World Websites with HTML and CSS* course. Omnifood is a fictional company made for learning purposes.
