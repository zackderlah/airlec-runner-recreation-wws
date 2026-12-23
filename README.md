# airlec-runner — WWS recreation

Static Astro recreation of https://www.airlecaustralia.com.au for import into Working Websites Studio (New Website -> Import from GitHub).

- Routes: /,/air-conditioning-evaporative.html,/on-grid-solar-systems.html,/contact.html,/air-conditioning-packages.html,/about-will-campbell.html,/off-grid-solar-systems.html,/solar-system-news.html,/solar-power-packages.html,/air-conditioning-ducted-systems.html,/electrical-design.html,/solar-power-products.html,/solar-power-benefits.html,/airlec-solar-installations.html,/electrical-wiring.html,/air-conditioning-split-systems.html,/electrical-lighting.html,/solar-system-news/which-solar-system-is-right-for-you,/solar-system-news/how-to-plan-a-solar-system-for-your-new-home,/solar-system-news/solar-system-servicing-5-checks-that-will-save-you-money,/airlec-solar-installations/on-grid-solar-system-for-commercial-turf-farm,/airlec-solar-installations/126-kw-on-grid-solar-system-installed-on-family-property,/airlec-solar-installations/off-grid-solar-installation-mc-innerney-farming,/airlec-solar-installations/on-grid-solar-system-affordable-quality-bathrooms-and-kitchens,/airlec-solar-installations/on-grid-solar-system-installation-for-abt-logistics,/airlec-solar-installations/commercial-on-grid-solar-installation-bp-on-bridge-and-mary-street (one page file per URL in `src/pages`).
- Editable copy, links, image paths, menu and form labels: `src/cms/content.json` (route-keyed `pageContent`).
- Layout: `src/styles/layout.css`, generated from the live site's measured geometry at 1440 / 1024 / 768 / 390 px.
- Images and icons: `public/assets/` (no hotlinks). Forms do not submit (no endpoint wired).

Build: Node >= 22.23.4, `npm ci && npm run build`.
