# Nightly: design brief

Brand name: **Nightly** (the repository folder is still called NightWearStore).

Source of truth for product scope: [ux/brief.md](ux/brief.md), which still uses the old name NightWearStore. This file adds the story (users, flow, storyboard, screen list). Status: Gate 1 approved, 10 screens.

## Decisions so far

- Tool: Penpot (local, Docker).
- Platform: responsive web. Desktop 1440 and mobile 390 frames.
- Reference feel: Lunya and Sleeper. Clearer shopping UI and a little more product density than The Row, while keeping the quiet-luxury look from the brief (monochrome, sharp edges, no gradients).
- Hero: two outlined CTAs side by side, Shop Women and Shop Men.
- Accessibility: WCAG 2.2 AA.
- Currency: INR with Indian digit grouping (for example ₹1,24,500).
- Palette, fonts and edge cases: as in the request (Cormorant Garamond plus Inter, monochrome only).

## Recommendations from you (to test at the style gate)

- **Color lean:** you like a blackish-grey and white feel. This is a recommendation, not a change to the approved palette. The exact hex values stay as in the request until you approve the style direction.
- **How I will test it:** direction A keeps the palette as specified (light alabaster pages, dark footer). Direction B leans darker and crisper: more blackish-grey sections (`#1C1C1C` and `#141414`, for example the fabric band and the hero overlay) against a very soft white (`#FAFAF8`) for pages and the purchase panel. Pure `#FFFFFF` stays out, because it clashes with the "never pure white" rule and glares next to near-black. I will check contrast on every pair.
- **Mood:** simple and ultra-rich. In practice that means few elements, large images, thin lines, generous space, and richness from material and typography, not from decoration.
- **End goal:** a good-looking, usable website. Agreed scope for this work: the Penpot file plus the specs in `ux/` (`wireframe-breakdown.md`, `design-tokens.md`, `tokens.css`, `motion-notes.md`). Building the site is a separate step after the designs are approved. The designs and tokens are written so the build can follow them directly.

## Users and goals

**Women's sleepwear shopper.** Buys premium nightwear for herself. Cares about fabric (silk, modal), feel and fit. Wants to see the product on a quiet, uncluttered page, check fabric notes, pick a size with confidence and add to bag in a few steps.

**Men's loungewear shopper.** Buys premium loungewear for himself. Wants a fast route to the Men's range, clear fabric and fit information, and little browsing friction. Equal weight with the women's shopper: the page never treats Men as secondary.

Both shoppers arrive curious about quality. They need proof of craft (fabric band) before they trust the price.

## User flow

1. Land on Home. See the hero and the transparent header.
2. Choose a gender through the hero CTAs (Shop Women or Shop Men), or scroll to the split banner.
3. Scroll the fabric and craftsmanship band to build trust in the materials.
4. Browse the featured product grid. On desktop hover a card to quick-select a size. On mobile use the visible size row or open the product.
5. Open a product detail page.
6. Read fabric notes, browse the editorial images, open the size guide if unsure.
7. Select an available size. Out-of-stock sizes are visibly unavailable.
8. Add to Bag. See the bag with the item. An empty bag shows a calm empty state with a route back to Women and Men.
9. Reach the footer: newsletter signup or sitemap.

## Storyboard

1. **Arrival.** A full-bleed, desaturated editorial image and a quiet headline. The shopper feels calm and sees that this is a high-end place.
2. **Choosing a side.** Two outlined buttons or a 50/50 split banner. The shopper picks Women or Men in one click and feels recognized.
3. **Trust in the material.** The fabric band names Mulberry Silk, Organic Supima Cotton and Breathable Modal with single-line icons and macro textures. The shopper feels the price is justified.
4. **Browsing.** A four-column grid on stone-grey cards. Name, fabric and price in ₹ under each. On hover a size row appears. The shopper feels in control, not overloaded.
5. **Deciding.** The product page shows large editorial photos on the left and a sticky purchase panel on the right. Fabric notes and the size guide remove doubt.
6. **Commitment.** A matte-black Add to Bag button. The shopper feels sure. Footer newsletter follows for those not ready.

## Screen list

Hero screen first. Each line is one frame in Penpot. Length: 10.

1. **Home, desktop 1440** (hero screen): header default, hero with two CTAs, split banner, fabric band, featured grid, footer.
2. **Home, desktop states**: header scrolled state, split banner hover-zoom, product card hover with size quick-select.
3. **Home, mobile 390**: same sections stacked; product card with visible size row (no hover).
4. **Mobile menu, 390**: full-screen menu with Women, Men, Collections, Search, Account, Bag.
5. **Product detail, desktop 1440**: scrolling editorial images, sticky purchase panel.
6. **Product detail, desktop, size guide drawer open.**
7. **Product detail, mobile 390**: stacked images, purchase panel below, sticky Add to Bag bar.
8. **Product detail, mobile, size guide sheet open.**
9. **Bag, empty state**: desktop drawer and mobile.
10. **Edge cases sheet**: long product name, out-of-stock sizes, very large price, slow or missing image placeholder.

## Assumptions to confirm

- Home is one scrolling page, so the seven brief sections live inside screens 1 to 3.
- Bag is a side drawer on desktop and a full sheet on mobile. A full bag with items is not in the list. Say if you want it.
- Search, Account, Collections and Checkout pages are out of scope. Only their header icons and links are shown.
- Imagery is grey placeholders, since Penpot cannot generate images. Supply real photos later.
