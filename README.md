# Moses Lake Basketball Academy — Website

Official website for the **Moses Lake Basketball Academy (MLBA)** — the basketball
organization serving Moses Lake and the broader Columbia Basin.

🌐 Live site: [mlbasketballacademy.org](https://mlbasketballacademy.org)

Static site (HTML, CSS, vanilla JS) hosted on **GitHub Pages**. No build step.

---

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `pathways.html` | Player Pathways |
| `academy.html` | Academy |
| `elite.html` | MLBA Elite |
| `columbia-basin-aau.html` | Columbia Basin AAU |
| `leagues-tournaments.html` | Leagues & Tournaments |
| `sponsors.html` | Sponsors |
| `about.html` | About |
| `contact.html` | Contact |
| `team-registration.html` | Outside Team Registration (embedded Zoho form; teams outside Moses Lake only; not in the main nav) |
| `fall-league-schedule.html` | Fall 2026 League Schedule (master-schedule PDF viewer + download; not in the main nav) |

## Folder structure

```
mlba-website/
├── index.html
├── pathways.html
├── academy.html
├── elite.html
├── columbia-basin-aau.html
├── leagues-tournaments.html
├── sponsors.html
├── about.html
├── contact.html
├── team-registration.html
├── fall-league-schedule.html
├── CNAME                  ← Custom domain for GitHub Pages (do not remove)
├── css/
│   ├── style.css          ← Design system + all page styles
│   └── seasonal-promo.css ← Winter 2026–27 player program section on pathways.html (see "Seasonal content")
├── js/
│   ├── components.js      ← Shared header / nav / footer (single source of truth)
│   └── main.js            ← Active nav, mobile menu, contact-form mailto handoff
├── files/
│   ├── 2026-fall-league/ ← Published league schedule PDFs
│   └── swishmas/         ← Swishmas 2026 flyer PDF (kept; not linked from any page)
└── images/
    └── mlba-logo.png      ← MLBA logo (also used as favicon)
```

## Seasonal content (Winter 2026–27)

The Christmas styling and the Swishmas 2026 promotions were removed after the tournament; the pages use the
standard MLBA design. To see the removed blocks, look at commit `a71273e` (or `68b7087`, which added them).

| Piece | Where | Purpose |
|---|---|---|
| Winter League band | `index.html`, section `winter-league` above the hero (`.league-band` in `css/style.css`) | Outside-team registration, in standard brand styling. |
| Winter programs | `pathways.html`, `SEASONAL: WINTER 2026–27 PLAYER REGISTRATION` (id `winter-2026-27`) | Four-program comparison, marked registration closed. Styles: `css/seasonal-promo.css` (`.sp-` only). |
| Swishmas 2026 flyer | `images/seasonal/`, `files/swishmas/` | Kept as files (PNG, WebP, PDF); no page links to them. |

**Registration status:** lines marked `STATUS` in `pathways.html` and `academy.html` mark Fall 2026 and Winter 2026–27 player
registration as closed. Winter 2027 outside-team registration is **reopened, with no published deadline**. It is stated on
`team-registration.html`, `leagues-tournaments.html`, the homepage Winter League band and "What's Ahead" card, and the
Team Registration card on `columbia-basin-aau.html`. Update all of them when it closes.

## Integrations

- **AthletePilot registration** — every Register call-to-action is a plain link (not a script or
  click handler) to a specific AthletePilot offering-registration URL:
  - General chooser: `https://www.athletepilot.com/register/mlba_1773697477281/offerings`
  - Academy only: `https://www.athletepilot.com/register/mlba_1773697477281/offerings/cmtbly5ib03wdnc2kz0k5lbtm`
  - Academy + Team: `https://www.athletepilot.com/register/mlba_1773697477281/offerings/cmtblzw0o03wfnc2kp4774ybh`

  The site previously loaded an AthletePilot widget script (`widget.js`) and called
  `window.AthletePilot.open()` from Register buttons; that global was never actually provided by
  the script, so every Register button was broken. Both have been removed in favor of the plain
  links above. **Do not change the club id (`mlba_1773697477281`) or the offering ids.**
- **Member Login** — the header button links to the AthletePilot production login at
  `https://www.athletepilot.com/login`.
- **Team registration (Zoho Forms)** — `team-registration.html` embeds an MLBA-owned Zoho form
  with Zoho's supplied embed script. The form URL is public embed configuration, not a secret.
  Zoho resizes the iframe to fit the form so the page scrolls normally. The form collects
  registration details only: **no payment is taken**, MLBA reviews each submission, and approved
  teams receive a separate payment request. The form is **only for teams outside Moses Lake**
  (currently Winter 2027 League only, January 9 – February 20, 2027, Saturdays; registration reopened, no published deadline;
  the Zoho form lists Winter 2027 as its only season); Moses Lake families register each player individually
  through an MLBA player offering (`pathways.html`). The "Start Outside Team Registration" button on
  `leagues-tournaments.html` links here. Roster corrections go to
  `league@mlbasketballacademy.org`. Change the form itself in Zoho, not in this repo.
- **League Communities** — `leagues-tournaments.html` lists the communities represented in league
  play as text-only cards (no logos: written authorization for official school logos is pending).
  Add a community by copying one `.community-card` `<li>`; add an approved image later with an
  `<img class="community-logo">` before the name. Never add school or mascot images without written permission.

## Hosting

Hosted on **GitHub Pages** at `https://MLbasketballacademy.github.io/mlba-website`.
The custom domain `mlbasketballacademy.org` is configured via the `CNAME` file and
GoDaddy DNS.

### GoDaddy DNS records

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | MLbasketballacademy.github.io |

## Updating the site

1. Edit the HTML/CSS/JS files.
2. Commit and push to GitHub.
3. GitHub Pages publishes automatically within ~1 minute.

### League schedule changes (version check)

Every change to the schedule in `fall-league-schedule.html` (between `SCHEDULE:START` and `SCHEDULE:END` —
dates, gyms, addresses, times, matchups, scores) must also update its version, or pages already open on
phones will not pick it up:

```
node scripts/schedule-version.mjs
```

This updates the `schedule-version` / `schedule-published` meta tags in the page and `schedule-version.json`
(a hash of the schedule plus the publish time). Commit all three together. The `schedule-version` GitHub
check fails a PR or push whose schedule changed without it (`node scripts/schedule-version.mjs --check`).

How open pages update (`js/league-schedule.js`): the page compares its own version with
`schedule-version.json` on load, when it becomes visible again, when the browser comes back online, and
about every 2 minutes while visible (never from the browser cache). Only a different version reloads it,
keeping the selected team and date, and not within 8 seconds of someone using a filter; a "Schedule updated"
notice shows the publish date and time. GitHub Pages' CDN caches files for up to 10 minutes and ignores query
strings, so an open page can take up to ~10 minutes after a publish to update; if a reload still gets the old
page it retries every ~2 minutes (5 tries), then asks the visitor to refresh. A failed check changes nothing.

## Contact form

The contact form has **no backend**. On submit it opens the visitor's email client
with the message pre-filled (a `mailto:` handoff) and shows a clear notice — it never
falsely reports that a message was sent. To make it a true server-backed form later,
wire it to a form service (e.g. Formspree) or a serverless endpoint.

## Member area

Member access is handled by **AthletePilot** — the Member Login button links directly to
the AthletePilot login. The site does not implement its own authentication.

## Contact

📧 info@mlbasketballacademy.org
📍 Moses Lake, WA
