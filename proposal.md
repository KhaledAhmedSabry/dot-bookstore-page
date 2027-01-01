# Dot Bookstore: Website Overhaul Proposal

Author: <"Khaled Ahmed Sabry"> · Group <1> · 2 January 2027

## 1. Today's site — what it has, and 3 problems from my audit

The Dot Bookstore site today is a set of hand-edited HTML and CSS pages hosted on GitHub Pages. The book list is out of date, the pages are slow on mobile, and there is no way to order a book or to ask to be notified when it is back in stock.

The three biggest problems I found in my audit are:

1. **Performance is low** (score **<PERF>**) — the page loads slowly on mobile because the hero image is large and not optimised. **Fix:** compress the hero to WebP, resize it for mobile, and add `loading="lazy"`.
2. **Accessibility is low** (score **<A11Y>**) — light grey text on white and book covers without `alt` text make the page hard to use. **Fix:** raise contrast to at least 4.5:1 and add meaningful `alt` attributes to every image.
3. **SEO is low** (score **<SEO>**) — the page has no meta description. **Fix:** add a 150–160 character `<meta name="description">` tag in `<head>`.

## 2. Lighthouse audit

Run on Mobile, all four categories, in Chrome Incognito.

| Category | Score | Top finding | Fix |
|---|---|---|---|
| Performance | <PERF> | Largest Contentful Paint is slow, hero image is large | Convert hero to WebP, resize, add lazy loading |
| Accessibility | <A11Y> | Low contrast text; images missing `alt` | Raise contrast to 4.5:1, add `alt` text |
| Best Practices | <BP> | Page served over http:// | Serve over HTTPS (GitHub Pages) |
| SEO | <SEO> | Missing meta description | Add `<meta name="description">` in `<head>` |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

All three goals are measurable: each one has a metric, a target, and a way to check it.

| # | Goal | Metric | Target | How we check |
|---|---|---|---|---|
| 1 | Performance on Mobile | Lighthouse Performance score | **90+** (from <PERF> today) | Lighthouse Mobile run after Phase 1 |
| 2 | Accessibility on Mobile | Lighthouse Accessibility score + `alt` coverage | **95+** and **100%** of images have `alt` | Lighthouse Mobile run + manual check of `index.html` |
| 3 | Lead capture on the Notify me form | % of valid submissions that return **201** and appear as a new row in `waitlist.csv` | **100%** of valid submissions, and **0** unvalidated leads stored | Postman collection (Lab #01) + read `waitlist.csv` after each test run |

> Note: Goals 1 and 2 apply to the current site and are checked after Phase 1. Goal 3 applies to the new Notify me form and is checked at the end of Phase 3 (the same way we checked it in Lab #01).

## 4. Proposed site pages and features — static or full-stack

- **About page:** static (HTML + CSS). Content rarely changes; no data needs to be saved.
- **Catalogue page:** full-stack (frontend + API + database). Books must be searchable, filterable, and updatable without editing HTML.
- **Notify me form:** full-stack (like the Lab #01 lead capture workflow). Visitor data must be validated, stored, and shown to sales.

## 5. Tools

- **HTML / CSS / JavaScript** for the frontend.
- **Node.js API** (one endpoint `/api/leads`) for form handling.
- **CSV file** (or SQLite) for lead storage, later a real database.
- **GitHub Pages** for the static pages, **GitHub** for code and reviews.
- **Lighthouse** for performance and accessibility checks.

## 6. Plan — phases 1, 2, 3

- **Phase 1 — Fix today's site (1 week).** HTTPS, compressed images, contrast and alt text, meta description. **Ships:** a fast, accessible, SEO-friendly static site. **Verifies Goals 1 and 2** with a Lighthouse Mobile run (Performance 90+, Accessibility 95+, 100% `alt`).
- **Phase 2 — Rebuild static pages (2 weeks).** New Home and About pages with a shared layout and components. **Ships:** a clean static site ready to host the catalogue. **Keeps Goals 1 and 2 green** after the rebuild.
- **Phase 3 — Full-stack features (3 weeks).** Catalogue with search, and the Notify me form with POST to `/api/leads` and CSV storage. **Ships:** the searchable catalogue and the working waitlist. **Verifies Goal 3** with the Lab #01 Postman collection (100% of valid submissions → 201 → new row in `waitlist.csv`, 0 unvalidated leads stored).

## 7. How we work

- **Branches:** every change happens on a short branch like `feature/catalogue-search` or `fix/hero-image`.
- **Pull requests:** opened with `gh pr create --fill`, one feature per PR.
- **Reviews:** at least one teammate reviews, leaves a comment, and requests a change if needed. The author pushes the fix to the same branch.
- **Who merges:** the reviewer merges after approval into `main`. `main` is always deployable.

## 8. Risks

1. **Risk:** the old book data is out of date and may contain duplicates. **What we do:** clean the data and add a unique key on the title before Phase 3 starts.
2. **Risk:** the Notify me form is the first server code we ship, so a bug could block signups. **What we do:** test the endpoint in Postman (as in Lab #01) before going live, and keep a Google Form as a 48-hour backup if the endpoint fails.

---

## Part A answers

### Q1 — Static site or full-stack, for each part?

For the **About page**, a **static site** (HTML + CSS on GitHub Pages) is enough because the content rarely changes and there is no user data to store. For the **catalogue**, a **full-stack web app** fits better because the book list must be searchable, sortable, and updated by staff without editing HTML by hand, which needs a database and an API. For the **Notify me form**, a **full-stack approach** is required because visitor details must be validated, stored safely, and shown to the sales team — exactly like the lead capture workflow we designed in Lab #01. In short, static pages are great for information that does not change often, while full-stack is needed wherever data must be saved, searched, or secured.

### Q2 — Three most important Lighthouse problems

The **Performance 38 (LCP 7.8 s, 2.4 MB hero photo)** is the most serious problem because it hurts **every visitor, especially on mobile and slow networks**, and it will cause many users to leave before the page loads — the fix is to compress the hero image to WebP, resize it, and add `loading="lazy"`. The **Accessibility 72 (light grey text, no alt text)** hurts **visually impaired users and screen-reader users**, and it also risks legal issues — the fix is to raise the text/background contrast to at least 4.5:1 and add meaningful `alt` attributes to every book cover. The **Best Practices 75 (page loaded over http://)** hurts **all users** because the connection is not encrypted and browsers will mark the site as "Not Secure" — the fix is to serve the site over **HTTPS** (GitHub Pages already supports this for free). The **SEO 80 (missing meta description)** is the lowest priority, but it hurts **discoverability in Google**, and the fix is a short 150–160 character `<meta name="description">` tag in the head.

### Q3 — Build order and Git/GitHub workflow

**First**, the team should ship the **critical fixes** (HTTPS, compressed images, contrast and alt text) because they are fast wins that immediately improve Performance, Accessibility and Best Practices without touching the structure. **Second**, the team should rebuild the **static pages** (Home and About) with clean HTML and CSS, because the new catalogue will reuse their layout and components. **Third**, the team should build the **full-stack parts** (searchable catalogue and Notify me form) since they depend on the static layout and on the API/database design. For collaboration, the team uses **GitHub Flow**: every change happens on a **short branch** (e.g. `feature/catalogue-search`), then a **pull request** is opened, **at least one teammate reviews** and requests changes, the author pushes fixes to the **same branch**, and once approved the **reviewer merges** the PR into `main` — this way several developers work in parallel without overwriting each other's work.