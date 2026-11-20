# AI Discoveries (2026–27): PL iframes

Interactive iframes for the AI Discoveries self-paced PL modules, served with GitHub Pages.

## Layout

```
unit-1/
unit-2/
  images/
```

- One folder per unit: `unit-1/`, `unit-2/`, and so on.
- One self-contained `.html` file per iframe, with styles and scripts inline. Name it for what it does, in lowercase with hyphens: `nearest-neighbors-demo.html`, not `index (1).html`.
- Images go in the unit's `images/` folder.

## Addresses

Each file is live at:

```
https://atrejo-code.github.io/AID_26-27/unit-<n>/<file-name>.html
```

Changes go live a minute or two after they're pushed to `main`.

## Editing

- **Edit files in place.** The address stays the same, so every level that embeds the file updates, and git keeps the history. Make a `-v2` copy only when a live level must keep the old version.
- **Renaming or moving a file breaks its address.** Update every level that embeds it.

## Embedding in LevelBuilder

```html
<div style="width:100%; border-radius:10px; overflow:hidden; margin:20px 0;">
  <iframe src="https://atrejo-code.github.io/AID_26-27/unit-2/<file-name>.html" title="<What the activity is>" width="100%" height="<px>" style="border:none;"></iframe>
</div>
```

Every iframe needs a `title` that says what it is. Screen readers announce it.

## Standards

Follow the PL team's standards (in the codeai-pl-designer skill): CADS colors, components, and fonts; body text at 16px (headings may be larger); responsive layouts; and WCAG 2.2 AA accessibility.
