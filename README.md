# Suyog Mainali Portfolio

Personal site for Suyog Mainali: integration and data engineer at Zakipoint Health, where he automates client implementation and maintenance, and part-time lecturer at Ace in Kathmandu.

## Pages

- `index.html`: the portfolio, one section per screen. Client implementation and renewal at Zakipoint (a client's plan-change board beside a run of the client setup tool), client request to delivered work, experience, projects, teaching, tools, and education.
- `experience.html`: every role in full, with all the points behind each one.
- `resume.html`: the résumé as a page; `files/suyog-mainali-resume.pdf` is printed from it.
- `404.html`: the not-found page GitHub Pages serves for a missing link.

## Tech stack

- Static HTML, CSS and vanilla JavaScript, hosted on GitHub Pages
- `assets/`: the design system (layout, motion, UI fragments, diagrams, icons) the pages load as plain files
- Epilogue and JetBrains Mono from Google Fonts
- Tool logos from the SVG Logos and Simple Icons sets; product names and logos are trademarks of their owners

## Project structure

```text
├── index.html
├── experience.html
├── assets/        design system, icons, diagrams, motion
├── images/        screenshots, portrait, logos
├── files/         résumé PDF
├── resume.html
├── 404.html
├── robots.txt, sitemap.xml
├── favicon.svg, apple-touch-icon.png
└── share.jpg      link preview image
```

## Search and sharing

Each page has a description, a canonical URL, Open Graph and Twitter tags, and the home page carries schema.org `Person` data. `sitemap.xml` lists the three pages and `robots.txt` points to it. `.nojekyll` makes GitHub Pages serve the files as they are.

## Moving to a custom domain

When the `.com.np` domain is approved, replace `https://suyog12.github.io/suyog-mainali-portfolio/` with the new address in `index.html`, `experience.html`, `resume.html`, `sitemap.xml` and `robots.txt`, add a `CNAME` file holding the domain, set the domain under Settings → Pages, and point its DNS at GitHub Pages.

## Updating the résumé PDF

Edit `resume.html`, serve the folder locally and print it to `files/suyog-mainali-resume.pdf` (A4, no headers or footers).
