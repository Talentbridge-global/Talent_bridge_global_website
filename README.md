# TalentBridge Global — Website

## What's in this folder
- `index.html` — Home
- `for-employers.html` — Employer solutions (CTA → your client request Tally form)
- `for-candidates.html` — Candidate page (CTA → your job application Tally form)
- `pricing.html` — Pricing tiers + FAQ
- `about.html` — About Us
- `privacy.html`, `terms.html` — basic legal pages
- `favicon.svg`, `robots.txt`, `sitemap.xml`

## Before you go live — 2 things to update
1. In `robots.txt` and `sitemap.xml`, replace `YOUR-USERNAME` and `YOUR-REPO` with your actual GitHub username and repo name once you know them.
2. Pricing tiers on `pricing.html` currently say **"Custom Quote"** — the original design had invented prices ($2,499/$4,999) that weren't real numbers, so I pulled them rather than publish fake pricing. Add your real rates whenever you're ready (I can help wire that in).

## Deploy to GitHub Pages (free, live in ~2 minutes)

1. Go to https://github.com/new and create a new repository (e.g. `talentbridge-global`). Keep it **Public**.
2. On your computer/phone, unzip this folder.
3. On the new repo's page, click **"uploading an existing file"** and drag in every file from this folder (not the folder itself — the files).
4. Commit the files (the green "Commit changes" button).
5. Go to **Settings → Pages** (left sidebar).
6. Under "Build and deployment," set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**. Click **Save**.
7. Wait 1–2 minutes, then refresh — GitHub will show your live URL, something like:
   `https://your-username.github.io/talentbridge-global/`

Your site is now live. Any time you re-upload changed files and commit, it auto-updates.

## What I fixed from the original export
- Every nav link was dead (`href="#"`) — now all pages link to each other properly
- Mobile visitors had **no navigation at all** — added a working hamburger menu on every page
- Removed fabricated stats, testimonials with invented names/photos, and a fake "founders" section with made-up executives and fake global offices (NY/London/Toronto/Sydney)
- Removed invented pricing ($2,499/$4,999/hire) — replaced with "Custom Quote" until you set real numbers
- Wired the real "Apply" and "Request Talent" buttons to your two Tally forms
- Added your real email and phone to every footer
- Fixed a mobile layout bug where the homepage's feature cards would overflow the screen instead of stacking
- Added privacy/terms pages so those footer links don't 404
- Fixed the copyright year (was 2024)
