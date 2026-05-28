# Global Energy Mentors — Website

Static site for [Global Energy Mentors (GEM)](https://www.linkedin.com/company/global-energy-mentors-gem/about/), a volunteer-led non-profit that mentors early-stage energy startups at no cost.

## Pages

- `index.html` — Home
- `who-we-are.html` — About the volunteer team
- `process.html` — How the mentoring program works
- `bios.html` — Mentor team
- `news.html` — News & insights hub
  - `news-lightbulb.html` — Article: The Lightbulb Goes Off
  - `news-ust.html` — Client success: UST story
- `apply.html` — Startup application form
- `mentor.html` — Mentor / SME request form
- `about.html` — GEM history
- `contact.html` — General inquiry + address

All pages share `styles.css`. No build step, no JS framework. One small inline script on each page handles the mobile nav toggle.

## Local preview

Open `index.html` in a browser, or serve the folder with any static server, e.g.:

```bash
python -m http.server 5179
```

Then visit http://localhost:5179.

## Forms

The `apply.html`, `mentor.html`, and `contact.html` forms are styled but not yet wired to a backend. The `action` attribute is intentionally empty — wire to Netlify Forms, Formspree, or a similar service when deploying.

## Hosting

Recommended: connect this repo to Netlify or Cloudflare Pages for one-click static hosting. No build command needed; publish directory is the repo root.
