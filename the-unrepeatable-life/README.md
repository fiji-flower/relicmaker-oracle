# THE UNREPEATABLE LIFE — Download edition

## Open the atelier

1. Extract this ZIP completely.
2. Open `docs/index.html` in your browser.
3. Allow JavaScript. No installation, account, or internet connection is required.

All six artworks and the functioning interface are included. Personal entries stay in your browser when local saving is available; the footer reports the actual saving status. Local-file saving varies by browser. Use **Keep / export** to keep a separate copy. Entries from the hosted atelier do not automatically transfer to this download.

## Source files

- `docs/index.html` — page
- `docs/style.css` — styling
- `docs/app.js` — interactions
- `docs/assets/` — room and five card illustrations
- `image-prompts.json` — original image-generation prompts

To serve locally instead, run `python3 -m http.server 8000 --directory docs` from the project root and open http://localhost:8000. This is optional. For web hosting, publish the contents of `docs` (this is what GitHub Pages serves).

---

# THE UNREPEATABLE LIFE

A private, browser-local first experience for Sugarbyte. EARTHSIGNAL is a custom, tarot-inspired oracle with five original illustrations. The atelier includes a generated room illustration, a native SVG sanctuary and symbolic avatar, intention-derived sigils, readings, sensory relics, making sessions, boundary reflection, and exports.

Run as a static site from `dist`. No dependencies, external font requests, analytics, AI inference, or backend journal. `localStorage` is attempted; an honest session-only status is shown when blocked. Draft sensory moments are excluded from persistent state until saved. Downloads use browser Blob URLs, with a visible text-copy fallback. Entries do not sync between the hosted site and an embedded preview, devices, or different browsers. The optional timer is page-local and resets after closing/reload.

The six raster assets were created using the built-in image-generation tool; their original generation prompts are retained in `image-prompts.json`. The references supplied by Anna were used for atmosphere and objects, not facial identity. The originals remain separate from this source; deployable WebP copies are in `dist/assets/`.

Random drawing uses rejection sampling with `crypto.getRandomValues` when available, with a Math.random fallback. Sigil orbit positions are a deterministic hash of the written hope (or agency sentence if no hope is entered); no semantic or spiritual measurement is performed. The user can revise all interpretations. The custom-deck route has no external tarot database or image recognition.

All example relics are explicitly labeled and excluded from exports. Interface wording makes room for uncertainty, boundaries, mutual participation, private pleasure, rest, and unfinished work.
