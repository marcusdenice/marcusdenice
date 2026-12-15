# Marcus Denice: Data Intermediary website

## What this is
The business website for **Marcus Denice**, a sole proprietor working as a public data intermediary.
Tagline: "Clear views of public data."
The site is one self-contained file, `index.html`, hosted on GitHub Pages at https://denicedata.com from the `marcusdenice/marcusdenice.github.io` repo (single `main` branch; renamed from `marcusdenice` in December 2026). Because it is the user-site repo, every project repo with Pages turned on is served at `denicedata.com/<repo-name>`. The `CNAME` file holds the domain. `logo.png` is the link-preview image. Saved `.mhtml` working files are git-ignored and must not be published.

## The business
- Cleans and analyzes raw public and agency data for local governments, nonprofits, foundations and community groups across the US.
- Modeled on the local data intermediaries in the National Neighborhood Indicators Partnership (NNIP), but this is an independent business, not an NNIP partner.
- Services:
  1. **Auditable databases and pipelines** (includes designing and building databases) using the medallion structure: bronze (raw, untouched), silver (cleaned and checked, with every change logged) and gold (analysis-ready). Any figure can be traced back to its raw source.
  2. **Data privacy and security:** removing or redacting PII (with plain examples), small-cell and complementary suppression, secure handling (worded generically on the site; encryption no longer named). No hashing. (No SFTP set up yet, so don't name it.)
  3. **Clear, human-readable documentation:** plain-language documentation for every dataset, also offered on its own for data a client already has. Its services card is titled "Documentation written for people, not machines". The separate Documentation section and palm oil data card were removed in December 2026; documentation will be added to each project instead, following Marcus's own documentation formula.
  4. **Analysis and dashboards:** data profiles, maps, reports and dashboards the organization can run and update itself. (The separate "Database and dashboard builds" service was merged into 1 and 4 in December 2026.)
  5. **Grant and compliance reporting:** preparing the data for grant applications and local, state and federal reporting requirements (the data, not grant writing).
  6. **Consulting** for organizations building their own data services. This one is optional and may be removed.
- Ways to work together: a free help desk (up to 2 hours per request), fixed-fee projects, monthly retainers and consulting. (Training workshops were removed in December 2026.)

## Brand
- Logo: three trees of different heights, like a bar chart, standing in a marsh with a heron wading beneath them. It is an inline SVG `<symbol id="mark">` that is reused across the page.
- Lockup: "Marcus Denice" in Manrope 700, with "DATA INTERMEDIARY" in small spaced capitals in Moss underneath.
- Font: Manrope (Google Fonts).
- Colors:

  | Name | Hex | Use |
  |---|---|---|
  | Forest | #1F4D3A | Main color |
  | Moss | #3F7A55 | Canopy shade, descriptor text |
  | Leaf | #5E9B6C | Canopy |
  | Sage | #8CBF97 | Highlights |
  | Marsh | #4F8FB0 | Water |
  | Deep water | #1F5A7A | Water line, links |
  | Bark | #6B5440 | Trunks |
  | Heron slate | #2E3B47 | Heron, body text |
  | Mist | #F7F8F4 | Light background |

- The page supports light and dark mode through CSS `light-dark()` variables.

## Page sections
Header and navigation → hero → medallion layers (bronze, silver and gold cards; the separate audit-trail row was removed) → services → projects (three real projects, each with a live page and an "About this project" dropdown; GitHub code links were removed in December 2026 so visitors are not sent to GitHub, and code samples will be added to each project later) → free help desk form → working together (steps and tiers) → about → footer and contact.

## Still to do
- Write the "About this project" text for each project card (palm oil, Vermont vacancies, Blue Ridge Parkway). Each is marked with a `PLACEHOLDER` comment in `index.html`.
- Connect the help desk form to a form service such as Formspree or a Google Form. It is not connected yet.
- Finish connecting denicedata.com: DNS records at the domain company, then turn on Enforce HTTPS under Settings → Pages.
- Add documentation to each project in the Projects section (following Marcus's own documentation formula).

## Rules
- The site speaks as "I" (Marcus works alone). Keep "we" only for the visitor's own words or things done together with a client.
- Never invent clients, testimonials, credentials or results.
- Keep example numbers labeled as examples.
