A pill-shaped glass button for actions that float over content; the one primary action per screen is filled with `solder`.

**Use it for** toolbar actions, sheet and dialog buttons, and the main call to action. Use at most one `solder` primary button per screen; everything else is plain glass.

**You provide** a short `label`-style verb phrase ("Save highlight"), optionally a leading icon in `ink` (or `on-solder` on the primary), and the action.

**Styles**
- Glass: `.sb-glass`, `radius-pill`, padding `space-3` × `space-6`, text `label` in `ink`.
- Primary: `solder` fill, `on-solder` text, `glass-edge` border, `glass-rim` + `glass-lift`.
- Pressed: scale 0.97 with a spring, fill switches to `glass-fill-strong`.
- Focus: `.sb-focusable` ring in `focus`.

**Do** keep labels to one to three words. **Don't** put two primary buttons side by side, use `tide` for a button fill, or shrink the touch target under 44px.

**Web:** `GlassButton` from the liquid-glass kit; `GlassActionButton` when one button expands into a group.
**iOS:** `Button` with the system glass button style (the prominent glass style for the primary), tinted `solder`.
