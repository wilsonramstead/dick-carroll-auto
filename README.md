# Dick Carroll Inc — Website Demo

Single-page pitch demo for **Dick Carroll Inc**, an independent, highly-rated auto repair
shop in Dunedin, FL that currently has no website. Static, self-contained `index.html`
(inline CSS + minimal JS, no build tools) — runs from `file://` and with JS disabled.

- **Business:** Dick Carroll Inc — 200 Douglas Ave # A, Dunedin, FL 34698 · (727) 736-6788
- **Reputation:** 4.9 stars across 187 Google reviews
- **Design:** deep harbor slate-blue + antique brass + warm ivory · Rufina (display) / Gelasio (body)
- **Angle:** "the honest neighborhood shop" — straight answers, a quote before you come in,
  a bill that never gets inflated (drawn directly from real reviews by Victoria Holmberg,
  Evie, and Calvin Sammons).

## Demo notes

- Stays `noindex` until they pay. On go-live: remove the `noindex` meta + `<!-- DEMO -->`
  comment (line 1) and repoint `og:url` at the real domain.
- All imagery is topical Unsplash stock, unique to this demo and verified live. The "Inside
  the shop" gallery is labeled as representative placeholders — swap in real photos of the
  Dunedin shop and team after the sale.
- Nothing invented: no hours, no email, no license/insurance/24-7 claims, no founding year.
  Phone + text (SMS) are the only CTAs. Testimonials paraphrase real Google reviews.
- Contact map is a keyless Google Maps embed pointed at the shop address.

## Domain

No domain exists yet — **dickcarrollauto.com** is available (~$11, confirmed via RDAP).
`dickcarrollinc.com` is also available as an alternative. Register on go-live, then swap the
`noindex` + `og:url` for the real domain.

## Deploy (GitHub Pages)

Run from inside this folder (`websites/dick-carroll-auto/`):

```sh
git init
git add -A
git commit -m "Dick Carroll Inc demo site"
gh repo create wilsonramstead/dick-carroll-auto --public --source . --push
gh api -X POST repos/wilsonramstead/dick-carroll-auto/pages -f "source[branch]=master" -f "source[path]=/"
```

Live URL: **https://wilsonramstead.github.io/dick-carroll-auto/**

(If `gh` is not on PATH, use the full path: `"C:\Program Files\GitHub CLI\gh.exe"`.)
