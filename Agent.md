# Agent rules and project notes

## Goal

Buniyaad is a frontend-only sample website for building material and hardware shops, shown to shop owners in Lucknow to sell them a website. React, Vite, Tailwind. English and Hindi (switch in the header). No backend. A contractor or a home builder asks three questions before buying: how much do I need, what does it cost, and can it reach my site. The site answers them with a calculator, a rate list and a list that turns into one WhatsApp message.

- Live: https://aman-0402.github.io/Buniyaad/
- Code: https://github.com/Aman-0402/Buniyaad
- Look: a painted rate board and brick bond. Cement-grey paper, ink, and one brick red (`#a8321a`) for the mark, the main numbers and the bond strip that closes each page head. Archivo in its narrow cut for headings (the font has a width axis) and Noto Sans Devanagari. Content width at most 1450px. Phones from 320px. No icon tiles, no status pills, no eyebrow labels.

## Editing

- Name, phone, address, hours, promises, policies, steps, sample registration numbers and the "Website by" line: `src/site.ts`.
- Items and their sample rates: `src/catalog.ts`. `rate` is rupees for `per` units (a bag, a kg, 1000 bricks), `kg` is the weight of one unit (used to pick a truck), `step` is what one tap on plus adds. Units are singular (`bag`, `brick`); the page adds the s.
- Calculator rules: `src/calc.js` (pure, tested in `test/calc.test.mjs`, typed in `src/calc.d.ts`). `wall`, `member` (slab, beam, column, footing) and `plaster` return the quantities and `lines` of catalogue items. A line with item `cement` stands for whichever cement the visitor picks. The numbers are rules of thumb and are written out on the Calculator page: change the page text when a constant changes.
- Delivery, slots and the WhatsApp order message: `src/order.js` (pure, tested in `test/order.test.mjs`, typed in `src/order.d.ts`). `VEHICLES` and `AREAS` hold the sample charges and distances. Delivery runs Monday to Saturday up to `MAX_KM`.
- The list: `src/store.ts` keeps it in `localStorage` (`buniyaad-list`) and tells every page that reads it. Nothing is sent anywhere until the visitor presses Send on WhatsApp.
- Wall drawings: `src/components/WallView.tsx` draws the wall flat and to scale (one repeating SVG pattern, so a long wall is still one shape). `src/three/wall.ts` and `src/components/Wall3D.tsx` draw it in 3D with one instanced mesh, lazily, and cap long walls at `MAX_BRICKS`. The 3D view starts by itself on a wide screen with a mouse and a real graphics chip (`src/wants3d.ts`), and on a tap everywhere else.
- Pages: `src/pages/` (Home, Materials, Calculator, Order, About, Contact, NotFound). One HTML file per page (`index.html`, `materials/`, `calculator/`, `order/`, `about/`, `contact/`), each with `data-page`. A new page needs its HTML file, an entry in `build.rolldownOptions.input` in `vite.config.ts`, an entry in `PAGES` in `src/shop.ts` and one in `views` in `src/App.tsx`. `test/data.test.mjs` checks they agree. Use `href(id)` from `src/shop.ts` for links between pages.
- Hindi: every visible text goes through `t()` or `rich()` from `src/i18n.tsx`; the English text is the key and its Hindi is in `src/hi.js`. Words that `logic.js` and `order.js` build into sentences are in `src/locale.js`. `test/hi.test.mjs` fails if a `t("...")` text, a sentence kept in a data file, or a catalogue unit (alone or with an s) has no Hindi. It does not see a `{blank}` text given as an attribute, or a `t(variable)` whose strings are not in the listed data files: add those by hand to its `data` list. In dev, `window.__missing` lists any English text shown in Hindi without a translation. The Hindi was written by the assistant: have a Hindi speaker read it before a client sees it.
- Opening: `src/components/Loader.tsx`, six courses of bricks drop in, then the name. About 2.3 s. Home only, once per visit; `?intro` replays it anywhere; reduced motion skips it. It closes with a clip-path wipe, not an opacity fade, so contrast checks never see half-faded text.
- Commands: `npm run dev` (port 5193), `npm test`, `npm run check`, `npm run build`.

## Rules

- After every change, add a Progress entry below, then commit and push to `origin/main` without waiting to be asked.
- No `Co-Authored-By` line or other co-author or tool attribution in commits.
- Keep `noindex`: the shop is fictional. No real shop's name, no made-up phone number (the one in `src/site.ts`, 9852104967, is the developer's own and public), no invented reviews, ratings, customer counts or years in business. Rates, delivery charges, the GST number, the shop registration and the policies are samples and say so on the page.
- No claim of a dealership, a brand, an ISO or BIS certificate, a mill test report, a lowest price or a discount. Items are listed by grade, not by brand. A test scans for those words, outside the list of what is not claimed.
- No photos. Every picture is drawn (SVG and the 3D wall). Nothing is loaded from other sites except the map, and only when asked.
- No fake live data: no stock counts, "in stock" badges or "today's rate" claims. The rate list says its rates are samples.
- No online payment. Cash, UPI or bank transfer at the shop or on delivery is the only payment said.
- This repository is public: no customer data, no lead data, no secrets. The order form only opens WhatsApp.
- The calculator is an estimate to plan a purchase. It must keep saying that an engineer's drawing decides the exact quantities, and must round up so a purchase is never short.
- Respect `prefers-reduced-motion`. No sideways scroll from 320px to 2560px.
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one. The Hindi is in `src/hi.js`; a test fails if it is missing.

## New shop checklist

Making this site for a real shop (do not push a real shop's data to this public repo; work in a copy):

1. `src/site.ts` and `src/hi.js`: name, tagline, phone without +91, address, `mapQuery`, hours, delivery times, policies and the shop's own GST number and registration, with Hindi for every new text.
2. `src/catalog.ts`: the shop's own items, units and rates, and the rate each time the market moves. Keep `kg` honest, because the truck is picked from it.
3. `src/order.js`: the real vehicles, their charges, the areas it serves with distances, `MAX_KM` and the delivery days.
4. `public/og.jpg`: redraw the 1200x630 share image with the new name.
5. Web address: `base` in `vite.config.ts`, the `/Buniyaad/` links in the page HTML files (`og:url`, `og:image`), and `.github/workflows` if the repository name changes.
6. Remove the `noindex` meta tag, and add the shop's real photos if it has them.
7. `npm test`, `npm run check`, `npm run build`, then check Home, Rate list, Calculator and My list at 390 px.

## Progress

- 2026-12-30: first version. Six pages, English and Hindi. A rate board and a nine inch wall answer on Home. Forty-four items with sample rates and search on the Rate list. A calculator for a wall (flat drawing to scale and a 3D wall laid course by course), a slab, beam, column or footing, and plaster, in feet or metres, with the method written out. One list that the calculator and the rate list both fill, delivery or pickup with a sample truck and charge picked by weight and distance, and a WhatsApp order message. About with promises, policies, sample registration and what the site does not claim. A brick-laying opening.
- 2026-12-31: phone pass (most visitors come from a phone). The header hides on scroll down and returns on scroll up, at the top and on focus (`useHeaderHide` in `src/motion.ts`). The phone menu is a sheet with big rows, Call, WhatsApp and Directions tiles, the shop status in words (`openStatus` in `src/logic.js`, tested, English and Hindi) and a full-width list button; the page behind it is locked and Escape closes it. The footer has the same tiles on phones, an hours card that marks today, a two-column pages grid with 44px links and a "Registered shop" panel with the GST and shop numbers in big blocks (the About page shows them the same way). The Home call-to-action box is one big link (`.stretch` in `index.css` covers the box; it is unlayered so no hover or press scale shrinks it). The 3D wall opens by itself on a phone that can draw it (`lite3D()` in `wants3d.ts`, not with reduced motion or Data Saver) with a lighter renderer: pixel ratio 1.5, no antialias at 2x (`lightRenderer()`), and a 4:3 box that fits the screen. Fixed on the way: in Hindi the header overflowed at 320 and 360px (a Hindi rule widened the logo's `.display` text), so the logo now uses `wordmark`, which Hindi leaves alone.

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it. Keep `LICENSE`, the README section and the package.json author and license fields.
