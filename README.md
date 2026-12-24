# fawazmajeed.in

Source for **[fawazmajeed.in](https://fawazmajeed.in)**, the portfolio of Fawaz Majeed, Senior IT Leader and Regional IT Manager based in Dubai, UAE.

The site is a hand-built pinboard: every card is pinned to a cork board, and each page tells part of a 17+ year career in IT service management, regional IT operations and digital transformation, with a focus on luxury retail.

## What's on the site

| Page | What it covers |
|---|---|
| `index.html` | The main board: profile, career journey, skills, qualifications, recognition and contact |
| `louis-vuitton-middle-east.html` | Case study: running IT for Louis Vuitton Middle East across 23 sites in 7 countries |
| `louis-vuitton-middle-east-projects.html` | Project log: store openings, renovations, pop-ups and technology rollouts, year by year |

## Repository layout

```
/
├── index.html                                 Main board
├── louis-vuitton-middle-east.html             Case study
├── louis-vuitton-middle-east-projects.html    Project log
├── images/                                    Web-ready photos (resized, sensitive details blurred)
├── profile.jpg                                Profile photo
├── sitemap.xml                                Page list for search engines
├── robots.txt                                 Crawler rules
├── llms.txt                                   Plain summary for AI search tools
├── CNAME                                      Custom domain (fawazmajeed.in)
└── index_Backup_*.html                        Earlier versions of the home page, kept for rollback
```

## How it's built

- Plain HTML and CSS, with no framework and no build step
- Hosted on GitHub Pages, served on the custom domain through `CNAME`
- Structured data (schema.org Person and FAQ) on the pages, so search engines and AI tools read the profile correctly

## Updating the site

1. Save a copy of the current `index.html` as `index_Backup_<DDMonYYYY>.html`.
2. Replace or add the changed files locally, then commit and push with GitHub Desktop.
3. Check the live pages on desktop and phone once GitHub Pages has published them.
4. In Google Search Console, resubmit `sitemap.xml` and request indexing for any new or changed pages.
5. Confirm Bing Webmaster Tools has picked up the sitemap, and that the analytics tag is on every new page.

To roll back, rename the latest backup to `index.html` and push again.

## Photos

All photos in `images/` are used with permission and prepared for the web. Please don't reuse them elsewhere.

## Contact

Contact details and LinkedIn are on [fawazmajeed.in](https://fawazmajeed.in).

© Fawaz Majeed. All rights reserved.
