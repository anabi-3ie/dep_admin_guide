# DEP Admin Panel Guide (MVP)

Documentation site for the DEP admin panel, built with [Quarto](https://quarto.org) and published with GitHub Pages.

Status: working draft. Titles and text are placeholders.

## What is in this repository

| Path | What it holds |
|---|---|
| `index.qmd` | Homepage with cards |
| `chapters/` | One page per chapter. The chapter table builds itself from the page headers |
| `egm_setup/` | The EGM setup guide, one page per step |
| `_shared/` | Reusable blocks pulled into many pages (not published on their own) |
| `_variables.yml` | Names and links used across pages. Change once, updates everywhere |
| `_templates/` | A blank page to copy |
| `media/` | Images in `images/`, short clips in `clips/` |
| `theme.scss` | 3ie colours and typeface (same file as the workflow guide) |
| `.github/workflows/publish.yml` | Builds and publishes the site when changes reach `main` |

## Companion site

The monthly workflow guide lives in a separate repository, `dep_workflow_docs`. The two sites link to each other.

## More

* How to edit, preview, publish and transfer: see `MAINTAINING.md`
* What must never go into this public repository: see `CONTENT_CHECKLIST.md`
