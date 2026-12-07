# Updated website pages — Ariana Williams portfolio

These files are drop-in replacements for the same-named files in the
`arianaWilliams.github.io` repo. They retarget the site from "Software
Engineer" to the remote Implementation / Onboarding Specialist job search,
using only facts from Ariana's reworked resume (Nov 26, 2026).

## Files

- `index.html` — new page title and a headline under the photo:
  "Aspiring Implementation Specialist | Onboarding Specialist" with
  "Remote · M.S. Software Engineering · B.S. Computer Science". The
  thought-cloud languages now read top to bottom (one per line) instead
  of a single line.
- `css/style.css` — the thought cloud is shifted left so it no longer
  overlaps her face, and the language text is bigger (26px) and centered
  in the cloud.
- `photos/thoughtCloud.png` — the cloud now has a solid white fill, so
  the purple language text reads clearly against it.
- `aboutMe.html` — new page title; the intro and "My background" sections
  rewritten to match the resume (degrees with years, TLG pre-apprenticeship
  Apr 2023–Aug 2024, U.S. Army Specialist May 2017–Aug 2021). Interests,
  hobbies, and photos are unchanged.
- `myWork.html` — new page title; a short intro line; a new first card for
  MyCoolRatingAnalyzer (TLG Rating Analyzer project). The Lost Kingdom of
  Eldoria card is labelled as the capstone project — corrected Dec 6, 2026:
  Lost Kingdom, the Java game with a real user interface, is the capstone,
  not MyCoolRatingAnalyzer. The three existing project
  cards and the Challenges section are unchanged, except the 'See the
  code' links on the Woofr and Lost Kingdom cards are muted (commented
  out) with TODO comments — their repos were not found publicly.
- `contactMe.html` — new page title; an email line added
  (ariana.d.williams1@gmail.com) next to the GitHub and LinkedIn links.
  The form and its links are unchanged.

## How to publish

Copy these files into the `arianaWilliams.github.io` repository,
replacing the files with the same names (keep the folder structure:
`css/style.css` goes in the repo's `css/` folder,
`photos/thoughtCloud.png` in `photos/`). Nothing else changes — the
JavaScript and all other files stay exactly as they are. Commit and push;
GitHub Pages rebuilds the live site automatically.

## Open questions for Ariana

1. **Capstone code link** — the capstone is Lost Kingdom of Eldoria, and its
   repo URL is still not found publicly (searched the TLG orgs, global
   GitHub search, and her own repos). If she finds it signed in to GitHub
   (most likely a private repo) or recovers it from the old laptop, add the
   link to the Lost Kingdom card. MyCoolRatingAnalyzer is a separate
   Rating Analyzer assignment — its repo URL
   (github.com/tlg-23-04-sde-2/rating-analyzer-arianaWilliams) does not
   open (private or renamed), and it is not the capstone.
2. **Lost Kingdom link** — on My Work, the "Lost Kingdom Game" card's "See the code" link pointed to the same repo as the Bingo Game card (JavaProject_Team3.git). No public repo for Lost Kingdom of Eldoria was found (searched the TLG orgs, global GitHub search, and her own repos, Nov 28, 2026), so the link is muted in the code with a TODO comment. The Woofr card's "See the code" link is muted the same way — the Team-Woofr repo returns 404 everywhere. Restore both links when the correct repo URLs are found.
3. **New headshot** — she plans to take a more professional headshot to replace `photos/myself.png`. Swap it in when she sends it; the cloud position was tuned to the current photo, so it may need a small re-adjust for the new crop.

## Notes

- The contact form is wired through EmailJS (see `js/contactScript.js`),
  so it works even though the form tag still points at `send_email.php`,
  which does not exist in the repo.
- `photocard.html` is an unrelated Flask/Jinja recipe-search experiment
  that is not linked from the site navigation; it was left untouched.
- No health, medical, or personal details beyond what is already on the
  site and resume were added anywhere.
