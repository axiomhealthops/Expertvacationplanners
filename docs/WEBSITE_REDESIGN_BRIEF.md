# Expert Vacation Planners — Website Redesign Brief & Lovable Prompt Pack

**Prepared:** 2026-08-30 · **Target:** Lovable project `fa851708-f139-4664-8356-3837bca789aa`
**Single goal:** increase qualified inbound leads (Fora intake submissions + booked consult calls).
**Authority for brand/voice:** `evp-platform/EVP_SYSTEM.md` §2 (Brand Kit v1.0).

---

## 0. Scope of what I could and could not inspect

| Source | Status |
|---|---|
| Live site HTML (`expertvacationplanners.com`) | **Blocked** by this environment's network egress policy — not crawled |
| Lovable preview (`*.lovableproject.com`) | **Blocked** — not crawled |
| Search-index metadata (title tags, indexed URL set) | **Verified** |
| EVP Brand Kit, verticals, proof trips, logo assets | **Verified** from repo |

Findings below are split into **Verified** (evidence cited) and **Assessment** (professional judgment about
structure, which you should sanity-check against the live pages). Nothing here invents page copy I did not see.

---

## 1. Audit

### 1.1 VERIFIED findings

**F1 — The site's title tag is a brand violation and a positioning error.**
Indexed title: `Expert Vacation Planners - AI-Powered Travel Planning`.
Indexed description: an *"AI-driven travel planning platform for personalized itineraries, seamless
reservations…"*

This breaks four banned words from your own brand kit in one sentence — **AI-powered, platform, seamless,
curated-adjacent** — and contradicts `EVP_SYSTEM.md` §0 verbatim: *"EVP is a boutique travel advisory
(**not an 'AI platform'**, not a booking site)."*

Commercially it is worse than a style problem. "AI travel planning" is a **free** category — ChatGPT, Google,
Expedia, Layla, Wonderplan. The moment you claim that lane, a visitor's next question is *"why would I pay a
fee for this?"* and the answer is: they wouldn't. You sell the one thing AI cannot sell: **a named human who
is accountable when the bus doesn't show up.** The homepage currently argues against your own fee.

**F2 — Duplicate metadata across pages.**
`/` and `/destinations` return the *same* title and description in the index. Every page fighting for the same
generic string is a self-inflicted SEO penalty and kills click-through from search results.

**F3 — The indexed footprint is essentially two pages.**
Only `/` and `/destinations` surface. There is no indexed page for sports/team travel, corporate/group travel,
about, or contact. **Sports team travel is your single most differentiated, least competitive, highest-ticket
service and it is invisible to search.** A club director googling "soccer tournament travel agency Orlando"
cannot find you.

**F4 — There is no lead-capture endpoint on the site.**
The Fora intake link (`secure.foratravel.com/intake/expert-vacation-planners/oFAUESMraq`) exists but lives
outside the site. Every visitor who is ready to act has nowhere on-site to convert.

**F5 — `/destinations` is titled "Where Can We Take You? | Expert Travel Destinations".**
This is inspiration-catalog content. See §1.3 — it is the wrong page for a fee-based advisory.

### 1.2 What is GOOD (keep / build on)

- **The domain and the name.** `expertvacationplanners.com` is exact-match, memorable, and the word *Expert*
  is doing free work for the human-advisor positioning.
- **The brand kit is genuinely excellent** — and it is already written down. Meridian Navy / Deep Water /
  Brass, Cormorant Garamond uppercase display, IBM Plex Sans/Mono, **zero rounded corners**. This reads
  institutional and expensive, which is exactly right for a fee-charging advisory. Most competitors look like
  a Canva template. You have a real identity; the site is not using it.
- **A real positioning line already exists:** *"Travel planned by someone who is accountable for how the trip
  actually goes."* That is the headline. It is already better than anything on the site.
- **A defensible sports wedge:** UPSL founding member, former club owner, Orlando City SC, collegiate playing
  career. *"Team travel run by someone who has been on the bus."* No competitor can copy that.
- **Real, nameable proof:** Hilton Head Retired General Officers Reunion (37 travelers, Sep 2026);
  Tampa Bay Super Cup / Stars Academy (4 teams, 47 players, ~160 people).
- **Fora backing** = advisor rates, hotel amenities, and supplier leverage. Currently unmentioned; it is a
  trust asset.
- **Keeping the site on Lovable is the right call** for now. Do not rebuild in Next.js to fix this. Every
  problem below is a content, structure, and conversion problem — not a framework problem.

### 1.3 What is BAD

| # | Problem | Why it costs you leads |
|---|---|---|
| B1 | "AI-Powered / platform / seamless" positioning | Commoditizes you into a free category and undercuts the fee |
| B2 | No visible pricing or fee explanation | Fee-based advisory with a hidden fee = the #1 reason group buyers bounce |
| B3 | No named human above the fold | You are selling Liam. Anonymous agency sites convert far worse in high-trust categories |
| B4 | No segmentation | Sports club directors, corporate planners, and private families have *nothing* in common. One generic funnel serves none of them |
| B5 | Generic stock imagery (assumed) | Every travel site has the same infinity-pool photo. It signals "we have no real trips" |
| B6 | Duplicate/absent per-page meta | Kills organic discovery and social sharing |
| B7 | Client-side-rendered SPA with no per-page meta | Lovable/Vite default — thin indexable content, broken link previews |
| B8 | No phone/text CTA | Group and team travel buyers call. Burying the number is lost revenue |
| B9 | No proof of process | "How do I know you won't drop the ball on 160 people?" is unanswered |
| B10 | Rounded corners / default shadcn look (assumed) | Directly violates `--radius: 0`; reads as software, not advisory |

### 1.4 What is MISSING (highest revenue impact first)

1. **A `/start` conversion page containing the Fora intake form.** Nothing matters more.
2. **A `/sports` page.** Your wedge. Should be the second-most-trafficked page on the site.
3. **A `/groups` page** for reunions, corporate offsites, milestone trips.
4. **A fee-transparency page** — "What planning costs and what it buys."
5. **An `/about` page for Liam** with the accountability story and the sports credentials.
6. **Named case studies** with real numbers (Hilton Head 37 · Super Cup 160).
7. **Testimonials.** Even three. In a trust category, zero social proof is a hard stop for many buyers.
8. **A phone/text CTA in the header and a sticky mobile CTA bar.**
9. **A consult-booking option** for people who will not fill a long form yet.
10. **Local SEO:** Orlando, FL — LocalBusiness/TravelAgency JSON-LD, NAP consistency, Google Business Profile.
11. **Analytics and conversion tracking.** You cannot improve what you do not measure.
12. **`robots.txt` + `sitemap.xml` + per-page OG tags.**

### 1.5 What NEEDS TO GO

- Every instance of **AI-powered, platform, seamless, curated, bespoke, unforgettable, magical, dream
  vacation, hassle-free, world-class, elevate, "journey"** (as metaphor), *"let us take care of everything"*,
  *"sit back and relax"*. These are `EVP_SYSTEM.md` §2 banned words. Global find-and-destroy.
- **The `/destinations` page in its current form.** A catalog of places you can send people is what a
  *booking site* offers. It invites the response "I'll just book it myself." Replace with **"Where we've
  planned"** — actual trips, real numbers, what went right, what you handled. Same URL, keep the SEO equity.
- **Any generic stock hero video/photo carousel.** Slow, and it says nothing.
- **Rounded corners, drop shadows, gradient buttons, emoji icons.** Off-brand.
- **Any multi-step native form that duplicates the Fora intake.** One form. Double entry kills conversion.

---

## 2. The conversion architecture

Three buyers, three anxieties, three doors — one destination.

```
                     ┌──────────────────────────────────┐
   Search / referral │  /  Home — accountability promise │
   / social          │     Three doors + proof + fee     │
                     └───────┬──────────┬──────────┬─────┘
                             │          │          │
                        /sports     /groups    /private
                     club directors  planners   families
                             │          │          │
                             └──────────┼──────────┘
                                        ▼
                        ┌───────────────────────────────┐
                        │ /start — Fora intake embedded │  ← PRIMARY
                        └───────────────────────────────┘
                   Secondary: book a 15-min call · Tertiary: call/text Liam
```

**Three CTA tiers, always visible, never competing:**

| Tier | Action | For whom |
|---|---|---|
| Primary | **Start your trip plan** → `/start` (Fora intake) | Ready to give details |
| Secondary | **Book a 15-minute call** → scheduler | Interested, not ready to fill a form |
| Tertiary | **Call or text Liam — (407) 401-0754** | Group/team buyers, who overwhelmingly call |

Do not add a fourth. Do not put a newsletter signup above the fold.

### 2.1 Embedding the Fora intake link — implementation and caveats

Link: `https://secure.foratravel.com/intake/expert-vacation-planners/oFAUESMraq`

**Recommended: a dedicated `/start` page with a full-height iframe plus a hard fallback.**

Why a page and not a modal: a real URL can be linked from email, texted to a prospect, used as an ad landing
page, and tracked as a pageview conversion. A modal can do none of that.

**You must test one thing before shipping.** Many secure form hosts send
`X-Frame-Options: DENY` or `Content-Security-Policy: frame-ancestors 'none'`, which makes the iframe render
blank. I could not test this from here (egress blocked). Test it yourself in 30 seconds:

1. Open the Lovable preview of `/start` in Chrome.
2. Right-click → Inspect → Console tab.
3. If you see `Refused to display … in a frame because it set 'X-Frame-Options'`, framing is blocked.

**If framing is blocked**, do not fight it. Change `/start` into a strong pre-frame page — headline, the
three things you will ask for, how fast Liam replies — with a single large button that opens the Fora intake
in a new tab. This converts nearly as well, because the click is already a committed action.

**Tracking limitation, stated plainly:** the iframe is cross-origin, so you **cannot** detect submission from
your own site. Track the *intent* instead — a click on any "Start your trip plan" button, and the `/start`
pageview — and reconcile against actual leads arriving in Fora. Append UTMs to the link
(`?utm_source=website&utm_medium=cta&utm_campaign=sports`) so that if Fora surfaces referral data you can
attribute by vertical; harmless if it does not.

**Also add:** a `<link rel="preconnect" href="https://secure.foratravel.com">` in `index.html` so the iframe
starts loading sooner.

---

## 3. The Lovable prompt pack

**How to use these.** Paste **one prompt at a time**, in order. Wait for the build, look at the preview,
then move on. Lovable degrades badly when given five instructions at once. Prompts 1 and 2 are foundational —
do not skip or reorder them. After every prompt, if Lovable adds rounded corners or a banned word, reply with
the single line: *"Remove all border-radius and replace any banned-word copy per the brand rules."*

---

### PROMPT 1 — Design system foundation

> This is a boutique travel advisory website, not a software product. Rebuild the design system to this exact
> brand kit and apply it globally. Do not change page content yet — this prompt is styling only.
>
> **Color tokens (CSS variables in index.css, and map them into the Tailwind theme):**
> `--navy: #0D2D49` (primary — headlines, body text, ~60% of every layout)
> `--deep: #071A2C` (anchor — full-bleed dark panels, footers)
> `--horizon: #2E5F86` (secondary — links, active states; never place on navy)
> `--brass: #B08D57` (accent — hairline rules and small ticks only, under 2% of any surface, never a large fill, never body text)
> `--slate: #44586B` (secondary copy, captions, labels)
> `--mist: #E8EDF2` (section bands, table stripes, card fills, input backgrounds)
> `--paper: #FBFCFD` (default page background)
> `--white: #FFFFFF` (cards that lift off paper)
>
> **Typography — load from Google Fonts:**
> Display: **Cormorant Garamond 600**, ALWAYS UPPERCASE, letter-spacing +0.05em, minimum 20px. Use for h1, h2, h3, section titles, and the wordmark. Never for body text.
> Body: **IBM Plex Sans** 300/400/500/600. All running text and UI. Minimum 16px.
> Data: **IBM Plex Mono** 400/500. ALL numbers, dates, prices, phone numbers, and small uppercase eyebrow labels (letter-spacing +0.14em, 10–11px, in `--slate`).
>
> **Non-negotiable rules:**
> 1. `--radius: 0`. Set border-radius to 0 on every element site-wide — buttons, cards, inputs, images, badges. No exceptions. The identity is engraved; rounded corners read as software.
> 2. No drop shadows, no gradients, no glassmorphism, no blur effects. Separation comes from 1px hairline borders in `rgba(13,45,73,0.14)` and from background tint changes.
> 3. Buttons are rectangular: solid `--navy` background, white text, 1px navy border, IBM Plex Sans 600, 13–15px. Secondary button is white background with navy text and a navy border. No hover animation beyond a background shift to `--deep`.
> 4. Section dividers are 1px `--brass` hairlines, never thick bars.
> 5. Page background is `--paper`, not pure white.
>
> Set the browser theme-color meta tag to `#0D2D49`.

---

### PROMPT 2 — Global copy rules (paste immediately after Prompt 1)

> Apply these writing rules to every page you generate from now on, and rewrite any existing copy that breaks them.
>
> **Banned words and phrases — never use these anywhere on the site, in any form:**
> AI-powered, AI-driven, platform, seamless, curated, bespoke, unforgettable, magical, dream vacation,
> hassle-free, world-class, elevate, "journey" used as a metaphor, "let us take care of everything",
> "sit back and relax", "your adventure awaits", "memories that last a lifetime".
>
> **Voice rules:**
> - Be specific or say nothing. Replace every adjective with a number, a name, or a concrete detail.
> - Name the person responsible. The advisor is **Liam**. Use his name, not "our team" or "we".
> - Name the failure and the plan. Say what happens when something goes wrong, not that nothing will.
> - Never make a superlative claim without evidence.
> - Short sentences. No exclamation marks. No emoji anywhere on the site.
>
> The business is **Expert Vacation Planners**, a boutique travel advisory in Orlando, Florida. It is **not**
> an AI product, not a booking engine, and not a software platform. It sells human planning and human
> accountability for complex trips, and it charges a planning fee for that work.

---

### PROMPT 3 — Header and footer

> Rebuild the site header and footer.
>
> **Header** (sticky, `--paper` background, 1px bottom border, 72px tall):
> - Left: the EVP stacked globe logo, then the wordmark "EXPERT VACATION PLANNERS" in Cormorant Garamond 600 uppercase, tracked.
> - Center-right nav, IBM Plex Sans 500, 14px, uppercase, tracked: Sports · Groups & Corporate · Private · How It Works · About
> - Right: the phone number `(407) 401-0754` as a `tel:` link in IBM Plex Mono, then a solid navy button labeled **Start Your Trip Plan** linking to `/start`.
> - On mobile: logo + a hamburger; the phone number stays visible as an icon-plus-number `tel:` link — it must never be hidden behind the menu.
>
> **Sticky mobile CTA bar** (mobile only, fixed to the bottom of the viewport, full width, `--deep` background,
> two equal halves separated by a 1px brass rule): left half **Call or Text** (`tel:+14074010754`), right half
> **Start Your Trip Plan** (`/start`). Always visible on every page.
>
> **Footer** (full-bleed `--deep` background, white text, 2px brass top border):
> - Column 1: reversed white globe logo, wordmark, and the line "Boutique travel advisory. Orlando, Florida."
> - Column 2: Services — Sports & Team Travel, Groups & Corporate, Private Travel, How It Works
> - Column 3: Contact — Liam · (407) 401-0754 · admin@expertvacationplanners.com · Orlando, FL — all in IBM Plex Mono, phone and email as `tel:` and `mailto:` links.
> - Column 4: a single navy-outlined white button, **Start Your Trip Plan** → `/start`.
> - Bottom hairline row: "Expert Vacation Planners · Bookings placed through Fora Travel · © 2026"

---

### PROMPT 4 — Homepage hero

> Replace the homepage hero entirely. Full-bleed `--deep` background with one high-quality photograph at 35%
> opacity behind it — a real destination photo, not a stock infinity pool, not a video, not a carousel.
> Left-aligned content, max-width 900px, generous vertical padding.
>
> - Eyebrow, IBM Plex Mono, uppercase, tracked, brass: `ORLANDO, FLORIDA · SPORTS · CORPORATE · PRIVATE`
> - H1, Cormorant Garamond 600, uppercase, tracked, white, very large:
>   **TRAVEL PLANNED BY SOMEONE WHO IS ACCOUNTABLE FOR HOW THE TRIP ACTUALLY GOES.**
> - Subhead, IBM Plex Sans 300, 20px, white at 85%, max-width 620px:
>   "Liam plans tournament travel for sports clubs, reunions and offsites for groups, and private trips for
>   families who would rather not spend forty hours on it. He books it, he runs the numbers, and he answers
>   the phone while you are on the road."
> - Two buttons side by side: solid white-on-navy **Start Your Trip Plan** → `/start`, and an outlined white
>   **Call or Text — (407) 401-0754** → `tel:+14074010754`.
> - Below the buttons, a single thin brass hairline, then three inline stats in IBM Plex Mono, small, white at 70%,
>   separated by brass vertical rules:
>   `160 TRAVELERS · ONE TOURNAMENT` | `37 GUESTS · FIVE-DAY REUNION` | `ONE POINT OF CONTACT`
>
> No rounded corners. No shadow. No scroll animation on the headline.

---

### PROMPT 5 — The three doors

> Directly under the hero, add a section on `--paper` background titled **WHO THIS IS FOR** (Cormorant
> Garamond uppercase, centered, with a brass hairline beneath it).
>
> Three equal cards in a row (stacked on mobile). Each card: white background, 1px hairline border, zero
> border-radius, generous padding, and a 3px `--navy` top edge that turns `--brass` on hover. No shadow, no lift.
>
> **Card 1 — SPORTS CLUBS** → links to `/sports`
> "Tournament and showcase travel for clubs."
> "Hotel blocks that satisfy stay-to-play, per-player team packages, and one clear invoice per family instead of forty email threads. Run by someone who has been on the bus."
> Link text: `TEAM TRAVEL →`
>
> **Card 2 — GROUPS & CORPORATE** → links to `/groups`
> "Reunions, offsites, and milestone trips."
> "Thirty-seven people to Hilton Head with a welcome reception, a trolley tour, a shrimp boil, and a farewell dinner. One plan, one budget, one person answering questions."
> Link text: `GROUP TRAVEL →`
>
> **Card 3 — PRIVATE TRAVEL** → links to `/private`
> "Families and couples."
> "Advisor rates and hotel amenities you cannot book yourself, plus a real person to call at 11pm when the connecting flight is cancelled."
> Link text: `PRIVATE TRAVEL →`
>
> Each card title is Cormorant Garamond uppercase tracked; the one-line summary is IBM Plex Sans 500 navy;
> the body is IBM Plex Sans 400 in `--slate`; the link is IBM Plex Mono uppercase tracked in `--horizon`.

---

### PROMPT 6 — Proof section

> Add a section on `--mist` background titled **RECENT WORK** with the eyebrow `WHAT THIS LOOKS LIKE IN PRACTICE`.
>
> Two case-study panels side by side (stacked on mobile). Each is a white panel with a 1px hairline border and
> zero border-radius, containing: a small IBM Plex Mono uppercase brass label, a Cormorant Garamond uppercase
> title, a three-row data table in IBM Plex Mono (label in `--slate`, value in `--navy`), and a short paragraph.
>
> **Panel 1 — label `GROUP · HILTON HEAD, SC`**
> Title: **RETIRED GENERAL OFFICERS REUNION**
> Data rows: `TRAVELERS — 37` · `DURATION — 5 DAYS` · `VENDORS COORDINATED — 6`
> Body: "A welcome reception, a trolley tour of Sea Pines, a shrimp boil, a charter bus, and a farewell dinner across five days. Liam held the budget, chased every RSVP, and paid the deposits on schedule. The families received one itinerary and one number to call."
>
> **Panel 2 — label `SPORTS · TAMPA BAY, FL`**
> Title: **TAMPA BAY SUPER CUP**
> Data rows: `TEAMS — 4` · `PLAYERS — 47` · `TOTAL TRAVELERS — 160`
> Body: "Four teams, forty-seven players, and roughly one hundred sixty people including families. Hotel block negotiated against stay-to-play requirements, per-player team package priced separately from family lodging, and each family invoiced once for exactly what they owed."
>
> Below both panels, centered: a single line in IBM Plex Sans and a text link — "Planning something similar? **Start your trip plan →**" pointing at `/start`.
>
> Note for the site owner: confirm these figures are accurate and that you have permission to publish the
> client names before this goes live. If not, replace the names with "A retired officers' reunion group" and
> "A Florida youth soccer club" and keep the numbers.

---

### PROMPT 7 — Fee transparency section

> Add a section on `--paper` background titled **WHAT PLANNING COSTS**, with the eyebrow `NO SURPRISES`.
> This section exists to remove the single biggest objection, so it must be direct and unapologetic.
>
> Left column (60%), IBM Plex Sans:
> "Expert Vacation Planners charges a planning fee. It is quoted in writing before any work begins, and it does not change after you accept it.
>
> The fee is built from the actual shape of the trip — how many people, how many days, and how many vendors have to be coordinated — not from a percentage of what you spend. That means Liam has no reason to steer you toward a more expensive hotel.
>
> Bookings are placed through Fora Travel, which gives you advisor rates and hotel amenities — room upgrades, resort credits, breakfast — that are not available when you book direct. On many trips those amenities offset a meaningful share of the fee.
>
> What the fee does not buy is a document. It buys someone who answers the phone from the first planning call until everyone is home."
>
> Right column (40%), a white panel with a hairline border, headed **THE FEE COVERS** in Cormorant Garamond
> uppercase, then a list with 1px brass hairline separators between items, each in IBM Plex Sans 400:
> Vendor sourcing and negotiation · Budget building and tracking · Deposit and payment scheduling · Rooming lists and rosters · Traveler communication and follow-up · A printed itinerary for every traveler · On-trip problem solving
>
> No pricing table, no tiers, no "starting at". Do not publish specific dollar figures.

---

### PROMPT 8 — The `/start` conversion page (the most important page on the site)

> Create a new page at `/start` titled "Start Your Trip Plan".
>
> **Top band** — `--deep` background, centered, compact (no tall hero, the form must be visible fast):
> - Eyebrow, IBM Plex Mono brass: `STEP ONE OF TWO`
> - H1, Cormorant Garamond uppercase white: **TELL LIAM ABOUT THE TRIP**
> - Subhead, IBM Plex Sans 300, white 85%, max-width 620px: "Five minutes of detail now saves an hour of back-and-forth later. Liam reads every submission himself and replies within one business day."
> - A row of three items in IBM Plex Mono, small, white 70%, separated by brass rules:
>   `NO OBLIGATION` | `NO AUTOMATED REPLY` | `ONE BUSINESS DAY`
>
> **Form band** — `--paper` background. Embed the Fora intake form in a full-width iframe inside a max-width
> 900px container with a 1px hairline border and zero border-radius:
>
> ```jsx
> <iframe
>   src="https://secure.foratravel.com/intake/expert-vacation-planners/oFAUESMraq?utm_source=website&utm_medium=start_page"
>   title="Expert Vacation Planners trip intake form"
>   width="100%"
>   height="1400"
>   loading="lazy"
>   style={{ border: 0, display: 'block' }}
>   allow="clipboard-write"
> />
> ```
>
> Directly beneath the iframe, always visible (not conditional), a fallback line in IBM Plex Sans, centered,
> in `--slate`:
> "Form not loading? **Open the form in a new tab →**" — linking to the same URL with `target="_blank"` and
> `rel="noopener noreferrer"`.
>
> **Bottom band** — `--mist` background, three columns in IBM Plex Sans:
> "Would rather talk first? Call or text Liam at (407) 401-0754." ·
> "Prefer email? admin@expertvacationplanners.com" ·
> "Planning for a club or a company? Say so in the form and Liam will send the group intake instead."
>
> Also add `<link rel="preconnect" href="https://secure.foratravel.com" />` to index.html.
>
> Finally, make every button labeled "Start Your Trip Plan" anywhere on the site link to `/start`.

---

### PROMPT 9 — `/sports` page

> Create a new page at `/sports`. This is the most important vertical page on the site. Audience: club
> directors, directors of coaching, and team managers who have to move 40–200 people to a tournament.
>
> **Hero** — `--deep` background, real photo of a youth soccer sideline at 30% opacity.
> Eyebrow (brass mono): `EVP | SPORTS`
> H1: **TEAM TRAVEL RUN BY SOMEONE WHO HAS BEEN ON THE BUS.**
> Subhead: "Liam is a UPSL founding member, a former club owner, and played collegiately before working with Orlando City SC. He has organized the trip, paid the deposit, and chased the rooming list. He knows what breaks."
> Buttons: **Start Your Trip Plan** → `/start` · **Call or Text — (407) 401-0754**
>
> **Section: WHAT CLUBS ACTUALLY NEED** — `--paper`, six items in a 3×2 grid. Each: IBM Plex Mono brass
> number (01–06), Cormorant Garamond uppercase title, IBM Plex Sans body in `--slate`. No icons.
> 01 HOTEL BLOCKS THAT PASS — "Blocks negotiated against the event's stay-to-play requirements, at properties close enough that you are not spending the tournament in traffic."
> 02 ONE INVOICE PER FAMILY — "The team package is priced separately from lodging and from per-person extras. Every family sees exactly what they owe and why."
> 03 ROOMING LISTS THAT SURVIVE — "Rosters change up to the day of departure. Liam handles the changes with the hotel so the team manager does not have to."
> 04 DEPOSITS ON A SCHEDULE — "Deposit deadlines tracked and chased. Nobody loses the block because one family missed an email."
> 05 COACHES AND STAFF HANDLED — "Staff rooms, arrival timing, and meals planned around the actual match schedule, not the other way around."
> 06 SOMEONE TO CALL DURING THE EVENT — "When a hotel loses a reservation on a Saturday morning, you call Liam, not a support queue."
>
> **Section: HOW A TEAM TRIP GETS BUILT** — `--mist`, five numbered steps in a horizontal row with brass
> hairline connectors: 01 Event and dates confirmed → 02 Hotel block sourced and held → 03 Package priced per player → 04 Families book and pay → 05 Rosters, rooming lists, and itineraries issued.
>
> **Proof panel** — reuse the Tampa Bay Super Cup case study from the homepage.
>
> **Credibility band** — `--deep` background, centered, a single line in Cormorant Garamond uppercase white:
> **"TEAM TRAVEL RUN BY SOMEONE WHO HAS BEEN ON THE BUS."** and beneath it in IBM Plex Mono at 70%:
> `UPSL FOUNDING MEMBER · FORMER CLUB OWNER · ORLANDO CITY SC · COLLEGIATE PLAYER`
>
> **Closing CTA band** — `--paper`: "Have a tournament on the calendar? Send Liam the event and the dates."
> with a **Start Your Trip Plan** button and the phone number.
>
> SEO: page title `Sports Team Travel & Tournament Planning | Expert Vacation Planners`, meta description
> "Tournament and showcase travel for sports clubs — hotel blocks, stay-to-play compliance, per-player packages, and one invoice per family. Orlando-based, run by Liam at Expert Vacation Planners."

---

### PROMPT 10 — `/groups` page

> Create a new page at `/groups` for reunions, corporate offsites, and milestone group trips.
>
> Hero on `--deep`. Eyebrow `EVP | GROUPS & CORPORATE`.
> H1: **THIRTY-SEVEN PEOPLE, FIVE DAYS, ONE PERSON RESPONSIBLE.**
> Subhead: "Reunions, company offsites, and milestone trips where the hard part is not the destination — it is the six vendors, the deposit schedule, and the twenty people who have not replied yet."
> Buttons: **Start Your Trip Plan** → `/start` · **Call or Text — (407) 401-0754**
>
> **Section: WHERE GROUP TRIPS GO WRONG** — `--paper`, four items, each a plain-language problem in
> Cormorant Garamond uppercase with the fix beneath it in IBM Plex Sans:
> THE BUDGET DRIFTS → "Every vendor line is tracked against the plan, with deposits paid and logged on schedule."
> NOBODY REPLIES → "Liam chases the RSVPs and the payments so the organizer is not the bad guy."
> SIX VENDORS, SIX CONTRACTS → "Venues, catering, transport, and tours are sourced, negotiated, and held in one place."
> THE ORGANIZER NEVER ENJOYS IT → "On the trip itself, the questions come to Liam."
>
> **Section: WHAT LIAM HANDLES** — `--mist`, a two-column list with brass hairlines:
> Venue and catering sourcing · Charter transport · Group hotel blocks · Welcome receptions and farewell dinners · Tours and activities · Budget and deposit tracking · RSVP and roster management · Printed itineraries for every traveler
>
> **Proof panel** — reuse the Hilton Head reunion case study.
>
> Closing CTA band identical in structure to `/sports`.
>
> SEO: title `Group & Corporate Travel Planning | Expert Vacation Planners`, meta description
> "Reunions, corporate offsites, and milestone group trips planned end to end from Orlando — vendors, budget, deposits, rosters, and itineraries handled by one accountable advisor."

---

### PROMPT 11 — `/private` page

> Create a new page at `/private` for families and couples.
>
> Hero on `--deep`. Eyebrow `EVP | PRIVATE`.
> H1: **YOU COULD PLAN IT YOURSELF. THIS IS WHAT YOU GET INSTEAD.**
> Subhead: "Liam books through Fora Travel, which means advisor rates and hotel amenities you cannot get on your own — and a real person to call when something goes wrong at the airport."
> Buttons as on the other vertical pages.
>
> **Section: THE DIFFERENCE** — a two-column comparison table, hairline borders, zero radius, IBM Plex Sans.
> Left column header `BOOKING IT YOURSELF`, right column header `BOOKING THROUGH LIAM`. Rows:
> "Public rate" / "Advisor rate, plus amenities — upgrades, resort credit, breakfast where available"
> "A confirmation email" / "A written itinerary with every reservation in one place"
> "A support queue at 11pm" / "A phone number that Liam answers"
> "Hours of tab-switching" / "One conversation, then a plan to review"
> "You absorb the problem" / "Liam fixes it before you have to"
>
> **Section: HOW IT WORKS** — three steps: 01 Tell Liam about the trip → 02 Review the plan and the fee →
> 03 Approve and travel.
>
> Closing CTA band.
>
> SEO: title `Private & Family Travel Planning | Expert Vacation Planners`, meta description
> "Private and family travel planned by a named advisor in Orlando. Advisor rates and hotel amenities through Fora Travel, plus one person to call when plans change."

---

### PROMPT 12 — `/how-it-works` and `/about`

> Create two pages.
>
> **`/how-it-works`** — hero on `--deep`, H1 **HOW PLANNING ACTUALLY WORKS**, then five numbered stages down
> the page, each a full-width row with the mono number on the left and the content on the right, separated by
> brass hairlines:
> 01 THE INTAKE — "You fill out the trip form. It takes about five minutes and covers dates, travelers, budget range, and what matters most to you."
> 02 THE CALL — "Liam calls within one business day. This is where the trip gets real: what is fixed, what is flexible, and what it is going to cost."
> 03 THE PLAN AND THE FEE — "You receive a written plan with vendors, dates, and a fixed planning fee. Nothing is booked and nothing is owed until you approve it."
> 04 BOOKING AND PAYMENTS — "Liam places the bookings through Fora Travel, tracks every deposit deadline, and keeps the budget current."
> 05 THE TRIP — "Every traveler gets an itinerary. During the trip, questions come to Liam. Not to you, and not to a call center."
> Then reuse the fee-transparency section from the homepage. Close with a CTA band.
>
> **`/about`** — hero on `--deep` with a real photograph of Liam, not an illustration and not a stock portrait.
> H1: **LIAM.**
> Body in IBM Plex Sans, first person, short paragraphs — covering: collegiate playing career, work with
> Orlando City SC, founding member of the UPSL, former club owner, and why running a club taught him what
> group travel actually costs people in time and stress. Then a paragraph on why Expert Vacation Planners
> charges a fee: because being paid by the traveler rather than by volume is what makes accountability
> possible. End on the positioning line, set in Cormorant Garamond uppercase:
> **"TRAVEL PLANNED BY SOMEONE WHO IS ACCOUNTABLE FOR HOW THE TRIP ACTUALLY GOES."**
> Contact block in IBM Plex Mono: Liam · (407) 401-0754 · admin@expertvacationplanners.com · Orlando, FL.
>
> Note for the site owner: fill in the real biographical detail — years, club names, and the specific role at
> Orlando City SC. Do not let Lovable invent any of it.

---

### PROMPT 13 — Rebuild `/destinations` as proof

> Rewrite the `/destinations` page. Keep the URL. Change what it does.
>
> It currently reads as a catalog of places, which invites visitors to book it themselves. Reframe it as
> evidence of work done.
>
> H1: **WHERE WE HAVE PLANNED**
> Subhead: "Expert Vacation Planners is not a booking site and this is not a brochure. These are trips Liam has planned, with what each one actually involved."
>
> Below, a grid of trip panels — white, hairline border, zero radius. Each panel: a real photograph, a mono
> brass label naming the vertical and the location, a Cormorant Garamond uppercase trip title, a three-row
> mono data table (travelers, duration, what was coordinated), and two sentences of plain description.
>
> Start with the Hilton Head reunion and the Tampa Bay Super Cup. Leave the grid structured so more trips can
> be added as a simple data array in the code — do not hardcode each panel as separate JSX.
>
> Below the grid, a `--mist` band: "Somewhere not on this list? Liam plans trips worldwide through Fora
> Travel. Tell him where you are going." with a **Start Your Trip Plan** button.
>
> SEO: title `Trips We Have Planned | Expert Vacation Planners`, meta description "Real group, sports, and
> private trips planned by Expert Vacation Planners — travelers, duration, and what was coordinated on each."

---

### PROMPT 14 — SEO and metadata

> Fix site-wide SEO. Currently every page shares one title and one description, which is hurting search
> visibility.
>
> 1. Install and configure `react-helmet-async` so **every page sets its own** `<title>`, `<meta name="description">`, canonical URL, and Open Graph and Twitter card tags. Use the titles and descriptions specified in the earlier page prompts.
> 2. Homepage title: `Expert Vacation Planners | Group, Sports & Private Travel Advisory — Orlando, FL`
>    Homepage description: `Boutique travel advisory in Orlando. Liam plans tournament travel for sports clubs, reunions and corporate offsites, and private family trips — then stays accountable through the trip itself.`
>    **The homepage must no longer describe the business as AI-powered, AI-driven, or a platform.**
> 3. Add a static `public/robots.txt` allowing all crawlers and pointing at the sitemap.
> 4. Add a static `public/sitemap.xml` listing `/`, `/sports`, `/groups`, `/private`, `/how-it-works`, `/about`, `/destinations`, `/start`.
> 5. Add JSON-LD structured data to the homepage `<head>` using schema.org **TravelAgency**: name "Expert Vacation Planners", telephone "+1-407-401-0754", email "admin@expertvacationplanners.com", addressLocality "Orlando", addressRegion "FL", addressCountry "US", url, logo, and `areaServed: "Worldwide"`.
> 6. Add descriptive `alt` text to every image. No empty alt attributes on content images.
> 7. Ensure exactly one `<h1>` per page and that headings descend in order.
> 8. Add an Open Graph share image (1200×630, `--deep` background, white reversed logo, the wordmark, and the positioning line).

---

### PROMPT 15 — Analytics and conversion tracking

> Add conversion tracking so leads can be measured.
>
> 1. Add Google Analytics 4 via `gtag.js` in `index.html`, with the measurement ID stored as an environment variable rather than hardcoded.
> 2. Fire a custom event `start_intake_click` on every click of any "Start Your Trip Plan" button, sending the originating page path as a parameter, so it is visible which vertical page drives intake.
> 3. Fire `phone_click` on any `tel:` link click and `email_click` on any `mailto:` link click.
> 4. Track `/start` as a key conversion pageview.
> 5. Because the Fora form is on another domain, the site cannot detect an actual submission — do not attempt to. Measure clicks and `/start` views and reconcile them against leads received in Fora.

---

### PROMPT 16 — Performance, accessibility, and final QA

> Final pass across the whole site.
>
> **Performance:** compress and convert all images to WebP with explicit width and height attributes to prevent
> layout shift; lazy-load everything below the fold; remove any unused component libraries, icon packs, or
> animation libraries; subset the Google Fonts request to only the weights actually used
> (Cormorant Garamond 600, IBM Plex Sans 300/400/500/600, IBM Plex Mono 400/500) with `display=swap`.
> Target a Lighthouse mobile performance score above 90.
>
> **Accessibility:** verify every text/background pair meets WCAG AA. Two brand rules to enforce specifically —
> `--horizon` (#2E5F86) must **never** appear on a navy background, and `--brass` (#B08D57) on white is
> permitted only at 24px and above. Give every interactive element a visible focus state (a 2px brass outline,
> square). Ensure the entire site is keyboard-navigable and that the mobile menu traps focus correctly.
>
> **Final QA sweep:** search the entire codebase for the banned words — AI-powered, AI-driven, platform,
> seamless, curated, bespoke, unforgettable, magical, dream vacation, hassle-free, world-class, elevate — and
> remove every instance including in meta tags, alt text, and image filenames. Confirm `border-radius: 0`
> everywhere. Confirm every CTA points at `/start`. Confirm the phone number is a working `tel:` link on
> mobile. Test every page at 375px, 768px, and 1440px.

---

## 4. Sequencing and what to expect

| Order | Prompts | Outcome |
|---|---|---|
| Day 1 | 1 → 2 → 3 | Site looks like EVP instead of a template |
| Day 1 | **8** | **`/start` is live — you can capture leads before anything else is finished** |
| Day 2 | 4 → 5 → 6 → 7 | Homepage sells the actual business |
| Day 3 | 9 → 10 → 11 | Three verticals get their own pages; `/sports` becomes the growth engine |
| Day 4 | 12 → 13 | Credibility and proof |
| Day 5 | 14 → 15 → 16 | Discoverable, measurable, fast |

**Run Prompt 8 early.** A working intake page on an ugly site earns more than a beautiful site with nowhere
to convert.

## 5. After the redesign — the things the site cannot fix

1. **Google Business Profile** for Orlando, FL. Free, and it is how local group buyers find advisors.
2. **Three testimonials.** Ask the Hilton Head organizer and a Stars Academy parent. One paragraph each,
   with a real name and role. This is the highest-ROI content you can add and it does not exist yet.
3. **Speed to lead.** Reply to every intake within one business day, as the site promises. If you cannot,
   change the promise on the site rather than break it.
4. **One page per tournament you serve** (phase 2). "Tampa Bay Super Cup travel", "Disney Cup team hotels" —
   long-tail pages that club directors search by name, with almost no competition.
5. **Photography.** Budget for real photos of Liam and of actual trips. Stock imagery is the fastest way to
   look like every other agency, and it is the one thing no prompt in this document can fix.
