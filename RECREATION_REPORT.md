# Recreation report — airlec-runner

Source: https://www.airlecaustralia.com.au · Routes: /about-will-campbell, /air-conditioning-ducted-systems, /air-conditioning-evaporative, /air-conditioning-packages, /air-conditioning-split-systems, /airlec-solar-installations, /airlec-solar-installations-126-kw-on-grid-solar-system-installed-on-family-property, /airlec-solar-installations-commercial-on-grid-solar-installation-bp-on-bridge-and-mary-street, /airlec-solar-installations-off-grid-solar-installation-mc-innerney-farming, /airlec-solar-installations-on-grid-solar-system-affordable-quality-bathrooms-and-kitchens, /airlec-solar-installations-on-grid-solar-system-for-commercial-turf-farm, /airlec-solar-installations-on-grid-solar-system-installation-for-abt-logistics, /contact, /electrical-design, /electrical-lighting, /electrical-wiring, /, /off-grid-solar-systems, /on-grid-solar-systems, /solar-power-benefits, /solar-power-packages, /solar-power-products, /solar-system-news, /solar-system-news-how-to-plan-a-solar-system-for-your-new-home, /solar-system-news-solar-system-servicing-5-checks-that-will-save-you-money, /solar-system-news-which-solar-system-is-right-for-you

## Proof: original vs the site imported into WWS
The repo was imported into WWS (Import from GitHub, public repo, no token), the draft's saved pages were rendered with WWS's own exporter
(the same build Publish runs) and compared with the live original at 1440, 1280, 768, 390 px. Cells are the share of differing pixels
(and the full-page height difference). Side-by-side images (original | WWS | difference) are kept with the migration runner under
`runner/state/proof/`.

| Route | 1440px | 1280px | 768px | 390px |
|---|---|---|---|---|
| /about-will-campbell | 3.2% (h +1.5%) | 9.6% (h +2.3%) | 7.3% (h +2.1%) | 9.5% (h +2.3%) |
| /air-conditioning-ducted-systems | 2.6% (h +1.5%) | 4.5% (h -0.4%) | 6% (h +2.3%) | 7% (h +2.5%) |
| /air-conditioning-evaporative | 2.6% (h +1.5%) | 5.1% (h +1.5%) | 7.8% (h +2.4%) | 8.3% (h +2.6%) |
| /air-conditioning-packages | 2.8% (h +1.2%) | 5% (h -1.5%) | 6.1% (h +1.6%) | 7.2% (h +1.8%) |
| /air-conditioning-split-systems | 2.6% (h +1.6%) | 5.3% (h +0.1%) | 7.2% (h +2.5%) | 8% (h +2.7%) |
| /airlec-solar-installations | 2.5% (h +0.5%) | 18.8% (h +2.2%) | 9.5% (h +0.9%) | 10.8% (h +1.3%) |
| /airlec-solar-installations-126-kw-on-grid-solar-system-installed-on-family-property | 3.8% (h +1%) | 7.7% (h +0.6%) | 7.4% (h +1.6%) | 8.2% (h +2%) |
| /airlec-solar-installations-commercial-on-grid-solar-installation-bp-on-bridge-and-mary-street | 2.3% (h +1.1%) | 7.3% (h +1%) | 7.3% (h +1.6%) | 7.8% (h +2.2%) |
| /airlec-solar-installations-off-grid-solar-installation-mc-innerney-farming | 2.1% (h +0.7%) | 7.2% (h +1.5%) | 6% (h +1.1%) | 7.2% (h +1.5%) |
| /airlec-solar-installations-on-grid-solar-system-affordable-quality-bathrooms-and-kitchens | 3.8% (h +1%) | 7.7% (h +0.6%) | 7.1% (h +1.6%) | 7.9% (h +2%) |
| /airlec-solar-installations-on-grid-solar-system-for-commercial-turf-farm | 5.1% (h +1.1%) | 9.1% (h +2.1%) | 8.9% (h +2%) | 9.4% (h +2.4%) |
| /airlec-solar-installations-on-grid-solar-system-installation-for-abt-logistics | 2% (h +1%) | 6.1% (h -2.7%) | 6.7% (h +1.6%) | 8.6% (h +1.9%) |
| /contact | 5.5% (h +0%) | 6.6% (h -0.7%) | 5.6% (h +0.4%) | 5.4% (h +0.2%) |
| /electrical-design | 3.1% (h +1.3%) | 6.1% (h -1.8%) | 7.2% (h +1.9%) | 9.3% (h +2.3%) |
| /electrical-lighting | 3.5% (h +1.3%) | 7.6% (h +0.3%) | 7.2% (h +2.1%) | 9.2% (h +2.4%) |
| /electrical-wiring | 3.4% (h +1.4%) | 8.5% (h -1.9%) | 8.3% (h +2.1%) | 9.4% (h +2.5%) |
| / | 2.5% (h +0%) | 8.1% (h -0.6%) | 5.2% (h +0.4%) | 5.8% (h +0.2%) |
| /off-grid-solar-systems | 1.9% (h +0.9%) | 2.6% (h -0.2%) | 4.9% (h +1.4%) | 6.1% (h +1.8%) |
| /on-grid-solar-systems | 3.2% (h +0.7%) | 7.4% (h -0.2%) | 7.5% (h +1.1%) | 7.3% (h +1.3%) |
| /solar-power-benefits | 3.4% (h +1.6%) | 4.1% (h +1.6%) | 6.9% (h +2.6%) | 7.5% (h +2.7%) |
| /solar-power-packages | 2.3% (h +1.4%) | 4.7% (h -2.1%) | 5.8% (h +1.9%) | 6.6% (h +2.1%) |
| /solar-power-products | 2.3% (h +1.6%) | 3.6% (h -0.3%) | 7.2% (h +2.7%) | 7.9% (h +3.2%) |
| /solar-system-news | 1.5% (h +0.6%) | 15% (h +3.1%) | 8.1% (h +1.2%) | 9.3% (h +1.9%) |
| /solar-system-news-how-to-plan-a-solar-system-for-your-new-home | 2.1% (h +0.8%) | 7% (h +0.3%) | 6.2% (h +1.2%) | 7.8% (h +1.7%) |
| /solar-system-news-solar-system-servicing-5-checks-that-will-save-you-money | 2.3% (h +0.7%) | 5.5% (h -0.7%) | 5.7% (h +1.2%) | 7.3% (h +1.7%) |
| /solar-system-news-which-solar-system-is-right-for-you | 2.3% (h +0.7%) | 8.1% (h -0.5%) | 6.7% (h +1.1%) | 7.5% (h +1.5%) |

Largest height difference: 3.2%. Worst pixel difference: 18.8% (/airlec-solar-installations at 1280px).

## Checks beyond pixels
- Every link and button clickable over its box and its text, with the pointer cursor; menu items navigate: **17 failing** (On Grid Solar System - Affordable Qualit not clickable /airlec-solar-installations@390; https://www.fronius.com/en-au/australia/ not clickable /airlec-solar-installations-126-kw-on-grid-solar-system-installed-on-family-property@390; https://www.solaredge.com/aus/products/p not clickable /airlec-solar-installations-commercial-on-grid-solar-installation-bp-on-bridge-and-mary-street@390; https://www.winaico.com.au/products/wst- not clickable /airlec-solar-installations-off-grid-solar-installation-mc-innerney-farming@390; On Grid Solar System - Affordable Qualit not clickable /airlec-solar-installations-on-grid-solar-system-affordable-quality-bathrooms-and-kitchens@390; https://www.lgenergy.com.au/products/sol not clickable /airlec-solar-installations-on-grid-solar-system-affordable-quality-bathrooms-and-kitchens@390)
- Every link on the original exists in WWS: **136 failing** (www.airlecaustralia.com.au/uploads/1/1/5/6/115632835/solar-commercial-bp-2-optimised_orig.jpg /airlec-solar-installations@1440; www.airlecaustralia.com.au/uploads/1/1/5/6/115632835/solar-commercial-bp-optimised_orig.jpg /airlec-solar-installations@1440; www.airlecaustralia.com.au/uploads/1/1/5/6/115632835/neil-1-1280px_orig.jpg /airlec-solar-installations@1440; www.airlecaustralia.com.au/uploads/1/1/5/6/115632835/neil-2-1280px_orig.jpg /airlec-solar-installations@1440; www.airlecaustralia.com.au/uploads/1/1/5/6/115632835/neil-3-1280px_orig.jpg /airlec-solar-installations@1440; www.airlecaustralia.com.au/uploads/1/1/5/6/115632835/affordable-quality-bathrooms-and-kitchens-2-1280px_orig.jpg /airlec-solar-installations@1440)
- Every text block on the original is present in WWS: **8 failing** (blends energy efficiency with sophisticated streamlined desi /air-conditioning-packages@1440; blends energy efficiency with sophisticated streamlined desi /air-conditioning-packages@390; solar edge inverter with 12 year warranty standard extendabl /solar-power-packages@1440; fronius inverter with 10 year warrantyjinko high efficiency  /solar-power-packages@1440; sungrow inverter with 5 year warranty extendable to 10 years /solar-power-packages@1440; solar edge inverter with 12 year warranty standard extendabl /solar-power-packages@390)
- Hover states match the original: pass
- Editor view (78 page/breakpoint views): **112 hidden, 26 out of bounds** (About Will Campbell Tablet; Air Conditioning Ducted Systems Tablet; Air Conditioning Evaporative Tablet; Air Conditioning Packages Tablet; Air Conditioning Split Systems Tablet); 80 sections show the editor's dark stage (transparent section on a transparent page)

## Settings applied to the imported draft (not yet set by the importer)
- Page background: transparent (full-width backdrops sit at negative z and an opaque page background hides them). The editor shows its dark stage through a transparent page, so the generator also paints the page colour as the lowest backdrop object of every section.
- Desktop scale-up: 1.25 (the generator emits the 1440 design at 0.8x so WWS's 1024-px column scales back to the original size).
- Menu: hamburger set per breakpoint where the original shows one.
- Hover states (button fill/text swaps) are rebuilt as a transparent hover button laid over the element, taken from the hover capture in the dump.

## Known differences (WWS limitations, not content problems)
- Buttons with a border are rebuilt as a bordered box with the label as linked text (WWS's Button has no border), so they are no longer WWS Button objects.
- The hamburger icon is WWS's own: set to a dark 3-bar icon at about the original size and position, but the bars are thinner.
- Between 1024 and 1199 px WWS shows the desktop design where the original has its own layout.
- Form submission is not wired (no endpoint).

## Airlec (Weebly) specifics — seen in this run
The "Known differences" list above is the runner's standard text; button hover states were not captured for Weebly.

Defects to fix before this could replace the live site:
- Home: the last word of the Air Conditioning card ("convenience.") is cut off; the hero phone number sits tight against the line above.
- Footer: the email address is clipped at some widths. News sidebar: "Maintenance" is clipped.
- Blog category pages are not in the sitemap, so they were not built and their links lead nowhere.
- Links from some photos to their full-size image files are missing.
- Some product links on installation pages are not clickable at 390 px.
- Collapsed accordion text (Solar Power Products) was not captured: only the headings are there.

Deliberate or platform differences:
- The Jotform and TradeHQ forms are pictures linking to the form, not working forms.
- Menu: "more..." is replaced by its two items; dropdown parents link to their first child page. Nav font (Adobe brandon-grotesque) is replaced.
- The "Approved Seller" badge is shrunk to fit inside the header.

Source-site issue worth raising with the client: the phone icon on the contact and news pages dials 0466 320 600; the printed number is 0472 621 860.

WWS note: its import allows 90 s in total to rebuild pages, so 5 of 26 needed `runner/tools/wws-rebuild-missed.js`.
