An on/off switch with a small glass thumb that slides across a well track, turning `tide` when on.

**Use it for** settings that take effect immediately (reminders, Face ID lock, sync). For choices that need a Save button, use a checkbox.

**You provide** the label text (`body`, sentence case), the current value and a change handler.

**Styles**
- Track: 56 × 32px, `radius-pill`, `bg-200` fill with a 1px `ink-muted` border when off; `tide` fill and border when on.
- Thumb: 24px glass circle, `glass-fill-strong`, `glass-blur-sm`; slides with a spring.
- Focus: `.sb-focusable` ring in `focus`. Use `role="switch"` and `aria-checked`, and label it.

**Do** put the label next to the switch and keep the whole row tappable. **Don't** use `solder` for the on state, or leave a switch without a visible label.

**Web:** `Switch` from the liquid-glass kit.
**iOS:** the system `Toggle`, tinted `tide`.
