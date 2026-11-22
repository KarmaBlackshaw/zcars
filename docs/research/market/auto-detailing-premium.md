# Market teardown: premium auto detailing, ceramic coating and PPF

Captured 2026-11-23 with gstack `browse` at 1440×900 and 390×844, using a private daemon. This is a new teardown. It reuses no earlier zcars market file.

## Sites studied

| Site | Type | Loaded headless | Why it's in the set |
|---|---|---|---|
| secondskinindustries.com | Philippine premium PPF / wrap / coating studio, Metro Manila (2 branches) | yes | The closest local premium peer, and the only PH studio found with a real website |
| sydneydetailstudio.com.au | Independent detailing + PPF studio, Sydney | yes | A studio-scale business that sells packages with prices online |
| xpel.com | PPF / tint / coating manufacturer | yes, behind a cookie wall | Category leader for how the finish is shown |
| ceramicpro.com | Coating / film manufacturer | yes | Category leader for how the quote action works |
| llumar.com | Window film / PPF manufacturer | yes, behind a cookie wall | Leader for the "light on paint" look |
| kellymoss.com/road/detailing | Porsche specialist detailing | 404 | Dropped |
| secondskin.ph | — | redirect stub | Dropped (the real site is secondskinindustries.com) |

The PH search came back thin. Most Manila and Cebu detailing shops sell through Facebook, Messenger and phone, with no website of their own: Full Torque (Makati) is reached "through Facebook Messenger or by phone", and the 3M / XPEL dealer lists give an address and phone only. That is the local norm. A website is the exception, and so are its booking forms.

## Per site

### Second Skin Industries (Metro Manila)
- **Section order:** top bar with hours, both branches and phone → nav (About, Services, Work, Products, Inozetek, Locations, BOOK NOW) → hero → "Luxury car care, reimagined as art" → 6 services → "Built for the extraordinary" → signature wrap finishes → "Watch the process" (YouTube) → products they trust (Magnus Pro, Inozetek) → why Second Skin (4 points) → two branches → "Book your transformation" form.
- **First viewport (1440):** near-black ground, a supercar photo dimmed to about 20%, a boxed label "METRO MANILA · SINCE 2019", an H1 of 3 lines in uppercase Archivo 800 at 80px, a 3-line lead, and two buttons: "Book a consultation" (white, solid) and "View our work" (outline). A cookie bar covers the bottom. Floating round buttons for phone and Instagram sit bottom-right.
- **First viewport (390):** the same stack. The H1 fills the width, both buttons are full width, and the cookie sheet covers half the screen.
- **How the main action works:** "Book" is an anchor to a form at the bottom. Fields: name ("Juan Dela Cruz"), phone ("09XX XXX XXXX"), email, service (select of 7), branch (select), message ("e.g. 2023 Porsche 911 — interested in full-front PPF…"). Other channels: `tel:+639173032742`, a Facebook page link labelled "Message us on Facebook", Instagram, and a Google Maps link per branch.
- **Trust:** product brands, the process video, branches with addresses. No prices.
- **Price display:** none.
- **Imagery:** dark studio shots of supercars, mostly full-bleed and dimmed.
- **Phone action bar:** floating round phone and Instagram buttons.
- **Probed tokens:** h1 Archivo 800 80px, letter-spacing -1px, uppercase, #F4F5F6. h2 Archivo 800 52px uppercase. Body Mulish 400 16px. Nav Mulish 600 12.5px, tracking 1.2px, uppercase. Ground rgb(10,10,11).

### Sydney Detail Studio
- **Section order:** top bar (phone, email, social) → nav with a shop cart → photo hero → "Choose from our range of packages" carousel (PPF full front $2,300, ceramic paint $1,099, interior ceramic $450, tint $395, full detail $400…) → more package carousels → about, services, work, contact.
- **First viewport:** a dark photo of a red Ferrari in their bay under **hexagon LED ceiling lights**, the H1 "SYDNEY DETAIL STUDIO" in Exo 2, and one pill button, "View all packages".
- **How the main action works:** packages are sold as products (cart). On phone a chat bubble pops up: "Have a question about protecting your vehicle? Send us a message here and we will get back to you with a quote".
- **Trust:** the photo of their own bay. Price is the pitch.
- **Phone action bar:** the chat bubble.

### XPEL
- **Section order:** hero slider ("Armor for your auto", Explore PPF) → coverage (Automotive, Marine, Home, Bike, Motorcycle) → product lines (PPF, tint, windshield, ceramic, interior film) → bestsellers shop → articles → "Need an XPEL installer?" → shop.
- **First viewport:** a macro shot of a gloved hand laying film on orange paint, with uppercase Mattone display type and a gold "Explore PPF" button.
- **Main action:** "Installer locator", in the nav and at the page end.
- **Imagery:** macro shots of hands, film edges and paint. The finish is the hero, not the car.
- **Tokens:** h1 Mattone (wide geometric caps), body neue-haas-grotesk-text.

### Ceramic Pro
- **First viewport:** a centred stack over a track photo of two Ferraris: the logo, the magenta word "COMPLETE", "AUTOMOTIVE PROTECTION", a services line, then "Get a free quote" and "Find an elite dealer" (magenta blocks).
- **Main action:** "Get a free quote" in the first viewport, plus a dealer finder. Further down: a visualizer, a quiz, and product tiers (Ceramic Pro LUX, Matte PPF…).
- **Tokens:** h1 Archivo, body Gotham Light.

### LLumar
- **First viewport:** a white ground, a huge H1 in wide caps ("See LLumar in a new light", Termina), and a white 911 GT3 RS inside a hexagon-cut photo frame. The CTA is a "Find a dealer" pill.
- **Takeaway:** wide extended caps on a light ground read as premium automotive without going dark.

## Patterns: adopt

| Pattern (seen at) | Why it fits Zcars |
|---|---|
| The main action in the hero in its working form, repeated at the end (Ceramic Pro "Get a free quote", Second Skin form) | Zcars' action is one tap: a Messenger thread or a `tel:` call |
| Phone, Facebook message and a short form side by side, with no account and no email required (Second Skin) | This matches the PH norm. Zcars drops email (not in its quote schema) and keeps photo upload, which Second Skin lacks |
| A form message placeholder that shows the vehicle line ("e.g. 2023 Porsche 911 …", Second Skin) | Zcars has a separate vehicle field. Use a local example (Toyota Vios) |
| Product brands named as "products we use" (Second Skin) | 8 real partner logos. Label them as products, never as clients |
| Wide extended caps for the display voice (XPEL Mattone, LLumar Termina, Second Skin Archivo uppercase) | The Zcars logo wordmark is extended bold caps, so the display face can echo the logo |
| A light ground with a big wide headline and a framed car photo (LLumar) | Proves "premium" doesn't have to mean dark. Zcars' logo has an opaque white background, so it needs a light surface |
| A price shown as the pitch where a price exists (Sydney packages) | Zcars has exactly one real price: the ₱6,299 full detail promo. Give it a featured panel |
| Hours, location and phone visible before the scroll (Second Skin top bar) | Zcars is a walk-in shop with fixed hours. Put them in the hero label strip as a live status line |
| Floating phone action on mobile (Second Skin) | Becomes a bottom action bar: Messenger + Call |

## Patterns: reject

| Pattern (seen at) | Why not |
|---|---|
| A near-black ground with a dimmed supercar photo (Second Skin, Sydney, Lamborghini DESIGN.md) | This is the category default. Zcars' photos are daylight phone shots of Hiluxes and Wigos, which look muddy when dimmed full-bleed. The logo can't sit on black |
| Full-bleed photo heroes (all five) | The largest Zcars photo is 1200px wide, which blurs at 1440 and above |
| "Since 2019"-style boxed labels and stat claims (Second Skin) | Zcars has no verified founding year or stats. Eyebrow labels are banned anyway |
| A hero slider or carousel (XPEL) | One message is enough, and a slider needs slides Zcars doesn't have |
| A cart / online checkout for packages (Sydney) | There are no per-service prices, and the local buyer pays in the shop |
| A chat pop-up widget (Sydney) | Messenger is a link, not a widget. A pop-up costs JS and LCP |
| "Book a consultation" wording (Second Skin) | Zcars' real step is "send a photo, get a price". Name that |
| Hexagon LED ceiling lights as a motif (Sydney's bay; also in Zcars' own shop photos) | Every detailing bay has them, so it's a category trope. It may show up in real photos, but never as a drawn pattern |
| Video process section (Second Skin) | The owner has no video, and the motion budget is CSS only |
| Cookie consent wall (XPEL, LLumar, Second Skin) | Zcars runs no tracking that needs one |

## Lead channel, verified
The local norm checks out. Every PH result ends in phone and/or Facebook Messenger. The one PH studio with a site (Second Skin) still floats a phone button and links "Message us on Facebook" next to its form. Zcars' own content repeats "Message us a photo" in 6 of 8 service FAQs and in the general quote FAQ. **Lead: Messenger. Second: call. Third: the on-site form.**

Sources: [3M Auto PH launch dealer list](https://carguide.ph/2024/12/3m-auto-unveils-paint-protection-film.html) · [Philkotse car wash guide, Metro Manila](https://philkotse.com/car-maintenance/a-guide-to-car-wash-services-in-metro-manila-price-list-contact-details-more-5805) · [Second Skin Alabang branch news](https://www.autoindustriya.com/auto-industry-news/second-skin-industries-opens-new-alabang-branch.html) · [Zarla detailing website examples](https://www.zarla.com/guides/auto-detailing-website-examples) · live captures above.
