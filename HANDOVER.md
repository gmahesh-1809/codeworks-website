# Handover: Codeworks website (status 6 October 2026)

The Codeworks website is live. This file lists everything still to do, plus the context needed to continue: which decisions were made, why, and what to watch out for.

> **Starting a Claude Code session on a new laptop?** Clone the repository, open it, and say:
> *"Read HANDOVER.md and README.md, then help me with the pending items."*
> This file replaces the notes from the original session, which stay on the first laptop.

---

## 1. Where things stand

| | |
|---|---|
| Source | https://github.com/gmahesh-1809/codeworks-website (the **company repository**) |
| Live site | https://www.codeworks.ind.in, served by GitHub Pages from that repository |
| Old preview | `fzmgt5c478-svg/codeworks-website` (personal account). Pages is off and the repository is private. Don't use it |
| Build | Eleventy 3 static site, deployed by GitHub Actions on every push to `main` |
| Domain and DNS | `codeworks.ind.in`, registered at **GoDaddy**, which also hosts its DNS (nameservers `ns47`/`ns48.domaincontrol.com`). Company email is **Google Workspace** (the MX records) |
| Tests | `npm test` (45 behaviour checks, all passing) |

**Every push to `main` goes live within about 30 seconds.** Work on a branch (`site-updates`, or a short-lived branch per change that is deleted after merging), check it locally, then open a pull request into `main`. Merging is done by a person on GitHub, not by Claude Code. Branches on GitHub as of 6 October 2026: `main` and `site-updates` only; delete short-lived branches once merged.

**Run one Claude Code session on this folder at a time.** On 6 October several sessions worked here at once and merged changes (#8–#14) the others didn't know about. Branches kept the work apart, but sessions editing the same files at the same moment can overwrite each other's uncommitted changes.

**Done:**
- The original design export (a single HTML file that rendered 9 pages in an iframe with React from unpkg) has been converted into real static pages at clean URLs.
- The visual design is unchanged. Screenshot comparison at 11 widths (360–1920px), light and dark, matches the original apart from the deliberate changes listed in §5.
- Added:
  - search basics: titles, descriptions, canonical URLs, sitemap, robots.txt, Organization schema
  - self-hosted fonts, SVG logos, favicon and link-preview image
  - Privacy and Terms drafts, a 404 page
  - an accessibility pass
  - a contact form backend ready to connect (Apps Script)
- Moved to the company repository and live on the custom domain (5 October 2026). See §3.5 for the steps still open.
- Third product, **Assay** (claims integrity & settlement for insurers), added 6 October 2026 at `/products/assay/`. Its wording comes from the Assay brief in the `assay-core` repository (`collateral/Assay_Insurance_Brief.html`), approved for the website by the project owner. Assay uses the site's dark navy (`--cw-navy`) as its colour.
- Fourth product, **Tarvanta** (service charges for banks and NBFCs), added in January 2027 at `/products/tarvanta/`. Its wording comes from the Tarvanta product brief in the `tarvanta-core` repository (`business/one-pagers/Tarvanta_Product_Brief.html`). It uses a deep teal (`--cw-teal`). Keep two statements accurate as the product moves on: "It is new, and we are choosing our first banks and NBFCs", and "Collecting through your loan system is not built yet". Say "a set of RBI rules", never all of them.
- With four products, the home cards and the Products page show two across on wide screens, in two rows.
- Spacing pass in January 2027: less empty space above page headings, around the product pages' example band, in the product banners and in the footer; home product cards show their picture beside the text on wide screens; the example's four cards start at the same height; Drishti's overview has a heading on each side (its wording is otherwise unchanged).
- Home page reworked on 6 October 2026:
  - the line above the heading names the fields served: "Lending · Insurance · Public-Scheme Finance" ("Charges" added with Tarvanta) ([#4](https://github.com/gmahesh-1809/codeworks-website/pull/4))
  - less space above the heading, so the product cards start on the first screen of a laptop ([#4](https://github.com/gmahesh-1809/codeworks-website/pull/4))
  - "Telecom-Grade Legacy" / "telecom engineering" reworded to "carrier-grade engineering" on the Home and Company pages; the Company page description no longer lists telcos ([#4](https://github.com/gmahesh-1809/codeworks-website/pull/4))
  - the hero window switches between the three products, with a product switcher and Pause/Play, and an "Explore <product> →" link in each window ([#5](https://github.com/gmahesh-1809/codeworks-website/pull/5))
- Products page showed three cards across on wide screens until Tarvanta was added, with the names lined up ([#2](https://github.com/gmahesh-1809/codeworks-website/pull/2), [#3](https://github.com/gmahesh-1809/codeworks-website/pull/3)).
- Product pages on 6 October 2026:
  - Drishti and Spectra "Talk to Us" buttons preselect the product on the contact form, as Assay's do ([#6](https://github.com/gmahesh-1809/codeworks-website/pull/6))
  - Assay copy corrected against the product's code, from `assay-core/docs/internal/2026-10-06-website-copy-fixes.md` ([#8](https://github.com/gmahesh-1809/codeworks-website/pull/8))
  - Assay text shortened (Overview 221 → 145 words) and made less specific about integrations: "with the customer's consent, their bank and tax data" instead of naming the account aggregator; "set in configuration" instead of "without a software release" ([#8](https://github.com/gmahesh-1809/codeworks-website/pull/8), [#9](https://github.com/gmahesh-1809/codeworks-website/pull/9), [#10](https://github.com/gmahesh-1809/codeworks-website/pull/10))
- Unused CSS removed: 41 rules, about 3 KB, every page pixel-identical before and after ([#7](https://github.com/gmahesh-1809/codeworks-website/pull/7)).
- Search engines and AI assistants ([#15](https://github.com/gmahesh-1809/codeworks-website/pull/15)): shorter titles and descriptions, structured data, a preview image per product, IndexNow and `/llms.txt`. Details and what's left in 3.6.
- Design review of the whole site on 6 October 2026, with quick fixes: dark-mode contrast of the home window's step numbers and the amber "!" badge, Services cards no longer alternating the product colours, numbered markers only on real sequences, and a narrower text column on the legal pages. The remaining findings are P1/P2 items below.

**Do not touch** the older private repository `fzmgt5c478-svg/codeworks-site`. It holds an earlier design and is unrelated.

---

## 2. Setting up on a new laptop

1. The project owner adds you as a collaborator: **repo Settings → Collaborators → Add people**. Accept the email invite.
2. Install [Node.js 22+](https://nodejs.org/), [Google Chrome](https://www.google.com/chrome/) (used by the tests) and the GitHub CLI (`brew install gh`, then `gh auth login`).
3. Clone the repository and start the site:
   ```bash
   git clone https://github.com/gmahesh-1809/codeworks-website.git
   cd codeworks-website
   npm install
   npm start                 # http://localhost:8080
   npm test                  # in a second terminal, while npm start is running
   ```
4. If Chrome isn't in the default macOS location, set `CHROME_PATH=/path/to/chrome` before `npm test`.

---

## 3. Pending items

### Next up (as of 1 January 2027)

1. [ ] Connect the contact form (3.3).
2. [ ] Add the company details (3.1).
3. [ ] Make the Tarvanta introduction video Public on YouTube. The link stays the same.

### P0: must be done before launch

#### 3.1 Company legal details
In `src/_data/site.js`:
- [ ] `cin`: the Corporate Identification Number. There's no `cin` field in `site.js` yet; add one and show it in the legal pages.
- [ ] `registeredOffice`: currently `"Navi Mumbai, Maharashtra"`. Replace it with the full registered address.
- [ ] `legalName` is currently `"Codeworks"`. Confirm it's the exact registered name, including any suffix such as "Private Limited".

Placeholders still in the legal pages:

| File | Placeholder |
|---|---|
| `src/privacy/index.md` | the grievance officer's **name**. The email (`grievance@codeworks.ind.in`) is already in place (Digital Personal Data Protection Act 2023) |

Already confirmed: the governing courts are **Mumbai, Maharashtra**. The build prints `Unresolved [TO CONFIRM] placeholders on: …` only while a field is empty, so it no longer warns: the fields above have interim values that still need confirming.

#### 3.2 Content review
- [ ] **Privacy Policy and Terms.** These are drafts written from how the site actually works: no cookies, no analytics, enquiries stored in Google Workspace, hosting on GitHub Pages. They are not legal advice.
- [ ] **Marketing claims that need evidence or softer wording:**
  - [x] "30+ years": confirmed by the project owner on 30 December 2026 as the team's own experience, and worded that way (Home, Company, `llms.txt`). Don't word it as the company's age.
  - Assay's "What you get" line (labelled "ROI Impact" until 30 December 2026) ("Checks every claim before payout…") is descriptive, because Assay has not yet been measured on real claims. Replace it with a figure once one exists.
- [ ] **Assay wording after the 6 October rounds:** the Assay team should read the live Assay page. Their fix list marked some sentences "correct, do not change", and later rounds shortened them (e.g. "Calculated, Not Estimated", the Key Highlight on thresholds). No fact was changed.
- [ ] **Home page product windows:** each now previews the same illustrative example case its product page tells in full (Indigo Loom Works MSME loan, KCC crop-loan claim, total-loss car claim), with an "Illustrative" tag; Spectra's steps are in the real order (file with the agency, then reconcile). Confirm with the product owners together with the illustrations below. They're in the `hero` entries in `src/_data/products.js`.
- [ ] **Product page workflow illustrations** (the four-step band on each product page, labelled "Illustrative example"): each follows one example case drawn from the product's own documentation. Confirm the details with each product's owner; they're in the `cw-viz` section of each product page.
  - **Drishti.ai:** an MSME working-capital loan of ₹2 Cr for **Indigo Loom Works Pvt Ltd, a fictional textile manufacturer**. GST revenue ₹18.4 Cr vs P&L ₹21.2 Cr (15% gap, limit 10%); DSCR 1.61× (policy minimum 1.25×); current ratio 1.38 (minimum 1.33). From `drishti-ai/docs/Drishti_AI_Visual_Walkthrough.md`.
  - **Spectra:** Kisan Credit Card crop loans under the government's interest subvention scheme (MISS), Spectra's reference domain in `subvention-core`: 1.5% subvention, ₹3 lakh cap, NPAs excluded, NABARD as payer; 1,240 loans, ₹38.6 L claimed, ₹37.9 L paid. Step titles renamed to plain steps (Find eligible loans, Calculate the claim, Approve & file, Reconcile & credit).
  - **Assay:** a ₹3.84 L total-loss car claim, from `assay-core` use cases M-01 and S-02 (10 days after inception, reported 4 days late, 93.7% of the ₹4.10 L cover; settled, then ₹62,000 salvage and ₹1,10,000 recovered).
  - **Tarvanta:** a customer's fourth ATM withdrawal of the month, from story S7 in `tarvanta-core/docs/demo-stories.md`: three free, then ₹23 plus 18% GST of ₹4.14, ₹27.14 in all. The home window adds a card fee of ₹354 taken twice and a low-balance charge collected in part (₹300 of ₹472), from the same demo data.

#### 3.3 Contact form backend (in the **company Google Workspace**)
The form currently falls back to opening the visitor's email program. To connect it properly:
- [ ] Follow `apps-script/README.md` while signed in to a **Codeworks Google Workspace account**, not a personal one. It takes about 10 minutes.
- [ ] Check `NOTIFY_EMAIL` in the script (currently `sales@codeworks.ind.in`).
- [ ] Paste the web-app URL (ends in `/exec`) into `formEndpoint` in `src/_data/site.js`, then commit and push.
- [ ] Test on the live site: the row appears in the Sheet, the email arrives, and the visitor sees "Thank you".
- [x] Retention period in the Privacy Policy: 24 months after last contact unless a business relationship follows. Confirm it when the form goes live.

#### 3.4 Content decisions
- [x] **Resources → Case Studies and Insights:** hidden on 6 October 2026 until there is real content. The placeholder text read like internal notes ("Case studies will be published here", "Only genuine implementations…", a writing template), and Insights listed topics with nothing behind them. To bring one back: restore its tab button and uncomment its panel in `src/resources/index.html`, and remove `hidden: true` from its entry in `src/_data/nav.js` (the menus and footer then show it again).
- [ ] Every Resources item says "Request this" and links to Contact; no documents are downloadable yet. Fine for launch if that's intended.

#### 3.5 Move to the company GitHub organisation and go live
1. [x] Move the code to the company organisation. Either use **Settings → Transfer** on this repository (GitHub keeps redirects), or create a new repository there and push `main` to it.
2. [x] In the company repository, set **Settings → Pages → Source: GitHub Actions**.
3. [x] Make sure the Actions variable `SITE_NOINDEX` is **not** set there. It exists only on the preview repository to keep it out of search engines.
4. [x] Add the custom domain `www.codeworks.ind.in` in **Settings → Pages**.
5. [x] Set up DNS for `codeworks.ind.in` (full steps in README → *Custom domain*):
   - `CNAME www` → `gmahesh-1809.github.io`
   - four `A` records for the bare domain
   - leave the `MX` (email) records unchanged
6. [ ] Verify the domain with GitHub, so no one else can use it on their own Pages site. gmahesh-1809 opens their **account** Settings → Pages → **Add a domain**, enters `codeworks.ind.in`, adds the `_github-pages-challenge-gmahesh-1809` TXT record GitHub shows to DNS, then clicks **Verify**. Not done as of 6 October (checked again late that day): no such TXT record exists.
7. [x] Once the certificate is issued, tick **Enforce HTTPS**. On since 5 October: `http://` (with or without `www`) and `https://codeworks.ind.in` all redirect (301) to `https://www.codeworks.ind.in/`. The certificate is valid to 3 January 2027 and GitHub renews it automatically.
8. [x] Re-run the deploy workflow after step 7. Done on 5 October: canonical URLs, Open Graph URLs, the sitemap, robots.txt and the Organization schema all use `https://www.codeworks.ind.in`.
9. [ ] In [Google Search Console](https://search.google.com/search-console), add `codeworks.ind.in` as a **Domain** property, add the `google-site-verification=…` TXT record it shows to DNS, click **Verify**, then submit `https://www.codeworks.ind.in/sitemap.xml`. Not done as of 6 October.
10. [x] Turn off Pages on the personal preview repository, then make it private or delete it, so two copies of the site aren't online.

Both TXT records (steps 6 and 9) go alongside the existing SPF record on `codeworks.ind.in`; leave that record unchanged.

#### 3.6 Search engines and AI assistants
Done in code (6 October 2026, [#15](https://github.com/gmahesh-1809/codeworks-website/pull/15)): titles under 60 characters and descriptions under 155; structured data (company and website on the home page; each product as software, with breadcrumbs, on its page); a link-preview image per product; an IndexNow notification to Bing and Yandex after every deploy; and `/llms.txt`, a plain-text summary for AI tools. The first IndexNow submission (12 pages, on the #15 deploy) was accepted with a 202.

Still to do, outside the code:
- [ ] **Google Search Console:** step 9 above. Sign in with a **Codeworks Google Workspace** account, not a personal one, so the company owns the property. The TXT record goes in **GoDaddy → My Products → codeworks.ind.in → DNS**.
- [ ] **Bing Webmaster Tools** ([bing.com/webmasters](https://www.bing.com/webmasters)): sign in and choose **Import from Google Search Console** (after step 9); the site and sitemap carry over. ChatGPT search and Microsoft Copilot draw on Bing's index.
- [ ] **LinkedIn company page** (and any other official profiles): add each URL to `profiles` in `src/_data/site.js`. They're listed as `sameAs` in the company's structured data, which helps search engines tell this Codeworks apart from others with the same name.
- [ ] **Presence elsewhere:** consistent name and short description on LinkedIn, industry directories and partner pages; articles and case studies that link back to the site. This, and real content (product explainers, FAQs, case studies), matter more than any code change.
- [ ] **Address and legal name in the structured data:** add them to the company details in `src/_data/schema.js` once 3.1 is confirmed.

### P1: should do soon after launch
- [ ] **Analytics (optional):** if wanted, use a cookieless tool (Plausible, GoatCounter or Cloudflare Web Analytics) with one goal: form submissions. Avoid Google Analytics unless advertising attribution is needed, because it requires a cookie banner. Any analytics tool must also be added to the Privacy Policy.
- [x] **Drishti "Four Intelligent Agents"** (PR #1): a Pause/Play button now controls the cycling, and the cards are an ordered list instead of `<button>`s.
- [x] **Drishti page headings** (PR #1): visually hidden H2s for the Overview and Agents panels; agent names are H3s.
- [x] **Unused CSS:** removed on 6 October 2026: 41 rules (about 3 KB) for removed product screenshots and earlier layouts (`.cw-shots`, `.cw-shot`, `.cw-peek`, `.cw-bento`, `.cw-asym`, `.cw-sw`, `.cw-tabs`), plus `.cw-tv` and `.cw-fl.strong`, which nothing used. Every page was pixel-identical before and after.
- [x] **Inline styles:** the 25 patterns repeated 3 or more times are now CSS classes (`cw-eyebrow`, `cw-h1`, `cw-sh`, `cw-card`, `cw-cta`, `cw-intro` and others, at the end of `site.css`): 314 `style=""` attributes → 222. The rest are one-offs (colours per product, spacing on a single element); convert them when a page is next reworked, not in bulk.
- [x] **Product summaries:** now in `src/_data/products.js`, the one source for the header, footer, home cards, Products page, Resources briefs, 404 page and contact topics. README → *Common changes* explains adding a product.
- [x] **Design pass (from the 6 October review):** inner-page headings max 54px (Services' took 4 lines, now 2); Company's "Who we work with" cards are light instead of solid blue and green; the home strip under the products gives every item a one-line explanation; home product cards drop their illustrations on phones (home page about 4,170px tall on a phone instead of 4,610px); Resources no longer repeats its tab name as a heading.
- [x] **Type scale and corner radii:** tokens in `:root` of `site.css`. Sizes: `--fs-12` … `--fs-28` (12, 13, 14, 15, 16, 18, 20, 22, 28px) plus fluid `--fs-lead`, `--fs-h4`, `--fs-h3`, `--fs-h2`, `--fs-h1`, `--fs-hero`. Radii: `--r-xs` 4, `--r-sm` 8, `--r-md` 14, `--r-lg` 22, `--r-xl` 28, `--r-pill`, and `50%` for circles. The site went from 41 distinct font sizes to 19 rendered (the fluid steps render differently at each width) and from 22 radii to 9.
- [x] **Content Security Policy:** added on 6 October 2026 as a `<meta>` tag in `base.njk` (details in §5).

### P2: nice to have
- [x] Product-page "Talk to Us" buttons preselect the product on the contact form: `/contact/?topic=drishti`, `?topic=spectra`, `?topic=assay` and `?topic=tarvanta`.
- [ ] Individual resource pages or PDFs in `src/assets/documents/` once real content exists.
- [ ] Automatic broken-link checking in the deploy workflow.
- [x] Services cards ended in lines like "→ Architectural Specs" that looked like links but weren't. They are now plain labels ("Deliverable: architectural specs").
- [x] `BreadcrumbList` structured data on product pages (see 3.6).

---

## 4. Decisions already made (don't reopen without the project owner)

- **Build tool: Eleventy**, chosen over Jekyll and over any front-end framework.
- **Hosting:** GitHub Pages. The production address is `www.codeworks.ind.in`; the bare domain redirects to `www`.
- **Form backend:** Google Apps Script → Google Sheet + email, owned by the company Workspace.
- **Logo:** no original vector artwork exists; `misc/` on the first laptop only had 512×74 PNGs. The SVGs in `src/assets/images/` were rebuilt from those PNGs.
  - Official colours are the website's: blue `#1878a4` and green `#5c903c`.
  - Dark-theme colours are `#5cb7e4` and `#8fc96a`.
  - The reversed version is all white.
  - The PNG values `#1979a7` and `#5e903c` were deliberately *not* used.
- **Product screenshots** that appeared in an earlier version were removed on purpose.
- **Dark mode is neutral charcoal, not tinted** (7 October 2026): page `#0f1114`, cards `#171a1e`, raised panels `#1c2025`, with greys that lean only slightly cool. This follows Apple's approach: neutral greys, raised surfaces lighter than the page, accent colours brightened for dark. The earlier teal-tinted palette (`#09151b`) made the whole page look blue-green. In dark mode Assay's navy is a calmer slate (`#2a3d4a`). Brand and status colours are unchanged, and light mode is unaffected.
- **Light mode is Apple-neutral, not tinted** (7 October 2026): page `#f5f5f7`, text `#1d1d1f` (apple.com's own values), greys and borders without the earlier blue-teal cast (`#f1f6f8` page, `#0d1f28` text). The dark panels (footer, Company "What we bring") are charcoal `#1d1d1f` in light mode too, so both themes share one neutral family. Colour appears only where it means something: products, links, statuses.
- **Legal name** "Codeworks"; governing courts Mumbai.

---

## 5. Things to know (gotchas)

- **Unlisted pages under `src/stories/`** (13 November 2026: the Drishti customer-story film) are copied as they are by a passthrough rule and ignored as templates, so they never get the site layout, nav, sitemap entry or the site-wide Content Security Policy. Each carries its own `noindex` and CSP, and self-hosts its fonts so the page makes no third-party requests, in line with the Privacy Policy. Share the link directly; nothing on the site links to it.

- **Search engine extras:**
  - Product preview images (`src/assets/images/og-<key>.png`) are generated from `products.js` by `npm run og-images`. Rerun it and commit the PNGs after changing a product's name, label or tagline. Other pages use `og-default.png`.
  - Structured data is built in `src/_data/schema.js` and output by `base.njk`. Check changes with Google's [Rich Results Test](https://search.google.com/test/rich-results).
  - IndexNow: the key in `site.js` (`indexNowKey`) is published at `/<key>.txt` and is public by design. If you change it, the old file disappears with the next deploy. The workflow step is skipped on preview repositories and never fails a deploy; its log shows the response code (200 or 202 is good).
  - `/llms.txt` is generated from `src/llms.txt.njk` and `products.js`. It's plain text, so values containing `&` are marked `| safe`.
- **Deliberate differences from the original design:**
  - Privacy and Terms links in the footer. On phones, "Talk to Us" moves to its own line.
  - A one-line privacy notice under the contact form's Send button.
  - The vector logo.
  - Privacy, Terms and 404 are new pages.
- **Page width stays at 1240px on large screens.** The original CSS had a rule widening it to 1360px above 1700px, but it never took effect in the original, so it was removed to keep what visitors actually saw.
- **The arrows (→ ↗)** render in a system font in both the original and the new site. The web fonts don't include those characters. This is expected.
- **Links:** write internal links from the site root (`/products/`). The build adds the GitHub Pages path prefix automatically. Inside CSS, use paths relative to the stylesheet (`../fonts/…`), because CSS isn't rewritten.
- **Favicon:** `src/favicon.ico` must stay at the source root. An earlier copy rule overwrote the whole output folder on fresh builds.
- **Visual check:** `tests/screens/` isn't committed. On a new laptop, run `node tests/visual.cjs baseline` once (it uses `reference/codeworks-export.html`). After that, `current` and `diff` work as described in the README.
- **Fonts:** Bricolage Grotesque and DM Sans are self-hosted under the SIL Open Font License. The licence files are in `src/assets/fonts/`.
- **Drishti agent cards:** their fill is `--ag-bg`: `#efefef` in light mode (the same grey Chrome's default button gave them before) and the raised-surface grey in dark mode. Until 7 October 2026 it was the browser's own button colour (`ButtonFace`), which made the cards mid grey in dark mode, with hard-to-read text (2.7:1).
- **Product data:** templates read `products` directly. Don't import `products.js` into another data file (such as `nav.js`): the dev server then keeps a stale copy and edits only appear after restarting `npm start`.
- **Type and radius tokens:** use `var(--fs-…)` and `var(--r-…)` for every new font size and corner radius, and the existing component classes before writing new inline styles. A size or radius that isn't on the scale is a sign to reuse a step, not to add one.
- **Colour and numbering conventions** (from the design review): blue, green, navy and teal are the four products' colours (and blue and green are also the logo's), so don't alternate them decoratively; use one neutral surface and the blue accent for groups of equal items. Use 01 / 02 / 03 markers only where the order is real: the Technology flow, Drishti's agents, the home window steps and Spectra's capabilities.
- **Line length:** in DM Sans a `ch` unit is wider than an average character, so `72ch` gave about 93 characters per line. Running text uses about `58ch` (around 75 characters).
- **Content Security Policy** (`<meta http-equiv="Content-Security-Policy">` in `src/_includes/layouts/base.njk`): everything loads from the site itself, except the contact form's calls to `script.google.com` and `script.googleusercontent.com`. The one inline script (the saved light/dark theme) is allowed by its SHA-256 hash, which the build calculates with the `cspHash` filter, so editing that script needs no manual update. Any new inline script, external script, font, image or API must be added to the policy, or browsers will silently block it. `style-src` allows `'unsafe-inline'` while pages use `style=""` attributes. GitHub Pages can't send headers, so `frame-ancestors` (clickjacking protection) isn't available. In `npm start` only, the 404 page reports one violation: the dev server inlines its live-reload script there; the built 404 page doesn't have it.
- **Home page carousel** (`src/assets/js/hero.js`): each product's window comes from its `hero` entry in `products.js`, so a new product needs one too. The first product's window is the one shown without JavaScript, and the one the page opens on. Rotation is every 6 seconds (the `cw-hfill` animation in `site.css`; the script advances when it ends). The windows are stacked in one grid cell; the 30px of bottom padding on each `.cw-slide` (removed below 1180px) is room for the floating note.
- **Product page workflow illustrations** (`cw-viz` in each product page, `viz.js`): four step cards with short real labels (not placeholder bars). One card at a time is highlighted for a quarter of a 9-second cycle (`cwlit`), with the bar under it lit in step (`cwstep`); `viz.js` adds a Pause/Play button to the window bar. The `role="img"` description is on the step cards (`.cw-vrow`), not the whole section, so the button stays reachable. On phones (560px and below) only the four numbered step titles show.
- **Asset versions:** the stylesheet and scripts are linked as `site.css?v=<hash>` through the `versioned` filter in `eleventy.config.js`. GitHub Pages lets browsers keep files for 10 minutes; without the hash, a visitor could get a new page with the old stylesheet right after a deploy (this happened on 8 October with the Drishti agent connectors). Link any new CSS or JS file the same way: `{{ "/assets/js/x.js" | versioned }}`.
- **Contact form:** it only shows "Thank you" when the Apps Script replies `{"ok": true}`. Never switch the request to `no-cors`, or every submission would look successful even when it failed.
