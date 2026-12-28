# Nightly: motion and interaction notes

Motion should be slow, soft and quiet. Nothing bounces. These values match the motion variables in [tokens.css](tokens.css). They are design targets: none of them has been tested in a browser yet.

## Timing and easing

| Name | Duration | Curve | Use |
|---|---|---|---|
| fast | 150 ms | `cubic-bezier(0.22, 0.61, 0.36, 1)` | Underline draw, color change on hover |
| base | 250 ms | same | Header solid fade, size row slide-up, focus ring |
| slow | 500 ms | `cubic-bezier(0.16, 1, 0.3, 1)` (ease-enter) | Drawers, menu, sheets opening |
| zoom | 700 ms | `cubic-bezier(0.22, 0.61, 0.36, 1)` | Image hover zoom |
| exit | 70% of the enter time | `cubic-bezier(0.4, 0, 1, 1)` | Anything closing is faster than opening |

## Page and scroll

- **Fade-in on scroll:** each section fades from 0 to 1 and rises 12 px, over 500 ms with ease-enter, when 15% of it is in view. Play once. Cards in a grid stagger by 80 ms, at most 4 steps.
- **Hero parallax:** the photo moves at 0.3 times the scroll speed, so it drifts slowly behind the copy. The text does not move. Apply it only while the hero is in view, and use `transform` only.
- **Header:** after 80 px of scroll the bar fades from transparent to solid `color.page` over 250 ms and a 1px divider appears. Icon and link color changes from light to dark in the same 250 ms.

## Hover and focus

- **Links and nav:** a 1px underline draws from the left over 150 ms and goes out the same way.
- **Buttons:** fill changes over 150 ms. No movement and no scale.
- **Split banner and product images:** zoom to 1.04 over 700 ms. The image is clipped by its frame, so layout does not move.
- **Quick size select on a card:** slides up 100% of its own height over 250 ms with ease-enter, and slides down over 175 ms.
- **Focus ring:** appears instantly, with no animation, so keyboard users never wait for it.

## Overlays

- **Size guide and bag drawers (desktop):** slide in from the right over 500 ms with ease-enter. The scrim fades to 40% over 250 ms. They close over 350 ms with the exit curve. Escape closes them and focus returns to the control that opened them.
- **Size guide sheet (mobile):** rises from the bottom over 500 ms. Dragging down more than a third of its height closes it.
- **Mobile menu:** fades in with a 12 px rise over 500 ms. The links appear one after another, 60 ms apart.

## Prefers-reduced-motion

When `prefers-reduced-motion: reduce` is set:
- No parallax. The hero photo stays still.
- No scroll fade-in or stagger. Content is simply visible.
- Zoom, slide and rise are replaced by an instant state change or a simple 150 ms opacity fade.
- Drawers and menus appear with a 150 ms opacity fade only, with no sliding.
- Underlines show as soon as hover starts, with no drawing animation.
- Focus rings are unchanged.

The CSS variables for duration already drop to `0ms` in this mode (see the end of tokens.css). Parallax and scroll reveals must be turned off in JavaScript as well.

## Loading

- Image placeholders use the flat card tint with no shimmer. The image fades in over 250 ms when it arrives. Under reduced motion it swaps instantly.
- Always reserve the 4:5 box so the layout does not shift.
