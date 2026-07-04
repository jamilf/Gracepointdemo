# GracePoint Presbyterian Church — Lidcombe

A visitor-first, single-page rebuild of [gracepoint.org.au](https://gracepoint.org.au). The page has one job: move a nervous first-time visitor from *considering* to *planning to come this Sunday*.

## What's here

- **`index.html`** — the entire site. Self-contained: embedded CSS and JS, Google Fonts with system fallbacks, no other dependencies. Open it in any browser.

## Design system (in brief)

| Thing | Choice |
|---|---|
| Palette | Heritage burgundy `#350000` family, warmed; gold split into decorative (`#C9A24B`) and text-safe (`#7A571B`) tones; warm cream background |
| Type | Libre Caslon Text (display) + Source Sans 3 (body), system fallbacks |
| Signature motif | A church-window **arch** — photo frames, timeline markers, heading devices, logo |
| Motion | Hero entrance choreography, one scroll-reveal pattern, and a self-drawing gold timeline in "Your First Sunday". All motion honours `prefers-reduced-motion`; the page is fully usable with JavaScript disabled |
| Accessibility | WCAG 2.1 AA: skip link, landmarks, logical headings, visible focus states, ≥44px targets, ≥4.5:1 text contrast, native `<details>` FAQ |

## How to edit

Work through `index.html` top to bottom. Every section has a banner comment, and everything the church still needs to supply is marked **`TODO CONTENT:`**.

## Content the church still needs to supply

### Photography (real people, real building — never stock)
- [ ] Congregation wide shot during singing (from the back) — **hero**
- [ ] Building exterior with signage + the street approach from Lidcombe Station — **times & location**
- [ ] Morning tea candids, GraceKids in action (with consent), welcome team at the door — for future pages

### Facts to confirm
- [ ] Phone number (one format everywhere: `(02) XXXX XXXX`) and contact email
- [ ] GraceKids age groups, check-in/out process, Working With Children Checks and PCNSW *Breaking the Silence* accreditation status
- [ ] Walking directions from Lidcombe Station (street by street) and parking details
- [ ] Wheelchair access, accessible toilets, hearing loop status
- [ ] Languages spoken / translation available
- [ ] Google Maps embed for 38 James St

### Written content
- [ ] Three latest talks (series, title, speaker, date, mp3 URLs for inline play)
- [ ] Community groups: day, suburb, format, named contact per group
- [ ] One member quote for the Community section (2–3 more for future pages)
- [ ] ~150 plain-English words of beliefs for the About page

### Functional
- [ ] Wire the Connect form to the existing Fluro endpoint (keep it on-domain and branded)
- [ ] Confirm footer URLs (`/talks`, `/about`, `/give`) against the final site map
- [ ] Active social accounts only — delete dormant ones
