# Portfolio Site: Iteration Roadmap

Handover document for iterating on `index.html` (kmorrison.dev). Written to be handed to a model (e.g. Opus) or a developer with no prior context.

---

## Context (read first)

- **What it is:** a single-page, single-file HTML portfolio for Katie Morrison, built as a conference handout. Mobile-first, warm and editorial. Fraunces (serif) + Karla (sans), cream background `#FAF5EE`, terracotta accent `#B4552D`, deep green `#3E5C4B` for the contact section, footer and tags.
- **Hard rules (never break these):**
  - Never name the employer. Refer only to "a not-for-profit domestic violence service". The domain `humanandco.org.au` must never appear anywhere, including metadata, alt text and analytics config.
  - Describe capability, never a job title.
  - Australian English spelling in all copy. No em dashes anywhere in copy.
  - Copy stays in Katie's voice: warm, plain, confident, no corporate tone. "Stewardship, not admin."
  - Single primary CTA: Connect on LinkedIn (`https://www.linkedin.com/in/katherine-a-morrison/`).
- **Keep it a single self-contained HTML file** until Phase 5 says otherwise.

---

## Phase 1: Content completion (blocked on Katie, do first when supplied)

Everything here needs input from Katie. Slot content in without changing structure.

1. **Photo.** DONE: hero photo in place as `katie.webp` (800x800 square) with `katie.jpg` fallback, EXIF stripped, `fetchpriority="high"`, alt text with no employer reference. Source file is `assets/source/BINADW KM 7.jpg` (5371x3581) if recrops are ever needed.
2. **Personal projects.** DONE: six real `.fun-card` entries (Idea Collider, Memory Line, HOULP!, Gym Coach, Blob Runner, pixel sprite lab), dashed borders removed. Each links to a live, playable single-file version in its own repo subfolder: `collider/`, `memory-line/`, `houlp/`, `gym-coach/`, `blob-runner/`, `drawing-playground/`. All were checked for employer identifiers and personal data before publishing; the Memory Line page is a demo with invented stories because the real line is private to the family.
3. **Case study.** Replace the drafted Claude + Obsidian article in the `<details class="post">` body with Katie's own write-up. Check it for identifying details before publishing.
4. **Work card accuracy review.** Katie raised that the selected-work cards overstated her contribution on work where she was a contributor rather than the owner. Pass done 31 Jul 2026:
   - Card 02 changed from digital business cards to digital staff ID cards, with credit split honestly (her proposal, external agency refined the design, her rollout). The old closing line "This site works the same way: scan, read, connect" was dropped with it, since the QR tie-in no longer applies.
   - Old card 03 (Starlink, 930 km from Sydney) **removed**: the research was done but the organisation did not proceed, so it was not a delivered outcome. Replaced in slot 03 by the contractor spend tracker.
   - About section: the "satellite internet for a property 900 kilometres from Sydney" example was swapped for the crisis accommodation booking automation, for the same reason.
   - Card 01 reviewed by Katie and confirmed accurate. No change.
   - Card 04 rewritten. It previously claimed she led the network upgrade and owned it "end to end" including quotes and vendor negotiation. In fact her manager set the project up and handles commercials; Katie is deputy, covering the on-site audit, staff coordination, day to day vendor contact and the incumbent IT provider handover. Tag changed from "Project lead" to "Coordination".
   - **Accuracy review now complete** for all four cards. Re-check any card whose underlying project changes.
5. **Card 03 interactive demo.** DONE 31 Jul 2026: an inline two-window demo sits inside work card 03 (`.card--demo`, markup id `sd`). A folder window holds four invoice files; the tracker window has a dropzone, two stat tiles, three site bars, a running table and a July overspend flag. Mouse users drag a file onto the dropzone; touch and keyboard users activate the button and the file animates across on its own. Adds roughly 6 KB to `index.html`, no dependencies.
   - **All data is invented.** No contractor name, no real site names, no real amounts, no employer branding. Site labels are Site A, B and C. The demo is labelled in the copy as a demonstration so it is not read as live data. Keep it that way if the demo is ever extended.
   - The demo is rendered in the portfolio palette, not the employer's brand colours. Those colours are themselves an identifier, so do not import them.
   - Behaviour was verified headlessly with jsdom: totals, per-site bars, folder count, the flag threshold, repeat-activation guarding and reset all behave. Not yet verified visually in a browser.
6. **Email decision.** Currently omitted deliberately (her work domain identifies the employer). If she supplies a personal or custom-domain address, add it to the contact section as a secondary action, styled like `.btn-ghost` in cream. Consider an obfuscation approach (JS-assembled mailto) to limit scraping.

**Acceptance:** no bracketed `[Katie to supply]` text remains anywhere on the page.

## Phase 2: Accessibility and robustness

1. **Reduced motion.** Wrap the marquee animation in `@media (prefers-reduced-motion: no-preference)`. With reduced motion, show the words as a static wrapped line.
2. **Focus states.** Add visible `:focus-visible` styles to all links, buttons and the `<details>` summary (terracotta outline works with the palette).
3. **Contrast audit.** Verify all text/background pairs at WCAG AA. Known risks: `--ink-soft #5C534A` on `--cream-deep #F3EADF` (check), footer text `#A9BEAF` on green `#3E5C4B` (likely fails for small text; lighten toward `#C9D8CD` if so).
4. **Semantics.** Confirm one `<h1>`, logical heading order, `<main>` landmark around sections, `aria-label` on the nav, and that the marquee stays `aria-hidden="true"`.
5. **Details animation.** The case study `<details>` snaps open. Add a gentle height/opacity transition (respecting reduced motion).

**Acceptance:** passes Lighthouse accessibility ≥ 95 and keyboard-only navigation works end to end.

## Phase 3: Conference readiness (do before the conference)

1. **Metadata for sharing.** DONE: canonical, Open Graph (including `og:image` at 1200x630), Twitter `summary_large_image` card, JSON-LD `Person` schema and an inline SVG "KM" favicon, all pointing at `https://kmorrison.dev/`.
2. **Hosting.** DONE: this GitHub repository is linked to Netlify and publishes to `kmorrison.dev` on every push to `main`. Rollback via Netlify's Deploys tab (publish an older deploy). Note: `.dev` is HSTS-preloaded, so HTTPS is mandatory (Netlify handles this).
3. **QR code.** DONE: generated for `https://kmorrison.dev/` in two colourways (ink-on-cream and green-on-cream) in `assets/`, each as SVG and high-res PNG, decode-verified. An inverted (cream-on-green) version was tested and failed to decode; keep QR codes dark-on-light. Remaining: test scan distance from a printed A6 before the conference.
4. **Performance pass.** Target Lighthouse performance ≥ 95 on mobile: `font-display: swap` is already set via Google Fonts; consider self-hosting the two fonts as woff2 subsets to remove the third-party request; total page weight should stay under ~500 KB.
5. **Analytics (optional, privacy-first).** If Katie wants to know whether conference scans convert, add a lightweight privacy-respecting counter (e.g. Plausible or GoatCounter). No cookies, no consent banner needed.

**Acceptance:** live URL + QR code scan to a page that loads in under 2 seconds on throttled 4G.

## Phase 4: Polish and personality (nice-to-haves)

1. **Scroll reveal.** Subtle fade-up on cards and section headings via `IntersectionObserver`, disabled under reduced motion.
2. **Marquee hover pause.** Pause the animation on hover/focus so the words are readable on desktop.
3. **Card interest.** Consider a small terracotta arc or textured accent (Cedar-template style) behind the hero or between sections; keep it restrained.
4. **"Open to" line.** Add a one-liner near contact: what Katie is interested in or open to (needs her words).
5. **Skills strip.** Optional one-line capability list if the page feels like it needs it; skip if it reads as padding.

## Phase 5: Growth (after the conference)

1. **Writing as a collection.** When there are 3+ pieces, move writing off the single scroll: either (a) generate lightweight static article pages from markdown with an index at `/writing/`, or (b) migrate to Squarespace Fluid (Cedar-style Journal module) as originally envisaged. Decide based on how much Katie wants to own the stack vs. edit through a UI.
2. **Squarespace copy deck.** If migrating, produce a section-by-section copy deck mapping this page onto a Fluid template, preserving the hard rules above.
3. **RSS / syndication.** If writing stays self-hosted, add an RSS feed so LinkedIn/Substack pieces can cross-link.
4. **Case-study pages.** If projects deepen, promote cards 01 and 02 to their own case-study pages linked from the cards.

## Gym coach (`gym-coach/`)

A separate phone-first workout tracker with its own design system (see working notes). Data lives only in the visitor's browser (`localStorage` key `gymWorkouts`, theme under `gymTheme`). Stays a single HTML file with no database.

**Data model:** each session is `{ uid, id, name, date, note, sets: [{ weight, reps }] }`. `uid` is a permanent id added on load to any session without one, so edit and delete track sessions by id, never by list position. Backups are a plain JSON array of sessions.

**Done 2 Dec 2026 (fixes from first-visitor test):**
1. History no longer clipped. Open cards have no height cap; each card shows the 5 most recent sessions with a "Show all N sessions" button.
2. Edits work on a draft copy (`editDraft`). The saved session only changes on Update. Cancel, closing the card or editing another session discards the draft.
3. Notes are remembered as you type (`formNotes`), so adding a set or opening another card no longer wipes them.
4. Edit and delete use `uid`. Deleting other sessions mid-edit no longer loses the edit; deleting the session being edited warns first.
5. Restore checks the file before replacing anything: old one-set backups are converted, non-backup files are rejected with "Nothing was changed", and the confirm shows the session count and date range.

**Known issues still open (from the same test):**
- "Today" means the last 24 hours, not the calendar day (orange square and Pebble).
- A set with weight but no reps is dropped without warning.
- Notes and weights are inserted as HTML, so `<` or `"` can break the display.
- Exercise headers are not keyboard focusable; Tab lands in fields inside closed cards.
- Pebble reads the last entry in the list rather than the newest date.
- Backup file name uses the UTC date (wrong before 11am in Sydney).
- Every tap replays the fade-in animation on all 18 cards.
- Confusing: plank needs reps despite "enter seconds as weight"; streak squares unexplained; no "kg" shown; first theme tap does nothing on a dark-mode phone; pinch zoom disabled; weight field opens the letter keyboard.

**Feature wishlist (Katie's picks):** rest timer, add/hide/reorder exercises, progress chart, today summary, export to spreadsheet (CSV). Katie only uses kg, so no kg/lb setting.

---

## Working notes for the implementing model

- The file is deliberately dependency-free: no frameworks, no build step. Keep it that way through Phase 4.
- Katie's browser did not apply CSS `aspect-ratio` on the hero image (the height attribute rendered literally, producing a stretched crop). Avoid `aspect-ratio` on replaced elements; crop images to their intended ratio at the file level instead and use `height:auto`.
- A truncated copy of `index.html` once shipped to production (file cut mid-body, losing the contact section and footer). After any copy, sync or deploy, verify the file ends with `</html>` before calling it done.
- Test at 360px, 768px and 1200px widths; the audience scans this on phones on conference wifi.
- After every iteration, re-run the three checks: no em dashes in copy, no US spellings in copy (CSS keywords excepted), no employer identifiers anywhere.
- When in doubt on tone, cut words rather than add them.
- Card 03 (contractor spend tracker) deliberately names neither the contractor nor the sites. The site labels on those invoices are employer identifiers, so keep them out if the card is ever expanded into a case study.
- A transformed ancestor becomes the containing block for `position:fixed` descendants. The card hover lift (`.card:hover{transform:translateY(-3px)}`) would therefore trap the dragged file inside card 03, so the lift is switched off on that one card via `.card--demo:hover{transform:none;}`. Do not remove that rule, and watch for the same trap if a transform is ever added to `section`, `.wrap` or `.cards`.
- Do not gate a feature on `window.matchMedia` existing. An early version of the demo bailed out entirely when it was absent, which silently disabled the whole thing. Feature queries now go through a small `mq()` helper that returns false rather than throwing.
- Both files in this repo use CRLF line endings, and the footer separator is a literal middot rather than `&middot;`. Match the existing bytes when doing find-and-replace or edits will miss.
- `gym-coach/` is a phone-first app with its own design system (dark by default, Inter Tight, orange `#FF5F1F`), separate from the portfolio palette. Desktop is handled by a `min-width: 768px` media query that centres everything in a 680px column, plus hover styles inside `@media (hover: hover)`. Anything under 768px is the original mobile layout, so leave the base styles alone when adjusting desktop.
- Pull in GitHub Desktop before editing anything. The local copy of `gym-coach/index.html` was once two commits behind the live site (missing the October theme toggle update); editing the stale copy and pushing would have overwritten that work.
