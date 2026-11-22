# Design: site art direction, full build (content in repo files, Phase A + Phase B)

Handoff h02 (rev 3) · 2026-11-23 · Direction: `docs/research/design/site-art-direction-direction.md` (owner-approved "Sample panels", revised h01b; **the direction wins on strings**) · Spec: the orchestrator's scope messages (owner decisions relayed: Messenger composer, Google-listing address, content in repo files, no Supabase). An inferred assumption below is not owner approval.

Supersedes rev 1 and rev 2 of this doc (Phase A only, Supabase facts). Carried over from them unchanged: the template brand contract, the §9 JSON-LD shape, og:image rules, the 404 head, docs/reference retirement.

## Context

What exists today, traced end to end.

**Content today.** It is all Supabase:
- `plugins/content.ts` fetches 12 tables with `@supabase/supabase-js`, zod-parses each row (`parseRow` / `parseRows`), checks the project → service slug refs, and throws one list of problems.
- It resizes every remote photo URL through `resizeImages` (`plugins/images.ts:50`).
- Its `load` hook emits `export const <key> = <json>` for every `TContent` key.
- `env.d.ts:9-24` hand-declares those exports. `env.d.ts:3-7` declares `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
- `loadContent(env)` is called from three places: the virtual module, `plugins/head.ts` (`transformIndexHtml`, `order: "pre"`) and `vite.config.ts` `createSsgOptions` (`includedRoutes` expands `/services/:slug`; `onBeforePageRender` swaps the head for 404 and service pages).

**Client Supabase.**
- `src/services/supabase.ts` (lazy `createClient`) and `src/services/quote.ts` handle the `quotes` insert and the `quote-photos` upload.
- `src/composables/useQuoteForm.ts` has `MAX_PHOTO_BYTES`.

**Precedent.** Before `ac6363f` the repo already had `src/content/*.json` plus per-entry folders (`services/`, `projects/`, `partners/`, `reviews/`), edited by Sveltia CMS:
- They were read with `fs.readFileSync` and zod.
- The slug was the file name.
- Problems were labelled by file.
- Changes triggered a dev `full-reload`.
- See `git show ac6363f^:plugins/content.ts`, lines 24-110 and 202-222.

`.prettierignore` still lists `src/content/**`.

**Images.** `plugins/images.ts`:
- `fetch`es each URL.
- Emits WebP at `[480, 800, 1200]` + intrinsic, capped at 1600 (`:10-11`, `:28`).
- Serves the files from memory in dev (`:73-87`) and emits them in `generateBundle` (`:88-96`).
- Returns `{ src, srcset }` keyed by source URL.
- `src/components/Base/Image.vue` looks them up in `images[src]`.

**Hours.**
- `src/utils/hours.ts` has `WEEKDAY_NAMES`, `getOpenStatus` and `getWeekSchedule`. `getWeekSchedule` hard-codes the label `"Closed"` at `:91`.
- `src/utils/hours/getHoursSummary.ts` filters `label !== "Closed"` and prints full day names.
- `src/composables/useOpenNow.ts:16-28` hard-codes the status strings.
- `scripts/hours.check.ts` asserts on them.

**Promos.** `src/composables/usePromos.ts` re-checks `starts_on` / `ends_on` against Manila "today" after mount.

**Head.** `plugins/head.ts`:
- `renderTags`, `getBusiness` (AutoBodyShop), `preloadHeroImage` (uses `HERO_PHOTO.sizes`, `src/constants/hero.ts`).
- Home / service / 404 renderers.
- `replaceServiceHead({ html, content, slug, siteUrl })` and `replaceNotFoundHead(html, content)`.

**Fonts and icons.**
- `src/main.ts:1-4` imports Saira and Barlow.
- `@phosphor-icons/vue` and `motion-v` are used only by old components and `src/constants/motion.ts`.
- `index.html:7` holds the `<!--zcars-head-->` placeholder.

**Lint guard.** `eslint.config.js:143-160` bans `zod` and value imports from `@/types` in `src/**/*.vue`, `src/composables/**`, `src/utils/**`.

**Netlify.** `netlify.toml` has the build command, `publish = "dist"` and the `/services` → `/` redirect. Nothing in it is Supabase-specific.

**README.**
- `README.md:5` holds the docs/reference contract sentence.
- `:16` is the Quick start Supabase note.
- `:36-75` is "Content: Supabase", "Images" and "One-time setup (owner)" (build hook + vault secret).
- `:79` is Deploy env vars.
- `:94` is a Troubleshooting row.

**Seed.**
- `docs/research/facts/content-snapshot.json` holds 12 tables: 8 services, 9 projects, 8 partners, 2 hiring roles, 6 hour rows, 2 promos (one expired), 3 sample reviews, 2 stats.
- Every photo is a public `uploads` storage URL.

**Premise check.**
- The direction and the brief agree with the code on every point the design relies on.
- One finding changes a direction number. Fontsource's `wdth.css` maps `₱` (U+20B1) to the **latin-ext** face (`unicode-range … U+20AD-20C0`, checked in the published `wdth.css`, 2026-11-23). The home promo price would pull a second woff2 (32.8 KB) on top of the 98.1 KB latin one, which breaks §13 "one file ≤ 100 KB". D17 handles it.

## Decisions

| # | Decision | Options | Choice | Why |
|---|---|---|---|---|
| D1 | Content file format | YAML (`yaml` devDep) · JSON (native) | **JSON** | `JSON.parse` is stdlib: no dependency, and no YAML type coercion (`6500` → number, `08:00` → sexagesimal under 1.1 parsers). The repo's own Sveltia precedent used JSON, Sveltia edits JSON natively, and zod issue paths map 1:1 to JSON paths. Switching later costs one parse line in the loader. |
| D2 | Folder and file layout | one file per domain holding a list · one file per entry for entities + singletons for the rest | **`src/content/`**:<br>• entity folders `services/`, `projects/`, `partners/`, `promos/`, `reviews/` with one `<slug>.json` each;<br>• singletons `site.json`, `hiring.json`, `photos.json`, `copy/{layout,quote,home,service,not-found}.json` | One entry per file is what Decap and Sveltia folder collections expect: the slug is the file name, so slugs are unique by construction, a git diff is one entry, and a GitHub edit is a small file. It matches the precedent. Small lists of plain values (hours, hiring roles) stay inside a singleton. |
| D3 | Order of folder entries | file-name order · `position` field | **`position` (int ≥ 1), then slug**. Partners sort by `name`. | A folder has no order. The build sorts (the build is the backend: `Standards.md §Principles "frontend is display-only"`). Same ORDER BYs as the old Supabase queries. |
| D4 | Where per-service copy lives | page copy keyed by slug (cross-ref check) · inside `services/<slug>.json` | **Inside the service file**: `oneLiner`, `seo`, `lead`, `included` / `sendUs`, `faqs`, `hero` samples | One service = one file, so adding a service is one file. The "copy key → service slug" check disappears by construction. The cross-refs left are checked (D7). |
| D5 | Facts inside copy strings | literal strings · `{key}` templates | **Pure-fact strings are dropped and rendered from the fact. Labels that wrap a fact become `TTemplate<K>` with an exact placeholder set. Prose (leads, step text, FAQ answers) stays the owner's literal words.** | One source per fact: a phone change in `site.json` updates every label and the tel link together. Typing is probe-verified (rev 2): a missing or extra key is a compile error, and a typo'd placeholder fails the build. |
| D6 | Derived data (service `doneOn`, `thumb`, sample groups, resolved hero samples, project service titles, home `work` group, expired promos) | client utils / computeds · build-time root `contentSchema.transform` | **Build time, in the root transform.** Components only render. | `Standards.md §Principles "frontend is display-only"`: joins, partitions and sorting belong to the backend, and here the build is the backend. The transform is pure (no fs), typed by inference. Its cross-ref failures are `ctx.issues` with paths. **Probe-verified** this run (zod 4.6.5: issue paths `services.0.hero.0`, output `photo: string`, 0 type errors; the probe was deleted). |
| D7 | Content validation | per-file only · per-file + cross-ref + file existence | **All three, collected into one error listing `src/content/<file>: <path>: <message>`.**<br>• Cross-refs: project → service slugs, sample → project slug, hero sample needs a project or photo + title + line.<br>• Every photo path exists.<br>• Every `photos.json` entry exists.<br>• File names are valid slugs.<br>• SEO title ≤ 60, description ≤ 160.<br>• Templates have exact placeholders.<br>• A service has exactly one of `included` / `sendUs`. | The brief requires it. Zod runs the transform only after the shape is valid, so the owner sees shape errors first, then cross-ref errors. That's acceptable: both name the file. |
| D8 | Where photo originals live | `public/uploads` (old Sveltia media folder) · `src/content/photos/` | **`src/content/photos/`.** Content refers to `photos/<file>`. | `public/` is copied raw into `dist`, so every original would ship unused next to its derivatives. Under `src/content` the originals only feed sharp. A future CMS sets `media_folder: src/content/photos`, `public_folder: photos`. |
| D9 | Which photos the build processes | hand-listed photo fields (precedent `checkImage` calls) · a generic walk | **The loader walks each raw content file and collects every string matching `PHOTO_PATH`** (`/^photos\/[a-z0-9][a-z0-9-]*\.(webp\|jpe?g\|png\|svg)$/`). `photos.json` is excluded from the walk. | A new photo field is picked up with no list to keep in sync (`Standards.md §Principles "Fix the cause"`: no hand-kept lists). Unreferenced uploads are not processed. |
| D10 | Per-photo `object-position` (§5.4) | code constant keyed by file name · a `{ src, position }` object at every reference · `photos.json` metadata | **`photos.json`: `{ photos: [{ src, position }] }`.** A missing entry means `50% 50%`. The loader folds it into `TImage.position`. | One source per photo (polish.webp is referenced 3 times). Photo refs stay plain strings, which is what a CMS image widget stores. A code constant would silently break on a CMS rename. |
| D11 | Display cap "≤ intrinsic ÷ 1.5" (§5.4.2) | per-slot max-width classes · data-driven | **`TImage.width` (intrinsic, after autoOrient).** `BasePhoto` caps its own `max-width` at `width / 1.5`. | Holds for photos the CMS adds later, without a code change. |
| D12 | Derivatives | committed WebP · build-time from originals | **Build time** (sharp, as today):<br>• widths `[360, 600, 900]` below intrinsic, plus `min(intrinsic, 1200)`;<br>• quality 60, effort 6;<br>• emitted under `/images/content/`. | The CMS uploads one original and the build makes the rest. The brief keeps `plugins/images.ts`. "Committed" in the direction §5.4.5 reads as "fixed widths", not files in git. |
| D13 | SVG partner logos | rasterize · pass through | **Pass through**: emit the SVG under a hashed name, `srcset` undefined, width/height from sharp metadata | Logos stay vector, and one media folder serves both. |
| D14 | Clipboard API | VueUse `useClipboard` (the brief's hint) · `navigator.clipboard.writeText` in try/catch | **`navigator.clipboard.writeText`** behind `copyText(text): Promise<boolean>` | VueUse 12.8.2 catches a `writeText` rejection, falls back to `execCommand` and sets `copied = true` whatever happens (`node_modules/@vueuse/core/index.mjs:1665-1681`). So the §6.1 "clipboard unavailable (the write throws or the API is missing)" state can't be detected through it. The platform API reports both cases exactly. **Flagged for the orchestrator**: say so if the owner specifically wants VueUse. |
| D15 | Copy + open order in the submit click | open, then copy · copy, then open · start the copy, open, then await | **`const copying = copyText(message); window.open(link, "_blank", "noopener"); phase = "ready"; isCopied = await copying`** | `writeText` must be called while the document still has focus and the click's activation. `window.open` must run synchronously in the click so popup blockers allow it. Calling `writeText` first (not awaited) satisfies both. |
| D16 | Composer validation | HTML `required` / `maxlength` · a pure util | **`getQuoteErrors(draft, copy)`**: name and car required (after trim), notes ≤ 300 (`QUOTE_NOTES_MAX`). It runs on submit, then live on every input once a submit has been tried. Submit stays enabled. No `maxlength` attribute. | Matches §6.1 "submit stays enabled and re-validates". A `maxlength` attribute would make the §8.2 notes error unreachable. |
| D17 | Font loading | `@fontsource-variable/mona-sans/wdth.css` · our own `@font-face` for the latin wdth file only | **Our own `@font-face`** in `src/assets/style.scss` (family `"Mona Sans"`, `font-weight: 200 900`, `font-stretch: 75% 125%`, `font-display: swap`), pointing at the package's `files/mona-sans-latin-wdth-normal.woff2`. One `<link rel="preload" as="font" type="font/woff2" crossorigin>` in `index.html` to the same file. Remove both `@fontsource/*` packages. | `wdth.css` would fetch latin-ext for `₱` (see Premise check), which breaks §13. With latin only, `₱` renders in the `system-ui` fallback. **Flagged**: if review rejects how the fallback `₱` looks next to the display-size digits, add the latin-ext face (+32.8 KB, a second file) and amend §13. |
| D18 | Icons | keep `@phosphor-icons/vue` · one `BaseIcon` + a 7-glyph path map | **`BaseIcon { name: TIconName }`** rendering one `<svg viewBox="0 0 256 256"><path :d></svg>` from `ICON_PATHS` (Phosphor *regular* path data, MIT). Remove `@phosphor-icons/vue`. | §10.12 allows ≤ 7 glyphs. Each Phosphor component ships all 6 weights (Learnings: phosphor-icons-vue bundle bloat). The global Icon-component rule is kept: the svg lives only inside `BaseIcon`. |
| D19 | Motion | keep `motion-v` · CSS only | **CSS only.** Gloss sweep: a `.gloss` component class (`::after` transform keyframes, `motion-safe`). Bench nudge and press: Tailwind `motion-safe:` utilities. Remove `motion-v` and `src/constants/motion.ts`. | §3.3 is transform-only and has no entrance animations (Learnings: motion-v prerenders `opacity:0`, which ties LCP to hydration). |
| D20 | Action bar trigger (S2) | `document.getElementById` · a shared anchor ref | **`useActionBarAnchor()`** returns one module-level `shallowRef<HTMLElement>()`. The hero's label strip binds it as a template ref. `LayoutActionBar` observes it with VueUse `useIntersectionObserver` and shows once the strip has scrolled above the viewport. With no anchor bound it shows. | Typed and greppable, with no id string shared between two files. It's UI plumbing, so a composable, not a store (`Standards.md §State management`). |
| D21 | Status strings and hours text | hard-coded in `useOpenNow` / `getWeekSchedule` · copy | **`layoutCopy.status` templates.** `hoursStatic` is **derived**: `getHoursSummary(site.hours, (day) => day)` gives "Mon to Sat, 8:00 AM to 5:00 PM". `getWeekSchedule` returns `ranges: string[]` with no "Closed" literal, and the view shows `homeCopy.visit.closed` when the list is empty. | No copy outside the content module. Hours have one source. |
| D22 | Promo price | `price_label` string (rev 2 parsed it) · integer | **`price: 6299`** (PHP), rendered with `formatPrice` (`src/utils/price.ts`, `en-PH` → "₱6,299"). JSON-LD uses it as is. | A number is the fact. The rev-2 label parser goes away. |
| D23 | Expired promos | client filter only · build drop + client re-check | **The build drops promos whose `endsOn` is before `builtOn`. The client keeps `usePromos` re-checking after mount** with `isPromoActive`, the same util the build uses. | A static page outlives its build day. This is the existing behaviour, now with one shared predicate. |
| D24 | Review shape | the old row shape · minimal | **`{ position, name, vehicle, quote ≤ 400, source: "facebook" \| "google", sourceUrl: https }`, all required.** Ship no `reviews/` folder (the loader reads a missing folder as `[]`). | The brief: an empty list, with the source URL required. Rating and date are never shown (§6.2 H9, §9). |
| D25 | Before/after label | home copy literal · on the project | **`project.before?: { photo, title, line }`.** "Before" / "After" go in `layoutCopy.pair`. | The pair shows on home, `/services/body-repair` and `/services/repaint`, and the label belongs to the Wigo job, not to one page. |
| D26 | Service hero samples (§6.3 matrix) | computed from projects · curated | **Curated `hero: TSampleRef[]` (1–2) per service.** A ref is `{ project?, photo?, title?, line? }`, and the build resolves it to `{ photo, title, line }` (photo defaults to the project's first photo, title to its title, line to its vehicle). The home hero uses the same ref type. | The matrix isn't derivable (exterior uses polish.webp; ceramic's hero order differs from P3). The labels come from facts unless the direction gives them (home §8.3, PMS §8.4). |
| D27 | Head + JSON-LD | (rev 2 design, kept) | One `@graph` per page:<br>• `AutoBodyShop` with `makesOffer` = one Offer per service + one per promo active at build;<br>• Service + FAQPage + BreadcrumbList on service pages;<br>• FAQPage on home;<br>• the business node only on 404, which gets `noindex` and no canonical/OG. | `og:image`: the site `ogImage` on home, the service's first hero sample on service pages, never stock. |
| D28 | Supabase | (binding) | **All gone from code.** Delete `src/services/**`. Remove `@supabase/supabase-js`, the `VITE_SUPABASE_*` keys in `env.d.ts` and `.env.example`, the README Supabase sections and the "One-time setup". `netlify.toml` is unchanged (nothing Supabase in it). | Brief. The build needs no Supabase env. `VITE_SITE_URL` stays. |
| D29 | Content imports in the client | trust convention · lint | **Add a pattern to `eslint.config.js:143` banning `@/content/*` and `**/content/**/*.json`** | Everything goes through the validated loader. |
| D30 | SEO strings in the client bundle | a projection in the virtual module · ship them | **Ship them** (~1 KB raw) | `virtual:content` keeps exporting whole content keys. A projection layer costs more than the bytes it saves. |

## Content model

### Folder

```text
src/content/
  site.json                 facts + hours (singleton)
  hiring.json               { roles: [...] }
  photos.json               { photos: [{ src, position }] }  (focal points)
  services/<slug>.json      8 entries
  projects/<slug>.json      9 entries
  partners/<slug>.json      8 entries
  promos/<slug>.json        1 entry (the expired "Free inspection" promo is not seeded)
  reviews/<slug>.json       folder absent today: []
  copy/layout.json          §8.1 + §8.6 (shell: nav, actions, status, finish index, address labels, pair, footer)
  copy/quote.json           §8.2
  copy/home.json            §8.3 (minus fact strings and per-service one-liners)
  copy/service.json         §8.4 shared template strings
  copy/not-found.json       §8.5
  photos/*.webp|*.svg       21 originals
```

Keys are camelCase: these are our files, not DB columns (`Standards.md §Code style "Name casing"`). The loader injects `slug` from the file name into each folder entry before validation.

### Seed (one-time; no seed script is committed)

- **Facts.** Facts come from `docs/research/facts/content-snapshot.json`; strings come from the direction §8, which wins.
- **Address.** The address is the Google listing (D8 of the brief):
  - `streetAddress` "Esperas Ave, Sagkahan", `locality` "Sagkahan, Tacloban City", `city` "Tacloban City", `region` "Leyte", `postalCode` "6500";
  - `plusCode` "6294+3FX", `landmark` "Aguz Beer Garden";
  - latitude, longitude, `googleMapsUrl` and `mapQuery` as in the snapshot.
- **Hours.** The 6 hour rows collapse to one `{ days: [Mon…Sat], opens: "08:00", closes: "17:00" }`.
- **Dropped.** `stats`, `home.warranty_*`, the 3 sample reviews, the expired promo, the snapshot's `services[].photo` / `icon` / `price_*` / `summary` / `intro`, and the promo poster.
- **Photos.** Download these 21 originals from the public `uploads` bucket into `src/content/photos/`:
  - `hilux-red`, `terra`, `hilux-white`, `hatchback-tint`, `montero`, `sedan-bumper`, `repaint`, `colt-undercoat`, `wigo-after`, `wigo-before`, `polish`, `ojt`, `og-image` (`.webp`);
  - `3m`, `anzahl`, `menzerna`, `microtex`, `mobil`, `rocci`, `solar-gard`, `timeless` (`.svg`).

  This is a read of public URLs only. The Supabase project itself is never touched.
- **`photos.json`.** The 11 positions from §5.4.

## Units

Layers per `Standards.md §Files & output`: types + zod in `src/types/<domain>.ts`, one util per file, constants in `src/constants/<domain>.ts`, UI-kit primitives in `components/Base`.

### Build side

| unit | responsibility | layer | status (path) |
|---|---|---|---|
| content loader | read `src/content` → raw; parse; map issues to files; walk photo refs; check existence; resize; cache; serve `virtual:content`; dev watch → reset cache + invalidate + full-reload | plugin | **changed** `plugins/content.ts` (no fetch, no env) |
| image pipeline | local file → WebP derivatives (or SVG passthrough); `TImage` with width/height/position; dev middleware; emit | plugin | **changed** `plugins/images.ts` |
| head | per-page meta + JSON-LD + hero preload from `TContent` | plugin | **changed** `plugins/head.ts` |
| sitemap | unchanged contract (`loadContent()` without env) | plugin | **changed (call only)** `plugins/sitemap.ts` |
| SSG options | `loadContent()` without env; `VITE_SITE_URL` guard unchanged | config | **changed** `vite.config.ts` |
| root schema + `TContent` | shared primitives, `PHOTO_PATH`, `templateSchema`, `sampleRefSchema`, root `contentSchema` with the deriving transform | types | **changed** `src/types/content.ts` |
| per-domain schemas | `site`, `service` (+ `serviceCopySchema`), `project`, `partner`, `promo`, `review`, `hiring`, `image` (+ `photosSchema`), `seo`, `faq`, `layout`, `quote` (+ `quoteCopySchema` + composer types), `home`, `notFound`, `icon` | types | **changed** most; **new** `layout.ts`, `notFound.ts`, `icon.ts`; **deleted** `stat.ts` |
| hours check | assert the new `getWeekSchedule` / `getHoursSummary` shape | script | **changed** `scripts/hours.check.ts` |
| quote check | assert `buildQuoteMessage` (all 4 line rules), `getQuoteErrors`, `fillTemplate` | script | **new** `scripts/quote.check.ts` + `check:quote` npm script |

### Client side: logic

| unit | responsibility | layer | status (path) |
|---|---|---|---|
| `useOpenNow` | live status, `today`, and a label from `layoutCopy.status` (prerender: derived `hoursStatic`) | composable | **changed** |
| `usePromos` | `featuredPromo` = first `isPromoActive(promo, today)` | composable | **changed** (camelCase fields, shared predicate) |
| `useActionBarAnchor` | a module-level anchor ref (D20) | composable | **new** |
| `fillTemplate` | fill a `TTemplate<K>` | util `strings/` | **new** |
| `collapseWhitespace` | trim and collapse inner whitespace | util `strings/` | **new** |
| `buildQuoteMessage` | the §6.1 message from a draft | util `quote/` | **new** |
| `getQuoteErrors` | field → error copy | util `quote/` | **new** |
| `getMessengerLink` | `${messengerUrl}?text=${encodeURIComponent(text)}` | util `link/` | **new** |
| `copyText` | clipboard write → `boolean` | util `clipboard/` | **new** |
| `isPromoActive` | the date predicate, shared with the loader | util `promo/` | **new** (extracted from `usePromos`) |
| `getWeekSchedule`, `getHoursSummary` | `ranges[]`; injectable day format | util | **changed** |
| `getServicePath`, `getLinkAttrs`, `formatPrice`, `toMidSentence`, `getTodayInManila`, `getOpenStatus`, `WEEKDAY_NAMES` | as today | util | **reused** |
| `ICON_PATHS` | `Record<TIconName, string>` | constants `icon.ts` | **new** |
| `HERO_SAMPLE_SIZES` | the one `sizes` string shared by the hero img and the head preload | constants `hero.ts` | **changed** (replaces `HERO_PHOTO`) |
| `SECTION_ID` | `{ finishes, work, visit, quote }` for anchors and nav | constants `section.ts` | **changed** (old class strings go) |
| `QUOTE_NOTES_MAX` | 300 | constants `quote.ts` | **new** (replaces `form.ts`) |
| `LOGO_PATH` | `/logo.webp` | constants `brand.ts` | **reused** |

Utils that `plugins/*` or `scripts/*` import (`isPromoActive`, `fillTemplate`, `getHoursSummary`, `buildQuoteMessage`, and their own deps) **keep explicit relative imports**. Node and the config bundle don't see auto-imports (`Standards.md §Dependencies "Check the auto-import config"`, the runner exemption).

### Client side: components

Every file under `src/components/**` today is deleted (list under Deletions). New tree (directoryAsNamespace + collapseSamePrefixes names in brackets):

| unit | responsibility | layer |
|---|---|---|
| `Base/Icon.vue` [BaseIcon] | one glyph from `ICON_PATHS`, `currentColor` | Base |
| `Base/Button.vue` [BaseButton] | `<a>` (with `getLinkAttrs`) when `href`, else `<button>`; tones; optional leading icon; press scale | Base |
| `Base/Panel.vue` [BasePanel] | `rounded-2xl` panel: white label panel or blue lacquer field (sheen, white text); optional raised shadow | Base |
| `Base/Photo.vue` [BasePhoto] | `<img>` from `images[src]`: `srcset`, `sizes`, `object-position`, the ÷1.5 cap, the §5.4.3 grade, and load mode (priority / eager / lazy) | Base (reads the `images` registry, like today's `BaseImage`) |
| `Base/Sample.vue` [BaseSample] | sample panel: an aspect-locked `BasePhoto` (`w-full`, Learnings 0×0) plus a white label strip (title + line + slot), tilt, raised, nudge, gloss | Base |
| `Base/ChipGroup.vue` [BaseChipGroup] | generic single-select chips | Base |
| `Base/Field.vue`, `Base/Input.vue`, `Base/Textarea.vue` | label / optional tag / help / error wrapper; text controls with an error border | Base |
| `Base/Details.vue` [BaseDetails] | one `<details>` row on a white strip | Base |
| `Base/Container.vue` [BaseContainer] | `max-w-page` + px-3 / px-12 | Base |
| `Layout/Nav/index.vue` [LayoutNav] | S1; owns `isSheetOpen` | Layout |
| `Layout/Nav/Sheet.vue` [LayoutNavSheet] | phone menu sheet under the bar: 3 links, phone, Facebook; closes on a link, Esc (`onKeyStroke`) and outside click (`onClickOutside`) | Layout |
| `Layout/ActionBar.vue` [LayoutActionBar] | S2 (`lg:hidden`) | Layout |
| `Layout/Footer.vue` [LayoutFooter] | S4 | Layout |
| `Layout/OpenStatus.vue` [LayoutOpenStatus] | status dot + `useOpenNow().label` | Layout |
| `Hero/index.vue` [Hero] | house panel (7/12) + bench (5/12) → phone: panel then rail; label strip (Messenger, Call, status, `actions` slot) bound to the action-bar anchor; one gloss pass 300 ms after load | shared section (home P1-like H1, service P1) |
| `Hero/Bench.vue` [HeroBench] | 1–3 askew `BaseSample`s at ≥ lg, a scroll-snap rail (62%) below; sample 0 is `priority` | shared section |
| `Finish/List.vue` [FinishList] | finish index rows, `full` (thumb, name, one-liner, Done on, arrow) or `compact` | shared (H2, P6, N1) |
| `Work/Grid.vue` [WorkGrid] | bench grid of 4:5 project samples with title · vehicle · service links | shared (H3, P3) |
| `Work/Pair.vue` [WorkPair] | before/after labelled pair (−2° / +2°) | shared (H3, P3) |
| `Quote/index.vue` [Quote] | S3 section: H2, lead, 3 steps, alternatives, composer panel | shared (H7, P5) |
| `Quote/Composer.vue` [QuoteComposer] | form ↔ ready state machine; owns the draft | shared |
| `Quote/Ready.vue` [QuoteReady] | ready panel: copied line or manual box (the text is selected so the visitor can copy it), again link, edit | shared |
| `Home/Finishes.vue`, `Home/Work.vue`, `Home/Reviews.vue`, `Home/Promo.vue`, `Home/Products.vue`, `Home/Crew.vue`, `Home/Visit/index.vue` (+ `Home/Visit/Hours.vue`) | H2–H6, H8, H9 | page sections |
| `Service/Included.vue`, `Service/Samples.vue`, `Service/Faq.vue`, `Service/More.vue` | P2, P3, P4, P6 | page sections |
| `src/pages/index.vue`, `src/pages/services/[slug].vue`, `src/pages/[...path].vue` | compose blocks in §6 order; own which data goes to shared sections | pages (**changed**) |
| `src/App.vue` | `LayoutNav` · `RouterView` · `LayoutFooter` · `LayoutActionBar` | **changed** |

**Data rule.** Sections may read copy and site facts from `virtual:content` directly. Entity data that differs per page goes in through props from the page: hero samples, the services for `FinishList`, the projects for `WorkGrid` / `WorkPair`, and the pre-selected service for `Quote`. Base components never import `virtual:content`. The one exception is `BasePhoto` reading the `images` registry.

### Styling (tokens), `tailwind.config.js` + `src/assets/style.scss`

- **Colors.** Replace the `theme.extend` colors with the §5.1 tokens: `blueGrotto`, `frenchBlue`, `windsorBlue`, `snowCream`, `splashyBlue`, `darkHeather`, `bohoRed`. `white` is native.
  - Run the 7 hexes through `tailwind-color-token`.
  - Delete the CSS-variable colors and the `.night` / `.streaks` / `:root` vars.
- **Type.** `fontFamily.sans: ["Mona Sans", "system-ui", "sans-serif"]`, then the §5.2 steps:
  - `fontSize` `display`, `heading`, `title`, `lead`, `body`, `label`: size, lineHeight, letterSpacing, fontWeight;
  - a `stretch-{100,108,112,125}` utility set (`plugin` + `matchUtilities` on `font-stretch`), because Tailwind 3 has no font-stretch utility.
- **Layout and effects.** `maxWidth.page: "1344px"`, `borderRadius.panelSm: "10px"`, `boxShadow.panel` (§5.3), `backgroundImage.lacquer` (§5.1), `keyframes.gloss`.
  - Delete `screens.desk`: §3 uses Tailwind's `lg` (1024).
  - Delete the old fontSize, animation and `spacing.nav` entries.
- **Base layer.** `@font-face` (D17), `::selection`, caret, scrollbar, underline offset 3px, body `bg-snowCream text-windsorBlue`.
- **Component layer.** Only `.gloss` (§3.3 sweep). Nothing else custom.

## Contracts

### Content types (`src/types/*`, zod in, inferred T out)

```ts
// content.ts: shared primitives (slugSchema, textSchema, httpsUrlSchema reused)
export const PHOTO_PATH = /^photos\/[a-z0-9][a-z0-9-]*\.(webp|jpe?g|png|svg)$/;
export const photoPathSchema = z.string().regex(PHOTO_PATH);
export const positionSchema = z.number().int().min(1);
export const isoDateSchema = z.iso.date();
export type TTemplate<K extends string> = string & z.$brand<K>;
export const templateSchema = <K extends string>(...keys: K[]) => /* textSchema.refine(exact {placeholder} set = keys).brand<K>() */;
export const sampleRefSchema = z.object({ project: slugSchema.optional(), photo: photoPathSchema.optional(), title: textSchema.optional(), line: textSchema.optional() });
export type TSample = { photo: string; title: string; line: string };

// image.ts
export const photosSchema = z.object({ photos: z.array(z.object({ src: photoPathSchema, position: z.string().regex(/^\d{1,3}% \d{1,3}%$/) })) });
export type TImage = { src: string; srcset?: string; width: number; height: number; position: string };

// seo.ts
export const seoSchema = z.object({ title: textSchema.max(60), description: textSchema.max(160) });

// faq.ts (reused)
export const faqItemSchema = z.object({ question: textSchema, answer: textSchema.max(800) });

// site.ts
export const hoursEntrySchema = z.object({ days: z.array(weekdaySchema).min(1), opens: timeSchema, closes: timeSchema });
export const siteSchema = z.object({
  name, phoneDisplay, phoneE164 /* /^\+639\d{9}$/ */, messengerUrl, facebookUrl, googleMapsUrl /* https */,
  streetAddress, locality, city, region, postalCode /* /^\d{4}$/ */, plusCode, landmark, mapQuery,
  latitude, longitude /* number */, ogImage: photoPathSchema, hours: z.array(hoursEntrySchema).min(1),
}).transform((site) => ({ ...site, telHref, mapEmbedUrl, mapDirectionsUrl, addressLines: [site.streetAddress, `${city}, ${region} ${postalCode}`] }));

// service.ts (slug injected from the file name)
export const serviceSchema = z.object({
  slug: slugSchema, position: positionSchema, title: textSchema, subtitle: textSchema.optional(),
  oneLiner: textSchema.max(140), seo: seoSchema, lead: textSchema,
  included: z.array(textSchema).default([]), sendUs: z.array(textSchema).default([]),
  faqs: z.array(faqItemSchema).min(1), hero: z.array(sampleRefSchema).min(1).max(2),
}).refine(({ included, sendUs }) => (included.length > 0) !== (sendUs.length > 0), "Fill either included or sendUs, not both");

// project.ts
export const projectSchema = z.object({
  slug: slugSchema, position: positionSchema, title: textSchema, vehicle: textSchema,
  services: z.array(slugSchema).min(1), photos: z.array(photoPathSchema).min(1),
  before: z.object({ photo: photoPathSchema, title: textSchema, line: textSchema }).optional(),
});

// partner.ts
export const partnerSchema = z.object({ slug: slugSchema, name: textSchema, logo: photoPathSchema });

// promo.ts
export const promoSchema = z.object({
  slug: slugSchema, position: positionSchema, title: textSchema.max(60), price: z.number().int().positive(),
  sizes: textSchema, included: z.array(textSchema).min(1).max(8), photo: photoPathSchema,
  startsOn: isoDateSchema.optional(), endsOn: isoDateSchema.optional(),
});

// review.ts
export const reviewSchema = z.object({
  slug: slugSchema, position: positionSchema, name: textSchema, vehicle: textSchema, quote: textSchema.max(400),
  source: z.enum(["facebook", "google"]), sourceUrl: httpsUrlSchema,
});
export const REVIEW_SOURCE_LABEL: Record<TReview["source"], string> = { facebook: "Facebook", google: "Google" };

// hiring.ts
export const hiringSchema = z.object({ roles: z.array(z.object({ name: textSchema, level: textSchema })) });
```

### Copy schemas (strings verbatim from §8; T = `templateSchema`)

```ts
// layout.ts  (copy/layout.json)
nav: { services, work, visit, message, menu, close }                       // nav.phone dropped → site.phoneDisplay
actions: { messengerPrimary, call: T("phone"), callShort, photoForm, directions, openMaps, facebook }
status: { openNow: T("closes"), opensLater: T("opens"), closedNext: T("day", "opens") }   // hoursStatic derived (D21)
finishIndex: { doneOn: T("vehicles"), more: T("service") }                 // also the service P1 "Done on" line
address: { landmark: T("landmark"), plusCode: T("plusCode", "city") }     // "Inside {landmark}", "Plus code {plusCode} {city}"
pair: { before, after }
footer: { visitTitle, hoursTitle, servicesTitle, contactTitle, copyright: T("year", "name"), signOff }

// quote.ts  (copy/quote.json)
title, lead, steps: [{ title, text }] (length 3), alternativesTitle,
form: { legend, name: { label, placeholder, error }, car: { label, placeholder, help, error },
        service: { label, optional, notSure }, notes: { label, optional, placeholder, help, error }, previewTitle, submit },
message: { greeting: T("name"), car: T("car"), service: T("service"), serviceNotSure, notes: T("notes") },
ready: { title: T("name"), text, copied, again, edit }, manual: { text }

// home.ts  (copy/home.json)
seo, hero: { lines: [text, text, text], lead, finishIndexLabel, samples: sampleRef[] (length 3) },   // locality → site.locality
finishes: { title, lead }, work: { title, lead }, promo: { includedTitle, messenger, call },
products: { title }, crew: { title, text, photo: photoPath, hiringTitle, role: T("name", "level"), hiringText, apply },
reviews: { title, source: T("source") }, visit: { title, addressTitle, hoursTitle, closed, faqTitle },
faqs: faqItem[] (min 1)

// service.ts  (copy/service.json)
includedTitle, sendUsTitle, samplesTitle: T("service"), faqTitle: T("service"), moreTitle, messenger, form

// notFound.ts  (copy/not-found.json)
seo, h1, text, home, services                                              // 3rd action = layoutCopy.actions.messengerPrimary
```

Where §8 strings moved: `home.finishes.oneLiners` → `services/*.json oneLiner`, `home.promo.{title,price,sizes,included}` → `promos/*.json`, `home.work.beforeAfter` → `project.before` + `layoutCopy.pair`, `§8.4 <slug>.*` → `services/<slug>.json`, `pms.heroSampleLabel` → `services/pms.json hero[0]`, `brand.name` / `nav.phone` / `home.visit.address|landmark|plusCode` / `footer.address|landmark` → site facts + `layoutCopy.address`.

### Root schema and `TContent`

```ts
// content.ts
export const contentSchema = z.object({
  site: siteSchema, hiring: hiringSchema, photos: photosSchema,
  services: z.array(serviceSchema).min(1), projects: z.array(projectSchema), partners: z.array(partnerSchema),
  promos: z.array(promoSchema), reviews: z.array(reviewSchema),
  layoutCopy: layoutCopySchema, quoteCopy: quoteCopySchema, homeCopy: homeCopySchema,
  serviceCopy: serviceCopySchema, notFoundCopy: notFoundCopySchema, builtOn: isoDateSchema,
}).transform((raw, ctx) => ({ /* see "Derivations" */ }));

export type TContent = Omit<z.output<typeof contentSchema>, "photos"> & { images: Partial<Record<string, TImage>>; work: TProjectGroup };
export type TService = TContent["services"][number];
export type TProject = TContent["projects"][number];
export type TPairProject = TProject & { before: NonNullable<TProject["before"]> };
export type TProjectGroup = { pair?: TPairProject; bench: TProject[] };
```

**Derivations** (inside the transform; a failed ref is a `ctx.issues.push({ code: "custom", path, message, input })`):

- Services, projects, promos and reviews are sorted by `position`, then slug. Partners are sorted by `name`.
- Promos whose `endsOn` is before `builtOn` are dropped (`isPromoActive` with the start check off; upcoming ones ship).
- `project.services: { slug: string; title: string }[]`, resolved against the services. An unknown slug is an issue: `services has "x", which is not a service. Was it renamed or deleted?`
- `service.hero` and `homeCopy.hero.samples` become `TSample[]` (D26). A sample with no resolvable project and no photo + title + line is an issue.
- `service.doneOn: string[]`: unique vehicles of the projects listing the slug, in project order.
- `service.thumb: string`: the first such project's first photo, else `hero[0].photo` (§6.2 H2: PMS → ojt).
- `service.samples: TProjectGroup`: `pair` = the first such project with `before`; `bench` = the rest (the hero project stays in, per the zcars hero-starves-slot lesson).
- `work: TProjectGroup` over all projects (§6.2 H3: the Wigo pair + the other 8).

### Loader and plugins

```ts
// plugins/content.ts
export function loadContent(): Promise<TContent>;   // cached promise; dev change under src/content resets it
export default function content(): Plugin;           // virtual:content: `export const <key> = <json>` per TContent key;
                                                     // configureServer: watcher.add(src/content) → reset + invalidateModule + full-reload (precedent ac6363f^)
// plugins/images.ts
export function resizeImages(photos: { path: string; position: string }[]): Promise<Record<string, TImage>>;
export default function images(): Plugin;            // unchanged: dev middleware on /images/content/, generateBundle emit
// plugins/head.ts (exports unchanged; internals per D27)
export function replaceServiceHead(options: { html: string; content: TContent; slug: string; siteUrl: string }): string;
export function replaceNotFoundHead(html: string, content: TContent): string;
export default function head(): Plugin;
```

Error text (one throw, every problem listed): `[zcars] Content is invalid. Fix these files in src/content and save again:` followed by one `src/content/<file>: <dotted path>: <message>` line per problem. A JSON syntax error reads `src/content/<file>: not valid JSON (<parser message>)`. A missing photo reads `src/content/<file>: photos/x.webp is not in src/content/photos (names are case sensitive)`.

`env.d.ts` drops the two Supabase keys. Its `virtual:content` block declares `site, hiring, services, projects, partners, promos, reviews, layoutCopy, quoteCopy, homeCopy, serviceCopy, notFoundCopy, work, images, builtOn`, each `TContent[...]`.

### Client logic

```ts
// types/quote.ts
export type TQuoteDraft = { name: string; car: string; service?: string; notes: string };
export type TQuoteField = "name" | "car" | "notes";
export type TQuoteErrors = Partial<Record<TQuoteField, string>>;
export type TQuotePhase = "form" | "ready";
export type TQuoteMessageOptions = { draft: TQuoteDraft; serviceTitle?: string; copy: TQuoteCopy["message"] };
// types/icon.ts
export type TIconName = "messenger" | "phone" | "map-pin" | "arrow-right" | "camera" | "check" | "x";

// utils
fillTemplate<K extends string>(template: TTemplate<K>, values: Record<K, string | number>): string
collapseWhitespace(value: string): string
buildQuoteMessage({ draft, serviceTitle, copy }: TQuoteMessageOptions): string
  // lines = greeting(name), car(car), serviceTitle ? service(serviceTitle) : serviceNotSure, notes ? notes(notes) : dropped;
  // every value collapseWhitespace'd; joined with "\n"
getQuoteErrors(draft: TQuoteDraft, copy: TQuoteCopy["form"]): TQuoteErrors
getMessengerLink(messengerUrl: string, text: string): string
copyText(text: string): Promise<boolean>          // try { await navigator.clipboard.writeText(text); return true } catch { return false }
isPromoActive(promo: { startsOn?: string; endsOn?: string }, today: string): boolean
getWeekSchedule(hours: THoursEntry[]): { day: TWeekday; ranges: string[] }[]
getHoursSummary(hours: THoursEntry[], formatDay?: (day: TWeekday) => string): string   // default WEEKDAY_NAMES[day]

// composables
useOpenNow(): { status: Readonly<Ref<TOpenStatus | undefined>>; today: Readonly<Ref<TWeekday | undefined>>; label: ComputedRef<string> }
  // label: status undefined → getHoursSummary(site.hours, (day) => day); open → openNow{closes};
  //        opensNext.day === today → opensLater{opens}; else closedNext{day: WEEKDAY_NAMES[day], opens}
usePromos(): { featuredPromo: ComputedRef<TContent["promos"][number] | undefined> }
useActionBarAnchor(): { anchor: ShallowRef<HTMLElement | undefined> }
```

### Base component props

```ts
BaseIcon      { name: TIconName }
BaseButton    { href?: string; tone?: "blue" | "ink" | "white"; icon?: TIconName; type?: "button" | "submit" }  // default slot = label
BasePanel     { tone?: "white" | "blue"; isRaised?: boolean }
BasePhoto     { src: string; alt: string; sizes: string; load?: "priority" | "eager" | "lazy" }                // default "lazy"
BaseSample    { src: string; title: string; line?: string; sizes: string; aspect: "4/5" | "3/4" | "4/3"; tilt?: number; isRaised?: boolean; load?: BasePhoto["load"] }  // slot: extra label content
BaseChipGroup <T extends string> { options: { value: T; label: string }[] } + defineModel<T>()
BaseField     { label: string; optionalLabel?: string; help?: string; error?: string }   // slot = control
BaseInput     { placeholder?: string; hasError?: boolean } + defineModel<string>({ required: true })
BaseTextarea  { placeholder?: string; rows?: number; hasError?: boolean } + defineModel<string>({ required: true })
BaseDetails   { summary: string }   // slot = answer
```

Variant names are the floor. The synthesizer may add a variant the §5 spec needs (for example the square 52 px Call), on the component and never as an outside restyle (`Standards.md §Styling "Never restyle a shared component from the outside"`).

### Domain component props / models

```ts
LayoutNavSheet  defineModel<boolean>("open") + { links: TNavLink[] }          // TNavLink reused (src/types/navigation.ts)
Hero            { samples: TSample[] }  slots: default (H1 block), actions (extra label-strip actions)
HeroBench       { samples: TSample[] }
FinishList      { services: TService[]; variant: "full" | "compact" }
WorkGrid        { projects: TProject[] }
WorkPair        { project: TPairProject }
Quote           { service?: string }      // slug pre-selected on service pages
QuoteComposer   { service?: string }
QuoteReady      { name: string; message: string; link: string; isCopied?: boolean } emits { edit: [] }
Service*        { service: TService }
```

### Composer flow (S3)

- **Draft.** `QuoteComposer` holds `draft` as `reactive<TQuoteDraft>({ name: "", car: "", service: props.service, notes: "" })`, plus `hasTriedSubmit`, `phase = ref<TQuotePhase>("form")` and `isCopied = ref<boolean>()`.
- **Chips.** The options are the 8 services `{ value: slug, label: title }` plus `{ value: "not-sure", label: form.service.notSure }`. Any value that matches no service slug, or nothing picked, gives `serviceNotSure`.
- **Derived values.** `errors = computed(() => hasTriedSubmit ? getQuoteErrors(draft, quoteCopy.form) : {})`. `message` comes from `buildQuoteMessage`. `link = getMessengerLink(site.messengerUrl, message)`. The live preview renders `message`.
- **Submit.**
  1. Set `hasTriedSubmit`.
  2. If there are any errors, return.
  3. Otherwise run the D15 sequence: start the copy, open Messenger, show the ready panel, await the copy.
- **Ready panel.**
  - `isCopied` true: the `ready.copied` line.
  - `isCopied` false: the `manual` box.
  - "Open Messenger again" is a plain `<a :href="link" target="_blank">`.
  - "Edit message" sets `phase` back to `"form"`, and the draft is kept.

## Data flow

- `src/content/**/*.json` + `src/content/photos/*` are read by `loadContent()`:
  1. `fs.readFileSync` + `JSON.parse` per file; folder entries get their `slug` from the file name.
  2. One raw object, plus `builtOn = getTodayInManila()`.
  3. `contentSchema.safeParse` (shape → cross-refs → derivations); issues are mapped to files.
  4. Walk the raw files for `PHOTO_PATH` strings and check they exist; check the `photos.json` entries.
  5. `resizeImages` with positions gives `images`.
  6. The result is a cached `TContent`.
- **Consumers.**
  - `virtual:content` → pages / sections / composables / `BasePhoto` (static module data; no fetch, no store).
  - `plugins/head.ts` → the home head at `transformIndexHtml`; `vite.config.ts` → `includedRoutes` + per-page head swaps; `plugins/sitemap.ts` → `sitemap.xml`.
- **In the page.** The page picks the entity data (home samples / `service` by route slug / `work`) and passes it as props to the shared sections. Sections read copy and facts. Templates are filled at render with `fillTemplate`.
- **Composer.** draft → `message` (computed) → submit → clipboard + `m.me?text=` → ready panel. Nothing leaves the browser except the Messenger navigation.

## State ownership

| state | owner | writers |
|---|---|---|
| all content, images map, `builtOn` | build (`loadContent`) → `virtual:content`, immutable | the owner, by editing files |
| open status, `today` | `useOpenNow` (`createSharedComposable`, 60 s interval after mount) | its own `refresh` |
| promo "today" | `usePromos` module-level ref | `onMounted` |
| action-bar anchor | `useActionBarAnchor` module-level `shallowRef` | the hero label strip (template ref) only |
| action bar shown | `LayoutActionBar` local | its intersection callback |
| nav sheet open | `LayoutNav` local, `v-model:open` to `LayoutNavSheet` | the toggle, link click, Esc, outside click |
| composer draft / errors / phase / `isCopied` | `QuoteComposer` local | its inputs and submit |
| pre-selected service | the route param, through the page into `Quote` | none (read-only prop) |

No Pinia (none installed, no domain session state). No URL state.

## Edge cases the design must hold

- **Invalid content.** The build fails and names every file and path. Dev shows Vite's overlay, and the next save reloads it. On Netlify, a failed build leaves the last good deploy live.
- **No reviews** (the folder is absent) → `[]` → H9 is not rendered, with no empty state (§6.2).
- **No active promo** → H4 is hidden and JSON-LD has no promo Offer.
- **A promo expires after the build.** The prerendered HTML shows it; the client hides it after mount (existing behaviour). JSON-LD stays stale until the next build.
- **Service with 0 projects (PMS).** P3 is hidden, the "Done on" lines are omitted (P1, H2), and `thumb` and the hero use `ojt`.
- **Service with only its hero project** (interior, undercoating). P3 still shows a 1-panel bench (§6.3 rule).
- **Pair-only service (body-repair).** P3 shows only the pair; repaint shows a 3-panel bench + the pair.
- **Hero with 1 sample.** A 1-panel bench and a 1-item rail.
- **Prerender status.** It shows the derived `hoursStatic`. The live label and today's bold hours row appear after mount (no hydration mismatch: both render the static label first).
- **The visitor's clock is off.** The status uses Manila time from `Date` (existing `getOpenStatus`).
- **Clipboard API missing or the write rejects** → `isCopied = false` → the manual box.
- **Popup blocked.** The ready panel's "Open Messenger again" is a real link.
- **Messenger ignores `?text=`.** The copied line and the manual box cover it (§6.1).
- **Notes over 300.** Error, submit stays enabled.
- **Name or car only whitespace.** Error (trim).
- **Multi-line notes** collapse to one line (§6.1 "inner whitespace collapsed").
- **Double submit.** The form is already replaced by the ready panel; "again" is a link.
- **Footer `{year}`.** Taken from `builtOn` on both server and client, so no hydration flip on New Year.
- **The ₱ glyph** renders in the fallback face (D17).
- **i18n:** N/A (English only, §8). **Permissions:** N/A. **Concurrency:** N/A (static).
- **Dev server.** A new file under `src/composables` or `src/utils` means restarting the dev server (auto-import scan, `Standards.md §Dependencies`). Content and photo edits reload without a restart.
- **Test ids.** Every interactive and asserted element gets a `data-qa` with the prefixes `nav-`, `nav-sheet-`, `action-bar-`, `hero-`, `finish-row-<slug>`, `work-`, `pair-`, `promo-`, `crew-`, `visit-`, `faq-`, `quote-` (`quote-name`, `quote-car`, `quote-chip-<value>`, `quote-notes`, `quote-preview`, `quote-submit`, `quote-ready`, `quote-ready-copied`, `quote-manual-text`, `quote-again`, `quote-edit`), `footer-`, `not-found-`. Ids on Base parts are set once, inside the Base component.

## Risks

- **`m.me` prefill support varies by client.** That is why the copy and the manual box exist. QA opens the link and checks the URL only; QA never sends a Messenger message.
- **Font URL resolution.** The `index.html` preload `href` (root path `/node_modules/@fontsource-variable/mona-sans/files/…`) and the `@font-face` `url()` must resolve to the same emitted asset.
  - Acceptance: `dist` holds exactly one `.woff2`, and the preload `href` equals the `@font-face` URL.
  - Fallback: a `post`-order `transformIndexHtml` in `plugins/head.ts` that finds the asset in `ctx.bundle`.
- **Zod transform ordering.** Cross-ref issues appear only once the shapes pass, so the owner may take 2 build rounds to fix both kinds.
- **Supabase side left as is (not touched).** Its table-edit build-hook trigger and vault secret, the old tables and buckets, and the Netlify `VITE_SUPABASE_*` env values all stay. They're harmless (rebuilds of the same git content), so removing them is an owner to-do.
- **Repo size.** About 2–3 MB of photo originals go into git. That's acceptable, and the CMS will add more over time.
- **Derived `work` / `samples` take the first `before` project.** A second before/after job would render as a bench panel showing its after photo. The direction defines a single pair.
- **Client bundle.** `services` ships with its `seo` and FAQ strings (D30).

## Deletions

**Files.**
- **Components.** Every tracked file under `src/components/` (Base 14, Home 11, Hours 1, Layout 7, Section 11, Service 1).
- **Composables.** `useModalDialog`, `useNavLinks`, `useQuoteDrawer`, `useQuoteForm`, `useScrollSpy`.
- **Constants.** `form.ts`, `motion.ts`, `promo.ts`.
- **Services.** `src/services/quote.ts`, `src/services/supabase.ts` (the folder goes).
- **Types.** `stat.ts`, plus the old `home.ts` / `quote.ts` contents (replaced).
- **Utils.** `utils/project/formatProjectServices.ts`, `utils/project/splitHomeProjects.ts`, `utils/review/getLinkedReviews.ts`, `utils/service/getServiceShowcase.ts`, and `formatPromoValidity` + its private formatters in `utils/date.ts` (`getTodayInManila` stays).
- **Docs.** `docs/reference/**` (`git rm -r`; not opened) and the `README.md:5` sentence.

**Dependencies.** Remove `@supabase/supabase-js`, `@fontsource/saira`, `@fontsource/barlow`, `@phosphor-icons/vue` and `motion-v`. Add `@fontsource-variable/mona-sans` (5.3.0, OFL-1.1).

**Config.**
- `.env.example` keeps only `VITE_SITE_URL`.
- `.prettierignore` keeps `src/content/**`, so the CMS formatting is left alone. Its `public/admin/**` line is pre-existing dead config: mention it, don't delete it.

**README.** Rewrite these parts:
- **Content.** Content lives in `src/content/` (the file map above). The owner edits through GitHub until the CMS ships. Every commit to `master` rebuilds Netlify. Invalid content fails the build, and the live site stays on the last good deploy.
- **Add a photo.** Put the file in `src/content/photos/` with a lowercase-dash name (`.webp`, `.jpg`, `.png`, or `.svg` for logos), landscape, ≥ 1600 px wide (§12.2). Reference it as `photos/<file>`, and optionally add its focus to `photos.json`.
- **Images.** The section describes the derivative widths.
- **Removed.** "One-time setup (owner)", the Supabase deploy env vars and the Quick start Supabase note.
- **Troubleshooting.** The "Content is invalid" row points to the files.

## Out of scope

- Sveltia / git-CMS config: the owner builds it later; D2 and D8 keep it possible.
- Any change to the Supabase project (tables, buckets, triggers, vault), and Netlify dashboard env cleanup.
- New photography (§12.2) and real review content (§12.4).
- `DESIGN.md`, which is written at finish from the built tokens (direction Decisions).
- Accessibility code or checks (`Standards.md §Never guess "No accessibility, ever"`).
- Analytics, a quote backend, and a prefilled message on the promo / hiring Messenger links (they use the plain `messengerUrl`).

## Lane

**Heavy.** The change crosses every layer:
- the build loader, the image pipeline and the head;
- types, tokens and fonts;
- every component;
- deletions across `src/`.

It also includes two judgment calls flagged for the orchestrator (D14, D17).
