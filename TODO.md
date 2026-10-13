# thej-portfolio: to do

New session? Read `CLAUDE.md` first.

Open items only, each with why. Finished items are removed; git keeps the rest.

## 1. Judgement calls for Thej

- [ ] **Public CV without private details.** Why: the CV at
  `assets/CV-Thej-Siddhotam-2026.pdf` is downloadable from both pages and
  shows his phone number, full home address and date of birth. `robots.txt`
  only keeps it out of search, not away from anyone who opens the site.
  Recommendation: publish a version with email and LinkedIn only; keep the
  full one for applications.
- [ ] **Contact email on `profile.html`.** Why: the page uses a personal
  address (Email me button and the cover letter). His call whether that
  stays or moves to a dedicated address.
- [ ] **AI App Generator on `index.html`.** Why: it's listed on the landing
  page as a web tool but is not on `profile.html`, and it isn't a shipped
  app. Keep, move to profile, or drop.
- [ ] **`index.html` vs `profile.html`.** Why: two pages say overlapping
  things in different words (two cover letters, two app lists), so every app
  change has to be made twice. Options: make `profile.html` the home page
  and redirect, or keep `index.html` as a short landing page that only links.
- [ ] **Past commit emails.** Why: all 11 existing commits carry an author
  email that isn't the GitHub noreply address. If the GitHub repo is public,
  that email is visible there. Rewriting history is possible but disruptive;
  his call. New commits use the noreply identity.

## 2. Content

- [ ] When Avogadro (App Store id6817130294) or Crossroute goes live,
  replace "Coming soon" with an `https://apps.apple.com/app/id<ID>` link.
  Why: the page should match the store.
- [ ] **Replace `assets/breakup-counter.png` with a real iPhone screenshot.**
  Why: the picture on `index.html` shows an Android-style phone, but
  Breakup Counter is iPhone only (confirmed by Thej, 13 Oct 2026, and the
  App Store page says "Only for iPhone"). Leave the file as it is until
  Thej supplies the new one.

- [ ] **Real Meal Metrics screen on `index.html`.** Why: its preview is an
  HTML/CSS mock using listing text only, because the repos have no plain
  app screenshot (only ad composites in `track-my-food/Marketing/ads/`).
  If Thej wants a real screen, drop a plain iPhone screenshot in `assets/`
  and swap the mock for an `<img>`, like Breakup Counter's.

## 3. Housekeeping

- [ ] On phones (390 px), the italic stage labels on `index.html` ("No
  sign-up.", "Healing takes time.", "Private by default.") sit partly behind
  the phone and window pictures. Why: hard to read; it was like this before
  13 Oct for every card. Small CSS fix (move the label above the picture
  under 760 px).

- [ ] `profile.html` "Back to top" links to `#top`, but that page has no
  `id="top"`. Why: the link does nothing. One-line fix.
- [ ] Record where the site is hosted (GitHub Pages or other) in `CLAUDE.md`.
  Why: a session can't check what's live without it.
