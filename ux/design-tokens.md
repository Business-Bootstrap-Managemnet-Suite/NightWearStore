# Nightly design tokens

Direction: Soft Grey Editorial (approved at Gate 2). Source of truth for the Penpot token set `core` and for [tokens.css](tokens.css). Where this differs from [brief.md](brief.md), this file wins: the accent, footer and page colors were changed to softer greys on the owner's request, and secondary text was darkened because the briefed grey failed contrast on cards.

## Color

| Token | Hex | Use |
|---|---|---|
| color.page | `#FAFAF9` | Page background. Never pure white. |
| color.page-alt | `#F0F0EE` | Alternate bands |
| color.card | `#E6E6E3` | Product cards, surfaces |
| color.text | `#2E2E2C` | Primary text |
| color.text-secondary | `#5F5F5C` | Secondary text, on page, page-alt and cards |
| color.divider | `#DADAD7` | Hairlines and section dividers (decorative only) |
| color.border | `#82827F` | Input lines, icon outlines, any border a user must see |
| color.accent | `#3B3B39` | Primary buttons, active states, wordmark. Used sparingly. |
| color.accent-hover | `#232321` | Button hover and pressed |
| color.on-accent | `#FAFAF9` | Text on accent |
| color.graphite | `#3E3E3C` | Footer, fabric band, hero overlay base |
| color.on-graphite | `#F2F2F0` | Headings on graphite |
| color.on-graphite-muted | `#CFCFCC` | Body text on graphite |
| color.focus | `#2E2E2C` | Focus ring |

No bright colors, gradients or patterns. The hero overlay is `color.graphite` at 35 to 45% opacity, a flat tint, not a gradient.

## Contrast (WCAG 2.2 AA, worked from the hex values)

| Pair | Ratio | Result |
|---|---|---|
| text on page | 13.03:1 | Pass |
| text on card | 10.88:1 | Pass |
| text-secondary on page | 6.13:1 | Pass |
| text-secondary on card | 5.12:1 | Pass |
| text-secondary on page-alt | 5.61:1 | Pass |
| on-accent on accent | 10.75:1 | Pass |
| on-accent on accent-hover | 15.07:1 | Pass |
| on-graphite on graphite | 9.56:1 | Pass |
| on-graphite-muted on graphite | 6.87:1 | Pass |
| border on page (UI, needs 3) | 3.69:1 | Pass |
| border on card (UI, needs 3) | 3.08:1 | Pass, verify with a tool |

The briefed secondary `#6E6E6E` was dropped: it is 3.93:1 on `#E2E2DF`, which fails. `color.divider` is below 3:1 on purpose and is only used for decoration, never for an input or button edge.

## Typography

Headings: Cormorant Garamond. Body, navigation, buttons and prices: Inter. Weights: 400 and 600 only. Nothing below 12px.

| Style | Font | Desktop (size / line) | Mobile (size / line) | Tracking |
|---|---|---|---|---|
| Display | Cormorant Garamond 400 | 72 / 76 | 44 / 48 | -1px |
| H1 | Cormorant Garamond 400 | 56 / 60 | 36 / 40 | -0.5px |
| H2 | Cormorant Garamond 400 | 40 / 46 | 30 / 36 | -0.5px |
| H3 | Cormorant Garamond 400 | 28 / 34 | 24 / 30 | 0 |
| H4 | Cormorant Garamond 400 | 22 / 28 | 20 / 26 | 0 |
| Body large | Inter 400 | 18 / 28 | 18 / 28 | 0 |
| Body | Inter 400 | 16 / 26 | 16 / 24 | 0 |
| Caption | Inter 400 | 13 / 20 | 13 / 20 | 0.2px |
| Overline, nav, button label | Inter 600, uppercase | 12 / 16 | 12 / 16 | 2px (0.16em) |
| Price | Inter 400 | 16 / 24 | 16 / 24 | 0.4px |
| Price large (product page) | Inter 400 | 24 / 32 | 24 / 32 | 0.4px |

Prices use Indian digit grouping with the rupee sign, for example `₹1,24,500`. In code use `Intl.NumberFormat('en-IN', {style: 'currency', currency: 'INR', maximumFractionDigits: 0})`. Prices never wrap: they get `white-space: nowrap`.

## Spacing (8px base)

`space.half` 4, `space.1` 8, `space.2` 16, `space.3` 24, `space.4` 32, `space.6` 48, `space.8` 64, `space.12` 96, `space.16` 128. Every gap, padding and margin uses one of these.

### Section padding

| Breakpoint | Section padding (top and bottom) | Page margin |
|---|---|---|
| 1280 and up (design at 1440) | 128 | 72 |
| 768 to 1279 | 96 | 40 |
| Below 768 (design at 390) | 64 | 24 |

Inside a section: 64 between a heading block and its content on desktop, 32 on mobile.

## Grid and breakpoints

| Breakpoint | Columns | Gutter | Max content width |
|---|---|---|---|
| 1280 and up | 12 | 24 | 1440 (full-bleed hero and banners ignore the max) |
| 768 to 1279 | 8 | 24 | fluid |
| Below 768 | 4 | 16 | fluid |

Design frames: 1440 and 390. Layouts use flex and fill sizing so they also hold at 360 and 430. The featured grid is 4 columns on desktop, 2 on tablet and 2 on mobile with a tighter gutter.

## Borders, dividers, radius, elevation

- Radius is 0 everywhere. No rounded corners, no pills.
- Dividers: 1px `color.divider`.
- Input and icon outlines: 1px `color.border`. Underline-only inputs use a 1px bottom line, 2px `color.text` when focused.
- Focus ring: 2px `color.focus`, 2px offset, on every interactive element. Visible on page, card and graphite (on graphite use `color.on-graphite`).
- Elevation: flat. No shadows. Drawers and menus are separated from the page by a 1px divider and a scrim of `color.text` at 40% opacity. This is the only overlay.

## Component state rules (applies to buttons, inputs, size chips, cards, nav links, icons)

| State | Rule |
|---|---|
| Default | Tokens above |
| Hover | Primary: fill to `color.accent-hover`. Outlined: fill to `color.accent`, text to `color.on-accent`. Text link and nav: 1px underline draws in. Card: image zooms. |
| Focus | 2px `color.focus` ring with 2px offset. Never removed. |
| Active (pressed) | Primary: `color.accent-hover`, no movement. Selected size chip: `color.accent` fill with `color.on-accent` text. |
| Disabled | 40% opacity, no hover, `aria-disabled`. Out-of-stock size: diagonal strike line plus the text "Sold out" in the size guide and screen reader label, never color alone. |

## Penpot

Token set `core` in the Penpot file holds the same colors, spacing, radius, border widths, font families, weights, sizes and letter spacing under these names (for example `color.accent`, `space.8`, `size.h1`).
