A floating glass tab bar that sits over the content at the bottom of the screen, with the selected tab filled in `solder`.

**Use it for** switching between three to five top-level sections of an app.

**You provide** the tab labels (one word each, `label` style), optional icons, the selected index and a change handler.

**Styles**
- Bar: `.sb-glass`, `radius-pill`, padding `space-2`, gap `space-1`, `glass-lift` so it floats.
- Tab: `label` text in `ink`, padding `space-3` × `space-4`, `radius-pill` (concentric with the bar).
- Selected: `solder` fill, `on-solder` text; moves between tabs with a spring.
- Focus: `.sb-focusable` ring in `focus`. Use `role="tablist"` / `role="tab"` with `aria-selected`.

**Do** keep it centred, `space-6` above the bottom edge (plus the safe area). **Don't** put more than five tabs, use it for filters inside a page (use a segmented control), or let content text sit under it without bottom padding.

**Web:** `GlassTabs` from the liquid-glass kit.
**iOS:** the system `TabView`, which gets glass automatically on iOS 26; set the accent to `solder`.
