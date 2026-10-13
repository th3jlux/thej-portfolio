# thej-portfolio: where we are, and how to work here

Read this first in a new session. It is the handover: what the site is, the
rules for working here, where things stand, what's next, and the decisions
already made (so they aren't reopened). Everything open is in `TODO.md`. The
shared playbook is `../app-playbook/`.

Last updated: 14 Oct 2026.

## The site

- Thej's personal portfolio and CV site (repo `thej-portfolio`, remote
  `github.com/th3jlux/thej-portfolio`). Static HTML, no build step.
- `profile.html` is the main page: experience, the Vuolt apps, cover letter,
  CV. Its styles are inline in its own `<style>` block.
- `index.html` is the older landing page ("Selected apps", letter, CV). It
  uses `styles.css`.
- `assets/`: the CV PDF, app icons (copies of the ones in
  `vuolt.github.io/icons/`, or 256 px exports of the app's own icon),
  employer logos. `robots.txt` keeps the CV PDF out of search engines.
- This is Thej's own CV, so his own name belongs here. That is the exception
  to "Vuolt everywhere", which applies to the apps.

## How to work here

- Linked folder on the Mac: `/Users/thej/Github/thej-portfolio`. In
  device_bash, run `ls $HOME/mnt` first: it's `$HOME/mnt/thej-portfolio` or
  `$HOME/mnt/Github/thej-portfolio`. Edit in place with small scripts that
  assert each replacement; never retype a whole file.
- **This session edits this repo only.** Other repos (the apps,
  `vuolt.github.io`, `app-playbook`) may be read for facts, never changed.
  Changes they need are written up for that repo's session.
- **Git:** Claude commits only when asked. Use `git --no-optional-locks` for
  reads. Never change git config. Commit identity is `th3jlux` /
  177020512+th3jlux@users.noreply.github.com (set by Thej; sessions pass it
  as env vars), never a personal email. Thej pushes. Check for `.git/*.lock`
  afterwards.
- Deleting needs permission (ask once per session); otherwise move files to
  `_to_delete/`.
- **Facts come from the app repos, not memory.** App names, App Store IDs
  and one-liners come from each app's `CLAUDE.md` / `AppStore.md` /
  `RELEASES.md`, or the live App Store page. If they disagree, leave it out
  and ask.
- **Say when the process isn't working.** Tell Thej in your reply (what,
  why, the change you'd make) and note it under "Suggestions for the
  playbook". Don't change the rule yourself.
- Check a change by rendering it: open the page, or screenshot it with
  Playwright at 1280 px and 390 px.

## Where things stand (13 Oct 2026)

- `main`, last commit `13cefcf` (23 Sep): trim achievement claims.
- 13 Oct (not committed yet): `profile.html` apps list updated: Meal Metrics
  live (App Store id6811470547), German A1 Quiz renamed Ja bitte
  (id6739214594), Avogadro added as coming soon; live apps before coming-soon
  ones. `index.html` platforms fixed (PDF Offline Studio: iPhone, iPad & Mac;
  Breakup Counter: iPhone). New icons `assets/jabitte.png`,
  `assets/avogadro.png`. This file and `TODO.md` added.
- 13–14 Oct (not committed yet): Meal Metrics is the first featured card on
  `profile.html` (card grid now 2×2 on wide screens) and 01 on `index.html`,
  shown there with an HTML/CSS phone mock that uses only listing text (new
  `.meal-*` rules in `styles.css`). Breakup Counter is back in the compact
  list, first, with App Store wording; on `index.html` it's 02.
- Hosting: not recorded in this repo (see `TODO.md`).

## Next steps, in order

1. Decide on a public CV without private details (TODO.md: Judgement calls).
2. Decide whether AI App Generator stays on `index.html` (TODO.md: Judgement calls).
3. When Avogadro or Crossroute goes live, swap "Coming soon" for the App Store link (TODO.md: Content).

A finished step is deleted here and in `TODO.md`, never struck through.

## Playbook proposals

## Suggestions for the playbook

## Decisions already made (don't re-ask)

- Location stays Berlin until a file says otherwise.
- Keyword Optimizer is not listed: it hasn't shipped.
- App names on the site are the app's real name as on the App Store
  ("Meal Metrics", two words; "Ja bitte"), so a reader can find them.
- Unreleased apps show "Coming soon" with no store link.
- Breakup Counter is iPhone only; there is no Android version (Thej, 13 Oct 2026).
- Meal Metrics is the featured app: first card on `profile.html`, 01 on
  `index.html` (Thej, 13 Oct 2026).
- App previews on `index.html` show only real screenshots or mocks whose
  text comes from the store listing, so nothing on the page overclaims.
