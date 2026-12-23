# AI Transformation deck

**Open the deck: https://dusan-kolenovic.github.io/ai-transformation/**

Add a slide number to open one slide, for example
https://dusan-kolenovic.github.io/ai-transformation/#7. This repository is the
official version. It started as a portable copy of an older page, and the notes
below describe how to move it to another repository.

Drop these files at the root of any new repo and you get the identical page at
`https://<user>.github.io/<new-repo>/ai-transformation/#1` — only the repo
segment of the URL changes. **Nothing needs editing.** Every path inside the
deck is relative, and there are no external dependencies (no CDNs, no Google
Fonts, no build step, no npm) — the fonts are self-hosted TTFs included here.

## Rebuild in 5 commands

```bash
# 1. create the new repo (needs the gh CLI, or make it in the GitHub UI)
gh repo create <new-repo> --public

# 2. unzip this bundle into a fresh folder and enter it
#    (copy .nojekyll too — see the warning below)

# 3. commit
git init -b main
git add -A
git commit -m "AI Transformation deck"

# 4. push
git remote add origin https://github.com/<user>/<new-repo>.git
git push -u origin main

# 5. enable Pages: Settings → Pages → Source: "Deploy from a branch",
#    Branch: main, Folder: / (root). Or:
gh api -X POST repos/<user>/<new-repo>/pages -f build_type=legacy \
  -F 'source[branch]=main' -F 'source[path]=/'
```

First build takes ~1 minute. Then open:
`https://<user>.github.io/<new-repo>/ai-transformation/#1`

## ⚠️ .nojekyll is mandatory, not optional

The design system lives in `ai-transformation/_ds/`. GitHub Pages runs Jekyll by
default, and **Jekyll silently refuses to publish any file or folder whose name
starts with `_`**. Without the empty `.nojekyll` file at the repo root, the deck
deploys with every stylesheet, token file and font returning 404 — the page
loads unstyled with system fonts and no color. It is a zero-byte file, so it is
easy to lose when copying with a GUI (Finder hides dotfiles: press
`Cmd+Shift+.` to show them) or when unzipping with tools that skip dotfiles.
Verify after cloning:

```bash
test -f .nojekyll && echo "OK" || echo "MISSING — run: touch .nojekyll"
```

## What's in here

| Path | Required? | What it is |
|---|---|---|
| `.nojekyll` | **Yes** | Disables Jekyll so `_ds/` is published. See above. |
| `ai-transformation/index.html` | **Yes** | The deck. All 30+ slides as inline `<section>` elements, plus the deck's own `<style>` block and the speaker-notes JSON. |
| `ai-transformation/deck-stage.js` | **Yes** | The `<deck-stage>` web component: keyboard nav (←/→, PgUp/PgDn, Space, Home/End, number keys, `R` to reset), URL hash sync (`#1`), auto-scaling of the 1920×1080 canvas to the viewport, thumbnail rail, print/PDF layout, speaker notes, PPTX export. Vanilla JS, no dependencies. |
| `ai-transformation/assets/` | **Yes** | 4 logo SVGs. `logo-mark.svg` and `logo-mark-white.svg` are used by the deck; the two lockups are included for completeness. |
| `ai-transformation/_ds/…/tokens/*.css` | **Yes** | The design tokens — colors, typography, spacing, effects, font faces. Loaded in that exact order by `index.html`. |
| `ai-transformation/_ds/…/styles.css` | **Yes** | Design-system component styles. |
| `ai-transformation/_ds/…/fonts/*.ttf` | **Yes** | Figtree, self-hosted: 2 variable fonts (roman + italic, weight 300–900) plus 12 static cuts as fallbacks. |
| `ai-transformation/_ds/…/_ds_manifest.json` | No | Machine-readable index of the design system: every token name/value, component list, font registry. Useful for tooling. |
| `ai-transformation/_ds/…/_ds_bundle.js`, `_adherence.oxlintrc.json` | No | Design-system tooling — component bundle and the lint config that enforces token use over raw hex/px. |
| `ai-transformation/_ds/…/readme.md` | No | The design system's own documentation. |
| `reference/brand-kit-v3.html` | No | The full visual brand kit page from the source repo's root (`v3.html`) — the human-readable style guide: palette, gradients, type scale, logo usage. Self-contained, open it in a browser. |
| `reference/design-system-readme.md` | No | Copy of the design-system readme, surfaced here so you don't have to dig into `_ds/`. |

The `reference/` folder is documentation only — the deck does not load anything
from it. Delete it if you want the leanest possible repo; the deck is unaffected.

## The design system: "The Hours" / Steady

Included in full at
`ai-transformation/_ds/the-hours-design-system-fb01919a-f688-4bd8-9f00-cb38461d1c6a/`.
Keep that folder name as-is — `index.html` references it literally in six
`<link>` tags. If you must rename it, update all six.

**Core palette** — coral `#F27059` is the brand; peach `#FFB088` and amber
`#F29E4C` are its warm family; teal `#3DB8B0`, sky `#6BA3E8` and lavender
`#9B8FD4` support but never lead. Ink is navy `#1E2A3A` on warm cream
`#FFF5EB` canvases — no cold greys.

**Type** — Figtree throughout. Light (300) headlines with negative tracking,
regular (400) body, medium (500) UI, semibold (600) accents.

**Signature effects** — an SVG-noise grain film over every gradient, and a
glass surface (22% white fill, 24px blur, white text only) for floating panels
on gradients. Both are tokens in `tokens/effects.css`.

The deck's own slide backgrounds are a deliberate dark→bright progression
(`.t-deep` → `.t-navy` → `.t-soft` → `.t-dawn` → `.t-cream` → `.t-warm` →
`.t-rise`), defined in the `<style>` block at the top of `index.html`.

## Local preview

Don't open `index.html` with `file://` — the fonts and stylesheets will be
blocked. Serve it:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/ai-transformation/#1`.

## Notes

- **The `#1` hash** is slide 1. `deck-stage.js` keeps the hash in sync as you
  navigate, so any slide is directly linkable.
- **Export to PDF**: open the deck and use the browser's Print → Save as PDF.
  `deck-stage.js` ships a `@media print` block that lays out one slide per page
  at full design size — no extra setup.
- **Repo can be public or private**, but Pages on a private repo requires a paid
  plan. Public is the free path.
- **Custom domain / user-root repo**: if you name the repo `<user>.github.io`
  instead, the deck serves at `https://<user>.github.io/ai-transformation/#1`
  (no repo segment). Still no file edits needed.
