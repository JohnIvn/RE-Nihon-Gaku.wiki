```markdown
# Design & Style

This page documents the visual language, colors, and small style snippets for the wiki and project UI.

## Color Palette

- **Primary:** `#0b3046` (deep teal/indigo) — used for headers and primary actions
- **Secondary:** `#67c1f5` (sky blue) — accents and links
- **Accent:** `#ffd166` (warm yellow) — highlights and CTAs
- **Background:** `#f7fbfd` — page background
- **Text (dark):** `#102027`

## Typography

- Prefer system fonts for performance, fallback stack:
```

font-family: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;

````

## CSS Snippet (copy into your app)

```css
:root{
  --color-primary:#0b3046;
  --color-secondary:#67c1f5;
  --color-accent:#ffd166;
  --bg:#f7fbfd;
  --text:#102027;
}
body{background:var(--bg);color:var(--text);font-family:Inter,system-ui,Segoe UI,Roboto,Arial;}
.site-header{background:var(--color-primary);color:#fff;padding:18px;border-radius:6px}
.btn-primary{background:var(--color-secondary);color:#062230;padding:8px 12px;border-radius:4px}
````

## Usage notes

- Use the primary color for large header blocks and the accent color sparingly for callouts.
- Keep high contrast for accessibility.

If you'd like, I can generate a PNG/SVG color swatch or an HTML demo page showing the palette.

```

```
