A glass panel for a short block of information that floats over imagery or colour, such as a summary, a stat or a highlight.

**Use it for** overlays on photos or card art, hero stats, onboarding panels. For long lists or reading, use an opaque `bg-100` panel instead.

**You provide** the content: an optional status chip, a `heading`, a sentence or two of `body`, and optionally a `readout` number.

**Styles**
- Panel: `.sb-glass .sb-glass--strong` (it carries sentences), `radius-lg`, padding `space-6`, gap `space-2`.
- Text: `ink` only. In the light theme `ink-muted` is allowed for captions.
- Chip: `tide` fill, `on-tide` `label` text, `radius-pill`.
- Nested items: `radius-md` (concentric with `radius-lg`).

**Do** keep it to about 40 words. **Don't** use `glass-fill` (the light one) for a card with sentences, nest a glass card inside another glass card, or scroll long content inside it.

**Web:** `GlassCard` from the liquid-glass kit.
**iOS:** a `VStack` with `.glassEffect()` in a rounded rectangle of `radius-lg`.
