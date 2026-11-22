# Run ledger — site-art-direction

run: 20261123-0001-site-art-direction · lane: heavy · dispatches used: 0
mode: autonomous (jeash-feature, Orca worker task_acf74b213c50; questions → `orca orchestration ask`, never AskUserQuestion)
lane: heavy — whole-site redesign: >3 files, new content module, cross-cutting shell + every page, WHAT partly open (direction TBD)
landing: yes — vite-ssg prerender, no auth, home of sections, services/hours/quote content, request says "redesign the whole public site"
design source: none (user: "ground-up redesign", "start from a blank page")
model: opus (claude-opus-5-5) — strongest available
branch: feat-site-art-direction off origin/master 7ed6ee0 (pre-run HEAD)
baseline typecheck: `npm run type-check` → exit 0, 0 errors (after `npm ci`; stale node_modules lacked @supabase/supabase-js)
facts snapshot: docs/research/facts/content-snapshot.json (read-only REST GET of all 12 content tables, 2026-11-23)

## Working spec (inferred — not user-approved)

**Outcome:** the whole public Zcars site — home, every service page (8), the 404, and the shared shell (nav, footer, quote/contact flow) — rebuilt from a fresh art direction that reads modern, luxurious and digital, without using the current site as a starting point.

**Acceptance criteria**
1. An art-director `direct` direction doc exists (category teardown of premium detailing studios, sections, tokens, copy); the built pages follow it, and art-director `review` mode passes on the rendered pages.
2. Nothing from the current site's layout, section order, visual system, type, palette, motifs, motion or copy is carried over. `docs/reference/index.html` is retired: replaced by the new direction's artifact, or its README line is dropped.
3. All user-facing copy is new and lives in typed content files in the repo, read through ONE content module, so the copy source can be switched in one place later.
4. Facts and assets come only from current content, read-only: business name, location + directions, phone / Messenger / Facebook, hours, services offered, partner brands, real reviews, real job photos. Logo `public/logo.webp` kept; the palette sits well with it.
5. No invented facts: no prices, awards, years in business, review counts or stats that the content does not hold.
6. Every current route keeps its URL and prerenders: `/`, `/services/<slug>` × 8, `/404`; `sitemap.xml` + `robots.txt`, LocalBusiness JSON-LD and per-page SEO meta (title, description, OG, canonical) still produced.
7. Every current contact channel works: tel link, Messenger, Facebook, Google Maps (directions / map), quote request form (Supabase insert + photo upload). The art director picks which one leads.
8. Phone (390) and desktop (1440) renders are correct on every page.
9. typecheck, lint and build pass.

**Exclusions:** no Supabase writes of any kind (schema, rows, storage) — the live project rebuilds `master` on save; no content-source migration (owner decision pending, arrives by message); no a11y code or checks; no `.env` commit; no cues from PR #11 (`redesign-site-art-direction`) or PR #5 (motorsport).

**Assumptions (sourced)**
- A1 · No real reviews exist: all 3 `reviews` rows are `name: "Sample customer"`, `source_url: null` (snapshot). The site may show reviews only from rows that carry a `source_url` (README "Reviews show only when the row has a `source_url`"), so no review is rendered today.
- A2 · `stats` ("10+ years", "1,000+ cars") are unverified and hidden today (README: "The `stats` table … not shown") → never shown (criterion 5).
- A3 · The active promo (`promos` id 1, "Full interior and exterior detailing", `price_label` "₱6,299", no end date) is owner content, not an invented price; showing it is allowed. Promo id 2 ended 2026-10-31 and is filtered by the build.
- A4 · Hours: Mon–Sat 08:00–17:00, Sunday closed (`opening_hours`, 6 rows).
- A5 · Quote form writes to live Supabase (`src/services/quote.ts` insert into `quotes`, upload to `quote-photos`). QA must never submit it against the live project.

**Spec amendments (owner answers D7, D8, D11 — supersede the criteria above where they conflict)**
- C3′ · All content (facts + copy) lives in plain YAML/JSON data files in ONE repo content folder, read through one typed, zod-validated loader; photos are repo files referenced by path. No Supabase reads; build needs no Supabase env; `@supabase/supabase-js` removed.
- C4′ · Facts are seeded from the 2026-11-23 snapshot; address from the Google listing (Esperas Ave, Sagkahan, plus code 6294+3FX, inside Aguz Beer Garden); name + phone + hours unchanged.
- C7′ · The quote form is a Messenger composer (name, car, service, notes → message template → clipboard + `m.me/…?text=`); no inbox / table / upload path; the site promises no reply. Tel, Messenger, Facebook, Maps unchanged.
- C10 · PR body states that after merge, content edits go through the repo until the owner's git CMS ships.

## Decisions

| id | phase | asked by | question | answer | alternatives | decided by + evidence |
|---|---|---|---|---|---|---|
| D1 | 0 | orchestrator | build in this worktree? | build here | hand off | fresh worktree: non-default branch, no own commits, clean tree (jeash-handoff isolation test); renamed `redesign-zcars-art-direction` → `feat-site-art-direction` |
| D2 | 2 | art-director-1 | address: Sagkahan (content) or "Brgy 79 Marasbaras, beside Mr Grey Donuts" (promo poster)? | Sagkahan; poster not rendered | ask coordinator and wait | auto: brief says facts come from content (`site.address`); relayed as a non-blocking note in the status message |
| D3 | 2 | art-director-1 | client approval of "Sample panels" before architect? | proceed | wait for approval | auto: brief says "send me a short status … then keep building. Don't wait for a reply." |
| D4 | 2 | art-director-1 | `docs/reference/index.html` | drop it + its assets + README line in this PR | update / replace | brief allows "replace it, or drop that README line"; direction doc Decisions table |
| D5 | 2 | art-director-1 | stock `services[].photo` (6 of 8) | never rendered; project photos per slot matrix | render them | direction §5.4 rule 6; owner to-do relayed |
| D6 | 2 | coordinator (msg_d22f5ed7ffe4) | proceed with visual build? | **HOLD** visual build (architect visual design, tokens, sections, builders) until owner approves direction; do groundwork only: facts snapshot, content module in repo files, route / prerender / SEO + structured-data plumbing. Keep Sagkahan, poster hidden, stock photos out, no Supabase writes | build everything now | coordinator relayed owner question (item 14): direction · address · form inbox · content source |
| D7 | 2 | coordinator (msg_fd6a53ca3525) | owner answers | direction APPROVED: build Sample panels; address = Google listing; quote form → Messenger composer (nobody reads submissions; remove inbox/table path, promise no reply); content source still open (Supabase vs Sveltia) → keep repo module, no Supabase writes | — | owner via coordinator |
| D8 | 2 | orchestrator | address facts | listing (Maps, kgmid /g/11zglt5zb7, CID 0xa5662c05443395): "6294+3FX, Esperas Ave, Tacloban City, Leyte", "Located in: Aguz Beer Garden", category Auto body shop, coords 11.217738,125.0062396 (= Supabase). Supabase short link maps.app.goo.gl/SnDtaEmkAzCYFH1w5 resolves to the SAME place → keep it. OSM reverse geocode of the coords: Real Street, Barangay 75, Sagkahan, 6500 → "Sagkahan" stays (listing silent, not contradicted); poster's "Brgy 79 Marasbaras" contradicted. Overrides live in the repo content module (no Supabase write) | write Supabase `site` | coordinator: "use the listing's address, coordinates and Maps link as the truth" |
| D9 | 2 | orchestrator | listing differences NOT adopted | name stays "Zcars Auto Detailing Garage" (listing "ZCARS AUTO DETAILING & CAR WASH"); phone stays 0963 745 7661 (listing shows 0935 761 0949 — not in the coordinator's override list); hours stay Supabase (listing has none); listing 5.0 rating not shown (no count) | adopt listing phone | flagged for report |
| D10 | 2 | orchestrator | does m.me accept prefilled text? | redirect keeps it: mobile UA → m.facebook.com/msg/632747947347697/?text=…; desktop → messenger.com/t/632747947347697/?text=… (behind login). Composer prefill itself unverifiable without a logged-in FB session → do BOTH: open m.me/<id>?text=<msg> AND copy msg to clipboard, copy tells visitor to paste if empty + attach the photo | text-only / clipboard-only | coordinator fallback rule |
| D11 | 2 | coordinator (msg_7e7dd374bbaa) | content source | **repo data files, no Supabase**: all content (site facts, services, projects, partners, hours, promo, page copy) as plain YAML/JSON in ONE content folder; typed loader (types per file) in the content module; photos as repo files referenced by path; remove all Supabase reads, build needs no Supabase env; don't touch the Supabase project; PR body says edits go through the repo until the owner's git CMS ships | Supabase tables / TS objects | owner via coordinator. Makes D8's override layer moot: listing address is written straight into the site data file |
| D12 | 2 | coordinator (msg_25875c78697d) | continue? | **PAUSED**: owner builds JeashCms (git CMS) first, resumes this site after. Stop at next clean point, WIP commit + push branch, no PR, no stash/reset/delete, report branch + last commit + done + left; no new tasks | — | owner via coordinator. `docs/` is gitignored (.gitignore:52) → WIP commit force-adds the run's docs, same as the tracked 20261003 run docs |

## Handoffs

| handoff | phase | teammate (model) | wave | owned files | status | round | note |
|---|---|---|---|---|---|---|---|
| skill | 0 | stack-skills | — | — | done | — | Vue 3 · TS · Tailwind 3 · Supabase (read-only) · Landing row → art-director: impeccable + strategize/evaluate; builders: impeccable (craft-floor.md) + antislop-ui; tailwind-color-token before hex |
| skill | 0 | jeash-branch | — | — | done | — | `redesign-zcars-art-direction` → `feat-site-art-direction` (local only); sidebar kept "Zcars luxury redesign" |
| h01 | 2 | art-director-1 (jeash:art-director, opus pin) | — | docs/research/design/site-art-direction-direction.md, docs/research/market/auto-detailing-premium.md | done | 1 | "Sample panels": Zcars Blue #0969CF lacquer panels on primer #E8ECF1, Mona Sans variable (one 98 KB woff2), Messenger → Call → form. Breach self-reported: first 3 browse calls hit the shared gstack daemon while the orchestrator's benchmark drove localhost:4179 (old site seen; what it saw is banned in §10). Fixed with a private BROWSE_STATE_FILE. Coordinator status sent (msg_4dd42cc348cd) |
| gate | 2 | orchestrator | — | — | baseline | — | bundle base (7ed6ee0, `npm run build-only`): JS+CSS 9 files raw 610,376 / gz 187,597 (app js 70,086 gz; app css 8,241 gz; supabase chunk index-Qaz69FoV 59,724 gz lazy); fonts 92,480 B (6 woff2); HTML gz: / 13,490 · /services/ceramic-coating 10,285 · /404 6,910 → scratchpad/bundle-base.txt |
| gate | 2 | orchestrator (gstack health) | — | — | baseline | — | composite 10.0/10: typecheck 10 (0 err, 3s) · lint 10 (`eslint . --max-warnings=0` exit 0, 4s) · tests skipped (no `test` script; `check:hours` self-check passes) · deadcode skipped (no knip) · shell skipped (no shellcheck) · gbrain n/a |
| gate | 2 | orchestrator (gstack benchmark) | — | — | baseline | — | prod preview of 7ed6ee0 (`vite preview` :4179, local, 3 runs each, warm cache): / FCP 44–48ms, domComplete 12–18ms, 29 requests · /services/ceramic-coating FCP 36–40ms, 14 req · /404 FCP 16–20ms, 11 req; TTFB 1ms. Local timings are near-floor; bundle bytes are the gating metric → .gstack/benchmark-reports/baselines/baseline-7ed6ee0.jsonl |
| h02 | 2 | architect-1 (jeash:architect, opus pin) | — | docs/research/design/site-art-direction.md | dispatched | 1 | scope = Phase A groundwork only (D6): content module + SEO/JSON-LD plumbing + docs/reference retirement; visual build designed later |
| h02 | 2 | architect-1 | — | docs/research/design/site-art-direction.md | rescoped | 1 | D7: full build (Phase A + B) + Messenger-composer form + listing address overrides (SendMessage) |
| h01b | 2 | art-director-1 | — | docs/research/design/site-art-direction-direction.md | done | 2 | S3 spec + §8.2 rewritten: fields name/car/service/notes(≤300), live message preview, `quote.message.*` template, `quote.ready.*` + `quote.manual.text` (clipboard fallback); address from listing in §1/§8.3/§8.6/§9 (streetAddress "Esperas Ave, Sagkahan"); 25 unique-match replacements, banned strings grep clean |
| h02 | 2 | architect-1 | — | docs/research/design/site-art-direction.md | returned | 1 | envelope predates the 3 scope messages: Phase A only, copy-in-JSON + facts-in-Supabase (D10 staged column drop), `templateSchema` brand (D7) + `no-restricted-imports` guard (D19) kept. Stale vs D7/D11 → round 2 |
| h02 | 2 | architect-1 | — | docs/research/design/site-art-direction.md | done (rev 3, finished before the stop landed) | 2 | FULL design A+B, 583 lines: content = repo JSON (one file per entry, slug = file name, zod root transform for cross-refs), no Supabase, Messenger composer (D14 `navigator.clipboard.writeText` try/catch, not VueUse `useClipboard`, which reports copied on failure), D17 one latin-only Mona Sans face (₱ U+20B1 falls back to system font; latin-ext +32.8 KB if review rejects), D21 hours line generated from data; netlify.toml unchanged. Owner to-dos: remove Supabase build hook + vault secret + old tables/buckets + Netlify VITE_SUPABASE_* env; promo end date. Recommends heavy lane |

## Pause point (D12) — resume here

Done: Phase 0 intake + branch; baselines (bundle, health 10.0, benchmark); facts snapshot; art direction "Sample panels" approved by owner (h01 + h01b revision for Messenger composer + listing address); architect full design rev 3 (h02).
Not started: source code. Next on resume: re-read D7–D12 + spec amendments → frontend + dx planners (one message) → synthesizer (`docs/research/components/site-*.spec.md`) → plan check → autoplan (heavy) → impact plan → builders → Phase 4 gates (impact diff, qa-reviewer per component, review, art-director `review` at 1440/768/390 with a private BROWSE_STATE_FILE, bundle/health/benchmark vs the baselines above, qa plan + run) → commit → PR (ready, not draft; phone + desktop shots of every page; body says content edits go through the repo until the CMS ships) → watch checks/reviews → worker_done.
Re-check on resume: content source may change again once JeashCms exists (the design's loader is the one switch point); the listing phone 0935 761 0949 vs site 0963 745 7661 still needs an owner answer; baselines are against 7ed6ee0, so re-baseline if master moved.
