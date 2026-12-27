# Nightly: wireframe breakdown

Screens live on the **Screens** page of the Penpot file. Components live on **Components**. All values come from [design-tokens.md](design-tokens.md). Desktop frames are 1440 wide, mobile frames 390 wide. Layouts use flex and fill sizing, so they should also hold at 360 and 430 wide. This has not been tested at those widths.

## Home

### 1. Header
| | Desktop | Mobile |
|---|---|---|
| Layout | 1440 x 80. Links left (Women, Men, Collections), wordmark centered, icons right (Search, Account, Bag). | 390 x 64. Menu button left, wordmark centered, Search and Bag right. Account moves into the menu. |
| Over the hero | Transparent, light text and icons. | Same. |
| After scrolling 80 px | Solid `color.page`, 1px divider, 240 ms fade. Sticky. | Same. |
| Targets | 48 px high links and icon buttons. | 48 x 48 icon buttons. |

### 2. Hero
- Desktop 1440 x 810, mobile 390 x 720. Full-bleed desaturated photo with a flat graphite tint at 40%.
- Copy block bottom left: overline, headline (Display 72 desktop, 44 mobile), tagline, two outlined buttons (Shop women, Shop men).
- Buttons are light outlines on graphite. Matte-black outlines would vanish on the dark tint.

### 3. Split banner
- Desktop: two halves, 720 x 800 each, no gap. Mobile: two tiles stacked, 390 x 480 each.
- Each tile: overline, serif title (Women's Sleepwear, Men's Loungewear), text link.
- Hover (desktop): image zooms to 1.04, link underlines. Mobile has no hover; the whole tile is the target.

### 4. Fabric and craftsmanship band
- Graphite band, 128 px vertical padding on desktop, 64 on mobile.
- Heading block, then three items in a row on desktop (stacked on mobile): single-line icon, fabric name, macro texture placeholder (4:3), one line of copy.
- Fabrics: Mulberry Silk, Organic Supima Cotton, Breathable Modal.

### 5. Featured product grid
- Desktop: 4 columns, 24 px gutter, 72 px page margin. Mobile: 2 columns, 16 px gutter, 24 px margin.
- Card: 4:5 image on `color.card`, then name (serif), fabric, price. Price in rupees with Indian grouping.
- Desktop hover: image zooms 1.04, a size row slides up over the image (Size chip instances). Mobile: a persistent 48 px quick-add button on the image opens a size sheet.
- States on the **Home / Desktop states** frame: default, hover, focus, sold out.

### 6. Footer
- Graphite. Desktop: newsletter (underline-only input) left, three sitemap columns right, bottom bar with wordmark and copyright. Mobile: everything stacked.

## Mobile menu
Full screen 390 x 844. Close button left, wordmark center. Large serif links: Women, Men, Collections, each with a chevron. Below a hairline: Search, Account, Bag.

## Product detail
| | Desktop 1440 | Mobile 390 |
|---|---|---|
| Header | Scrolled (solid) state | Mobile header |
| Images | Left column, 776 wide, three 4:5 images scrolling | Full width, 4:5, with a position indicator, then two more images below the panel |
| Purchase | Right column, 440 wide, sticky 112 px from the top | Panel below the first image |
| Panel content | Overline, name, price, fabric notes, size row, size guide link, Add to bag, availability note | Same |
| Add to bag | In the panel | In the panel, plus a sticky bar pinned to the bottom once the panel scrolls away |
| Size guide | 480 px drawer from the right, scrim at 40% | Bottom sheet |

## Bag, empty state
Desktop: 440 px drawer from the right with scrim. Mobile: full-height sheet. Title, close button, bag icon, "Your bag is empty", one line of copy, two buttons (Shop women, Shop men).

## Bag, with items
Same drawer (440 x 900) and sheet (390 x 844) as the empty bag. Title with count ("Your bag (2)"), close button, two line items, then a summary pinned to the bottom: subtotal in `₹`, a note that shipping and taxes are calculated at checkout, a primary Checkout button and a "Continue shopping" link.
- **Line item:** 96 x 120 thumbnail (4:5), name clamped to two lines, fabric and size, quantity stepper (44 px targets, minus dimmed at 1), line price, Remove link. Hairline between items.
- **Not designed:** checkout, promo codes, shipping estimates, a "saved for later" list.

## Edge cases (the **Edge cases** frame)
- **Long product name:** clamped to two lines with an ellipsis in the grid. The full name shows on the product page.
- **Out-of-stock sizes:** struck through, dimmed, not selectable. A text note names the sold-out sizes. Screen readers hear "Size L, sold out".
- **Very large price:** for example `₹12,45,00,000`. Prices never wrap.
- **Empty bag:** see the Bag frame.
- **Slow or missing image:** a flat tint with a quiet "Loading image" label, or an icon with "Image unavailable". The 4:5 box stays the same size, so nothing shifts.

## Not covered
Search, Account, Collections and checkout pages. Tablet (768 to 1279) frames.
