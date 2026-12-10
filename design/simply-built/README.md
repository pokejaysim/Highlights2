Simply Built is the one look shared by every app, site and device screen under @simplybuilt.lab: a dark ground, warm solder and cool tide accents, and controls made of liquid glass that float over the content. Build every new screen from these tokens and components, on the web and on iOS.

## Principles

- **Content first, glass on top.** Put the content (cards, photos, numbers) on `bg-000`. Glass is only for the controls and panels that float over it: tab bars, toolbars, buttons, sheets, dialogs. Never put body text in a glass block that scrolls with the content.
- **One accent per job.** `solder` is the single primary action on a screen and the selected state. `tide` means good, live or connected (in tune, saved, synced) and links. Never use both on one control.
- **Dark first.** Design in the dark theme, then check light. Both themes must pass the same contrast rules.
- **Built, not decorated.** No gradients, no emoji as decoration, no drop shadows except `glass-lift`. Shapes come from the radius scale.

## Voice

Write like a maker talking to a friend: short, plain, specific. Sentence case everywhere ("Add card", not "Add Card"). Use "you"; say "I" only in personal notes. Numbers are exact and set in `readout` or `mono-sm` ("PSA 10", "440.0 Hz", "12-day streak"). Buttons say what happens: "Save highlight", "Start tuning", "Open pack". No exclamation marks in UI text. No emoji in UI text.

## Colour

- Page ground is `bg-000`. Opaque content panels and long reading sit on `bg-100`. Inputs and tracks sit in `bg-200` wells.
- Text is `ink`. Secondary text is `ink-muted`, on opaque surfaces only (`bg-000`, `bg-100`, `bg-200`), plus on `glass-fill-strong` in the light theme.
- Fill the primary action with `solder` and put `on-solder` text on it. Fill success or live chips with `tide` and `on-tide`.
- Use `danger` only for errors and destructive actions, always with a word or icon.
- Dim the page behind dialogs with `scrim`.

## Glass

Every glass shape is the same recipe; `components/bundle.css` has it as `.sb-glass`.

1. Fill: `glass-fill` for controls over the app's own ground and accent colour; `glass-fill-strong` for glass that holds sentences or sits over photos, card art or anything you don't control.
2. Blur: `backdrop-filter: blur(glass-blur-md) saturate(glass-saturate)`. Use `glass-blur-sm` on switches and chips, `glass-blur-lg` on sheets and dialogs.
3. Edge: 1px `glass-edge` border.
4. Depth: `glass-rim` always; add `glass-lift` when the shape floats (not on glass nested in glass).
5. Shape: `radius-pill` for controls, `radius-lg` for cards, sheets and dialogs.

Rules:

- Never lower the glass fill opacity to make it "clearer". The fill is what keeps text readable.
- Only `ink` text, `label` weight or heavier, goes on `glass-fill`. Longer text goes on `glass-fill-strong`.
- Never stack more than two layers of glass.
- With Reduce Transparency on, glass becomes `bg-100` with no blur (handled in `.sb-glass`). Keep that fallback in every platform build.

## Type

- Titles and headings use the display family (Space Grotesk): `display` once per page for heroes, `title` for screen titles, `heading` for sections and cards.
- Reading text uses the sans family (Manrope): `body`, `body-sm` for captions, `label` for buttons, tabs and chips.
- Numbers that matter use the mono family (JetBrains Mono): `readout` for big live values, `mono-sm` for codes, set numbers and prices.
- All three are Google Fonts; load them on the web. On iOS use SF Pro for text and SF Mono for numerals at the same sizes and weights, and support Dynamic Type.

## Spacing and radius

- Space in 4px steps from `space-1` to `space-12`. Pad glass controls with `space-3` vertically and `space-4` horizontally; pad cards with `space-6`.
- Side margins: `space-4` on phones, `space-8` on desktop.
- Corners are concentric: a shape nested inside another takes the outer radius minus the gap between them (a `radius-lg` card with `space-2` padding holds `radius-md` items, not `radius-lg`).

## Motion

Glass moves like a liquid: short spring animations (about 0.35s, slight overshoot) when it appears, presses or changes shape. Pressed controls scale to 0.97 and switch to `glass-fill-strong`. Respect Reduce Motion: replace springs with a 150ms fade.

## Focus and accessibility

- Every interactive element shows a 2px solid `focus` ring with 2px offset on keyboard focus (`.sb-focusable`).
- Text holds 4.5:1 on its stated grounds in both themes; marks and focus rings hold 3:1.
- Touch targets are at least 44×44px, even when the glass shape is smaller.

## Platforms

**Web (React 19 + Tailwind v4).** Use the liquid-glass kit (github.com/bilalgursen/liquid-glass, MIT) for the real refracting glass: add it with `npx shadcn@latest add https://liquidglass.onemorethink.dev/r/liquid-glass.json` and give Claude Code its guide with `npx skills add bilalgursen/liquid-glass`. Map these tokens into Tailwind's `@theme` so kit components and your own share one palette, and keep the kit's MIT notice. Each component card below names the kit component to use. On sites that aren't React, use `.sb-glass` from `components/bundle.css`.

**iOS (SwiftUI, iOS 26+).** Use Apple's native glass (`.glassEffect()`, glass button styles, the system tab bar) rather than recreating it. Apply these colours as the tint and accent, and these radii and spacing to your layouts.

## Iconography

No icon set is chosen yet. On iOS use SF Symbols. On the web, pick one outlined set, use it everywhere, and record it here. Icons on glass are `ink`; icons on accent fills use `on-solder` or `on-tide`.

## Logo

There is no logo yet. Set the name "Simply Built" in the `display` style until one exists.
