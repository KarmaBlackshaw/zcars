# Zcars: site art direction ("Sample panels")

Mode: `direct` · Date: 2026-11-23 · Market file: `docs/research/market/auto-detailing-premium.md` · Seed reference: `seed:c20a38b61c5f0294`

## Direction summary (for the client, verbatim)

1. The site is laid out like Zcars' own finish samples: every service and every real job sits on a glossy panel with a clean white label naming the work and the car it was done on.
2. Zcars Blue, the exact blue in your logo, is the main colour. It covers whole panels, set on a cool primer-grey page, so the site reads loud and polished without going dark.
3. Headlines use a wide, heavy typeface that echoes the ZCARS wordmark. Everything else is clean and modern, in the same family.
4. Your real job photos are the proof. We crop them tight on the paint, finish and glass and frame them like samples, so no stock pictures and no made-up numbers.
5. One action leads everywhere: "Send a photo on Messenger". Calling sits right beside it. A short form on the site writes your Messenger message for you, and on phones a bottom bar keeps Messenger and Call one tap away.

---

## 1. Facts

Source: `docs/research/facts/content-snapshot.json` (snapshot of 2026-11-23, abbreviated `snap`). The line numbers refer to the pretty-printed JSON. Fields are named by table and key, which is how the content module reads them.

| Fact | Value | Source |
|---|---|---|
| Name | Zcars Auto Detailing Garage | `site.name` |
| Tagline | "Alagang Zcars" | `site.tagline` |
| Address | Esperas Ave, Sagkahan, Tacloban City, Leyte 6500, Philippines · plus code 6294+3FX · landmark: inside Aguz Beer Garden | Google Maps listing "ZCARS AUTO DETAILING & CAR WASH" (via lead, h01b) for street, plus code and landmark; locality from `site.address` + `postal_code`, confirmed by OpenStreetMap at the unchanged coordinates (Sagkahan, Barangay 75, 6500). The listing's phone differs from `site.phone_e164`; the site keeps 0963 745 7661 (lead flags it to the owner) |
| Map | 11.217738, 125.0062396 · https://maps.app.goo.gl/SnDtaEmkAzCYFH1w5 · query "Zcars Auto Detailing Garage, Sagkahan, Tacloban City" | `site.latitude/longitude/google_maps_url/map_query` |
| Phone | 0963 745 7661 · +639637457661 | `site.phone_display/phone_e164` |
| Messenger | https://m.me/100064154490589 | `site.messenger_url` |
| Facebook | https://www.facebook.com/profile.php?id=100064154490589 | `site.facebook_url` |
| Hours | Mon–Sat 08:00–17:00, Sunday closed (no row) | `opening_hours` ids 1–6 |
| Services (by `position`) | 1 Interior detailing · 2 Exterior detailing · 3 Ceramic coating · 4 Body repair · 5 Repaint · 6 PMS · 7 Window tint · 8 Undercoating | `services[].position` |
| Service facts | per-service `includes` + `faqs` (facts only; wording rewritten below). `pms` and `undercoating` have `includes: []` | `services[]` |
| Prices | none per service (`price_from` null ×8). One promo: "Full interior and exterior detailing", **₱6,299**, for all car sizes: interior deep clean, odor and bacteria removal, machine buffing, scratch reduction, headlight restoration, paint protection wax. No end date. | `promos` id 1 |
| Expired promo | "Free inspection and quote", ends 2026-10-31, so it is hidden | `promos` id 2 |
| Free quote | FAQ answers say "The quote is free" (interior, exterior, undercoating, repaint "free quote") | `services[].faqs` |
| Price confirmation | "We check the car and confirm the price before any work starts" | `home.contact_lead`, `faqs` id 3, `body-repair.includes` |
| Projects | 9 real jobs, phone photos, `completed_on` null on all; 1 before/after (Toyota Wigo) | `projects[]` |
| Partners | 3M, Anzahl, Menzerna, Microtex, Mobil, Rocci, Solar Gard, Timeless (SVG logos) | `partners[]` |
| Team | EVSU automotive OJT students learn on real cars in the Sagkahan shop | `home.team_title/team_lead/team_image` |
| Hiring | Car painter (Experienced), Car detailer (Experienced); apply by message | `hiring_roles`, `home.hiring_text` |
| Reviews | 3 rows, all placeholders ("Sample customer", `source_url` null), so **none can be shown** | `reviews[]` |
| Stats | "10+ years", "1,000+ cars" unverified, so **never used** | `stats[]` |
| Warranty | placeholder text ("Sample text, replace in Supabase") so **never used** | `home.warranty_text` |
| OG image | `og-image.webp`, the same file size as `montero.webp` (80,496 B) | `seo.og_image` |
| Logo | `public/logo.webp`, 720×720, **no alpha, white background** (#FEFEFE). Logo blue measured mean rgb(9,105,207) = #0969CF; black #080808; navy shadow #082868; glint #95D8FD | measured with sharp |

### Photo audit (contact sheet built from every image URL in `snap`)

| File | Size | Real? | Use |
|---|---|---|---|
| hilux-red.webp | 902×1200 | real job | hero sample, ceramic + repaint |
| terra.webp | 1200×1139 | real job | hero sample, coating / tint / interior |
| polish.webp (service photo, exterior) | 540×960 | **real** (shop, buffer on red panel) | promo panel, exterior detailing |
| hilux-white.webp | 900×1200 | real job, hex lights visible | tint |
| hatchback-tint.webp | 900×1200 | real job | tint |
| montero.webp | 540×960 | real job | exterior detailing |
| sedan-bumper.webp | 900×1200 | real job | repaint |
| repaint.webp (Subaru) | 540×634 | real job, primer stage | repaint (in progress) |
| colt-undercoat.webp | 900×1200 | real job | undercoating |
| wigo-before / wigo-after | 900×1200 / 602×1200 | real, **different framings** | body repair pair |
| ojt.webp | 960×1280 | real team / shop bay | crew section, PMS hero |
| promo-full-detailing.jpg | 848×1264 | owner poster (graphic) | **not used**: it prints "Brgy 79 Marasbaras, beside Mr Grey Donuts", which the Google listing contradicts (the shop is on Esperas Ave, Sagkahan) |
| istockphoto-1203343517-612x612 (repaint), 360_f_198254934… (tint), 360_f_288497655… (ceramic), auto-detailing-car-interior-eps… (interior), pngtree-… (PMS), solution.webp (undercoat collage), collision.webp (315×315) | small | **stock or unknown origin** (iStock comp, Adobe Stock 360_F previews, pngtree) | **never used**. They're likely unlicensed and they aren't Zcars' work. Owner to-do |

Image host: Supabase image transform `/render/image/…?width=400` returns **403** (checked). Use committed derivatives with `srcset`, through the repo's existing build-time WebP resize (commit `b860460`).

### Taste signals
- **Logo** (`public/logo.webp`): chrome-black ZC monogram with electric-blue gloss, and a bold **extended** caps wordmark with a bevel. The energy is loud, glossy and sporty.
- **Owner promo poster** (`promos[0].photo`): electric blue and chrome, ice and lightning, "MASSIVE PROMO", a huge price. Loud and local, and it sells on price.
- **Brief**: "modern, luxurious and digital".
- **Reconciled:** keep the owner's loudness through **scale and saturated blue fields**. That's the Committed colour strategy, with the logo blue covering whole panels. Get luxury from restraint in structure and a glossy material. Get "digital" from precise, live UI: open/closed status, selectable finish chips, a live preview of the Messenger message the form writes. Drop the poster's chrome, lightning, ice and italic-speed tropes.

## 2. Category

Leaders studied: Second Skin Industries (PH), Sydney Detail Studio, XPEL, Ceramic Pro and LLumar. Details are in the market file. Adopted: the action in its working form in the hero; phone + message + short form side by side; wide extended display caps; a light premium ground (LLumar); product brands as "products we use"; the one real price shown as a pitch; hours and location before the scroll. Rejected: the dark dimmed-supercar default, full-bleed photo heroes (the photos are ≤1200px), sliders, cart checkout, chat widgets, hex-light motifs, "since" labels and stats.

Local norm checked: PH detailing shops end in Messenger or phone. The one PH studio with a website (Second Skin) still floats a phone button and "Message us on Facebook".

## 3. Direction contract

- **THESIS:** Zcars sells finishes, so the site is Zcars' sample panels. Each service and each real job is a glossy panel: a field (Zcars Blue lacquer or a tight crop of a real job) above a crisp white label strip that names the work and the car. The site refuses the category default: a dark full-bleed car photo, a centred headline, two buttons and a row of icon tiles.
- **OWN-WORLD:** a cool **primer-grey** page (`snowCream`). **Zcars Blue** lacquer panels (`blueGrotto`) cover 30–60% of every screen. **White label strips** carry names, actions and fine print. **Windsor Blue** ink (`windsorBlue`) for text and the one dark band. Panels have 16px corners. Type is Mona Sans throughout: expanded and heavy for display, normal width for reading. Sample panels lie slightly askew (−3° to +4°), like cards laid on a bench. Panels only; no icon tiles.
- **STORY:** "They do my job" (the finish index) → "the work is real" (the job panels and the Wigo before/after) → "getting a price is easy and costs nothing" (send a photo; the quote is free and the price is confirmed before work starts) → "here's when and where" (live status, map). Then they tap Messenger.
- **FIRST VIEWPORT:** see §3.2.
- **FORM:** grounded candidate 4 of 7 (assigned by the seed): the paint-shop **spray-out sample panels / colour fan deck**. It is raised by the challengers as listed in §5. `seed:c20a38b61c5f0294`.
- **FINISH:** unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance.

### 3.1 Visitor and proof (strategize)
- **Visitor:** a car owner in Tacloban or Leyte, usually on a phone, often arriving from a Facebook post. Their cars are pickups, SUVs, sedans and hatchbacks (from the `projects` vehicles).
- **Task:** find out whether Zcars does their job and what it will cost, without driving over first.
- **Obstacle:** there are no prices online (`price_from` null ×8, sourced). They can't tell whether the shop is good (no reviews exist, sourced). They don't know the place or hours (assumption: Sagkahan isn't on their usual route).
- **What they must believe:** (1) Zcars does this exact service: the finish index. (2) The work is real and good: 9 job photos, the before/after, 8 product brands. (3) Getting a price is free and low-risk: the free quote, and the price confirmed before work starts (sourced). (4) It's open and reachable: the live status, hours and map.
- **Business outcome:** quote conversations that turn into shop bookings.
- **Success signal (observable):** a tap on the Messenger link (`m.me`), a `tel:` tap, or a composer submit (message copied + `m.me?text=` opened). The site saves nothing, and whether the visitor then presses Send in Messenger can't be observed. A booking itself **can't** be observed on-site; the owner confirms bookings in Messenger. Opening a thread is not a booking.

### 3.2 First viewport

**1440×900**
- **Nav** (white label strip, 72px): the logo (52px tall, on white because it has no alpha) on the left. Centre: `Services` · `Work` · `Visit`. Right: `0963 745 7661` (a tel: text link) and a small blue `Message us` button.
- **Hero** (primer ground, a 48px gutter, a 12-col grid with columns 7fr / 5fr):
  - **House panel** (left, about 7/12 wide, about 740px tall, radius 16, the only shadowed element):
    - Field: `blueGrotto` lacquer with one static sheen. Top-left: the H1 in 3 stacked lines of uppercase, expanded, heavy white type ("DETAILING / REPAINT / COATING", about 92px). Under it, "Sagkahan, Tacloban City" (30px, 600). Then the lead (19px, `white/90`). At the field's bottom edge: the **finish index strip**, 8 small links (one per service, 13px, 600) that jump to each service page.
    - Label strip (white, about 92px): `Send a photo on Messenger` (blue, primary), `Call 0963 745 7661` (outlined in ink), and the live status line "Open today until 5:00 PM" led by an 8px `rounded-full` dot element (not a glyph) (`darkHeather`, 14px).
  - **Bench** (right, about 5/12 wide): 3 real sample panels laid slightly askew, each a photo with a white label strip underneath:
    - (a) Toyota Hilux red, 300px wide, −3°, overlapping the house panel by 28px, label "Ceramic coating and repaint · Toyota Hilux";
    - (b) Nissan Terra, 260px, +4°, top-right, label "Coating, tint and interior · Nissan Terra";
    - (c) polishing shot, 250px, −1.5°, bottom-right, label "Machine polishing · In the Sagkahan shop".
  - Placement rule: no panel may cover another panel's label strip. The proof (a real job) and the working action (Messenger) are both fully visible without scrolling.

**390×844**
- **Nav:** logo (40px) + `Menu` text button. The bottom action bar takes over the Message us job.
- **House panel** full width (12px gutters): H1 in 3 lines at about 42px, then the locality, the lead, and the finish index as a 2-row wrap of small links. Then the label strip with full-width `Send a photo on Messenger`, full-width `Call 0963 745 7661`, and the status line.
- **Bench** becomes a horizontal scroll-snap rail of the 3 sample panels (62% width each, no rotation). Its top edge, with the first photo, shows at about 600px, so proof is visible in the first viewport.
- **Bottom action bar:** fixed, white, 64px. `Send a photo on Messenger` (blue, flex-1) + a 52px square `Call` button (ink). It appears after the hero's label strip scrolls out of view, so it never doubles the visible buttons.

Validated with a throwaway HTML mock at 1440 and 390 (scratchpad, not in the repo). `scrollWidth` was 390 at 390. A literal fanned deck was tried first and rejected: it hid the photos behind the house panel and showed only slivers of sky and wires.

### 3.3 Signature interaction and motion grammar
- **Gloss sweep:** the inspection light passing over paint. Each panel (house panel, sample panels, finish rows, the promo panel) has an overlay `::after`: a soft white band (`linear-gradient(105deg, transparent 0 40%, rgb(255 255 255 / .28) 50%, transparent 60%)`), skewed. It runs `translateX(-120%) → translateX(120%)` over 900ms with `cubic-bezier(.2,.7,.2,1)`, **once** per hover or focus-within (`@media (hover:hover)`), and once on the house panel 300ms after load. Transform only, on its own layer, never on the image or the H1.
- **Bench nudge** (desktop hover on a sample panel): rotation goes to 0° and it lifts `translateY(-6px)` over 200ms.
- **Press:** buttons `scale(.98)` on active.
- Everything is gated on `@media (prefers-reduced-motion: no-preference)`. No entrance animations on the hero: the H1, panels and photos are static and visible in the prerendered HTML (the LCP lesson). No scroll-driven reveals anywhere: they're not needed, and the screenshot trap is avoided. No JS animation library is needed, so motion-v can be dropped if nothing else uses it (builder: grep first).

## 4. Reference translation and techniques

There's no owner reference site. The structural reference is the local premium peer, **Second Skin Industries**, captured and probed (tokens in the market file). The look comes from the logo.

| # | Reference pattern (Second Skin) | Becomes on Zcars | Or dropped, and why |
|---|---|---|---|
| 1 | Uppercase Archivo 800 80px H1, −1px tracking | Mona Sans at `wdth 125`, `wght 800`, uppercase, −0.02em, up to 92px | Archivo itself is dropped: it's the peer's face. Mona Sans expanded is closer to the ZCARS wordmark |
| 2 | Top bar with hours, branches and phone | The live status line inside the hero label strip, plus the nav phone link | A separate top bar is dropped (one branch, and the space is better spent) |
| 3 | "Book a consultation" + "View our work" | `Send a photo on Messenger` + `Call 0963 745 7661` | "Consultation" is dropped: it isn't Zcars' process |
| 4 | Boxed eyebrow "METRO MANILA · SINCE 2019" | — | Dropped: eyebrows are banned, and there's no founding year |
| 5 | Booking form: name, phone, email, service, branch, message | Messenger composer: name, car, service chips, notes. It writes the message, copies it and opens Messenger | Phone, email and branch are dropped (the reply comes in Messenger, one branch). The photo is attached in Messenger, not uploaded |
| 6 | Floating round phone + Instagram buttons | Bottom action bar: Messenger + Call | Instagram is dropped (none in the content) |
| 7 | Products we trust (logos) | "Products on our shelf", 8 partner SVGs, monochrome ink | — |
| 8 | Two branches with map links | One "Visit" block: map embed, Get directions, hours | — |
| 9 | Dark dimmed supercar hero | — | Dropped: category default; the photos are too small; the logo needs white |
| 10 | Process video | A process strip of 3 real steps | Video dropped: there is none |

**Techniques**
- **Taken:** the gloss sweep (CSS, transform-only overlay); slightly rotated sample panels (static CSS `rotate`); `scroll-snap` rails on phone; a live open/closed status (computed on hydration from `opening_hours`, prerendered as the static hours line in the same box so there's no layout shift).
- **Rejected:**
  - WebGL paint shaders (motion budget).
  - Before/after drag slider: the two Wigo photos have different framings (900×1200 vs 602×1200), so a slider would misalign.
  - Hero video: there is none.
  - Hex-light patterns: category trope.
  - A count-up stats band: there are no real stats.
  - Review carousel: zero real reviews.
  - Smooth-scroll library.
  - Fanned deck: it hid the proof (mock evidence above).

## 5. Visual world: choice and raises

Seven grounded candidates, by resonance with the buyer:
1. Showroom launch brochure (Toyota / Nissan / Mitsubishi PH model pages)
2. The inspection light on lacquer
3. The shop's job card / repair order
4. **Paint-shop spray-out sample panels / colour fan deck (assigned)**
5. Window-film shade sample strips
6. A Messenger thread (the tool; at most one)
7. The Tacloban tarpaulin promo poster

**Recommendation: build #4.** Why it wins for this owner's assets: the photos are 540–1200px daylight phone shots with sky, wires and other cars in them. Sample panels crop them tight and present them small and labelled, which makes them look curated. The showroom brochure (#1, my pick, below) needs full-bleed studio photography the shop doesn't have. Filipino owners know paint chips from the hardware-store fan deck, and every repaint starts with a colour match.

Challengers dealt by the seed, fused and weighed (audience identification · product clarity):

| Challenger | Verdict | What the direction kept (raise) |
|---|---|---|
| Single-hue brand program (one hue at full strength, gloss) | **competitive**: holds identification (it's the owner's loud logo blue) | **Raise: total colour commitment.** Zcars Blue is owned outright and covers whole panels (house panel, promo, quote form, the 404 field). White is the only relief on blue. A gloss sweep is the one motion |
| Cloud quarry (cut blocks, deep blue gaps) | declined | **Raise: section rhythm.** Sections are stacked blocks separated by deep, generous gaps (`py-24`/`py-32`), with no hairline dividers |
| Film cutting bench (one condensed size, rank by span) | declined | **Raise: type economy.** Only 5 type steps. Rank comes from panel span and weight, not extra sizes |
| Normalled jackfield (state is a mark, not a hue) | declined | **Raise: states as marks.** A selected service chip gets a filled check mark plus an ink border. An attached photo shows its thumbnail. Open is a filled dot, closed a hollow ring |
| Rubber-hose cel | declined | nothing (it's foreign to the subject) |
| Silk colour chords | declined | **Raise: a rest field.** After each dense passage (finish index, work grid) comes one quiet primer band with a single line or action |

- **My pick (alternate, not built): showroom launch brochure.** Each finished car is presented like a model launch: the vehicle name in huge expanded caps, a full-bleed photo, spec lines listing the services done. Risk: it's familiar (where most automotive sites land), and it exposes the photos' low resolution and daylight clutter at full bleed.
- **Canon (the standing exit, not recommended):** dark studio, dimmed car photo, uppercase headline, two buttons. This is what Second Skin and Sydney do.

### 5.1 Tokens

Colour strategy: **Committed** (Zcars Blue covers 30–60% of each screen). Names come from color-name.com, as the `tailwind-color-token` skill requires. The builder checks `tailwind.config.js` for existing entries first.

| Token | Hex | Role / where it appears |
|---|---|---|
| `blueGrotto` | #0969CF | Zcars Blue, sampled from the logo. House-panel field, promo field, quote-panel field, 404 field, primary buttons, selected-chip mark, open-status dot |
| `frenchBlue` | #0753A6 | Hover and pressed state of `blueGrotto` buttons; the sheen's dark end on blue fields |
| `windsorBlue` | #0A1424 | Ink: all text on light grounds, outline buttons, the Call button, the footer ground |
| `snowCream` | #E8ECF1 | The primer page ground |
| `white` (Tailwind core) | #FFFFFF | Label strips, nav, form inputs, sample-panel labels, text on blue |
| `splashyBlue` | #9AD7FF | Glint, from the logo's highlight: links on `windsorBlue` (footer), the focus ring of inputs on blue, the price numerals' underline on the promo |
| `darkHeather` | #5B6678 | Secondary text on white: label fine print, help text, the status line |
| `bohoRed` | #D92D20 | Form error text and the error border only |

- Text on blue is `white` with `white/90` for leads. On `windsorBlue`, text is `white` and links are `splashyBlue`.
- **Lacquer sheen** (the one sanctioned gradient; it gives the material, not decoration): on `blueGrotto` fields only, `linear-gradient(160deg, rgb(255 255 255 / .10) 0%, transparent 38%, rgb(7 83 166 / .35) 100%)` as a static background layer over the flat blue. Nowhere else.
- **Browser surfaces:** `::selection` gets `blueGrotto` bg with white text. `caret-color: blueGrotto`. Scrollbar thumb `darkHeather` on a `snowCream` track. `text-underline-offset: 3px`. Tabular numerals (`tabular-nums`) for hours, phone and price.

### 5.2 Type

One family, self-hosted: **`@fontsource-variable/mona-sans`**, imported as `@fontsource-variable/mona-sans/wdth.css`, which carries both the `wdth` 75–125 and `wght` 200–900 axes. Only the latin `wdth-normal` woff2 downloads (98 KB, checked in the package); latin-ext and vietnamese are split off by `unicode-range`. Preload that one woff2. `font-display: swap`. Fallback stack: `"Mona Sans Variable", ui-sans-serif, system-ui, sans-serif`. Remove any font packages the new pages no longer use (builder: grep `@fontsource` in `package.json` and `src/`).

| Step | Use | wdth | wght | Size (390 → 1440) | Line height | Tracking | Case |
|---|---|---|---|---|---|---|---|
| `display` | H1 (hero, service hero, 404) | 125 | 800 | `clamp(2.625rem, 6.2vw, 5.75rem)` | 0.9 | −0.02em | upper |
| `heading` | H2 section titles, promo price | 125 | 760 | `clamp(1.875rem, 3.4vw, 3.25rem)` | 0.98 | −0.015em | upper |
| `title` | H3, panel names, finish rows, form legend | 112 | 700 | `clamp(1.125rem, 1.6vw, 1.5rem)` | 1.15 | −0.005em | sentence |
| `body` | Paragraphs, leads (lead is `text-lg`/`text-xl` of the same step) | 100 | 400 (lead 450) | 1.0625rem (17px); lead 1.1875rem | 1.6 / 1.5 | 0 | sentence |
| `label` | Label strips, chips, nav, buttons, help text | 108 | 600 (buttons 700) | 0.8125–1rem | 1.3 | 0 | sentence (never tracked caps) |

- Measure: body ≤ 68ch, leads ≤ 36ch on blue.
- No italics anywhere. The old site's italic speed caps are not part of this world.

### 5.3 Space, radius, elevation

- **Spacing scale** (Tailwind default 4px base): inside panels `p-5`/`p-6` (390) and `p-10`/`p-14` (1440).
- **Between sections:** `py-20` (390) and `py-28` (1440). Rest bands are `py-14`. The gap above an H2 is twice the gap below it.
- **Container:** `max-w-[1344px]` with `px-3` (390) / `px-12` (1440). Every section sits inside it except the footer ground and the dark work band, which go full-bleed with their content inside the container.
- **Radius:** `rounded-2xl` (16px) on panels and photos. `rounded-[10px]` on buttons, inputs and chips (add a `radius` token `panelSm: 10px` if you prefer). `rounded-full` only on the status dot.
- **Elevation, declared once:**
  - The house panel and the bench sample panels (the physical "laid on the bench" objects) are the only things with a shadow: `0 1px 2px rgb(10 20 36 / .12), 0 18px 40px -16px rgb(10 20 36 / .45)`. Name it `shadow-panel`.
  - Everything else is flat: white on primer, or blue on primer. No borders on panels.
  - Inputs get a 1.5px `windsorBlue/20` border. There are no ghost cards.

### 5.4 Imagery rules (phone-shot photos)

1. **Crop tight on the subject.** A sample shows paint, glass and finish, not the street. Default aspect is **4:5** for sample panels and **3:4** for the before/after pair. Per-photo `object-position`:
   - hilux-red `50% 62%`
   - terra `50% 55%`
   - hilux-white `50% 62%`
   - hatchback-tint `50% 55%`
   - montero `50% 72%`
   - polish `50% 64%`
   - sedan-bumper `50% 70%`
   - repaint (Subaru) `50% 58%`
   - colt-undercoat `50% 60%`
   - wigo-before / wigo-after `50% 55%`
   - ojt `50% 38%`, at 4:3
2. **Never upscale.** The displayed CSS width is at most intrinsic width ÷ 1.5. Caps: hilux-red / sedan / hatchback / hilux-white / colt / wigo-before **600px**; terra **800px**; ojt **640px**; wigo-after **400px**; montero / polish / repaint **360px**.
3. **Static CSS grade** on every job photo: `filter: contrast(1.06) saturate(1.1) brightness(.98)`. Never animated (the LCP rule).
4. **Always framed:** each photo sits in a panel with a white label strip below (title 700 + `darkHeather` vehicle line). Captions never sit on top of photos, so no scrims are needed.
5. **Derivatives:** committed WebP at 360 / 600 / 900 / 1200 widths (up to the intrinsic width) with `srcset` + `sizes`. The hero's hilux-red gets `fetchpriority="high"` and a preload; the other hero samples are eager. Everything below the fold is `loading="lazy"`.
6. **Stock service photos (`services[].photo` other than polish.webp) are never rendered.** Each service hero uses that service's project photos (§6.2 matrix).
7. **Partner SVG logos:** monochrome `windsorBlue` via `filter: brightness(0) saturate(100%)` plus opacity .8, at a 28px cap height, on a white strip.

## 6. Sections

### 6.1 Shell

| # | id | Its one job | Content (real facts) | Picture | Composition (1440) | Phone (390) |
|---|---|---|---|---|---|---|
| S1 | `site-nav` | Find the logo and the main action anywhere | Logo; Services (→ `/#finishes`), Work (→ `/#work`), Visit (→ `/#visit`); phone; Message us | logo.webp | White label strip, 72px, sticky after the hero (`top-0`, `bg-white`, no blur) | Logo + `Menu`. The menu opens a full-width white sheet under the bar with the 3 links, the phone and Facebook |
| S2 | `action-bar` | Keep Messenger + Call one tap away on phones | Messenger URL, tel | — | Hidden at ≥1024px | Fixed bottom, white, 64px + safe-area. Blue Messenger (flex-1) + square ink Call. Shows once the hero label strip leaves the viewport (IntersectionObserver via VueUse `useIntersectionObserver`) |
| S3 | `quote` (shared section; home and every service page) | Turn intent into a Messenger thread with the message already written | The process (3 steps, from facts), the Messenger composer, Messenger + call alternatives | — | Two parts in one blue panel: left 5/12 is the H2, the process steps as 3 label rows and the alternatives; right 7/12 is the form on a white label panel | One column: H2, steps, then the form panel full width |
| S4 | `site-footer` | Close with every channel and the facts | Name, address, hours, phone, Messenger, Facebook, Directions, 8 service links, "Alagang Zcars." | logo on a white chip | `windsorBlue` ground, 3 columns: identity + sign-off / visit + hours / services. A bottom row with © and Facebook | Stacked; services in 2 columns. Extra `pb-20` so the action bar never covers the © line |

**Quote form (S3) spec: the Messenger composer.** Nobody reads form submissions, so the form saves nothing and makes no network request. It writes a Messenger message, copies it, and opens Messenger with it. Fields, in order:
1. Name, required.
2. Your car, required (make and model, year if known).
3. Service, optional: 8 chips + "Not sure", single select. Pre-selected on service pages. Nothing picked counts as "Not sure".
4. Notes, optional, a textarea with 3 rows, max 300 characters.

The message (built from §8.2 `quote.message`; values trimmed, inner whitespace collapsed, lines joined with `\n`):

```text
Hi Zcars, I'm {name}. I'd like a price.
Car: {car}
Service: {service}
Notes: {notes}
```

- "Not sure" or nothing picked: the Service line reads `Service: Not sure yet, please advise`.
- Empty notes: the Notes line is dropped.
- Link: `{site.messenger_url}?text={encodeURIComponent(message)}`, i.e. `https://m.me/100064154490589?text=…`.

Submit is one blue button. States:
- **idle**: a live preview of the message sits under the fields (white label strip, `label` step, `darkHeather`), so the visitor sees exactly what will be sent.
- **field error**: inline under the field, `bohoRed` text and border. Submit stays enabled and re-validates.
- **opening Messenger + copied**: on a valid submit, in the same click, the message is written to the clipboard and Messenger is opened (new tab; on phones the app takes over). Open it synchronously in the click handler so popup blockers allow it. The form is replaced in place by the ready panel (`quote.ready`): it says Messenger is opening with the message, that the message is copied in case the box is empty, and that the photo is attached in Messenger. It offers `Open Messenger again` (the same link) and `Edit message` (back to the filled form).
- **clipboard unavailable** (the write throws or the API is missing): Messenger still opens. The ready panel swaps the "copied" line for `quote.manual`: the message shown in a read-only box with the text selected, so the visitor can copy it by hand.

There is no sending state, no server failure state and no photo upload. The site promises no reply of its own: replies come from the shop in Messenger. The old submit path and photo upload are retired from the page (architect: remove their client code; no schema or backend change).

### 6.2 Home (`/`)

| # | id | Its one job | Content (real facts) | Picture | Composition (1440) | Phone (390) |
|---|---|---|---|---|---|---|
| H1 | `hero` | Name the offer, show proof, start the action | H1, locality, free-quote lead, finish index (8), Messenger / Call, live status | hilux-red, terra, polish (sample panels) | §3.2: the house panel (7/12) + bench of 3 askew samples (5/12) | §3.2: house panel, then the swipe rail of 3 samples |
| H2 | `finishes` | "They do my job": each service with where it's been done | 8 services by `position`: name, one-line, "Done on" vehicles from `projects[].services`; link to `/services/<slug>` | a 96×120 crop per row from that service's first project photo (PMS: ojt; interior: terra) | **Finish index**, a full-width list, not cards. Each row is a white strip: thumb panel · name (`title`, wdth 125, 28px) · one-line · "Done on …" · arrow. The gloss sweep runs on hover. Rows have a 2px gap on the primer ground, like a fanned deck seen edge-on | Rows stack: 64×80 thumb, name, one-line; "Done on" wraps below |
| H3 | `work` | "The work is real" | Wigo before/after pair, then the other 8 projects: title + vehicle | all 9 project photos + wigo-before | **Full-bleed `windsorBlue` band** (the one dark band; the "booth"). Left: the H2 + lead + the before/after pair as two sample panels (Before −2°, After +2°, labelled). Right / below: an 8-panel bench in a 4-col grid of 4:5 sample panels, each with a white label (title · vehicle · service links). No masonry | H2, the before/after pair side by side (2 cols, 3:4), then a 2-col grid of 8 panels |
| H4 | `promo` | Give one ready price | `promos` where `ends_on` is null or ≥ today: title, ₱6,299, "For all car sizes", 6 inclusions | polish.webp (a real buffing shot) | Blue panel at 8/12 + a sample panel (polish, 4:5, +3°) at 4/12. The price uses the `display` step (max 5.75rem), tabular. A `splashyBlue` 3px underline under the price. Inclusions in 2 columns with check marks. Actions: `Ask for this on Messenger` + `Call to book` | Stacked: photo panel on top (no rotation), then the blue panel with price and inclusions in 1 column |
| H5 | `products` | "They use real products" | 8 partner logos | partner SVGs | Rest band: primer ground, one line "Products on our shelf", then a single white strip with 8 logos evenly spaced | 4×2 grid on a white strip |
| H6 | `crew` | Humanise the shop; show hiring | EVSU OJT fact; 2 hiring roles; apply by message | ojt.webp | Sample panel (ojt, 4:3, −2°) at 6/12 + text at 6/12. Hiring sits as a white label strip under the text: role · level, and `Apply on Messenger` | Photo, text, hiring strip stacked |
| H7 | `quote` | Convert | S3 | — | S3 | S3 |
| H8 | `visit` | Where and when, plus the last doubts | Address, hours table, map embed, `Get directions`, `Open in Google Maps`, 4 general FAQs | Google map embed (lazy, click-to-load optional) | 2 columns: left is a white label panel with address, hours (tabular, today's row bold) and two links; right is the map panel (16px radius, 4:3). The FAQ follows as a 2-col list of `<details>` on white strips | Address panel, map (4:3), FAQ stacked |
| H9 | `reviews` (**data-gated**) | Real social proof, only when it exists | `reviews` rows where `source_url` is set: quote, name, vehicle, source link | — | Hidden today. When ≥1 real row exists, it goes between H3 and H4: quotes on white label strips (quote in `title` step, name + vehicle + "on Facebook ↗" in `label` step). **No star graphics**; the rating number isn't shown | Same, stacked |

**The zero-reviews and one before/after rules.**
- The page is designed complete without H9. No empty state is shown and no "reviews coming soon".
- The before/after pair appears on the home page in H3 and on `/services/body-repair` and `/services/repaint` (the Wigo project lists both). It's always shown as two labelled panels side by side, never as a slider.
- Other projects never show "before" placeholders.

### 6.3 Service page template (`/services/<slug>`)

| # | id | Its one job | Content | Picture | Composition (1440) | Phone (390) |
|---|---|---|---|---|---|---|
| P1 | `service-hero` | Name the service; start the action with the service pre-set | H1 = service name; a lead (§8); "Done on" line; Messenger, Call, `Write your message here` (→ `#quote` with the service pre-selected); status line | up to 2 project photos for this slug (matrix below) | Same anatomy as the home hero: house panel (7/12) with the H1 in `display` + bench of 1–2 samples. With 0 project photos (PMS), the bench shows ojt as "The Sagkahan shop" | House panel, then the rail |
| P2 | `included` | What the job covers | `includes` (3 items) as label rows. If `includes` is empty (pms, undercoating), show "What to send us" (§8) | — | White label panel, 8/12, items as rows with a check mark; right 4/12 a rest line | Stacked |
| P3 | `samples` | Proof for this exact service | Projects where `services` contains the slug; Wigo shown as a before/after pair where present | project photos | Bench grid of 4:5 sample panels (2–4), or the before/after pair | 2-col grid |
| P4 | `faq` | Answer this service's questions | the service's `faqs`, rewritten (§8) | — | `<details>` rows on white strips, 8/12 | Stacked |
| P5 | `quote` | Convert, with the service pre-selected | S3 | — | S3 | S3 |
| P6 | `more-finishes` | Next service | the finish index (H2) minus the current slug, in compact rows (no "Done on") | thumbs | Compact rows in 2 columns | Single column |

**Slot matrix** (computed from `projects[].services`; every slug × each block):

| slug | Hero samples | P3 samples | Before/after | P2 |
|---|---|---|---|---|
| interior-detailing | terra | terra (1) | — | includes (3) |
| exterior-detailing | montero, polish | montero (1) | — | includes (3) |
| ceramic-coating | hilux-red, terra | terra, hilux-red (2) | — | includes (3) |
| body-repair | wigo-after, wigo-before | — (P3 shows the pair) | **yes** | includes (3) |
| repaint | hilux-red, sedan-bumper | sedan, Subaru, hilux-red, Wigo (4) | **yes** (Wigo) | includes (3) |
| window-tint | hilux-white, hatchback-tint | hatchback, terra, hilux-white (3) | — | includes (3) |
| pms | ojt ("The Sagkahan shop") | **hidden** (0 projects) | — | "What to send us" |
| undercoating | colt-undercoat | colt (1) | — | "What to send us" |

- P3 never hides when it holds a pair. A service whose only qualifying project is its hero project still shows it in P3 (zcars lesson: a hero pick must not starve the samples slot).
- A single P3 sample still renders as a one-panel bench with the label. No "more coming" text.

### 6.4 404 (`/404`)

| # | id | Its one job | Content | Picture | Composition | Phone |
|---|---|---|---|---|---|---|
| N1 | `not-found` | Get the visitor back on a path | H1 "404", line, 3 actions, the finish index | — | One house panel, centred at 8/12: blue field with "404" in `display` + the line; white label strip with `Back to home`, `See all services`, `Send a photo on Messenger` | Full width |

## 7. Main action

- **Lead channel: Messenger** (`site.messenger_url`). Label: "Send a photo on Messenger". Reasons:
  - The PH norm, verified in the teardown: shops end in Messenger and phone, and the one PH premium studio with a site still floats phone + "Message us on Facebook".
  - The owner already answers there, and every price FAQ in the content says "message us a photo".
  - On a phone, one tap opens the thread with the camera roll a tap away.
  - Nobody reads on-site form submissions (owner, h01b), so the form became a composer that hands off to Messenger.
- **Second: Call** (`tel:+639637457661`), "Call 0963 745 7661". This is for owners who'd rather talk, and for older buyers.
- **Third: the Messenger composer** (S3), for visitors who want help writing the request. It saves nothing: it writes the message, copies it and opens Messenger, where the visitor attaches a photo and sends.
- Always present: Facebook page (footer, nav sheet), Google Maps (`visit`, footer "Get directions").

## 8. Copy

Voice card:
- Plain, confident, short.
- Speak like the shop owner talking to a car owner at the counter.
- Name the actual work and the actual car.
- No hype words (elevate, transform, unleash, premium experience, seamless, world-class, ultimate), no em dashes, no exclamation marks.
- No promises the facts don't hold: no turnaround times, warranties, "best", ratings or years.
- Prices only where the content has one (₱6,299).
- English, with the owner's own "Alagang Zcars" as the footer sign-off.

The strings below are final. Keys are suggested for the content module. `{…}` marks data inserted at render.

### 8.1 Shared

```yaml
brand:
  name: "Zcars Auto Detailing Garage"
  signOff: "Alagang Zcars."
nav:
  services: "Services"
  work: "Work"
  visit: "Visit"
  phone: "0963 745 7661"
  message: "Message us"
  menu: "Menu"
  close: "Close"
actions:
  messengerPrimary: "Send a photo on Messenger"
  call: "Call 0963 745 7661"
  callShort: "Call"
  photoForm: "Write your message here"   # key kept stable; no photo field anymore
  directions: "Get directions"
  openMaps: "Open in Google Maps"
  facebook: "Zcars on Facebook"
status:            # live, from opening_hours; prerender shows `hoursStatic`
  hoursStatic: "Mon to Sat, 8:00 AM to 5:00 PM"
  openNow: "Open today until {closes}"
  opensLater: "Opens today at {opens}"
  closedNext: "Closed now. Opens {day} at {opens}"
finishIndex:
  doneOn: "Done on {vehicles}"
  more: "See {service}"
```

### 8.2 Quote section (S3)

```yaml
quote:
  title: "Get a price from a photo"
  lead: "Fill this in and we open Messenger with your message written. Attach a photo of your car there and send it. The quote is free."
  steps:
    - title: "Send a photo"
      text: "On Messenger, or fill in the form here and it opens Messenger with your message ready. Or call 0963 745 7661."
    - title: "Get a price"
      text: "We look at the photo and reply on Messenger with a price."
    - title: "We check the car first"
      text: "When you bring the car in, we check it and confirm the price before any work starts."
  alternativesTitle: "Rather chat or talk?"
  form:
    legend: "Your details"
    name: { label: "Name", placeholder: "Your name", error: "Enter your name." }
    vehicle: { label: "Your car", placeholder: "e.g. Toyota Vios 2019", help: "Make and model, plus the year if you know it.", error: "Tell us the make and model." }
    service: { label: "Service", optional: "optional", notSure: "Not sure" }
    notes: { label: "Notes", optional: "optional", placeholder: "e.g. a scratch on the rear bumper", help: "We add this to your message.", error: "Keep notes under 300 characters." }
    previewTitle: "Your message"
    submit: "Open Messenger with my message"
  message:                              # the text sent to m.me?text=
    greeting: "Hi Zcars, I'm {name}. I'd like a price."
    car: "Car: {car}"
    service: "Service: {service}"
    serviceNotSure: "Service: Not sure yet, please advise"
    notes: "Notes: {notes}"             # line dropped when notes are empty
  ready:
    title: "Your message is ready, {name}"
    text: "Messenger is opening with your message in the box. Attach a photo of your car, then tap Send."
    copied: "It's also copied. If the message box is empty, paste it in."
    again: "Open Messenger again"
    edit: "Edit message"
  manual:
    text: "We couldn't copy it for you. If the message box in Messenger is empty, copy this and paste it in:"
```

### 8.3 Home

```yaml
home:
  seo:
    title: "Car detailing, repaint and coating in Tacloban City | Zcars"
    description: "Detailing, ceramic coating, repaint, body repair, window tint, PMS and undercoating in Sagkahan, Tacloban City. Send a photo on Messenger for a free quote."   # 158 chars
  hero:
    h1: ["Detailing", "Repaint", "Coating"]      # 3 stacked lines; one <h1>
    locality: "Sagkahan, Tacloban City"
    lead: "Send a photo of your car on Messenger for a free quote. We confirm the price when we see the car, before any work starts."
    finishIndexLabel: "All services"
    samples:                                      # labels for the bench panels
      - { project: "toyota-hilux-ceramic-coating-and-repaint", title: "Ceramic coating and repaint", line: "Toyota Hilux" }
      - { project: "nissan-terra-full-package", title: "Coating, tint and interior", line: "Nissan Terra" }
      - { photo: "polish.webp", title: "Machine polishing", line: "In the Sagkahan shop" }
  finishes:
    title: "Eight ways we look after your car"
    lead: "Pick a service to see what's included and the cars we've done it on."
    oneLiners:
      interior-detailing: "Seats, carpets, dash and trim deep cleaned, with odor and bacteria removal."
      exterior-detailing: "Wash, paint decontamination and machine polishing that cuts light scratches."
      ceramic-coating: "We correct the paint first, then coat it to hold the gloss."
      body-repair: "Dents and collision damage fixed, then the panel refinished."
      repaint: "One panel or the whole car, sanded and primed before paint."
      pms: "Preventive maintenance to keep your car in shape between bigger jobs."
      window-tint: "Ceramic tint and Solar Gard film for less heat and glare."
      undercoating: "An underbody coat that protects against rust."
  work:
    title: "From the shop floor"
    lead: "Real cars we worked on in Sagkahan, photographed on our phones."
    beforeAfter:
      title: "Toyota Wigo bumper"
      before: "Before"
      after: "After"
      line: "Body repair and repaint"
  promo:
    title: "Full interior and exterior detailing"
    price: "₱6,299"
    sizes: "For all car sizes"
    includedTitle: "What you get"
    included:
      - "Interior deep clean"
      - "Odor and bacteria removal"
      - "Machine buffing"
      - "Scratch reduction"
      - "Headlight restoration"
      - "Paint protection wax"
    messenger: "Ask for this on Messenger"
    call: "Call to book"
  products:
    title: "Products on our shelf"
  crew:
    title: "Where EVSU students learn the trade"
    text: "Automotive OJT students from EVSU work on real cars in our Sagkahan shop, next to the crew."
    hiringTitle: "We're hiring"
    role: "{name}, {level}"            # "Car painter, Experienced"
    hiringText: "Send us a message with your experience."
    apply: "Apply on Messenger"
  reviews:                              # rendered only when a row has source_url
    title: "What customers told us"
    source: "Read it on {source}"       # Facebook | Google
  visit:
    title: "Visit the shop"
    addressTitle: "Address"
    address: ["Esperas Ave, Sagkahan", "Tacloban City, Leyte 6500"]
    landmark: "Inside Aguz Beer Garden"
    plusCode: "Plus code 6294+3FX Tacloban City"
    hoursTitle: "Hours"
    sunday: "Closed"
    faqTitle: "Good to know"
  faqs:                                  # general, from `faqs` facts
    - q: "Where is the shop?"
      a: "On Esperas Ave in Sagkahan, Tacloban City, inside Aguz Beer Garden. Tap Get directions above and Google Maps takes you there."
    - q: "What products do you use?"
      a: "Products from Menzerna, 3M, Solar Gard, Mobil, Anzahl, Microtex, Timeless and Rocci."
    - q: "How do I get a quote?"
      a: "Send a photo of your car on Messenger or call us. The form on this page writes the message and opens Messenger for you. The quote is free, and we confirm the price when we see the car, before any work starts."
    - q: "Are you open on Sunday?"
      a: "No. We're open Monday to Saturday, 8:00 AM to 5:00 PM."
```

### 8.4 Service pages

The shared template strings:

```yaml
service:
  doneOn: "Done on {vehicles}"
  includedTitle: "What's included"
  sendUsTitle: "What to send us"
  samplesTitle: "{service} we've done"
  faqTitle: "Questions about {service}"   # lower-case service name mid-sentence
  moreTitle: "Other services"
  messenger: "Send a photo on Messenger"
  form: "Write your message here"
```

Per service:

```yaml
interior-detailing:
  seo:
    title: "Interior detailing in Tacloban City | Zcars"
    description: "Interior detailing in Sagkahan, Tacloban City: seats, carpets, dash and trim deep cleaned, with odor and bacteria removal. Free quote from a photo."
  h1: "Interior detailing"
  lead: "We deep clean the inside of your car and take out odors and bacteria. Send a photo of the interior for a free quote."
  included: ["Seats and carpets deep cleaned", "Dash and trim cleaned", "Odor and bacteria removal"]
  faqs:
    - q: "How much does interior detailing cost?"
      a: "Send us a photo of the interior and we reply with a price. The quote is free."
    - q: "Can I get the inside and outside done together?"
      a: "Yes. Ask for the full interior and exterior detailing package."

exterior-detailing:
  seo:
    title: "Exterior detailing in Tacloban City | Zcars"
    description: "Exterior detailing in Sagkahan, Tacloban City: wash, paint decontamination and machine polishing that cuts light scratches. Free quote from a photo."
  h1: "Exterior detailing"
  lead: "We wash and decontaminate the paint, then machine polish it to bring the gloss back and cut light scratches."
  included: ["Wash and paint decontamination", "Machine polishing", "Light scratch reduction"]
  faqs:
    - q: "How much does exterior detailing cost?"
      a: "Send us a photo of your car and we reply with a price. The quote is free."
    - q: "Do you restore cloudy headlights?"
      a: "Yes. Headlight restoration is part of the full interior and exterior detailing package."

ceramic-coating:
  seo:
    title: "Ceramic coating in Tacloban City | Zcars"
    description: "Ceramic coating in Sagkahan, Tacloban City. We correct the paint first, then coat it to hold the gloss. Send a photo to Zcars for a free quote."
  h1: "Ceramic coating"
  lead: "We correct the paint before we coat it, so the coating locks in gloss, not scratches."
  included: ["Paint correction before coating", "Ceramic coat over the corrected paint", "Can be added after a repaint"]
  faqs:
    - q: "How much does ceramic coating cost?"
      a: "Send us a photo of your car for a free quote. We check the paint and confirm the price before any work starts."
    - q: "Can you coat a car you just repainted?"
      a: "Yes. We repainted and ceramic coated the same Toyota Hilux."

body-repair:
  seo:
    title: "Body repair in Tacloban City | Zcars"
    description: "Body repair in Sagkahan, Tacloban City. Dents and collision damage fixed, then the panel refinished. Send photos of the damage for a free quote."
  h1: "Body repair"
  lead: "We fix dents and collision damage, then refinish the panel with professional-grade paint. Send clear photos of the damage for a quote."
  included: ["Dent and collision damage repair", "Panel refinished with professional-grade paint", "Price confirmed before work starts"]
  faqs:
    - q: "Can you quote body repair from a photo?"
      a: "Yes. Send us clear photos of the damage and we reply with a price, then confirm it when we see the car."
    - q: "Do you repaint the panel after the repair?"
      a: "Yes. Repaired panels are refinished with professional-grade paint, like the Toyota Wigo bumper on this page."

repaint:
  seo:
    title: "Car repaint in Tacloban City | Zcars"
    description: "Car repaint in Sagkahan, Tacloban City. One panel or the whole car, sanded and primed before paint. Send a photo to Zcars for a free quote."
  h1: "Repaint"
  lead: "One panel or the whole car. Every repaint starts with proper sanding and primer, so the new paint lasts."
  included: ["Single panel or full-body repaint", "Sanding and primer before paint", "Ceramic coating available after the repaint"]
  faqs:
    - q: "Can you repaint just one panel?"
      a: "Yes. We repaint single panels, like a bumper, or the whole car."
    - q: "How much does a repaint cost?"
      a: "It depends on how many panels need paint. Send us a photo for a free quote."

window-tint:
  seo:
    title: "Window tint in Tacloban City | Zcars"
    description: "Window tint in Sagkahan, Tacloban City, including ceramic tint and Solar Gard film, for less heat and glare. Send your car's make and model for a quote."
  h1: "Window tint"
  lead: "Tint cuts heat and glare inside the cabin. We install ceramic tint and work with Solar Gard window film."
  included: ["Ceramic tint", "Solar Gard window film", "Less heat and glare inside the cabin"]
  faqs:
    - q: "Do you install ceramic tint?"
      a: "Yes. Recent ceramic tint jobs include a Toyota Hilux and a hatchback."
    - q: "How much does window tint cost?"
      a: "It depends on the car and the film. Send us your car's make and model for a free quote."

pms:
  seo:
    title: "PMS in Tacloban City | Zcars"
    description: "PMS (preventive maintenance service) at Zcars in Sagkahan, Tacloban City. Keep your car in shape between bigger jobs. Message us to book."
  h1: "PMS"
  subtitle: "Preventive maintenance service"
  lead: "Preventive maintenance keeps your car in shape between bigger jobs. Send us your car's make, model and mileage and we reply with a price."
  sendUs: ["Make and model", "Mileage", "The year, if you know it"]
  faqs:
    - q: "How do I book a PMS?"
      a: "Message us on Messenger or call us with your car's make, model and mileage."
  heroSampleLabel: { title: "The Sagkahan shop", line: "Zcars crew and EVSU OJT students" }

undercoating:
  seo:
    title: "Undercoating in Tacloban City | Zcars"
    description: "Undercoating in Sagkahan, Tacloban City. An underbody coat that protects your car against rust. Send your car's make and model for a free quote."
  h1: "Undercoating"
  lead: "Undercoating seals the underside of your car against rust. We recently gave a Mitsubishi Colt a rubberized undercoat."
  sendUs: ["Make and model", "The year, if you know it", "A photo of the underside, if you can"]
  faqs:
    - q: "How much does undercoating cost?"
      a: "Send us your car's make and model and we reply with a price. The quote is free."
```

The "Recent" wording in the window-tint FAQ and undercoating lead repeats the owner's own word ("recent tint jobs", "recently"). The dates are unknown (`completed_on` null), so the builder may drop "recent" / "recently" if the review flags it.

### 8.5 404

```yaml
notFound:
  seo:
    title: "Page not found | Zcars"
    description: "This page isn't on the Zcars site. Go back to the home page, see all services, or send a photo of your car on Messenger for a free quote."
  h1: "404"
  text: "This page isn't here. It may have moved, or the link has a typo."
  home: "Back to home"
  services: "See all services"
```

### 8.6 Footer

```yaml
footer:
  visitTitle: "Visit"
  address: ["Esperas Ave, Sagkahan", "Tacloban City, Leyte 6500"]   # same lines as home.visit.address
  landmark: "Inside Aguz Beer Garden"
  hoursTitle: "Hours"
  servicesTitle: "Services"
  contactTitle: "Talk to us"
  copyright: "© {year} Zcars Auto Detailing Garage"
```

## 9. Structured data

- **Every page:** `AutoBodyShop`, a `LocalBusiness` subtype, because repaint, body repair and coating are the core. It replaces a generic `LocalBusiness` while keeping the same subtree. Fields:
  - `@id` `{origin}/#business`, `name`, `url`, `logo` (`/logo.webp`), `image` (`seo.og_image`), `telephone` `+639637457661`.
  - `address` `PostalAddress { streetAddress: "Esperas Ave, Sagkahan", addressLocality: "Tacloban City", addressRegion: "Leyte", postalCode: "6500", addressCountry: "PH" }`.
  - `geo` `{11.217738, 125.0062396}`, `hasMap` (google_maps_url).
  - `openingHoursSpecification` Mon–Sat 08:00–17:00.
  - `sameAs` [facebook_url].
  - `makesOffer`: one `Offer` per service (`itemOffered: Service{name}`, no price), plus the promo `Offer { name, price: 6299, priceCurrency: "PHP" }`.
  - **No** `aggregateRating`, `review`, `foundingDate` or `numberOfEmployees`.
- **Service pages:** add `Service { name, serviceType, provider: {@id business}, url }`, `FAQPage` from the service FAQs, and `BreadcrumbList` (Home → service).
- **Home:** add `FAQPage` from the 4 general FAQs.
- **404:** business only.

## 10. Bans (builders and review check the same list)

1. Eyebrow / kicker labels above any heading.
2. Same-size icon + heading + text cards as structure. Services are a **list**, work is a **photo bench**.
3. Stats or metrics bands, or any number other than the ₱6,299 price, the hours and the phone.
4. Star ratings, review placeholders, "Sample customer", "reviews coming soon".
5. Stock photos (every `services[].photo` except polish.webp); the promo poster image.
6. Dark mode as the page default; near-black + glow; neon edges; glassmorphism (the nav is solid white).
7. Gradient text; any gradient except the one lacquer sheen on blue fields and the gloss-sweep band.
8. Italic or slanted type, chamfered or slanted buttons, speed lines or light-streak overlays.
9. Hex-light, grid, blueprint or stripe background patterns.
10. A coloured `border-left` above 1px on rows or callouts; hard offset shadows; a border + wide shadow on the same element.
11. Carousels or sliders with autoplay; before/after drag sliders; chat widgets; cookie walls.
12. Unicode or emoji as icons. Icons come through the repo's Icon component, max 7 glyphs: messenger, phone, map-pin, arrow-right, camera, check, x (menu close / remove photo).
13. Hype copy (elevate, transform, unleash, seamless, premium experience, world-class, ultimate, "your car deserves"), em dashes, exclamation marks, "Since …", warranty or turnaround promises.
14. Hero entrance animations, opacity or clip reveals above the fold, animated filters on any image, scroll-jacking, `overflow-hidden` ancestors on anything that scrolls horizontally (use `overflow-clip` on page wrappers).
15. Any `aspect-*` panel whose children are all absolute without `w-full` (the 0×0 collapse lesson).
16. Monospace "tech" labels. Section numbers. A 4-column template footer.

## 11. Builder skills

- `impeccable`: read `reference/craft-floor.md` before any UI edit. Skip its a11y lines (global Standard).
- `antislop-ui`.
- `tailwind-color-token` for the 7 new hexes (§5.1).
- Global Standards: Tailwind-first, named tokens, Icon component, `data-qa` on every interactive and asserted element, `defineModel` on the form inputs, one content module for all strings in §8.

## 12. Owner to-dos

1. **Address: resolved.** The Google listing gives Esperas Ave, Sagkahan, inside Aguz Beer Garden; the poster's "Brgy 79 Marasbaras" is contradicted. To-do: update `site.address` in the content to "Esperas Ave, Sagkahan, Tacloban City, Leyte" and fix the poster. The listing's phone number differs from 0963 745 7661 (lead raises it with the owner).
2. **Real photos:**
   - interiors (seats, dash) for interior detailing;
   - a PMS / engine-bay shot;
   - close-ups of gloss and water beading after coating;
   - tint from inside the cabin.
   Shoot in shade or at dusk, with the car filling the frame against the shop wall, landscape, the phone's full resolution (≥1600px wide), and no other cars or wires behind.
3. **Confirm the licence** for the stock service photos, or delete them from storage. The site won't use them either way.
4. **Real reviews:** paste Facebook or Google review links into `reviews` with `source_url`. The site shows them automatically.
5. **Promo end date** for the ₱6,299 package, if there is one.
6. **Warranty text:** write the real terms, or leave it unused (it currently says "Sample text").
7. **Quote-form inbox: resolved.** Nobody reads it, so the form now hands off to Messenger and saves nothing.

## 13. Acceptance (review mode)

Review renders 1440, 768 and 390, first viewport + full page (stitched tiles), for `/`, `/services/repaint`, `/services/pms`, `/services/body-repair` and `/404`.
- **First viewport:** at 1440 and 390, it matches §3.2: the H1, the Messenger action and at least one real job photo are fully visible without scrolling, and the bottom bar works at 390.
- Section order and copy match §6 and §8 verbatim. The tokens are the ones in §5.
- **Side by side:** composites of the build next to Second Skin (structure peer) at 1440 and 390, whole page. The check is whether Zcars explains the offer and the action faster.
- **Measured:**
  - `scrollWidth` at 360 / 390 / 768 / 1440;
  - no 0×0 panels;
  - nowrap labels (buttons, chips, status) fit at 360;
  - the H1 fits at 360 and 1440;
  - photos never display wider than intrinsic ÷ 1.5;
  - the woff2 payload is one file ≤ 100 KB;
  - LCP is not delayed by motion.
- The slot matrix (§6.3) holds on every slug. No stock photo is in the DOM.

## Decisions

| Decision | Options | Choice | Why |
|---|---|---|---|
| Visual world | Sample panels (assigned) · Showroom brochure (my pick) · Single-hue program (competitive challenger) · Dark studio (canon) | **Sample panels**, raised by single-hue commitment, deep section gaps, type economy, marks-for-state and rest fields | Crops the ≤1200px daylight phone photos tight and labelled; owners know paint chips; the brochure needs studio photography the shop lacks |
| Light or dark | Dark luxury (category norm) · Light primer + blue fields | **Light primer + Committed blue** | Use scene: phones in daylight. The logo is opaque on white. Dark-dimmed photos is the category rut |
| Lead channel | Messenger · Call · Form | **Messenger → Call → Messenger composer** | PH norm verified in the teardown; the owner answers there; nobody reads form submissions, so the form writes the Messenger message instead of saving |
| Hero composition | Literal fan deck · Spread samples on a bench | **House panel + bench of 3 askew samples** | The mocked fan hid the photos; the spread shows proof + action in the first viewport at both widths |
| Display face | Mona Sans variable (wdth+wght) · an expanded display + separate text face · keep current faces | **Mona Sans, one variable file (98 KB latin)** | Expanded heavy caps echo the ZCARS wordmark; one request for display and body; not a peer's face (Archivo) |
| Service hero photos | `services[].photo` (mostly stock) · project photos | **Project photos per slot matrix**; PMS uses the shop photo | 6 of 8 service photos are stock comps (licence risk) and not Zcars' work |
| Reviews | Show placeholders · Hide · "Coming soon" | **Hidden until a row has `source_url`**; no star graphic even then | Only real, linked reviews earn a place |
| Before/after | Drag slider · Side-by-side pair | **Side-by-side labelled pair** | The two Wigo photos have different framings |
| Promo | Show the owner poster · Rebuild as a blue panel with a real photo | **Blue panel + polish.webp** | The poster prints a conflicting address; the polish photo shows the "machine buffing" it sells |
| "Alagang Zcars" | Hero tagline · Footer sign-off · Drop | **Footer sign-off** | The owner's own warm phrase; the hero must name the offer in words every visitor reads |
| Stats / warranty | Show · Never | **Never** | Unverified / placeholder content |
| Motion | Entrance animations · Scroll reveals · One gloss sweep | **One gloss sweep (transform overlay) + bench nudge** | The LCP lesson; one authored moment; CSS only |
| Retired `docs/reference/index.html` | Update it · Replace it · Drop it | **Drop it in the build PR. This doc is the contract until the build ships; then DESIGN.md (tokens from the built site) is written at finish and replaces it** | I haven't opened it (barred), so it can't be updated in good faith. A stale contract misleads later agents |
| Icons | Icon per service · Minimal set | **≤7 glyphs, none per service** | Services are named in words. The Phosphor 6-weight bundle cost (lesson) |
| JSON-LD type | LocalBusiness · AutoBodyShop · AutoRepair | **AutoBodyShop** (a LocalBusiness subtype) | Repaint, body and coating are the core; keeps the LocalBusiness requirement |

## Clarifying questions

1. **Address conflict: resolved (h01b).** Esperas Ave, Sagkahan, Tacloban City, inside Aguz Beer Garden (Google listing, coordinates unchanged).
2. **Direction approval: resolved (h01b).** The owner approved Sample panels.
3. **Quote form inbox: resolved (h01b).** Nobody reads submissions, so the form is a Messenger composer (§6.1 S3, §8.2) and the site promises no reply of its own.
