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

## Files

| File | Unit | Section and level | What it is | Height |
| --- | --- | --- | --- | --- |
| `unit-1/projectreview.html` | 1 | Project section | Unit 1 project review | |
| `unit-2/data-makes-ai-everyday-examples.html` | 2: Data Makes AI | Section 1, Level 5 (What is Data Makes AI?) | Carousel of four everyday examples of AI that sorts and predicts | 420px |
| `unit-2/data-makes-ai-key-terms.html` | 2: Data Makes AI | Section 1, Level 8 (Vocabulary) | Word-and-definition flashcards for the seven key terms, modeled on the Lesson 16 widget | 510px |
| `unit-2/data-makes-ai-concepts.html` | 2: Data Makes AI | Section 1, Level 9 (Concepts) | Flip cards for the four unit concepts, with icons and friendly descriptions | 300px (600px if the cards wrap to two rows) |
| `unit-2/data-makes-ai-monster-sorter.html` | 2: Data Makes AI | Section 2, Level 2 (Lesson 1: Sorting by Rules) | Three-step try-it of the Lesson 1 monster sort with 8 cards: drag monsters into Yes/No for a question, guess another group's rule, then drag the Yes monsters into a two-question decision tree. Cropped card images in `unit-2/images/monsters/` | 720px |

Add a row for each new iframe, so it's clear where each one is embedded before anything is renamed or moved.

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
