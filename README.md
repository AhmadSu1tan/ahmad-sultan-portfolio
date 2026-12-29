# Ahmad Sultan — Professional Portfolio

Personal portfolio website for **Ahmad Sultan**, a digital solutions consultant based in Dar es Salaam, Tanzania, working with businesses online.

**Main services:** SEO, Content Writing, Niche Research, E-commerce Product Research and Web Development.
**Additional expertise:** AI Automation, E-commerce Stores and Pentesting (authorized testing only, with written permission and an agreed scope, delivered as a report with fixes).

## Design

Theme: **Friendly Modern Gradient** — a clean, premium SaaS/startup style chosen by Ahmad.

- Soft lavender/white background (`#F8F7FF`), section tint `#EDE9FE`, white cards
- Purple `#8B5CF6` to cyan `#06B6D4` gradients, dark text `#111827`
- Poppins headings, Inter body
- Rounded cards (22–24px), pill buttons, soft shadows, generous whitespace
- Layout replicates Ahmad's approved reference design exactly: lavender hero
  with soft gradient blobs, "Grow Your Business with Smart Digital Solutions"
  headline, Ahmad's photo in an arch-shaped card (GitHub avatar URL `https://github.com/AhmadSu1tan.png`,
  his own supplied photo), Grow / Automate / Secure / Sell Online / Build
  icon strip, "My Services" cards in a 3 + 2 row layout, "Recent Projects"
  3-card row with View All, and a purple-to-cyan "Let's Work Together"
  gradient banner with a white Get in Touch pill
- Project thumbnails are pure CSS gradients; the only photo is Ahmad's own
- Mobile-first responsive layout with hamburger navigation, scroll-reveal animations, a working project filter and reduced-motion support

## Structure

```text
.
├── index.html        # Single-page portfolio (hero, icon strip, services,
│                     # recent projects, CTA banner, about, process, skills,
│                     # education, network)
├── css/
│   └── style.css     # Friendly Modern Gradient theme
├── js/
│   └── main.js       # Mobile nav, scrollspy, scroll-reveal, project filter
├── vercel.json       # Clean URLs + security/cache headers
├── robots.txt
├── sitemap.xml
└── .gitignore
```

No build step and no dependencies — plain HTML, CSS and JavaScript. Google Fonts (Poppins + Inter) load from Google's CDN with system-font fallbacks.

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deployment (GitHub → Vercel CI/CD)

1. Push this folder to the GitHub repository `ahmad-sultan-portfolio`.
2. In Vercel, import the repository as a new project (framework preset: **Other**, no build command, output directory: root).
3. Every push to `main` deploys to production automatically; other branches get preview deployments.

## Before going live — checklist

- [ ] Confirm the final production domain, then replace the placeholder canonical
      `https://ahmad-sultan-portfolio.vercel.app/` in `index.html`, `robots.txt`
      and `sitemap.xml` with the real URL.
- [ ] Add Ahmad's LinkedIn profile URL (the LinkedIn panel currently says
      "Profile link coming soon" — no placeholder URL is linked).
- [ ] Projects are intentionally anonymized case studies (no real project,
      brand or shop names, no outbound project links) at Ahmad's direction.
      Keep it that way unless he approves naming a project.

## Content honesty

Every claim on the site is a verified fact: 11,000+ keywords researched,
200+ digital products created, 100+ niches researched, a live tool website
with SEO content structure, and a live digital-products store that is
mobile-first. Project names are anonymized (generic case-study titles only). Projects are labelled with their real status (live, full-stack build,
active build, concept, proposed). No fake ratings, reviews, client counts or
guaranteed-result promises anywhere.

## Contact

- Email: ahmadsultan.ecom@gmail.com
- GitHub: https://github.com/AhmadSu1tan
